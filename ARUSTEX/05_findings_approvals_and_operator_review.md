# Chapter 5: Findings, Approvals and Operator Review

In [Chapter 4: Record Ingestion and Redaction](04_record_ingestion_and_redaction.md) we brought records safely into ARUSTEX and redacted secrets. But we ended with a promise: when a model reviews those records and produces a **finding**, we need to keep track of what it said, *without* letting a model's suggestion slip into the "confirmed" column. This chapter is where that promise is kept.

## The problem we're solving

Imagine the "Check refund totals" task from [Chapter 1](01_domain_model_and_provenance.md) has just run. A worker model reviewed record 17 and produced:

> "Missing total on record 17. Looks like a duplicate of record 3 — please dismiss."

The model might be right. It might be wrong. It might have been tricked by a hostile record body. So we need two guarantees:

1. **A model can propose, but never apply.** A generated finding is stored with status `Pending` — no matter what status the model requested.
2. **Every change to stored state has an operator's signature.** There's a paper trail: *who* approved *what* and *when*.

The whole chapter is about how ARUSTEX achieves both.

## The analogy: a suggestion box beside a locked change box

Picture an office with two pieces of furniture:

- **A suggestion box** — open to all staff (workers, reviewers, the assistant). Anyone can drop slips in: *"This finding should be dismissed."* *"This status should change."* Those slips are **proposals**.
- **A locked change box** — the key is in the operator's pocket. Every proposal that turns into a *real change* has to be pushed through this box, and the operator turns the key. There's no other way for a change to land.
- **A ledger** beside both boxes records every decision: who approved, who refused, when, and why.

No matter how clever the staff are, they can only *write slips*. Only the operator can open the locked box.

## Key concepts, one by one

### 1. Findings are proposals, not facts

A **`Finding`** is what a session observed. It has a title, a severity, a summary, and a status. There are five possible statuses:

| Status | Meaning |
|--------|---------|
| `Pending` | Freshly recorded; needs operator review |
| `Confirmed` | The operator agreed it's a real issue |
| `Dismissed` | The operator decided not to act on it |
| `Resolved` | The operator marked it as fixed |
| `Duplicate` | The operator marked it as a repeat of another finding |

The rule "generated findings always start `Pending`" lives in the domain model:

```rust
pub fn initial_status(&self) -> FindingStatus {
    match self.provenance.origin {
        Origin::ModelGenerated => FindingStatus::Pending,
        _ => self.status.unwrap_or(FindingStatus::Pending),
    }
}
```

If you tried to hand this finding `status: Some(Confirmed)`, the domain would quietly return `Pending` anyway. That's the same [Chapter 1](01_domain_model_and_provenance.md) rule: *the model can propose, but cannot confirm its own work.*

### 2. Approvals are the suggestion slips

An **`Approval`** is a formal, wire-shaped request. It carries everything needed to reproduce the change: what operation, a human-readable summary, and a JSON payload describing exactly what to do.

```rust
pub struct Approval {
    pub id: ApprovalId,
    pub operation: String,       // e.g. "propose_status_update"
    pub summary: String,         // one-line description for the operator
    pub request: serde_json::Value, // the payload of the proposed change
    pub status: ApprovalStatus,  // starts Pending, moves as the operator decides
    pub decided_by: Option<String>, // who decided — filled by the operator
    // ... plus task_id, session_id, timestamps
}
```

It moves through a small lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Rejected: operator says no
    Pending --> Approved: operator says yes
    Approved --> Applied: the change lands
    Approved --> Failed: handler could not apply it
    Applied --> [*]
    Failed --> [*]
    Rejected --> [*]
