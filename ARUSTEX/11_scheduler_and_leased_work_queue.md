# Chapter 11: Scheduler and Leased Work Queue

In [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md), we started the daemon and watched it open its sealed secret envelopes. The daemon is now awake, connected to PostgreSQL, and ready to work. But being *ready* is not the same as *doing something*. This chapter is about the part of ARUSTEX that actually drives tasks forward: the **scheduler** and its **leased work queue**.

## The problem we're solving

Imagine the operator created the “Check refund totals” task from [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md). The task has 100 refund records, a batch size of 25, and a maximum of 2 workers.

The operator wants the system to:

- Split the 100 records into batches of 25.
- Run at most 2 batches at a time for this task.
- Hand each batch to a worker session.
- Never review the same record twice by accident.
- Keep going if a worker crashes.
- Retry temporary failures, but not forever.
- Compare successful worker results with a reviewer.
- Finish the task as `Completed` only when everything is in good shape.
- Mark the task `NeedsReview` if batches failed or a reviewer disagrees.

That is a lot of coordination. ARUSTEX solves it with a **dispatch office** and **numbered tickets**.

## The dispatch office analogy

Picture a busy dispatch office:

- The **scheduler** is the dispatcher. It looks at the room, checks which tickets are due, and hands out work.
- A **work item** is a numbered ticket. It says: “Review these 25 records” or “Compare this batch’s result.”
- The **work queue** is the tray where numbered tickets wait.
- A **lease** is a temporary claim on a ticket. A worker does not own the ticket forever; it borrows it for a short time.
- A **heartbeat** is the worker checking in: “I’m still working on ticket #5.”
- If the worker crashes, the lease expires and the ticket goes back into the tray for someone else.
- A **trigger** is an appointment the operator configured: “Re-check this task every hour” or “Re-check when new records are imported.”

The important rule is: **a lease is a loan, not ownership**. The ticket can be reissued safely after the loan expires.

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> leased: claim
    leased --> done: complete
    leased --> queued: retry / release / expired
    leased --> failed: give up
    queued --> cancelled
    leased --> cancelled
```

This state diagram is the whole life of a ticket. Now let’s unpack the pieces one by one.

## Key concepts, one by one

### 1. A work item is a numbered ticket

A **work item** is one unit of queued work. It has a kind, a list of records, a status, and lease information.

| Field | Meaning |
|-------|---------|
| `kind` | `review` or `compare` |
| `record_ids` | Which records this ticket covers (at most 1000) |
| `status` | `queued`, `leased`, `done`, `failed`, or `cancelled` |
| `attempts` | How many times a worker has tried |
| `max_attempts` | When to stop retrying |
| `lease_owner` | Which worker currently holds the ticket |
| `lease_expires_at` | When the loan expires |
| `node_id` | The exploration node this ticket belongs to |

The `node_id` connects the ticket to the review map from [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md). When the ticket finishes, its exploration node closes, and the records it anchors become “reviewed” for coverage.

The `operation_id` is a unique UUID for the work item. It is another safety label: every ticket has its own identity.

### 2. The scheduler tick is one pass of the dispatch office

The scheduler does not run one giant loop forever inside one function. Instead, it performs a **tick**: one short pass that looks at the whole office and does the next useful things.

A tick roughly does this:

1. Recover expired leases.
2. Fire due triggers.
3. Time out overdue tasks.
4. Plan new batches for running tasks.
5. Claim queued work items.
6. Start worker executions.
7. Finish tasks whose queues are empty and whose records are all planned.

At the end, it returns a small report:

```rust
pub struct TickReport {
    pub recovered: u64,
    pub planned_items: usize,
    pub started: usize,
    pub finished_tasks: Vec<(TaskId, TaskStatus)>,
}
```

This report is useful for logs and tests. For example, a test can assert “this tick recovered 1 expired lease, planned 4 items, and started 2 workers.”

### 3. Planning splits unplanned records into batches

Before any review ticket exists, the scheduler has to decide what to review. It asks the store:

> “Which records in this task’s datasets are not covered by any review work item yet?”

That query is the heart of “plan records not yet covered”:

```sql
SELECT r.id FROM records r
JOIN task_datasets td ON td.dataset_id = r.dataset_id AND td.task_id = $1
WHERE NOT EXISTS (
  SELECT 1 FROM work_items w
  WHERE w.task_id = $1 AND w.kind = 'review' AND r.id = ANY (w.record_ids))
