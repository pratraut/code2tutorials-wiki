# Chapter 9: Durable Events and Live Sync

In [Chapter 8: PostgreSQL Store and Repositories](08_postgresql_store_and_repositories.md), we saw that every row of ARUSTEX lives in PostgreSQL and every change passes through one `Store` gateway. We briefly met the `events` table there — we know that every state change writes a row into it — but we never asked the question a curious beginner asks next: *how does that table actually make the TUI feel instant?*

That's what this chapter is about.

## The problem we're solving

Imagine the operator has the TUI open. It's showing the list of tasks. Now three things happen out in the daemon:

- **At 9:03 AM**, a worker session finishes a batch, so the `"totals-check"` task moves from `Running` to `NeedsReview`.
- **At 9:04 AM**, an approval is requested on a finding.
- **At 9:10 AM**, the operator's laptop goes to sleep. They wake it up at 9:20 and want to see what changed while they were gone.

The naive way to keep the TUI current is **polling**: refresh the list every second. That works, but it's wasteful (thousands of redundant database queries) and laggy (always up to a second behind). ARUSTEX does something better: **push**. When the daemon knows something changed, it tells the TUI immediately. And when the TUI comes back after a disconnect — dropped socket, sleeping laptop, crashed daemon — it catches up *from where it left off* without losing its place.

That "catch up from where you left off" part is the hard bit. If we just pushed live events and forgot them, a disconnected client would miss everything. So we also need **durable history**: a record of every event, in order, that a client can replay later.

The overall idea has a name: **durable events and live sync**. The word "durable" means *stored reliably*; "live sync" means *delivered in real time*.

## A numbered bulletin board

Picture a corkboard in an office lobby. Every time something important happens, someone pins a **numbered notice** to it:

> **Notice #1:** Task created — "totals-check"  
> **Notice #2:** Task status changed to queued  
> **Notice #3:** Session started  
> **Notice #4:** Finding recorded (severity high)  
> **Notice #5:** Task status changed to needs_review

The numbers increase strictly — 1, 2, 3, 4, 5 — and never go backward. Notices are pinned **at the same moment** as the actual change; there is no chance of a change happening without its notice.

Now imagine **readers**:

- **A reader who is sitting right there** sees each notice as it's pinned. That's the *live* path.
- **A reader who stepped out for coffee** remembers the number they last saw (say, #3). When they come back, they ask: *"Show me everything after #3."* They get #4 and #5. That's the *replay* path.
- **A reader who went on vacation and comes back to 80,000 notices** is told: *"That's too many to replay; just look at the board fresh."* That's `Resync`.

That's the whole chapter. Every concept we'll look at is a piece of this corkboard.

## Key concepts, one by one

### 1. `DomainEvent` — the kind of notice

A **`DomainEvent`** is a small enum describing *what kind of thing happened*. There are sixteen variants today (task created, approval decided, finding recorded, ...), but each has the same shape: a tag saying what kind, followed by just enough fields to describe it.

A couple of examples:

```rust
DomainEvent::TaskCreated { task_id: TaskId(7), name: "totals-check".into() }
DomainEvent::TaskStatusChanged {
    task_id: TaskId(7), from: TaskStatus::Running,
    to: TaskStatus::NeedsReview, reason: None,
}
```

The first says "task 7 was created with this name." The second says "task 7 moved from running to needs_review." Neither one repeats the entire task — just the fact that changed.

Every event also has a stable **`kind()`** name for storage. For example, `TaskCreated` becomes the string `"task_created"`. That's what gets stored in the `events` table's `kind` column, so you can query by kind later if you want.

### 2. `EventEnvelope` — the notice with its number and timestamp

Here's how the plain `DomainEvent` gets wrapped into something sendable:

```rust
pub struct EventEnvelope {
    pub seq: i64,                       // the notice number
    pub at: DateTime<Utc>,              // when it was pinned
    pub task_id: Option<TaskId>,        // related task, if any
    pub session_id: Option<SessionId>,  // related session, if any
    pub event: DomainEvent,             // the actual notice
}
```

Read the field order: **number first, then when, then context, then the payload.** The `seq` is the most important field — it's what turns a stream of notices into a **resumable history**. Every client remembers the last `seq` it saw, and that's all it needs to catch up.

`task_id` and `session_id` are optional because not every event belongs to a task ()a `DaemonStarted` event, say) or to a session (a `TaskCreated` event). They're there for **filtering**: a client that only cares about task 7 can ignore everything whose `task_id` isn't 7.