```

Two important things to notice:

- **`Rejected` is final.** The approval is closed. There's no path back to `Pending`.
- **`Approved` is not the same as `Applied`.** `Approved` means "the operator authorized this." `Applied` means "the change is actually in the store." The gap between them is where the handler runs — and where it could fail.

### 3. Only an operator turns the key

The crucial "only the operator" enforcement happens *in SQL*, not just in a calling function. When an operator decides an approval, the store runs:

```sql
UPDATE approvals SET status = $2, decided_by = $3, reason = $4, decided_at = now()
WHERE id = $1 AND status = 'pending' RETURNING *
```

Look closely at that `WHERE`: `status = 'pending'`. If the approval was already decided, no row matches, and the store returns `Conflict("approval … is already …")`. Deciding twice is impossible — even if two operator clicks arrive at the same instant, only one wins the `UPDATE`.

That's **atomicity**: one hand on the key at a time.

### 4. Reviewer verdicts also wait for confirmation

A `ReviewResult` is what a **reviewer** session produces when it compares a worker's output to a fixture. It carries a `Verdict` (`Match`, `Mismatch`, `Inconclusive`), but here's the twist: it starts with `ConfirmationStatus::PendingConfirmation`, not "final."

```rust
pub enum ConfirmationStatus {
    PendingConfirmation,
    Confirmed,
    Rejected,
}
```

Same pattern as findings: the reviewer's verdict is a **proposal**, and only an operator's `Request::DecideReviewResult` turns it into a confirmed fact. Two different mechanisms, same guarantee.

### 5. Policy keeps the roles separate

Operation permissions come from the **capability policy**, which we'll meet properly in [Chapter 13: Operation Registry and Capability Policy](13_operation_registry_and_capability_policy.md). For this chapter, all you need is one tiny enum:

```rust
pub enum EffectClass {
    ReadOnly,          // read data, change nothing
    Proposal,          // write a pending finding or draft
    ApprovalRequired,  // the change itself needs operator approval
}
```

`ProposeUpdate` is the *only* operation with `EffectClass::ApprovalRequired`, and it's granted *only* to the `Assistant` role in the default policy. There is **no capability** for approving an approval — that action exists only as an operator input, never as a model tool. The policy test `no_role_can_both_propose_and_approve` exists to keep this true forever.

## How to use it: the refund-totals flow

Let's trace what happens when the worker's model produces that unwelcome "missing total" finding.

1. **The worker creates a finding.** Its provenance is `ModelGenerated`, so the domain forces the status to `Pending` — regardless of what the model asked for. The operator sees it in the TUI's Reviews view.
2. **Someone proposes a change.** A worker or the assistant files an `Approval` with `operation = "propose_status_update"` and payload `{"finding_id": 17, "status": "dismissed"}`. The approval lands as `Pending`. Nothing else has changed.
3. **The operator decides.** In the Approvals view (TUI key `4`), they press `y`. The TUI sends `Request::DecideApproval { id, approve: true, reason: None }`. If they'd pressed `n`, they could also record a short `reason` — useful for the audit log.
4. **`Services::decide_approval` claims the decision.** The store flips the approval to `Approved`. The claim is atomic.
5. **A recognized handler runs.** The Services matches the operation name against a small, fixed list. It finds one for `propose_status_update`, parses the JSON proposal with strict deserialization, checks that the finding belongs to the same task, and calls `set_finding_status`.
6. **Success or failure is recorded.** If the change landed, `finish_approval(applied=true)` marks the approval `Applied`. If anything went wrong, `finish_approval(false, reason)` marks it `Failed` with the message. Either way the operator can read exactly what happened.

## Under the hood: what happens step-by-step

Here is the sequence when the operator presses `y`:

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Svc as Services
    participant Store as Store
    participant Finding as Finding

    Op->>Svc: DecideApproval(id, approve=true)
    Svc->>Store: decide_approval(id, true, actor)
    Store->>Store: UPDATE ... WHERE status='pending'
    Store-->>Svc: Approval (now Approved)
    Svc->>Svc: match operation == PROPOSE_STATUS_UPDATE
    Svc->>Store: get_finding(17)
    Store-->>Svc: Finding (task_id matches?)
    Svc->>Finding: set_finding_status(dismissed, actor)
    Svc->>Store: finish_approval(id, applied=true)
    Svc-->>Op: Approval (status=Applied)
```

If the operation name isn't recognized — say a future model invents `delete_task` — the handler returns `Denied` and the approval exits as `Failed` with that message. **Unknown operations do nothing**, always.

## Under the hood: the code

### `Services::decide_approval` — the door to the locked box

The wire-facing arm in [Chapter 3](03_daemon_ipc_server_and_services.md)'s `Services::handle` is one line:

```rust
Request::DecideApproval { id, approve, reason } => {
    Response::Approval(self.decide_approval(caller, id, approve, reason).await?)
}
```

Inside `decide_approval`, the work splits into **claim → apply → finish**. The claim step uses the atomic SQL we saw, and if the operator said *no* we stop there:

```rust
let approval = self.store
    .decide_approval(id, approve, &actor, reason.as_deref())
    .await?;
if !approve {
    return Ok(approval); // operator rejected; nothing more to do
}
```

If they said yes, only **recognized** handlers can run. This is a `match`, not a lookup table — the list of handlers is compiled in and reviewed by a programmer:

```rust
let outcome = match approval.operation.as_str() {
    PROPOSE_STATUS_UPDATE => self.apply_status_update(&approval, &actor).await,
    other => Err(CoreError::denied(format!("no handler for {other:?}"))),
};
```

Finally, the **finish** step records what happened:

```rust
match outcome {
    Ok(()) => self.store.finish_approval(id, true, None).await?,
    Err(e) => self.store.finish_approval(id, false, Some(&e.to_string())).await?,
}
```

Either `Applied` with no error, or `Failed` with the reason. The operator never has to guess.

### `apply_status_update` — the one handler we have today

