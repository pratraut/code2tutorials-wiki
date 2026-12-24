# Chapter 7: Reports and Telegram Notifications

In [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md) we built a map of what a task has reviewed — nodes, anchors, and a coverage number that says *"63 of 100 records reviewed."* That's very useful if you happen to be looking at a screen. But the operator is often *away* from the screen. They'd like a **permanent, printable answer** to "what happened in task 7?" and a **short ping** when the task finishes.

This chapter is about those two things: **Reports** (the printable answer) and **Telegram Notifications** (the ping).

## The problem we're solving

Imagine the "Check refund totals" task from [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md) has just finished. Its worker reviewed 100 refund records and recorded four findings. The operator wants to know:

1. **"What happened?"** — a fixed summary they can read later, send to a colleague, or archive. It must say *who produced each finding*, whether it was imported, model-generated, or confirmed.
2. **"Tell me when it's done."** — a short ping to Telegram so the operator doesn't have to refresh a terminal every five minutes.

Now here's the twist. Both answers must obey three safety rules at once:

- **Never leak record contents.** The report may say *"Missing total on record 17"*, but must **never** copy record 17's body into the report — even after redaction.
- **Never let a model claim a report is final.** A model can propose a draft, but only the operator can turn it into a final report.
- **Never give agents a megaphone.** A model cannot queue a notification, and it cannot pick the destination. There is one operator-configured chat, and that's it.

That last one is the most important. A model that could enqueue notifications could *spam the operator* or *send things to another chat*. We shut that door from inside the design.

## The analogy: a bound report and a sealed courier slip

Picture two objects on the operator's desk when a task finishes:

- **A bound final report** — a notebook that has been filled in, stitched together, and stamped with a date. Every page is **computed from stored data**: coverage numbers, findings, verdicts, origins. It references records by number (*"see record 17"*) — it never pastes their contents. Once bound, it does not change. If the operator wants a fresher one, they have to generate a new book.

- **A sealed courier slip** — a tiny envelope with a note inside that says only *"Task 7 finished — needs review — report #1."* It's sealed so nobody can alter the message. It goes to **one address**: the operator's Telegram chat. It's handed to a *courier* (the outbox loop), not sent directly — so if the courier is late or the address is temporarily unreachable, it can try again later.

The bound report is the *truth* for humans to read. The sealed slip is a *hint* to tell them truth exists.

## Key concepts, one by one

### 1. Reports are snapshots, not live views

A `Report` is a **fixed record of one moment**. It's built once, stored, and never updated.

- The body is a Markdown document (`body_markdown`) — readable by a human.
- The `document` field is a JSON payload — readable by a machine.
- `created_at` records when it was built. `finalized_at` records when the operator approved it (more on that shortly).

Because a report is a snapshot, it never lies about coverage: even if the task keeps running, the report says what coverage *was* at that moment.

### 2. A report references records; it never copies them

Look at what `build_report` actually puts in the report:

- The task's **name, objective, status, and token count**, from the task table.
- **Coverage numbers** — `reviewed / total`.
- Each **finding's** title, severity, status, category, summary, record IDs, and provenance.
- Counts of reviewer verdicts (`match`, `mismatch`, `inconclusive`).

What's *not* in a report? The **body** of any record. Even a redacted body stays out. A finding that says *"Missing total on record 17"* carries **`record_ids: [17]`** — a reference — but not the contents of record 17. If the operator wants to see the body, they open the Records view in the TUI, which shows it through the sanitizing glass filter from [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md).

The JSON document says this out loud in a `provenance.note` field:

> `"Computed from stored findings and review results; record bodies are not included."`

That note is the promise written into the file.

### 3. Two roads to a report: derived and model-generated

There are two ways a report can come into being, and they're labeled differently:

| Origin | Who made it | When it's used |
|--------|-------------|----------------|
| `derived` | The app itself, from stored data | `save_generated_report` (the automatic report on task finish) |
| `model_generated` | A model proposed a draft | `insert_report` with `Origin::ModelGenerated` and a `session_id` |

Derived reports are **deterministic** — run `build_report` twice on the same stored state and you get the same answer (aside from the timestamp). Model-generated reports are *proposals* — the model might have reworded things, and the report's own provenance field records *which session produced it*.