```

It returns the missing records in ascending order. Then the scheduler chunks them by the task’s `batch_size`.

For each chunk, it creates an exploration **intent** node and anchors those records to it. Then it enqueues a `review` work item.

A simplified sketch looks like this:

```rust
for chunk in ids.chunks(task.batch_size as usize) {
    let node = self.store.plan_node(task.id, "Batch", chunk).await?;
    items.push(NewWorkItem {
        task_id: task.id, kind: WorkKind::Review,
        record_ids: chunk.to_vec(), node_id: Some(node), /* ... */
    });
}
self.store.enqueue(items).await?;
```

Notice the important promise: **every record is planned exactly once**. A planner agent may suggest priority, but it cannot make the scheduler skip a record or review one twice.

### 4. Claiming a ticket means leasing it

Now the scheduler has tickets in the tray. How does a worker get one?

It calls `claim(worker, task, lease)`. The claim is a single careful database operation. Its key conditions are:

```sql
WHERE w.status = 'queued' AND t.status = 'running'
  AND (SELECT count(*) FROM work_items l
       WHERE l.task_id = w.task_id AND l.status = 'leased') < t.max_workers
ORDER BY w.priority DESC, w.id
FOR UPDATE SKIP LOCKED
```

Read it slowly:

- Only `queued` tickets can be claimed.
- Only tasks in `running` status are eligible. A paused task gets no new work.
- The subquery counts leased tickets for the same task. It must be **below `max_workers`**.
- `ORDER BY priority DESC, id` means urgent or older tickets go first.
- `FOR UPDATE SKIP LOCKED` means: “lock this row while I claim it, but don’t wait for rows other workers are already claiming.”

When the claim succeeds, the store sets:

- `status = 'leased'`
- `lease_owner = worker`
- `lease_expires_at = now() + lease`
- `attempts = attempts + 1`

That is the whole lease idea: a worker has temporary permission to work on this ticket.

### 5. Heartbeat proves the worker is still alive

A lease is only useful if a dead worker eventually loses it. That is what the heartbeat is for.

While a worker session is running, a small background task sends a heartbeat every third of the lease duration. With the default 120-second lease, that means roughly every 40 seconds.

The SQL is tiny:

```sql
UPDATE work_items
SET lease_expires_at = now() + $3
WHERE id = $1 AND status = 'leased' AND lease_owner = $2
```

If the update returns “one row changed,” the lease is renewed. If it returns zero, the worker has lost its lease — maybe the ticket expired and was reissued. The scheduler then cancels the worker session.

And even if a confused old worker later tries to finish the ticket, the `complete` query also checks `lease_owner`. If ownership changed, the completion is rejected with a `Conflict` error. The old worker cannot overwrite the new worker’s result.

### 6. Completing, retrying, releasing, and recovering

A ticket can leave the `leased` state in four ways.

**Complete.** The worker finished successfully:

- `status = 'done'`
- `result` is stored
- `lease_owner` and `lease_expires_at` are cleared
- a `WorkItemFinished { succeeded: true }` event is recorded

**Fail.** The worker hit an error. The scheduler checks whether the error is transient, using the `is_transient()` helper from [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md). If yes and attempts remain, the ticket goes back to `queued`. Otherwise it becomes `failed`:

```sql
SET status = CASE WHEN $4 AND attempts < max_attempts
                  THEN 'queued' ELSE 'failed' END