### 3. The `seq` number is strictly increasing

The `seq` isn't generated in Rust. It's assigned by PostgreSQL when the row is inserted — an **auto-incrementing sequence** (the `BIGSERIAL` column type). So:

- Every event's `seq` is **unique**.
- Every event's `seq` is **larger than all previous ones**.
- Two events can never share a number.

That last part is what makes the corkboard analogy work. When you tell the server *"give me everything after 42"*, it can meaningfully carry on from 43. There is no ambiguity, no duplicate, no gap.

### 4. Written in the same transaction as the change

Here's the rule that makes everything safe. When the store changes something (say, moves a task's status), the event is written **in the same database transaction**:

```
BEGIN
  UPDATE tasks SET status = 'needs_review' WHERE id = 7;
  INSERT INTO events (kind, payload) VALUES ('task_status_changed', {...});
  INSERT INTO audit_log (actor, action, ...) VALUES (...);
COMMIT
```

Three writes, one transaction. The consequence:

- If the transaction fails, **no event is written** — and no change either.
- If it succeeds, both the change and its notice land together.
- If the process dies right after `COMMIT` but before the live broadcast, the event is still in the table — a reconnecting client will replay it. **Nothing is lost.**

That's the "durable" half of "durable events."

### 5. The advisory lock makes `seq` order match commit order

A subtle point. Two writers might both try to insert events at the same time. If we let PostgreSQL assign `seq` freely, then in rare cases you could see:

- Transaction A gets `seq=42` (from `INSERT ...`)
- Transaction B gets `seq=43`
- Transaction B commits first — good.
- Transaction A commits second — **bad**: someone reading at "seq up to 42" would already have missed #43, and #42 would land *after*.

To avoid this, ARUSTEX takes a small **advisory lock** before inserting the event:

```sql
SELECT pg_advisory_xact_lock(7405623341);
```

This is a single database mutex that **serializes event writers**. Only one transaction can insert an event at a time, and it holds the lock until it commits. That's why `seq` order always equals *commit* order — which is what makes "give me everything after 42" a coherent request.

### 6. Transient events: live only, no number

One event kind doesn't fit this picture: **`OutputDelta`**. That's the little streamed text chunks from a model as it runs, e.g.:

```rust
DomainEvent::OutputDelta { session_id: s, text: "The finding is..." }
```

A model can stream thousands of these tiny chunks. Storing all of them would bloat the events table for no benefit — nobody needs to *replay* the mid-sentence of yesterday's model output.

So ARUSTEX marks `OutputDelta` as **transient**:

```rust
pub fn is_transient(&self) -> bool {
    matches!(self, Self::OutputDelta { .. })
}
```

Transient events are **never stored**. They get `seq = 0` (which means "no number, just broadcast") and travel only on the live path. A reconnecting client will never see yesterday's `OutputDelta` — the persisted transcript (written separately) covers what matters.

### 7. Live broadcast: the in-memory chime

Here's the second half of the picture. When a transaction commits and its events are durably written, the store **also** sends them to any clients that are listening right now. This is not stored — it's a **broadcast channel** in memory:

```rust
pub fn subscribe_live(&self) -> broadcast::Receiver<EventEnvelope> {
    self.events.subscribe()
}
```

`broadcast::channel` is Tokio's "one message, many readers" channel. Every live client gets a little receiver; the store keeps one sender. When `commit` fires, it sends to the sender and every receiver gets a copy.

The nice property: **no receivers is fine.** If nobody's listening, the `send` just returns an error the store ignores. The events are already safely in the `events` table for later.

### 8. Subscribe: replay, then live

Now we come to the interesting request. A client doesn't just receive events — it **subscribes**:

```rust
Request::Subscribe { after_seq: 42 }
```