This distinction matters because the provenance labels travel with the report and with every finding inside it. In the Markdown, each row of the findings table has an **Origin** column showing *imported*, *model-generated*, *operator*, or *derived*.

### 4. Draft → final: the operator turns the key

Here's the tricky part. Even a *derived* report starts as a `draft`. Only the operator can move it to `final`:

```mermaid
stateDiagram-v2
    [*] --> draft: report generated
    draft --> final: operator finalizes
    final --> [*]
```

`finalize_report` does this **atomically** — one SQL statement that only fires if the report is still `draft`:

```sql
UPDATE reports
SET status = 'final', finalized_at = now()
WHERE id = $1 AND status = 'draft'
RETURNING *
```

If two operator clicks arrive at once, only one wins. That's the same "one hand on the key" pattern you saw in [Chapter 5: Findings, Approvals and Operator Review](05_findings_approvals_and_operator_review.md).

So the workflow is:

1. Task finishes → automatic `derived` report generated (status = `draft`).
2. Operator reads the report in the TUI.
3. Operator presses a key → `finalize_report` → status becomes `final`.

Even a generated report — safe and provenance-labeled — still needs a human's nod before it's declared final.

### 5. The notification outbox: durable, retryable

Notifications are **never sent directly**. They're written to a database table first, and a background loop claims them later:

```mermaid
stateDiagram-v2
    [*] --> pending: enqueue
    pending --> sending: claimed by worker
    sending --> sent: HTTP 200
    sending --> pending: failed (will retry)
    sending --> failed: gave up (max attempts)
    pending --> skipped: delivery disabled
```

Why this shape?

- If the network is flaky, the send can retry **without blocking the worker** that produced the notification.
- If the daemon crashes mid-send, the row stays in `sending` — and after 5 minutes it becomes due again. Nothing is silently lost.
- If delivery is disabled by config (the default!), any pending entries are marked `skipped`, and nothing is ever sent.

Failures back off **exponentially**: 15 seconds, 30, 60, 120, 240, … capped at one hour. After `max_attempts` (default 5), the row is marked `failed` and stays in the table with its `last_error` for the operator to see.

### 6. One fixed destination, no exceptions

The Telegram chat ID is read from configuration **once**, at `TelegramSender::new`:

```rust
let chat_id = cfg.chat_id.ok_or_else(|| ...)?;
let url = format!("{base}/bot{}/sendMessage", token.expose());
```

Once constructed, the sender *is* the destination. There's no parameter for a chat ID in `send()`. So even if some code wanted to choose a different chat, **it couldn't** — the sender doesn't expose that option.

And crucially: **there is no IPC request to enqueue a notification**. Agents can't invite themselves to the API because the API doesn't exist. The only paths that write to the notifications table are:

1. `NotifyHooks::task_finished` — the task runtime when a task completes, fails, or needs review.
2. `run_notifier` — when it sees a `DomainEvent::ApprovalRequested` on the live event stream and `approval_requested` is enabled.

Neither is something a model can trigger. This is the "no megaphone" rule, enforced structurally.

### 7. The slip carries only status text

The short text of a notification is crafted conservatively. Here's the actual function:

```rust
fn task_text(cfg: &TelegramConfig, task: &Task, report_id: Option<i64>) -> Option<String> {
    // ... picks the right event kind, checks cfg.events ...
    let name: String = task.display_name().chars().take(80).collect();
    format!("ARUSTEX task #{} \"{}\": {}",
        task.id, name, task.status)
}
```

The text contains:

- The task **number** (`#7`)
- The task's **display name**, truncated to 80 characters
- The task's **status** (`completed`, `failed`, `needs_review`)
- Optionally, a **report id**

That's it. **No record bodies. No finding summaries. No objectives. No paths.** The full text is also truncated to 1000 characters when enqueued. And approvals get a similarly short text: `"ARUSTEX approval #42 requested for propose_status_update"`.

The snippet uses `format!` with a fixed template. The message can only ever say what that template allows — even the "name" field is a *task name*, not a record.

## How to use it: the refund-totals completion

Let's put it together. The "Check refund totals" task has just completed. Here's what the operator sees.