Only one handler exists so far: `propose_status_update`. It parses the JSON payload with the same strict serde rules we saw on the wire in [Chapter 3](03_daemon_ipc_server_and_services.md):

```rust
#[derive(serde::Deserialize)]
#[serde(deny_unknown_fields)]
struct Proposal {
    finding_id: FindingId,
    status: FindingStatus,
}
```

`deny_unknown_fields` means a proposal like `{"finding_id": 17, "status": "confirmed", "admin": true}` **fails to parse**. There is no way to smuggle extra meaning past the operator's eyes.

Two checks before the change:

```rust
let finding = self.store.get_finding(p.finding_id).await?;
if approval.task_id.is_some() && finding.task_id != approval.task_id {
    return Err(CoreError::denied("the finding belongs to another task"));
}
```

If the approval was scoped to a task, the proposal cannot touch a finding from a different task. Only after both checks pass does `set_finding_status` run — and it records the operator's `actor` string (`"operator:uid1000"`), so the audit trail shows *which human* signed off.

### `Store::decide_approval` — the atomic claim

The SQL is the heart of the safety property:

```sql
UPDATE approvals SET status = $2, decided_by = $3, reason = $4, decided_at = now()
WHERE id = $1 AND status = 'pending' RETURNING *
```

When no row comes back (someone already decided), the store returns a `Conflict`:

```rust
let Some(row) = row else {
    let current = self.get_approval(id).await?;
    return Err(CoreError::Conflict(format!(
        "approval {id} is already {}", current.status)));
};
```

Then, in the same transaction, the store writes an **audit record** (`approval.decide`, the actor, approve/reject) and a `DomainEvent::ApprovalDecided`. The ledger can never drift from the decision — they commit together.

### `Store::finish_approval` — the closing door

After the handler runs, `finish_approval` moves the approval to its final state:

```sql
UPDATE approvals SET status = $2, reason = COALESCE($3, reason)
WHERE id = $1 AND status = 'approved'
```

Notice the `WHERE status = 'approved'`. Only an *approved* approval can be finished. You can't fail something that wasn't approved, and you can't re-finish something that's already applied. If the row count comes back zero, the function returns `Conflict` — a clean error, not a silent no-op.

### Where the finding-status rule lives

The "generated findings start pending" promise is enforced in `NewFinding::initial_status`, called by `Store::create_finding`:

```rust
let status = input.initial_status(); // ModelGenerated → Pending
```

The domain test `generated_findings_start_pending` tries to force `Confirmed` on a model-generated finding and asserts the result is still `Pending`. If a future change ever accidentally lets a model self-confirm, this test fails immediately.

## Putting it all together

Read the entire chapter in one breath:

- **Model operations can record findings and request status changes.** The worker produces a `Finding` and, if needed, an `Approval`.
- **Generated findings always start pending** — enforced by `NewFinding::initial_status`.
- **Changes to stored state require an operator decision through approval records** — enforced by `Services::decide_approval` and the SQL `WHERE status = 'pending'`.
- **`Services::decide_approval` atomically claims the decision** — no two clicks can both win.
- **Only recognized handlers apply** — today, just `PROPOSE_STATUS_UPDATE`.
- **Reviewer verdicts also wait for confirmation** — `ReviewResult` carries `PendingConfirmation` until an operator decides.
- **The ledger records who approved what** — `decided_by`, an audit row, and a `DomainEvent::ApprovalDecided`, all in one transaction.

Staff write slips to the suggestion box. Only the operator opens the locked change box, and only with the key. The ledger remembers every key turn.

## Summary

In this chapter you learned about the **human-control spine** — the part of ARUSTEX that keeps model output on a leash:

- **Findings** start `Pending` when model-generated, and only an operator can move them to `Confirmed`, `Dismissed`, `Resolved`, or `Duplicate`.
- **Approvals** are formal requests with an operation name, a summary, and a JSON payload. They move through `Pending → Approved/Rejected → Applied/Failed`.
- **`Services::decide_approval`** is the door to the locked box. It claims the decision atomically, runs *only* recognized handlers, and records the outcome.
- **One handler exists today**: `propose_status_update`. Unknown operations are refused with `Denied`.
- **Reviewer verdicts** wait for confirmation just like findings do.
- **Policy keeps roles separated.** No model role has a capability to approve its own changes.
- **Every decision is written down.** The database stores `decided_by`, an audit entry, and a `DomainEvent::ApprovalDecided`.

You now know how ARUSTEX keeps its models on a short leash: the model writes slips, the operator turns the key, and the ledger keeps the record.

In the next chapter, we'll look at what findings *point at* — the exploration graph that links records, findings, and coverage together. That's where we get a big-picture map of what a task has looked at and what it has missed. See you at [Chapter 6: Graphs and Review Coverage](06_graphs_and_review_coverage.md)!