That's the client saying: *"I've seen everything up through 42. Now keep me up to date."* The server's job is to give it everything after 42 — first the **stored** history, then the **live** stream. Two halves, no gaps, no duplicates.

The server opens a subscription *first*, then reads the latest sequence:

```rust
// Open BEFORE reading the tail so no events fall between the two.
let mut live = store.subscribe_live();
let latest = store.latest_event_seq().await?;
```

That order is important. If we read the latest first and then subscribed, any event written in the tiny gap would be missed. Subscribing first guarantees no gap.

Then the server replies with the sequence it's caught up to:

```rust
Response::Subscribed { latest_seq: latest }
```

Now the client knows its "high-water mark." And the server **replays** stored events before that mark — in pages of up to 1000 — before starting to forward live events.

### 9. `Resync`: when you're too far behind

There's one case where replay would be absurd: a client that says `Subscribe { after_seq: 12 }` when the latest is 400,000. Replaying 399,988 events at 1000 per page would be 400 database round trips and a huge burst of JSON. Instead, ARUSTEX just says *"please refresh from scratch."*

That's the **`Resync`** frame:

```rust
ServerFrame::Resync { v, latest_seq }
```

The rule is simple. If `latest - after_seq > MAX_REPLAY` (50,000), the server skips replay and sends a bare `Resync` frame with the current sequence. The client's job: **take a fresh snapshot** of whatever it was displaying (Dashboard, task list, whatever), update its `after_seq` to `latest_seq`, and re-subscribe. It's the "please just look at the bulletin board fresh" from our analogy.

The same treatment happens if a live subscriber **falls behind** — for example, the client isn't draining its connection fast enough and its outbox fills up. Then the server sends `Resync` and closes the stream. The client knows to restart from a fresh snapshot.

### 10. Client-side overflow: what a slow client does

Symmetrically, the **client** also has a bounded event queue. The TUI can be slow (rendering, drawing); the daemon can push events faster than the TUI drains them. When the client's `events` channel is full and a new event arrives, `try_send` returns an error — and the client can't just silently drop events.

The `push_event` helper handles this with a **sticky overflow flag**. First, the "remember we're behind" part:

```rust
if *overflow {
    // Try to deliver the Resync; if it fits, we're caught up.
    if events.try_send(ClientEvent::Resync { latest_seq: last_seq }).is_ok() {
        *overflow = false;
    }
    return;
}
```

And the "normal case" part:

```rust
// Push the event; if the queue is full, drop it and enter
// overflow mode (the next push will deliver a Resync instead).
if events.try_send(event).is_err() { *overflow = true; }
```

Read it as three cases:

- **Normal, queue has room:** push the event.
- **Normal, queue is full:** flip to overflow mode, drop the event.
- **Overflow mode, queue has room:** push a **Resync** (not the missed events). Turn off overflow mode.

That's the whole "slow client" story. The TUI app sees either a real event or a `Resync`; it never silently misses events.

## How to use it: the TUI's subscription loop

You don't have to write any of this yourself — the TUI does it for you. But knowing the flow helps when you're reading the code.

1. The TUI **connects** to the daemon. This is the `Client::connect` from [Chapter 3: Daemon, IPC Server and Services](03_daemon_ipc_server_and_services.md) — the handshake with `Hello`. It returns the client *and* a receiver of `ClientEvent`s.
2. The TUI **subscribes**: `Request::Subscribe { after_seq: 0 }`. The server replies `Subscribed { latest_seq }` and starts replaying.
3. On every `ClientEvent::Event(envelope)`, the TUI calls `App::on_event(envelope)` — which, per [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md), just **marks affected views dirty**. No fetching here; just a note.
4. The runtime's 400ms ticker picks up the dirty set and **refetches only the visible view**.
5. If `ClientEvent::Resync { latest_seq }` arrives, the TUI's runtime treats it as "everything is dirty": every visible view refreshes from a fresh snapshot.

Step 3 is the key insight. **Events don't carry the new state**; they carry **"this changed."** The TUI's refresh loop then asks the daemon for a proper snapshot of the affected view. That's why a `TaskStatusChanged` event has only `{ task_id, from, to, reason }` — enough to identify what changed, not enough to reconstruct the whole task. The TUI just reloads the task list.