**Step 1 — the notification arrives on their phone (if enabled):**

```
ARUSTEX task #7 "totals-check": completed (report #1)
```

Short. Sealed. Tells them the thing they actually want to know: *look at report 1*.

**Step 2 — they open the report in the TUI (Reports tab, key `8`).** The Markdown body looks like this (excerpt):

```markdown
# Report: totals-check

- Task: #7 (totals-check)
- Objective: Verify line totals
- Status: needs_review
- Review coverage: 63/100 records
- Tokens used: 15000

> Findings marked *model-generated* were produced by a workflow agent
> from imported records and are not verified unless their status is `confirmed`.

## Findings

| # | Severity | Status | Title | Records | Origin |
|---|---|---|---|---|---|
| 42 | high | pending | Missing total on record 17 | 17 | model-generated |
```

Two things stand out immediately:

- The **coverage number** comes from [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md). The same number the graphs compute is baked into the report.
- The **Origin** column says `model-generated`. The operator knows it's a model's finding — not a verified fact.

**Step 3 — they inspect finding #42.** The detail section pulls in the finding's summary (already a short human-readable field), the session it came from, and the severity. Record 17's body — maybe a refund confirmation with customer PII — is *not* there.

**Step 4 — after reading, the operator finalizes the report.** In the TUI, that fires `Request::FinalizeReport { id }`, which calls `finalize_report`. The report flips from `draft` to `final` and gains a `finalized_at` timestamp.

## Under the hood: what happens step-by-step

Let's trace the exact sequence when the worker session ends.

```mermaid
sequenceDiagram
    participant T as Task
    participant H as NotifyHooks
    participant S as Store
    participant N as Notifier
    participant TG as Telegram
    T->>H: task_finished
    H->>S: generate_report → save (derived, draft)
    H->>S: enqueue_notification (short text)
    Note over S: outbox row = pending
    N->>S: claim_notifications
    S-->>N: text, attempts
    N->>TG: sendMessage (status only)
    TG-->>N: HTTP 200
    N->>S: notification_sent
```

Step by step:

1. **Task runtime calls a hook.** When a task finishes, the scheduler calls `NotifyHooks::task_finished`. This hook is *the* integration point — it runs after the domain has moved the task to its terminal status.
2. **Report generated.** The hook calls `reports::generate_report(&store, task.id)`. That runs `build_report` (a snapshot from stored state) and `save_generated_report` (inserts a row with `origin = derived` and default status `draft`).
3. **Notification enqueued.** If Telegram is enabled *and* `task_completed` / `task_failed` / `task_needs_review` is in `cfg.events`, the hook formats the short text via `task_text` and calls `store.enqueue_notification`. The row goes in with `state = pending`.
4. **Notifier loop claims.** Independently, the notifier loop is ticking on `min_interval_secs` (default 3 seconds). On each tick, it calls `claim_notifications(1)`. That claims one row: flips `state` to `sending`, increments `attempts`, uses `FOR UPDATE SKIP LOCKED` so multiple notifiers can't fight over the same row.
5. **Notifier sends.** `TelegramSender::send` POSTs a tiny JSON `{chat_id, text}` to `https://api.telegram.org/bot<token>/sendMessage`.
6. **Success recorded.** On HTTP 200, `notification_sent` sets `state = 'sent'` and `sent_at = now()`. On failure, `notification_failed` schedules a retry with backoff.

Two things are worth highlighting:

- **Report generation and notification sending are independent.** The report succeeds even if Telegram is unreachable, and the notification succeeds even if report generation failed (in the latter case, the notification omits the report id).
- **The notifier loop runs in the daemon's runtime**, not on the task worker. So a slow Telegram API never makes a task "look slow".

## Deep dive into the code

Now the code. There are four files to look at, plus one migration.

### `crates/arustex-app/src/reports.rs` — the deterministic snapshot builder

This file defines `build_report` (the pure computation), `generate_report` (build + save), and the one password that keeps the report safe: `md()`.

`build_report` returns **three** things at once:

```rust
// returns (title, body_markdown, json_document)
Ok((title, body, document))
```

The same stored state produces a Markdown body for humans *and* a JSON document for machines. Consistency is guaranteed because both are built together — not generated separately and hoped to match.