```

**Release.** The task was paused, the daemon is shutting down, or the session was cancelled. The worker gives the ticket back without consuming an attempt. The `attempts` counter is decremented back down.

**Recover expired.** No worker is needed for this one. At the start of every tick, the scheduler scans for expired leases:

```sql
UPDATE work_items
SET status = CASE WHEN attempts < max_attempts THEN 'queued' ELSE 'failed' END
WHERE status = 'leased' AND lease_expires_at < now()
```

If a worker crashed, its ticket is now back in the tray or marked failed after too many attempts. That is the crash-safety promise: **a dead worker does not hold a ticket forever**.

### 7. Two gates: per-task workers and global sessions

ARUSTEX enforces two limits at the same time:

- **Per-task limit:** `task.max_workers`. This is checked inside the claim query.
- **Global limit:** `SchedulerSettings.max_concurrent_sessions`. This is enforced by a semaphore in the scheduler.

Think of a building with a front door and individual rooms. The semaphore is the front door: only so many sessions can be inside the building at once. The task’s `max_workers` is the room capacity: only so many workers can work on one task at once.

Claims are also serialized with a short advisory lock. That ensures the per-task count is exact even when several scheduler instances or claims happen at the same time. Two workers cannot both see “only 1 leased, and `max_workers = 2`” and both claim a ticket that would push the total to 3.

### 8. Triggers are operator-configured appointments

Some tasks are **standing tasks**. They should not finish just because today’s records are all reviewed. They should wake up again later.

The operator can attach a **trigger** to a task:

- **Interval trigger:** fire every N seconds. The minimum is 60 seconds.
- **Records-imported trigger:** fire when new records are imported into one of the task’s datasets.

When a trigger fires, `fire_due_triggers` returns the task IDs that should be re-queued or re-planned. The scheduler then plans any new records and keeps the task `running`.

A standing task with an enabled trigger stays `Running` even when its queue is temporarily empty. That is why `finish_task` only runs when there are no queued or leased items, no unplanned records, **and** no enabled triggers.

### 9. Successful reviews may enqueue reviewer comparisons

When a `review` ticket completes, the scheduler does more than mark it done.

If the reviewer agent is enabled, the scheduler enqueues a second work item with `kind = Compare`. This new ticket covers the same records and points to the same exploration node. Its job is to ask a reviewer agent:

> “Does the worker’s result match what you would expect?”

The comparison produces a `ReviewResult` with a verdict: `Match`, `Mismatch`, or `Inconclusive`. That result starts with status `pending_confirmation`. It becomes confirmed or rejected only when an operator decides, as described in [Chapter 5: Findings, Approvals and Operator Review](05_findings_approvals_and_operator_review.md).

So a single “review” batch can create two tickets: one `review`, then one `compare`.

### 10. Final task status depends on failed batches and disputed verdicts

When the queue is empty and no more planning is possible, the scheduler calls `finish_task`. It does not simply say “all done.” It checks three things:

1. **Failed batches:** `failed_items > 0`
2. **Batches flagged for review:** a work item result contains `needs_review`
3. **Disputed reviewer verdicts:** a review result is not `match` and is still `pending_confirmation`

The store’s `unresolved_outcomes` query measures the second and third:

```sql
(SELECT count(*) FROM work_items WHERE task_id = $1 AND result ? 'needs_review'),
(SELECT count(*) FROM review_results
 WHERE task_id = $1 AND verdict <> 'match' AND status = 'pending_confirmation')