The one exception is `OutputDelta` — those are streamed straight into a live transcript buffer, since there's no state to reload. That's the model's text arriving literally as it's generated.

## Under the hood: what happens when a client subscribes

Here's the timeline. Assume the client sends `Subscribe { after_seq: 42 }`, the daemon's latest sequence is 100, and event 101 arrives right after.

```mermaid
sequenceDiagram
    participant T as TUI
    participant S as IPC Server
    participant Store
    participant B as Broadcast

    T->>S: Subscribe { after_seq: 42 }
    S->>B: subscribe_live() (open receiver first)
    S->>Store: latest_event_seq() → 100
    S-->>T: Response::Subscribed { latest_seq: 100 }
    S->>Store: events_after(42, 1000) → 43..100
    S-->>T: Event frames (43, 44, ..., 100)
    Note over Store: Writer commits event 101
    Store->>B: send(envelope 101)
    B-->>S: receive 101
    S-->>T: Event frame (101)
```

Step by step:

1. **`Subscribe` arrives.** The server opens a **live receiver** on the broadcast channel *before* anything else.
2. **The server reads the latest `seq`.** It says 100. Now it knows the "ceiling" for replay.
3. **It sends `Subscribed { latest_seq: 100 }`.** The client can now tell the user "you've caught up to 100."
4. **It replays.** `events_after(42, 1000)` returns events 43 through 100. Each is sent as an `Event` frame. If there were more than 1000, it would loop and page.
5. **Then it forwards live.** Any event on the receiver — like 101 — is sent as an `Event` frame.
6. **It skips duplicates.** Events that arrived during the replay via the live channel are checked with `if event.seq <= last { continue; }`. So a client never sees 100 twice.

Now consider the "too far behind" variant. A client returns after a week and sends `Subscribe { after_seq: 100 }` when the latest is `500,000`:

- The server computes `500,000 - 100 = 499,900 > 50,000` (MAX_REPLAY).
- It sends a bare `Resync { latest_seq: 500,000 }`.
- It **does not** replay; it closes the subscription.
- The client knows to load a fresh snapshot, then re-subscribe from `500,000`.

One frame instead of 400 database round trips. Cheap, clear, and correct.

## A disconnected client, when the daemon restarts

Now a slightly more interesting case: the **daemon crashes and restarts**.

The good news: the `events` table is durable. When the new daemon comes up, its "latest seq" is whatever was committed before the crash. Nothing was lost.

The client's behavior:

1. The socket closes → `ClientEvent::Disconnected` arrives.
2. The TUI's reconnect loop reconnects with exponential backoff (described in [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md)).
3. When it succeeds, it subscribes again from the last `seq` it remembers.

Events that happened between crash and restart: they'll be replayed. Events that happened just before the crash and never made it to a commit: they never happened. There's no "hole" — the `events` table records only what actually committed.

## Under the hood: the code

Now let's look at the small pieces that make this work.

### `crates/arustex-core/src/events.rs` — the notice catalogue

This file defines `DomainEvent` and `EventEnvelope`. `DomainEvent` is a plain enum with `#[serde(tag = "type", rename_all = "snake_case")]`, so the JSON form is always `{"type": "task_created", "task_id": 7, ...}`. That's what `kind()` returns in string form too.

The `is_transient` check is one line:

```rust
pub fn is_transient(&self) -> bool {
    matches!(self, Self::OutputDelta { .. })
}
```

That's the whole "transient" rule — today only `OutputDelta`. The `..` inside the pattern means "match any fields." If a future event needs to be live-only, add another arm here.

### `crates/arustex-store/src/postgres.rs` — the two key helpers

Here's `insert_event`, heavily simplified:

```rust
pub(crate) async fn insert_event(
    tx: &mut Transaction<'static, Postgres>,
    task_id: Option<TaskId>, session_id: Option<SessionId>,
    event: DomainEvent,
) -> CoreResult<EventEnvelope> {
    // Serialize event writers so seq order = commit order.
    sqlx::query("SELECT pg_advisory_xact_lock(7405623341)").execute(&mut **tx).await?;
    // INSERT ... RETURNING seq, at → returns (seq, at)
    // Wrap in EventEnvelope and return it for later broadcast.
}
```