The document's format is pinned:

```rust
pub const REPORT_FORMAT: &str = "arustex.report.v1";
```

If a future version of ARUSTEX changes the schema, the version string changes too. Any consumer can check it.

The Markdown escaper keeps table cells safe:

```rust
fn md(text: &str) -> String {
    text.replace('|', "\\|")
        .replace('<', "&lt;").replace('>', "&gt;")
        .replace(['\r', '\n'], " ")
}
```

A finding title containing `|` could otherwise break the findings table; `<script>` could otherwise inject raw HTML into a Markdown viewer. This is the report's own version of the "glass filter" from [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md) — a *text-level* filter for a different medium.

The provenance label helper turns the enum from [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md) into human-readable text:

```rust
fn origin_label(p: &Provenance) -> &'static str {
    match p.origin {
        Origin::Supplied => "imported",
        Origin::ModelGenerated => "model-generated",
        Origin::Operator => "operator",
        Origin::Derived => "derived",
    }
}
```

This string appears in the findings table so a reader can immediately see: *"this finding came from the model."*

### `crates/arustex-core/src/domain/report.rs` — the domain vocabulary

Two types, both tiny:

- **`ReportStatus`** — `Draft` or `Final`. A string enum, built with the same `str_enum!` macro used elsewhere, so the DB stores `"draft"` and `"final"` exactly.
- **`Report`** — the full record (id, task_id, title, status, origin, body_markdown, document, timestamps).

There's also **`ReportSummary`** — a "no body" version used in list views. That way listing 500 reports doesn't pull 4 MiB of Markdown per row.

### `crates/arustex-store/src/repository/reports.rs` — report storage plus the notification outbox

This file is the workhorse. It has **two jobs** stitched together: report CRUD, and the notification outbox.

**For reports:**

- `insert_report` (crate-private) — the single insert that *both* `save_generated_report` and any future model-draft path use.
- `save_generated_report` — the public method that always uses `Origin::Derived`:

  ```rust
  self.insert_report(
      task_id, title, body_markdown, document,
      Origin::Derived,   // ← mark it computed
      None,
  ).await
  ```

  Note the comment and the constant: a *derived* report is always stamped `Derived` — there's no way to accidentally produce a report that claims to be operator-authored.

- `finalize_report` — the atomic draft → final move. It's a single SQL `UPDATE ... WHERE id=$1 AND status='draft'`, wrapped in a transaction that also writes an audit row.

- `get_report`, `list_reports` — simple reads.

**For notifications:**

- `enqueue_notification` — writes one row with `state = pending`, truncated to 1000 characters:

  ```rust
  let text: String = text.chars().take(MAX_NOTIFICATION_CHARS).collect();
  if text.trim().is_empty() { return Err(...); }
  sqlx::query_scalar(
      "INSERT INTO notifications (kind, task_id, text) VALUES ($1, $2, $3) RETURNING id"
  )
  ```

  The `chars().take(1000)` is a courtesy — the DB `CHECK` also enforces it, so a bug in the code above can't sneak a longer message through.

- `claim_notifications(limit)` — the outbox claim. Reads *with lock* and flips state:

  ```sql
  WITH due AS (
      SELECT id FROM notifications
      WHERE state = 'pending' AND next_attempt_at <= now()
      ORDER BY id FOR UPDATE SKIP LOCKED LIMIT $1)
  UPDATE notifications n SET state = 'sending', attempts = n.attempts + 1
  FROM due WHERE n.id = due.id RETURNING ...
  ```

  `FOR UPDATE SKIP LOCKED` is the trick that makes this safe across multiple workers: each row is claimed by *one* worker; others skip it. The `state = 'sending' AND next_attempt_at <= now() - interval '5 minutes'` clause retries things stuck by a crashed sender.

- `notification_sent(id)` — happy path.

- `notification_failed(id, error, max_attempts)` — failure path with **exponential backoff**:

  ```sql
  next_attempt_at = now() +
    make_interval(secs => least(3600, 15 * power(2, attempts)::int))
  ```

  Read that out loud: `15 * 2^attempts`, capped at 3600 seconds (one hour). After `max_attempts`, the row is marked `failed` — no more tries.