```

Then the decision is simple:

```rust
let (flagged, disputed) = self.store.unresolved_outcomes(task.id).await?;
let status = if failed_items > 0 || flagged > 0 || disputed > 0 {
    TaskStatus::NeedsReview
} else {
    TaskStatus::Completed
};
```

If anything is unresolved, the task goes to `NeedsReview`. Otherwise it goes to `Completed`.

After the transition, the scheduler calls `hooks.task_finished(task)`. That is the hook from [Chapter 7: Reports and Telegram Notifications](07_reports_and_telegram_notifications.md) that generates a report and may enqueue a short notification.

## How to use it: the refund-totals flow

Let’s put the pieces together with the “Check refund totals” task.

The operator has created a task with:

- 100 refund records in one dataset,
- `batch_size = 25`,
- `max_workers = 2`,
- the task is moved to `Running`.

Now the scheduler starts ticking.

1. **First tick — planning.**  
   `unplanned_record_ids` returns all 100 records. The scheduler chunks them into 4 groups of 25. For each group it creates an exploration intent node and enqueues a `review` work item. The tick report says something like:

   ```text
   TickReport { recovered: 0, planned_items: 4, started: 2, finished_tasks: [] }
   ```

2. **First tick — claiming.**  
   The scheduler has capacity for 2 global sessions, and the task allows 2 workers. It claims 2 review tickets and leases them to its worker ID. Each ticket gets `attempts = 1` and a lease expiry 120 seconds in the future.

3. **Workers run.**  
   Each worker runs an agent session for its batch. While it runs, the heartbeat background task renews the lease every 40 seconds. This is where [Chapter 12: Agent Session Loop](12_agent_session_loop.md) takes over.

4. **Review completes.**  
   The worker finishes and calls `complete`. The ticket becomes `done`, the exploration node becomes `done`, and those 25 records now count toward review coverage. If reviewer comparison is enabled, a `compare` ticket is enqueued.

5. **Compare runs.**  
   The reviewer produces a `ReviewResult`. If the verdict is `Match`, it is still `pending_confirmation` until an operator confirms it. If it is `Mismatch` or `Inconclusive`, it is also `pending_confirmation`, and it counts as disputed until decided.

6. **Failure and retry.**  
   Suppose one worker’s model provider returns a temporary HTTP 503. The scheduler calls `fail`, and because the error is transient and `attempts < max_attempts`, the ticket goes back to `queued`. The next tick may claim it again. If it keeps failing until attempts run out, the ticket becomes `failed`.

7. **Crash recovery.**  
   Suppose the daemon crashes while ticket #5 is leased. When the new daemon starts, `recover_on_start` finishes truly interrupted sessions and calls `recover_expired`. Ticket #5’s lease has expired, so it becomes `queued` again. A new worker can claim it. If an old worker somehow wakes up later, its `complete` or `fail` call fails with “lease lost.”

8. **Final status.**  
   Once every review and compare ticket has finished, and no unplanned records remain, `finish_task` runs. If there was a failed batch or a disputed verdict, the task becomes `NeedsReview`. If everything succeeded and matched, it becomes `Completed`. The `TaskHooks` callback then generates the report and notification.

9. **Standing task trigger.**  
   If the task has an enabled trigger, it stays `Running` even when idle. When new records are imported, the `RecordsImported` event makes the trigger due. The scheduler plans only the new records and enqueues new review items.

That is the full lifecycle: plan, lease, heartbeat, finish, compare, recover, and decide.

## Under the hood: one ticket’s life

Here is the short version of one work item’s journey, with four participants.

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant Q as Work Queue
    participant W as Worker
    participant A as Agent Session
    S->>Q: claim(lease 120s)
    Q-->>S: ticket #5 leased
    S->>W: execute(#5)
    W->>A: run session + heartbeat
    A-->>W: Completed
    W->>Q: complete(#5)
```

Step by step:

1. The scheduler calls `claim`. The store updates a queued ticket to `leased`, increments `attempts`, and returns the ticket.
2. The scheduler spawns a worker task and inserts ticket #5 into its `running` map.
3. The worker task attaches a session ID to the ticket before running the session. That way, if the process crashes, the next worker can find the session and potentially resume it.
4. A heartbeat task renews the lease while the session runs.
5. When the session finishes, the worker calls `complete`, `fail`, or `release`. The store updates the ticket and records the appropriate event.