Two things to notice:

- **The advisory lock.** It has a fixed key (`7405623341`) and is held until the surrounding transaction commits. That's the mutex we discussed.
- **It runs *inside* an open transaction.** The caller already did `begin()`. So the insert becomes durable together with the change, which is the whole point.

And here's `commit`:

```rust
pub(crate) async fn commit(
    &self, tx: Transaction<'static, Postgres>,
    events: Vec<EventEnvelope>,
) -> CoreResult<()> {
    tx.commit().await?;      // first: make it durable
    self.broadcast(events);  // second: tell the live subscribers
    Ok(())
}
```

Read it top to bottom: **commit first, broadcast second.** That is a small but crucial rule: durability before visibility. If the broadcast happened first and the commit failed, subscribers would be told about changes that never actually happened.

### `crates/arustex-store/src/events.rs` — the query side

The `events_after` method does exactly what its name says:

```sql
SELECT seq, at, task_id, session_id, payload FROM events
WHERE seq > $1 ORDER BY seq LIMIT $2
```

That single query is the "replay from sequence N" operation. The `ORDER BY seq` matters — events are replayed **in order**. And `LIMIT $2` bounds a single query — the server calls this repeatedly in a loop, up to 1000 per page.

`latest_event_seq` is even simpler:

```sql
SELECT max(seq) FROM events
```

Empty table → `NULL` → `unwrap_or(0)`. So on a brand-new database, "catch me up" means "from sequence 0," which is correct.

### `crates/arustex-app/src/server.rs` — the subscribe function

This is the most interesting bit of code in the whole chapter. Its shape:

```rust
async fn subscribe(services: Arc<Services>, outbox: Outbox, id: u64, after_seq: i64) {
    let store = services.store().clone();
    let mut live = store.subscribe_live();          // ← open BEFORE reading latest
    let latest = store.latest_event_seq().await?;
    // ... send Subscribed { latest_seq: latest }
    // ... if latest - after_seq > MAX_REPLAY { send Resync; return }
    // ... replay in pages: events_after(last, REPLAY_PAGE)
    // ... forward live events, skipping any with seq <= last
}
```

Three details to notice:

- **`subscribe_live()` runs first.** We covered why: no gap between "latest" and "start receiving."
- **`MAX_REPLAY = 50_000`.** If the client is further behind than this, we send `Resync` and stop. One frame, no database round trips.
- **`if event.seq <= last { continue; }`.** Live events that arrived *during* replay are already covered; we skip them so the client doesn't see 100 twice.

There's also a **failure-handling path**: if a page of replay fails to fetch, or the outbox fills up mid-stream, the code sends a `Resync` and returns. That's how the server copes with slow clients: it doesn't try to catch them up with a huge backlog, it just says "refresh."

### `crates/arustex-app/src/client.rs` — the client side

The client's reader task does three things: it matches responses to requesting callers (via `id`), hands events to the app, and handles `Resync`. The event-handling bit is where the overflow-protection lives — we already saw `push_event` above.

The `last_seq` is tracked in the client's reader loop — every incoming `ServerFrame::Event { event, .. }` updates it if `event.seq > last_seq`. So when overflow hits, the `Resync` carries the most recent sequence number the client saw. The TUI knows exactly how far it had gotten.

## Putting it all together: the refund-totals use case

Let's close the loop with a small end-to-end story.

**Setup:** the TUI is open and subscribed at `after_seq = 42`. It has just been told the latest was 42.