- `skip_pending_notifications()` — the "delivery disabled" emergency exit.

### `crates/arustex-app/src/notify.rs` — the courier

This file knows only three things: the text, the destination, and how to fire one message.

**The text** is the `task_text` function we saw earlier. Minimal, truncated, fixed template.

**The destination** is constructed exactly once in `TelegramSender::new`. The sender holds:

- The `reqwest::Client`, configured with `redirect::Policy::none()` — no HTTP redirects (a malicious server can't redirect to a chat we didn't authorize).
- The assembled `url` with the token baked in.
- The `chat_id` — locked at construction.

The `send` method then POSTs a tiny JSON body:

```rust
.json(&serde_json::json!({
    "chat_id": self.chat_id,
    "text": text,
    "disable_web_page_preview": true,
}))
```

`disable_web_page_preview` is a small safety feature — if a task name accidentally contains a URL-looking string, Telegram won't render a link preview that could expose it to third parties.

Errors never leak the token either. On timeout it says `"request timed out"`, on connect failure `"connection failed"`, otherwise `"request failed"`. No URL. No token. This matters because notification failure text goes into the database (`last_error` column) and could later be displayed in the TUI.

**The loop** is `run_notifier`, a `tokio::select!` over three things:

```rust
tokio::select! {
    () = shutdown.cancelled() => return,
    event = live.recv() => { /* on ApprovalRequested, enqueue if enabled */ }
    _ = ticker.tick() => { deliver_one(&store, &sender, cfg.max_attempts).await; }
}
```

- If `shutdown` fires, the loop returns — graceful shutdown.
- If a live `ApprovalRequested` event arrives *and* `approval_requested` is enabled, it enqueues a short approval note. This is the *only* other enqueue path.
- On each tick (default 3 seconds), it calls `deliver_one`, which claims a single row, sends it, and records the outcome.

Why one message per tick? Rate limiting. `min_interval_secs = 3` means at most one message every 3 seconds. That's a natural limit: even if 500 tasks finish in one second, the operator's phone gets at most one message every 3 seconds — no spam, no Telegram rate-limit errors.

**When delivery is disabled** (the default), `run_notifier` doesn't send anything. Instead it calls `skip_pending_notifications` once to clear the backlog, then returns immediately. That's a nice feature: toggling Telegram off doesn't leave 500 stale notifications queued forever.

### `migrations/0005_reports_notifications.sql` — the tables

Two tables, each with strong constraints:

**`reports`** — with a `CHECK` that catches the invalidity:

```sql
status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'final')),
origin TEXT NOT NULL CHECK (origin IN (
    'supplied', 'model_generated', 'operator', 'derived')),
...
CHECK ((status = 'final') = (finalized_at IS NOT NULL))
```

That last `CHECK` says: *"a final report must have a finalization time, and a draft must not."* You can't accidentally write an inconsistent row — the database itself refuses.

**`notifications`** — the outbox:

```sql
kind TEXT NOT NULL,
text TEXT NOT NULL CHECK (length(text) BETWEEN 1 AND 1000),
state TEXT NOT NULL DEFAULT 'pending' CHECK (state IN (
    'pending', 'sending', 'sent', 'failed', 'skipped')),
```

Three things to notice:

- **`text` is capped at 1000 characters** at the schema level. The code also truncates 1000 — belt and suspenders.
- **`task_id` has no foreign key.** Notifications survive task deletion. That's intentional: the notification *is* a record of "task 5 failed" — even if task 5 is deleted, the notification history still exists.
- **`next_attempt_at` is indexed** with a partial index for `state IN ('pending', 'sending')`. Claim queries stay fast even with millions of sent rows in the table.

## The two guarantees, restated cleanly

By now you've seen every file. Let me restate the two safety promises and show exactly where each is enforced:

**"Record bodies never enter a report or notification."**

- In `build_report` (reports.rs) — only `findings`, `coverage`, task metadata, and verdict counts are ever inserted into the report. Records' `body` fields aren't even selected by the queries.
- In `task_text` (notify.rs) — only the task's `display_name()` (truncated to 80 chars), id, and status.
- In the JSON document's provenance note — the promise is written into the file itself.

**"Agents cannot enqueue notifications or choose the destination."**