## Under the hood: the code

Now let’s look at the files that make this work.

### `migrations/0003_work.sql` — the ticket table

The work items table enforces the lease rule directly in the schema:

```sql
status TEXT NOT NULL DEFAULT 'queued'
  CHECK (status IN ('queued','leased','done','failed','cancelled')),
lease_owner TEXT, lease_expires_at TIMESTAMPTZ,
CHECK ((status = 'leased') = (lease_owner IS NOT NULL AND lease_expires_at IS NOT NULL))
```

That last `CHECK` says: “If a ticket is leased, it must have both an owner and an expiry time. If it is not leased, it must have neither.” You cannot accidentally write a leased row without knowing who holds it or when the loan ends.

The table also has `operation_id UUID NOT NULL UNIQUE`, `attempts`, `max_attempts`, and `CHECK (cardinality(record_ids) <= 1000)`. These are small guardrails: every ticket has an identity, a bounded record list, and a retry limit.

### `crates/arustex-store/src/repository/work.rs` — claiming, heartbeat, retry, recovery

This file implements the `WorkQueue` port. Its methods are the dispatch office’s daily operations.

**`claim`** is the most important method. It opens a transaction, takes an advisory lock to serialize claims, and runs one SQL statement that both checks the task’s worker limit and claims the next eligible ticket. `FOR UPDATE SKIP LOCKED` lets other workers claim different tickets without blocking.

**`heartbeat`** is the tiny query we saw earlier. It returns `true` only if the worker still owns the lease. A `false` result tells the scheduler to cancel the worker session.

**`fail`** decides between retry and final failure:

```sql
SET status = CASE WHEN $4 AND attempts < max_attempts
                  THEN 'queued' ELSE 'failed' END
```

The `$4` is the `retry` flag. The scheduler passes `true` only when the error is transient.

**`recover_expired`** returns expired leased tickets to the queue or marks them failed:

```sql
UPDATE work_items
SET status = CASE WHEN attempts < max_attempts THEN 'queued' ELSE 'failed' END
WHERE status = 'leased' AND lease_expires_at < now()
```

**`release`** gives a ticket back when a task is paused or the daemon shuts down. It sets `status = 'queued'` and decrements `attempts` back down.

**`cancel_task_items`** marks queued and leased tickets as `cancelled` when the operator cancels a task.

**`unplanned_record_ids`** is the planning query we saw earlier. It returns records not covered by any non-cancelled `review` work item.

**`unresolved_outcomes`** counts flagged and disputed items for `finish_task`.

### `crates/arustex-store/src/repository/tasks.rs` — planning anchored in exploration

The scheduler does not just create random work items. It creates exploration nodes so the review map from [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md) stays accurate.

`plan_node` inserts an intent node and anchors its records:

```rust
INSERT INTO exploration_nodes (exploration_id, kind, state, title, origin)
VALUES ($1, 'intent', 'open', $3, 'planner') RETURNING id
```

```rust
INSERT INTO node_record_anchors (node_id, record_id)
SELECT $1, unnest($2::bigint[]) ON CONFLICT DO NOTHING
```

It also adds a `spawns` edge from the task’s `begin` node to this intent. When the intent later becomes `done`, the anchored records count as reviewed in coverage.

`set_node_state` validates the state using the node-kind rules. If the new state is closed — like `done` for an intent — it sets `completed_at`. If the state moves out of closed, it clears `completed_at`.

### `crates/arustex-runtime/src/scheduler.rs` — tick, plan, execute, finish

This is the dispatcher’s office. The main scheduling pass looks like this:

```rust
let report = TickReport {
    recovered: self.store.recover_expired().await?,
    ..Default::default()
};
// fire triggers, time out tasks, plan, claim, spawn workers...
```

