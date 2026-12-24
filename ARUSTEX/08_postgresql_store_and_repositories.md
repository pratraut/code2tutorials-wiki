# Chapter 8: PostgreSQL Store and Repositories

In [Chapter 7: Reports and Telegram Notifications](07_reports_and_telegram_notifications.md), the "Check refund totals" task finished, wrote a report, and dropped a little outbox row for Telegram. We watched all of those rows appear — but we never asked the most basic question a beginner asks: *where do they actually live?*

This chapter answers it. Every row you've seen in the last four chapters lives in **one** place: PostgreSQL. And the whole thing is wrapped in **one** type you've already seen referenced: `Store`.

## The problem we're solving

By the time "Check refund totals" is done, ARUSTEX has written a lot of things to remember:

- The task row and its exploration graph.
- The imported records (from [Chapter 4](04_record_ingestion_and_redaction.md)).
- Findings and approvals (from [Chapter 5](05_findings_approvals_and_operator_review.md)).
- The coverage number the [Chapter 6](06_graphs_and_review_coverage.md) graphs computed.
- The report and the notification outbox row (from [Chapter 7](07_reports_and_telegram_notifications.md)).
- An audit entry and a domain event for each change.

Imagine storing all of that in three separate files and a small JSON log. You'd have to keep them in sync *by hand* — and "keeping things in sync by hand" is the bug factory.

ARUSTEX solves this by putting **everything in PostgreSQL** and passing **all access through a single gateway**.

## The analogy: a warehouse with specialized clerks

Picture PostgreSQL as a big, well-organized warehouse.

- **One loading dock** — the `Store`. There is exactly one way goods come in and go out.
- **One order ledger** — the connection pool. It tracks who has borrowed a forklift and for how long.
- **Specialized clerks** — the repositories. There's a clerk for records, one for tasks, one for findings, one for approvals, one for sessions, one for work items, one for graphs, and one for reports. You ask *the right clerk*; that clerk enforces its own aisle's rules.
- **A signed logbook** — the `audit_log` and `events` tables, written *at the same time* as the thing they describe.
- **A checklist at the dock** — the migrations. Before the warehouse opens, someone walks the aisles and makes sure every shelf is built to the right shape.

You never go rummaging in the warehouse yourself. You show up at the dock, say *"I need finding 17"*, and the finding clerk hands it over through a typed `Finding` — never raw SQL.

## Key concepts, one by one

### 1. `Store` is one gateway, not a pile of helpers

The public type is remarkably small:

```rust
pub struct Store {
    pool: PgPool,
    events: broadcast::Sender<EventEnvelope>,
}
```

Two fields, two jobs:

- **`pool`** owns the connections to PostgreSQL (the order ledger).
- **`events`** is a small in-memory broadcast that tells live subscribers — the TUI and the notifier — "something just happened."