- No `Request::EnqueueNotification` exists in the IPC protocol.
- No capability in [Chapter 13: Operation Registry and Capability Policy](13_operation_registry_and_capability_policy.md) maps to enqueuing notifications.
- `TelegramSender::send` has no chat_id parameter; the destination is *the sender*.
- Enqueue paths are limited to `NotifyHooks::task_finished` and `run_notifier` on an approval event — both internal to the daemon, both unreachable from a model tool call.

Two small structural facts, doing a lot of work.

## Putting it all together: one more pass over refund-totals

Let's close the loop with a small, end-to-end retelling.

1. **Task 7 ends.** The scheduler calls `NotifyHooks.task_finished(task)`.
2. **Report built.** `generate_report` calls `build_report`. It reads:
   - the task (`totals-check`, objective, status, token count),
   - the coverage number from [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md) — `63/100`,
   - the four findings (via `store.task_findings`) — *each carrying its own provenance*,
   - review verdicts from `list_review_results` (paginated).
3. **Report stored.** `save_generated_report` writes the row with `origin = derived`, `status = draft`, `body_markdown`, and `document` JSON. The database `CHECK`s reject an inconsistent row.
4. **Notification enqueued.** `NotifyHooks` composes `"ARUSTEX task #7 \"totals-check\": needs_review (report #1)"` and calls `enqueue_notification`. It's truncated to 1000 chars, but our text is 55 chars — fine.
5. **Notifier claims, sends, marks done.** On the next tick, `claim_notifications(1)` claims the row, `TelegramSender::send` POSTs, and `notification_sent` records success. The operator's phone buzzes.
6. **Operator reads the report.** In the TUI's Reports tab, the Markdown body renders — each finding labeled with `Origin`, the header stating *"model-generated findings are not verified unless their status is `confirmed`"*.
7. **Operator finalizes.** `Request::FinalizeReport` → `finalize_report` → status `draft → final` and `finalized_at = now()`. The `CHECK` enforces the pairing; the audit row remembers who did it.
8. **Later, a fresh report** can be generated to capture new findings — but the old one stays `final` and unchanged. Reports never lie about history.

## Summary

In this chapter you learned about the **output side** of ARUSTEX — how the system tells humans what happened without leaking anything or yielding control:

- **Reports are snapshots.** Computed from stored tasks, coverage, findings, and review verdicts. Once built, they don't change.
- **Reports reference records; they never copy record bodies.** A finding carries `record_ids` as references, not contents. The JSON document records this promise explicitly.
- **Two origins.** `derived` for computed reports (like `save_generated_report`); `model_generated` for model-proposed drafts. Both start as `draft`.
- **`draft → final`** is an operator-only move. `finalize_report` enforces it with an atomic SQL claim: only a `draft` row can become `final`. The database `CHECK` guarantees `final` and `finalized_at` always agree.
- **Notifications use a durable outbox.** They're written to a `notifications` table and later claimed and sent by `run_notifier`. On failure, they back off exponentially and retry. If the daemon crashes, stuck `sending` rows become due again after 5 minutes.
- **One destination, locked at construction.** The chat ID and bot token are baked into `TelegramSender::new`. There's no per-call parameter to change either. And there's **no IPC request** that enqueues a notification — agents can't even ask.
- **The slip is short and safe.** Task number, name (truncated), status, report ID. No record bodies. No finding summaries. Truncated to 1000 chars. Link previews disabled. Errors never contain the bot token.
- **Two enqueue paths** — `NotifyHooks::task_finished` and `run_notifier` on an `ApprovalRequested` event. Both live in the daemon; neither is model-callable.
- **When disabled, pending entries are skipped.** Turning Telegram off doesn't leave a backlog piling up.

You now know how ARUSTEX reports *and pings* — with a bound book and a sealed courier slip — and how those stay safe, deterministic, and under the operator's control.

In the next chapter, we'll follow that report, that outbox row, and every other piece of data down to their resting place: **PostgreSQL**. We'll see how the `Store` type wraps the database, how transactions work, and how the domain's rules are enforced by the schema itself.

[Chapter 8: PostgreSQL Store and Repositories](08_postgresql_store_and_repositories.md)