If the task has no work items yet, the scheduler either runs an optional planner agent or uses the default planner. If the task has queued items, the scheduler claims them while permits are available. If the task has no queued or leased items, it plans more records. If planning finds nothing and there are no triggers, it finishes the task.

The `execute` method decides what to do based on the session outcome and the item kind:

```rust
match (&report.outcome, item.kind) {
    (TerminalOutcome::Completed, WorkKind::Review) => { /* done + maybe Compare */ }
    (TerminalOutcome::Completed, WorkKind::Compare) => { /* record verdict */ }
    (TerminalOutcome::Cancelled, _) => { /* release ticket */ }
    (outcome, _) => { /* fail or needs_review */ }
}
```

A completed `Review` marks the work item done, closes its exploration node, and may enqueue a `Compare` item. A completed `Compare` records a `ReviewResult` with a verdict that is still `pending_confirmation`.

Any other outcome — such as `NeedsReview`, `Failed`, or `BudgetExhausted` — completes the work item with a `needs_review` marker so the final task status can reflect it.

The `finish_task` method is where everything comes together:

```rust
let (flagged, disputed) = self.store.unresolved_outcomes(task.id).await?;
let status = if failed_items > 0 || flagged > 0 || disputed > 0 {
    TaskStatus::NeedsReview
} else {
    TaskStatus::Completed
};
```

That is the literal answer to “when is a task done?” It is done when there are no failed batches, no batches flagged for review, and no disputed verdicts waiting for an operator.

### `recover_on_start` — what happens after a restart

When the daemon starts, the scheduler calls `recover_on_start`. It looks at sessions that were left `running` by a previous process.

- If the session’s work item is still `queued` or `leased`, the session is considered resumable. The next worker can load its checkpoint.
- Otherwise, the session is finished with `TerminalOutcome::Failed { reason: "interrupted by a restart" }`.

Then it calls `recover_expired` to return or fail any expired work item leases.

This is why the durable store from [Chapter 8: PostgreSQL Store and Repositories](08_postgresql_store_and_repositories.md) matters: after a crash, the queue and lease state are still there, and the scheduler can clean up.

## Summary

In this chapter you learned how ARUSTEX turns a task into real, safe work:

- **Work items are numbered tickets.** They have a kind (`review` or `compare`), a list of records, attempts, a status, and a lease.
- **The scheduler tick is one dispatch pass.** It recovers expired leases, fires triggers, plans batches, claims tickets, starts workers, and finishes tasks.
- **Planning splits unplanned records into batches.** It creates an exploration intent and anchors the records so coverage can be computed later. Every record is planned exactly once.
- **Claiming is leasing.** A worker receives temporary permission to work on a ticket, with an owner and an expiry time.
- **Per-task worker limits are enforced in the claim query.** A global semaphore caps total concurrent sessions. An advisory lock keeps the per-task limit exact under concurrency.
- **Heartbeats renew leases.** If a worker stops checking in, the lease expires and the ticket is reissued or failed after too many attempts.
- **Completion, retry, release, and recovery are explicit.** Temporary errors go back to `queued`; permanent errors become `failed`; paused tasks release their tickets; crashed workers lose expired leases.
- **Triggers wake standing tasks.** Interval triggers and `RecordsImported` triggers cause new planning without creating a new task.
- **Successful reviews may enqueue reviewer comparisons.** A comparison records a verdict as `pending_confirmation`.
- **Final task status is honest.** A task becomes `NeedsReview` if there are failed batches, flagged results, or disputed verdicts; otherwise it becomes `Completed`.
- **The `TaskHooks` callback reports the finish.** That is how report generation and Telegram notifications from [Chapter 7: Reports and Telegram Notifications](07_reports_and_telegram_notifications.md) are triggered.

You now know how work is planned, leased, heartbeated, retried, and recovered. The scheduler hands out tickets; the next chapter looks inside one worker’s ticket and follows the agent session that actually reviews the records.

[Chapter 12: Agent Session Loop](12_agent_session_loop.md)