1. **The worker session runs.** It reads 25 records from `"totals-check"`'s datasets and confirms the batch.
2. **Inside one transaction** (in the scheduler's code, using `Store`), the store changes the intent node state to `done` and inserts a `DomainEvent::WorkItemFinished { work_item_id, succeeded: true }`.
3. **The transaction commits.** The intent node is now `done` — its anchors now count towards [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md)'s coverage. The event row is in the `events` table with, say, `seq = 43`.
4. **The store broadcasts event 43** to its live sender. Every connected subscriber's receiver gets a copy.
5. **The TUI's server-side subscribe task** picks up event 43 and sends an `Event` frame to the client.
6. **The client** matches it to event 43 (advancing its `last_seq`), pushes it to `ClientEvent::Event(43)`, and the TUI's runtime delivers it to `App::on_event`.
7. **`App::on_event`** for `WorkItemFinished` marks the Tasks and Dashboard views **dirty** (the same pattern from [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md)).
8. **The 400ms ticker** fires. The visible view is Tasks → `App::take_dirty` produces a `Request::ListTasks { page }` — the TUI refreshes.
9. **The operator sees the new task state** in less than half a second, with no polling.

Now suppose the operator's laptop sleeps at 9:10 and wakes at 9:20. Events 44 through 500 happened while they slept. On reconnect:

1. **Client reconnects** and sends `Subscribe { after_seq: 43 }`.
2. **The server** replays 44 through 500 (one page of 457 events), then starts forwarding live events again.
3. **The TUI** processes them all → marks the same handful of views dirty (Tasks, Dashboard, Approvals, ...) many times over.
4. **On the next 400ms tick**, only the *visible* view and Dashboard are refetched — one request for the current screen, not 457 individual queries.
5. **The operator sees the new state** as if they'd been watching the whole time.

And if the operator had been gone for a week (500,000 events)? The server would have sent `Resync { latest_seq: 500_000 }` and the TUI would refresh its snapshot fresh — no flood.

## What "catch up" looks like in a fresh TUI

When you open a brand-new TUI, it doesn't just ask for events. It:

1. Loads `Dashboard` (a snapshot from the store) — the "current state."
2. Subscribes with `Subscribe { after_seq: ... }` — using `Dashboard.latest_seq` as the starting point.
3. Receives the replay, which brings it up to date.
4. Receives live events from then on.

That `Dashboard.latest_seq` field (`DashboardSnapshot.latest_seq` in the IPC protocol) is a neat little hint. The dashboard snapshot tells you *the sequence it was taken at*. The client knows: *"I got the snapshot at seq 42; ask for events after 42."* Everything from there forward is delivered by subscription. No double-fetching, no gap.

This is the "take a fresh snapshot then subscribe" pattern — the same one `Resync` asks the client to do, just done voluntarily at startup.

## Summary

In this chapter you learned how ARUSTEX keeps clients in sync:

- **`DomainEvent`** is the kind of notice — *what* happened (task created, approval decided, ...).
- **`EventEnvelope`** is the notice with its number and context — `seq`, `at`, `task_id`, `session_id`. The `seq` is what makes it resumable history.
- **`seq` is strictly increasing**, assigned by PostgreSQL, and serialized so commit order equals sequence order — via a small advisory lock in `insert_event`.
- **Events are written in the same transaction as the change they describe.** Both land together, or neither does. This is the "durable" in "durable events."
- **After commit, events are broadcast live** via an in-memory Tokio broadcast channel. No receivers is fine — the history is still in the table.
- **`OutputDelta`** events are **transient**: live only, never stored, with `seq = 0`. There's no reason to replay yesterday's model streaming.
- **`Request::Subscribe { after_seq }`** makes the server: open a live receiver *first*, then read the latest seq, then replay everything in between in pages, then forward live events.
- **`Resync`** is the "you fell too far behind, refresh from scratch" signal. Sent when a client is more than `MAX_REPLAY` (50,000) events behind, or when its outbox fills up, or when a subscriber's broadcast receiver lags.
- **On the client side**, a bounded event queue and an overflow flag ensure a slow TUI never grows its memory without bound and never silently drops events — it gets pushed into overflow mode and later a single `Resync`.
- **On the TUI side**, `App::on_event` doesn't fetch anything — it just marks views dirty. The visible view gets refreshed by the 400ms ticker's `take_dirty`. That's why the TUI feels instant without polling.

You now know what makes the TUI feel alive — a corkboard of numbered notices, a live chime, and a resumable history that lets a sleeping laptop wake up and catch up in one breath. In the next chapter, we'll follow the daemon's startup path: how it reads its configuration, resolves secret references, and decides which parts of the system to enable. See you at [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md).