`Store` is cheap to clone (it's just handles). That's how the daemon, `Services`, the scheduler, and the notifier all hold the *same* store: shared pool, shared event channel.

### 2. Repositories: one clerk per aggregate

The `arustex-store` crate groups its SQL by *what kind of thing it touches*:

| File | What it owns |
|------|--------------|
| `repository/records.rs` | Datasets and records |
| `repository/tasks.rs` | Tasks, exploration nodes, coverage, queue counts |
| `repository/reviews.rs` | Findings, approvals, notes, review results |
| `repository/work.rs` | Triggers, leases, queue mechanics |
| `repository/agents.rs` | Sessions, transcripts, checkpoints |
| `repository/graphs.rs` | The exploration and asset graphs |
| `repository/reports.rs` | Reports and the notification outbox |

Each file writes SQL only for its own aggregate. That's the "one clerk per aisle" rule: the records clerk cannot reach onto the work-items shelf. Short queries, obvious ownership, easier tests.

### 3. Port traits: callers speak interfaces, not SQL

Here's the architectural trick that makes the whole system testable. The runtime does **not** depend on `Store`. It depends on small **traits** declared in `arustex-core/src/ports.rs`:

```rust
#[async_trait]
pub trait TaskStore: Send + Sync {
    async fn get_task(&self, id: TaskId) -> CoreResult<Task>;
    async fn transition_task(&self, id: TaskId, to: TaskStatus, ...) -> CoreResult<Task>;
    // ...
}
```

The scheduler and services are written against `Arc<dyn TaskStore>`, not `Arc<Store>`. Then `Store` "implements" the trait:

```rust
#[async_trait]
impl TaskStore for Store {
    async fn get_task(&self, id: TaskId) -> CoreResult<Task> { /* the real query */ }
    // ...
}
```

That's the "ask the clerk through the intercom, not the warehouse door" trick. Two big wins:

- **Runtime code contains zero SQL.** A model workflow can only ask the store to change things via reviewed, typed port methods.
- **Tests can swap the warehouse.** An in-memory fake that implements `TaskStore` behaves just like PostgreSQL for a test run — no database required.

There are six ports: `EventSink`, `SessionStore`, `RecordSource`, `ReviewSink`, `TaskStore`, and `WorkQueue`. Each is a small, focused interface.

### 4. Transactions: domain change and event commit together

This is the safety rule that makes the system trustworthy. When a store method changes something *and* records an event, both happen inside **one transaction**:

```rust
let mut tx = self.begin().await?;
// 1. domain change (INSERT / UPDATE)
// 2. insert_event(...)  → a row in `events`
// 3. audit(...)         → a row in `audit_log`
self.commit(tx, vec![event]).await?;
```

`commit` does two things, in a fixed order: first `tx.commit()`, then broadcast to live subscribers. That order matters:

- If the transaction fails, **no event is broadcast** — no ghost notices.
- If the process dies mid-transaction, PostgreSQL rolls back. Neither the change nor the event happened.
- If the process dies *after* commit, the event is already durably in the `events` table, so a reconnecting client can replay it. That's what [Chapter 9](09_durable_events_and_live_sync.md) is about.

No half-written state, no lying notices.

### 5. Migrations: embedded, versioned, checked at the door

The schema isn't a folder of mystery `.sql` files on someone's laptop. It's **embedded into the binary**:

```rust
pub static MIGRATOR: Migrator = sqlx::migrate!("../../migrations");
```

That macro reads the `migrations/` folder at compile time and stitches it into the program. So the schema that created a database is *exactly* the schema the code expects — no "did I remember to copy the SQL?" bugs.

Before the daemon does anything, it checks:

```rust
let pending: Vec<_> = self.migration_status().await?
    .into_iter().filter(|m| !m.applied).collect();
if !pending.is_empty() {
    return Err(CoreError::Unavailable(
        "database schema is not up to date; run `arustex db migrate`"));
}
```

If a migration hasn't run, the daemon refuses to start and tells the operator exactly what to do — much friendlier than a mysterious "relation \"foo\" does not exist" ten seconds later.

### 6. One schema for backups, restores, tests, and production

Because the schema comes from the same embedded migrations everywhere, all four paths have the *same shape*:

- **Production** (driven by `arustex daemon`),
- **CLI maintenance** (`arustex db migrate`, `status`, `backup`),
- **Test databases** (a test harness runs the same migrator on a fresh database),
- **Restored backups** (a dump of the same schema, not a translation).

Like a warehouse chain that uses one blueprint for every building: a shelf built in the test warehouse is exactly the shelf built in production.

### 7. Errors map into one shared language

PostgreSQL speaks its own error language (five-character SQLSTATE codes). One helper, `db_err`, translates them into the `CoreError` classes you know from [Chapter 1](01_domain_model_and_provenance.md):

```rust
match db.code().as_deref() {
    Some("23505") => CoreError::Conflict(message),  // unique violation
    Some("23503") => CoreError::Invalid(...),       // bad foreign key
    Some("57014") => CoreError::Timeout(message),   // statement timeout
    _             => CoreError::Storage(message),
}
```

Now a duplicate key becomes `Conflict` — the exact same code the domain uses for "illegal state move" and the IPC layer sends on the wire. The operator, the TUI, and the daemon all see the same error class, no matter where in the stack it came from.

### 8. Audit and events live beside the change

Two helpers do the bookkeeping, and both accept the open transaction so they are *inside* the atomic unit:

```rust
pub(crate) async fn audit(tx, actor, action, subject, detail) -> CoreResult<()> {
    sqlx::query("INSERT INTO audit_log ...").execute(&mut **tx).await?;
    Ok(())
}
```

Every state-changing write adds an `audit_log` row naming the `actor` (for example `operator:uid1000` or `planner`). It's the same ledger idea from [Chapter 5](05_findings_approvals_and_operator_review.md): *who* did *what*.

`insert_event` adds one extra step *before* its insert:

```rust
sqlx::query("SELECT pg_advisory_xact_lock(7405623341)")
    .execute(&mut **tx).await.map_err(db_err)?;
```

That advisory lock serializes all event writers inside their transactions. It's a small trick, but it guarantees that the `seq` column of `events` increases in exactly commit order — so replaying from sequence N always sees a consistent history.

## How to use it: the refund-totals use case

The operator rarely thinks about `Store` directly, but there are three moments where they do.

### Moment 1 — preparing the database

Before the daemon runs:

```sh
arustex db migrate
arustex db status
```

The first calls `Store::migrate()`, which applies every embedded migration in order. The second calls `migration_status()` and prints each migration's version, description, and whether it's applied. If everything's applied, the daemon is safe to start.

### Moment 2 — the daemon starts

`Daemon::build` calls:

```rust
let store = Store::connect(&cfg.database_url, &StoreOptions::default()).await?;
store.ensure_migrated().await?;
```

One shared `Arc<Store>` flows into `Services`, the scheduler, the notifier, and the IPC server. That's the "one loading dock" from our analogy — every path goes through the same door.

### Moment 3 — the operator decides the approval

[Chapter 5](05_findings_approvals_and_operator_review.md) traced `Services::decide_approval`. Here's what the store does underneath:

```mermaid
sequenceDiagram
    participant Svc as Services
    participant Store
    participant PG as PostgreSQL
    participant Chan as Event Channel

    Svc->>Store: decide_approval(id, true, actor)
    Store->>PG: BEGIN
    Store->>PG: UPDATE approvals ... WHERE status='pending'
    PG-->>Store: row
    Store->>PG: INSERT audit_log (approval.decide)
    Store->>PG: INSERT events (approval_decided)
    PG-->>Store: seq
    Store->>PG: COMMIT
    Store->>Chan: broadcast(envelope)
    Store-->>Svc: Approval (status=Approved)
```

One transaction. The approval flips, the audit row appears, the event is written, *and only then* is the event broadcast to live subscribers. If anything in the middle fails, we're back to "approval still pending" — no half-applied state.

## Under the hood: how the pieces fit

Now let's peek at the actual code.

### `crates/arustex-store/src/lib.rs` — the module map

The public surface is one re-export line plus a short list of modules:

```rust
pub mod attachments;  pub mod backup;  pub mod events;
pub mod legacy;  pub mod migration;  pub mod postgres;
pub mod repository;  pub mod testing;

pub use postgres::{Store, StoreOptions};
```

`Store` and `StoreOptions` are the two types most callers touch. The rest are internal helpers or testing utilities.

### `crates/arustex-store/src/postgres.rs` — the loading dock

`Store::connect` parses the database URL, applies the configured timeouts, opens a connection pool, and wraps everything together:

```rust
pub async fn connect(url: &str, options: &StoreOptions) -> CoreResult<Self> {
    let connect: PgConnectOptions = url.parse().map_err(...)?;
    // ... statement_timeout, application_name ...
    let pool = PgPoolOptions::new()
        .max_connections(options.max_connections)
        .connect_with(connect).await.map_err(...)?;
    Ok(Self::from_pool(pool, options.event_buffer))
}
```

The `StoreOptions` defaults are friendly numbers: 16 connections, 10-second acquire timeout, 30-second statement timeout, event buffer of 1024. Same defaults whether the daemon, the CLI, or a test calls `connect` — no "why did production behave differently?" moments.

The `commit` method is tiny and central:

```rust
pub(crate) async fn commit(
    &self, tx: Transaction<'static, Postgres>, events: Vec<EventEnvelope>,
) -> CoreResult<()> {
    tx.commit().await.map_err(db_err)?;
    self.broadcast(events);
    Ok(())
}
```

Read it top to bottom: **commit the database first, broadcast the event second**. Two lines, one invariant.

`broadcast` is "fire and forget". If nobody is listening right now, that's fine — the events are durably in the `events` table and any future subscriber can replay them from there.

### `crates/arustex-store/src/migration.rs` — the embedded schema

We already saw `MIGRATOR` and `ensure_migrated`. One more small type powers `arustex db status`:

```rust
pub struct MigrationState {
    pub version: i64,
    pub description: String,
    pub applied: bool,
}
```

One small struct, printed as a table by the CLI. The operator can see at a glance: *"ah, migration 0005 hasn't been applied yet — that's why the daemon refuses to start."*

### `crates/arustex-store/src/repository/reviews.rs` — the approval clerk

The approval repository shows the whole transaction pattern in one method. First, the atomic claim:

```rust
let mut tx = self.begin().await?;
let row = sqlx::query(
    "UPDATE approvals SET status = $2, decided_by = $3, reason = $4,
            decided_at = now()
     WHERE id = $1 AND status = 'pending' RETURNING *")
    .bind(id.0).bind(status.as_str()).bind(actor).bind(reason)
    .fetch_optional(&mut *tx).await.map_err(db_err)?;
```

That `WHERE status = 'pending'` is the whole safety property: if the approval was already decided, no row comes back, and the function returns `Conflict`. You cannot decide twice — even if two operator clicks arrive at the same instant.

Then the audit row and the event, in the *same* transaction:

```rust
audit(&mut tx, actor, "approval.decide",
      &format!("approval:{id}"), serde_json::json!({"approve": approve})).await?;
let event = insert_event(&mut tx, approval.task_id, approval.session_id,
      DomainEvent::ApprovalDecided { approval_id: id, approved: approve }).await?;
self.commit(tx, vec![event]).await?;
```

A handful of lines, three concerns, one atomic unit. You'll see this exact shape repeated across every repository file.

### `crates/arustex-store/src/repository/tasks.rs` — the task clerk and the `TaskStore` port

`create_task` is the "how many things must happen together" example. In one transaction it:

1. Inserts an `explorations` row,
2. Inserts a `begin` and a `goal` node,
3. Draws a `derived_from` edge between them,
4. Inserts the `tasks` row,
5. Inserts one `task_datasets` row per dataset,
6. Records a `TaskCreated` event,
7. Records a `task.create` audit row.

If step 5 fails, the operator gets an error and none of rows 1–4 persist. The task never appears with a missing dataset. That's the promise of a transaction in one sentence: *"all or nothing."*

Further down, `impl TaskStore for Store` is tiny — each method just delegates to the corresponding `Store` method. That's the port adapter in action: the interface card delegates straight to the clerk.

### `crates/arustex-core/src/ports.rs` — the interface cards

Six traits, all small, all `#[async_trait]`, all returning `CoreResult<…>`. The important design fact is their **location**: they live in `arustex-core`, not in `arustex-store`. That keeps the dependency arrow pointing one way:

```text
runtime code  →  ports (abstract)  →  Store (concrete)  →  PostgreSQL
```

The runtime doesn't know PostgreSQL exists. That's what lets `arustex-app`'s tests use a fake store with no database at all.

## Putting it all together: the refund-totals story, from the warehouse's view

Let's close the loop one more time, this time focusing on the store.

1. **Operator runs `arustex db migrate`.** Every embedded migration applies; the schema is at the right version.
2. **The daemon starts.** `Store::connect` opens a 16-connection pool; `ensure_migrated` confirms there is nothing pending. One `Arc<Store>` is shared with everyone.
3. **Operator imports records.** `Store::ingest_records` opens a transaction, validates, redacts, hashes, upserts, writes a `RecordsImported` event, commits, then broadcasts — exactly the flow from [Chapter 4](04_record_ingestion_and_redaction.md), now seen from the warehouse's point of view.
4. **Operator creates the task.** `Store::create_task` runs seven inserts and one event in a single transaction. The TUI is notified by the broadcast.
5. **The scheduler leases work.** `Store::claim` uses `FOR UPDATE SKIP LOCKED` to claim a queue item; `Store::complete` flips it to `done` and emits a `WorkItemFinished` event, both in one transaction.
6. **A model produces a finding.** `Store::create_finding` sets `status = pending` (the provenance rule from [Chapter 1](01_domain_model_and_provenance.md)), inserts record anchors, records a `FindingRecorded` event, and drops in an audit row.
7. **Operator decides the approval.** `Store::decide_approval` claims the decision atomically, records an audit entry, writes an event, and commits.
8. **The task finishes.** `Store::save_generated_report` writes a `derived` draft; the notification outbox row goes in as `pending`; the notifier later claims and sends it.
9. **Everything above lives in one PostgreSQL database** — one `Store`, one schema, one set of migrations, one error language.

Every arrow is one ticket at the same loading dock.

## Summary

In this chapter you learned that **PostgreSQL is ARUSTEX's one and only datastore**, wrapped in one type:

- **`Store`** is the single gateway. It holds a connection pool (16 connections, 10-second acquire timeout, 30-second statement timeout) and a live event channel.
- **Repositories** are the specialized clerks — one per aggregate (`records`, `tasks`, `reviews`, `work`, `agents`, `graphs`, `reports`). Each holds only the SQL for its own aisle.
- **Port traits** (`TaskStore`, `WorkQueue`, `SessionStore`, `RecordSource`, `ReviewSink`, `EventSink`) live in `arustex-core`. Runtime code depends on them; tests can swap in a fake.
- **Transactions commit changes and events together.** `commit(tx, events)` calls `tx.commit()` first, then broadcasts. No half-applied state, no lying notices. `audit` and `insert_event` take the open transaction so they are inside the same atomic unit.
- **The advisory lock in `insert_event`** serializes event writers so `seq` is monotonic in commit order.
- **Migrations are embedded and versioned** via `sqlx::migrate!`. `ensure_migrated` makes the daemon refuse to start with a clear message if the schema is behind.
- **One schema for backups, restores, tests, and production.** Tests run the same migrator; a restore is a schema-preserving copy.
- **PostgreSQL errors map into `CoreError`** in one place (`db_err`), so duplicate keys become `Conflict`, foreign-key violations become `Invalid`, and timeouts become `Timeout`.
- **Everything durable lives here**: tasks, sessions, records, findings, approvals, work items, graphs, reports, transcripts, audit rows, notification outbox rows, attachments, and events. No other datastore.

You now know where every row from Chapters 4–7 actually lives and how it got there safely. In [Chapter 9: Durable Events and Live Sync](09_durable_events_and_live_sync.md), we'll zoom into the one table we've talked around but not fully explained — `events` — and see how the daemon, the TUI, and a reconnecting client all stay in step with it.

