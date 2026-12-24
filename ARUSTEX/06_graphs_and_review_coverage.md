# Chapter 6: Graphs and Review Coverage

In [Chapter 5: Findings, Approvals and Operator Review](05_findings_approvals_and_operator_review.md), we saw how ARUSTEX keeps a model's findings on a leash: the model writes slips, the operator turns the key, and the ledger remembers. But we left one very natural question unanswered: once a task has run for a while, *how do we know what it has actually looked at, and what it has missed?*

This chapter answers that with **two graphs** — two maps that show relationships and progress, and never *act*.

## The problem we're solving

Picture the "Check refund totals" task from [Chapter 1](01_domain_model_and_provenance.md). The operator imported 100 refund records. A worker has been chipping away for an hour. Now the operator asks a very reasonable question:

> "Of the 100 refund records in scope, how many has this task actually reviewed — and which ones are still missing?"

To answer, ARUSTEX needs to remember:

- **What the task is trying to do** (its goal).
- **Which work items it planned** (little plan items like "check records 1–25").
- **What happened on each item** (it finished, got stuck, or was stopped).
- **Which records each item pointed at**.
- **Which records it already touched** (so a review doesn't count the same record twice).

That's the **Exploration Graph**. It lives **per task** and answers questions like *"what's this task doing and how far along is it?"*

Separately, the operator also has a question about the *outside world*:

> "Which organization does this refund dataset belong to? Which documents does that collection contain? Which assets are duplicates of each other?"

That's the **Asset Graph**. It lives **globally**, has no per-task flavor, and answers questions like *"how are these things related?"*

## The analogy: a pinned review map plus a family tree

Think of two pieces of paper on the project wall:

- **The review map**, pinned to a specific project board (*this* task only). It shows the goal at the top, arrows going down to plan items, and little stickers on each plan item saying "done" or "still open". Colored pins stick from each item to the record folders it concerns. That's the **Exploration Graph**.
- **The family tree**, hanging in the main office. It shows every organization, collection, document, dataset, and reference — with lines saying "contains", "references", "derived from", "duplicate of". It never changes when a task runs; it just describes the world. That's the **Asset Graph**.

Neither paper ever *contacts* a customer, a website, or a model. They only show relationships. The important word in this chapter is **descriptive**: graphs describe; they never act.

## Key concepts, one by one

Let's start with the Exploration Graph, since that's the one that produces the "review coverage" number.

### 1. Nodes have a kind and a state

A **node** is one thing on the review map. Every node has a **kind** that says what role it plays, and a **state** that says where it is in that role.

| Kind | What it means | Example states |
|------|---------------|----------------|
| `begin` | The starting point of the task | `open` |
| `goal` | The objective the task is trying to reach | `open`, `met`, `abandoned` |
| `intent` | A planned work item | `open`, `running`, `done`, `exhausted`, `stopped`, `deleted`, … |
| `fact` | Something confirmed or dismissed about the data | `confirmed`, `dismissed`, `origin` |
| `finding` | A finding recorded during review | `confirmed`, `dismissed` |
| `hint` | A note that might be consumed later | `active`, `consumed` |
| `digest` | A summarized view that can be superseded | `active`, `superseded` |

The states are like a board game: each kind has its own *allowed squares*. You can't put a `finding` into an `open` state — the system rejects that. This is the same "state machine" idea you saw in [Chapter 1](01_domain_model_and_provenance.md).

### 2. Every task starts with a begin and a goal

When a task is created, ARUSTEX doesn't leave the exploration map empty. It creates exactly two nodes:

- **one `begin` node** — the starting dot,
- **one `goal` node** — the objective in the task.

Then it draws a **`derived_from`** edge from the goal back to the begin, so the map already has a shape: *the goal is derived from the start*. Think of it like the first two dots on a treasure map.

Later, when the planner creates a work item (an `intent`), it draws a `spawns` edge from the `begin` (or whatever node the intent came from) down to the intent. So the map grows downward as the task runs.

### 3. Anchors connect a node to records (or assets)

A node doesn't have to guess what it's *about*. It can have **anchors** — pins pointing to the records or assets it concerns.

```rust
pub enum Anchor {
    Asset(AssetId),
    Record(RecordId),
}
```

An **intent** like "check records 1–25" gets 25 anchors to those records. A **finding** like "missing total on record 17" gets one anchor to record 17. That's literally how the system remembers *which record a finding points at*.

### 4. "Closed" means "this node is finished being looked at"

Some states mean a node is **closed** — it's done contributing to coverage. The domain dictionary says:

```rust
Self::Intent => matches!(state, "done" | "exhausted" | "stopped" | "deleted"),
Self::Goal   => matches!(state, "met" | "abandoned"),
Self::Fact | Self::Finding => matches!(state, "confirmed" | "dismissed"),
// Begin, Hint, and Digest never count as closed
```

So an `intent` that finished, or got blocked and stopped, or was explicitly deleted, has **closed**. A `finding` that the operator confirmed or dismissed has **closed**. A `begin` node never closes, because it's the starting point — it's always there.

This is the key to understanding coverage in one sentence:

> **A record is "reviewed" if some *closed* node is anchored to it.**

### 5. Review coverage is just a count of closed anchors

Given a set of records *in scope* (all records from the task's datasets), coverage is:

- **total** = how many records are in scope,
- **reviewed** = how many *distinct* in-scope records have at least one closed-node anchor.

Two tiny methods round it out:

```rust
pub fn ratio(&self) -> f64 {
    if self.total == 0 { 1.0 }
    else { self.reviewed as f64 / self.total as f64 }
}
```

If there are zero records in scope, the ratio is `1.0` (100%) — nothing to check, so nothing is missing. That's a nice small edge case: "empty = done".

```rust
pub fn percent(&self) -> u8 {
    (self.ratio() * 100.0).floor().clamp(0.0, 100.0) as u8
}
```

`floor` so we never round *up* a percentage — the operator never sees "100%" when only 99.7% is reviewed.

A concrete example: suppose a task has 4 records in scope, and 3 of them are anchored to closed nodes. Then `ReviewCoverage { total: 4, reviewed: 3 }` → `ratio = 0.75`, `percent = 75`.

### 6. The Asset Graph: the family tree of your data

Now flip to the other paper on the wall. The Asset Graph describes the world outside any single task. Its **kinds**:

| Kind | Example |
|------|---------|
| `organization` | "ACME Corp" |
| `collection` | "Q3 refunds folder" |
| `document` | "refund policy v3.pdf" |
| `dataset` | "support-tickets" |
| `entity` | "SKU 8842" |
| `reference` | A legacy inventory entry — a label, never contacted |

Its **relations** are:

| Relation | Meaning |
|----------|---------|
| `contains` | Hierarchical ownership. Forms a **forest** — at most one parent, no cycles. |
| `references` | A gentle pointer. |
| `derived_from` | One asset built from another. |
| `duplicate_of` | Points at a *canonical* asset (never at another duplicate). |

Assets carry a **normalized identity key** — lowercased, trimmed, inner whitespace collapsed — so that *"Quarterly Report"* and *"quarterly report."* become the same asset. That's how the graph stays deduplicated over time.

### 7. Bounded graph algorithms

Both graphs are checked with the same small tool: the **`Digraph`**. It's a tiny helper that:

- does a **breadth-first walk** from a node, bounded by *max depth* and *max nodes*,
- finds **cycles** without recursion (so a graph with 200,000 nodes in a chain doesn't blow up the stack).

"Bounded" is a promise: the algorithm will never wander forever. Even on a hostile or huge graph, it stops and reports the count, never hangs the daemon. This is the same "bounded" spirit you saw in the IPC frame limits in [Chapter 3](03_daemon_ipc_server_and_services.md).

### 8. Invariant validators: the checklist at the door

When you check a graph, you get back a list of **issues**. These are things that *should never happen* if everything else worked correctly:

**For the Exploration Graph:**

- `MissingBegin` — a graph with nodes but no starting node.
- `MultipleBegins` — more than one starting node (the DB even enforces exactly one).
- `InvalidState` — a node in a state its kind doesn't allow.
- `SpawnCycle` / `DerivationCycle` — the "spawns" or "derived_from" edges loop.
- `UnreachableIntent` — an intent that isn't connected to the begin node.

**For the Asset Graph:**

- `MultipleParents` — an asset claimed by two `contains` parents.
- `ContainmentCycle` — an organization contained by one of its own collections.
- `DuplicateChain` — `duplicate_of` pointing at a *duplicate*, not a canonical asset.
- `DanglingEdge` / `SelfLoop` — an edge with a missing endpoint, or an asset related to itself.

If everything is healthy, the list is **empty**. Empty means "checklist passed". If something's wrong, you get a specific issue naming the node or asset.

Think of these validators as a **fire drill**: you don't run them every second, but when you do, they tell you exactly what part of the palace needs fixing.

### 9. Descriptive only: what these graphs *never* do

Notice that nothing in this chapter sends a network request, calls a model, or writes to an external system. These graphs:

- **describe** what a task is doing,
- **describe** how assets relate,
- **compute** a coverage number from closure states,
- **report** invariant violations if something is off.

They **never act**. That's a deliberate design choice: the graphs are *descriptive*, not *prescriptive*. They can be read, checked, and printed for the operator; they can't do anything on their own. If a graph has a bug, the worst case is a wrong progress bar — never a change to the outside world.

## How to use it: the refund-totals coverage check

At the surface, you don't have to write any graph code. The operator just opens the task's detail view and sees *"Review coverage: 63 / 100 (63%)"*. But we're going to peek at the query that produces that number so you can see the whole idea.

The heart of it is a single SQL query in the store's task repository:

```sql
WITH scope AS (
    SELECT r.id FROM records r JOIN task_datasets td ON td.dataset_id = r.dataset_id
    WHERE td.task_id = $1
), reviewed AS (
    SELECT DISTINCT a.record_id FROM node_record_anchors a
    JOIN exploration_nodes n ON n.id = a.node_id
    JOIN tasks t ON t.exploration_id = n.exploration_id AND t.id = $1
    WHERE (n.kind = 'intent' AND n.state IN ('done','exhausted','stopped','deleted'))
       OR (n.kind IN ('fact','finding') AND n.state IN ('confirmed','dismissed'))
)
SELECT (SELECT count(*) FROM scope) AS total,
       (SELECT count(*) FROM reviewed WHERE record_id IN (SELECT id FROM scope)) AS reviewed
```

The query has **three ideas**, one per line of the narrative:

1. **`scope`** — every record from the datasets attached to this task. That's the "total" you're trying to cover.
2. **`reviewed`** — every distinct record anchored to a *closed* intent, fact, or finding node in *this task's exploration*. Notice `DISTINCT`: even if five closed nodes point at the same record, it counts once.
3. **The final `SELECT`** — count `scope`, count `reviewed ∩ scope`, return as `ReviewCoverage { total, reviewed }`.

Two things to notice:

- **The task's exploration ties everything together.** The join `t.exploration_id = n.exploration_id AND t.id = $1` ensures we only count nodes belonging to *this* task's map, not someone else's.
- **The closure state list matches the Rust code** exactly. That's not a coincidence — the two representations of "closed" must agree, and the coverage logic keeps them in sync.

So if the task has 100 records and 63 of them are pointed at by closed intents, the operator sees **63 / 100 = 63%**.

## Under the hood: a plan item runs and finishes

Let's walk through what happens when the task runs and completes one batch of work — the exact journey from "an intent is planned" to "coverage goes up by 25".

```mermaid
sequenceDiagram
    participant Sch as Scheduler
    participant Store as Store
    participant Graph as Exploration Graph
    participant Svc as Services

    Sch->>Store: plan_node(task, "records 1..25", records)
    Store->>Graph: add intent (state=open) + anchors
    Sch->>Graph: set_node_state(intent, "running")
    Note over Sch: worker runs the batch
    Sch->>Store: set_node_state(intent, "done")
    Store->>Graph: completed_at=now, closed=true
    Svc->>Store: task_coverage(task)
    Store-->>Svc: ReviewCoverage { total:100, reviewed:63 }
```

Step by step:

1. **Plan.** The scheduler decides to work on the next 25 records. It calls `Store::plan_node`. The store inserts an `intent` node (state `open`), adds anchors for the 25 records, and draws a `spawns` edge from the begin node. The exploration round counter goes up by one.
2. **Run.** The scheduler marks the intent `running`. Nothing about coverage changes yet — `running` is *not* a closed state.
3. **Finish.** When the batch completes, the scheduler calls `set_node_state(intent, "done")`. The store recognizes `done` as a closed state and sets `completed_at` — the moment this plan item became a completed review.
4. **Report.** Any `task_coverage` call now counts the 25 records as reviewed. If the operator was looking at the task detail screen, a `TaskStatusChanged` event will have pinged the TUI to mark the Dashboard dirty (see [Chapter 2](02_tui_state_machine_and_sanitized_rendering.md) for that refresh loop).
5. **Validate (optional).** If a background check calls `check_exploration`, the answer should be **empty** — no dangling edges, no cycles, every intent reachable from the begin. Any issue it reports would be a real bug worth investigating.

The same story happens for findings: when the operator confirms a finding (from [Chapter 5](05_findings_approvals_and_operator_review.md)), the finding node it sits on closes, and *its* anchored record suddenly counts as reviewed — even if no intent touched it. That's the safety net: some records get confirmed by a finding, not by an intent.

## Under the hood: the code

Now let's look at the short pieces that make both graphs work.

### `crates/arustex-core/src/domain/exploration.rs` — the review map's vocabulary

This file defines `NodeKind`, `EdgeRelation`, `ExplorationNode`, `NewNode`, `ExplorationSnapshot`, and `ReviewCoverage`. It's pure domain code: no SQL, no sockets, no file I/O. That means it can be unit-tested straight from a unit test.

The **allowed states** per kind are declared as one small match:

```rust
Self::Intent => &["open","running","paused","done","blocked",
                  "exhausted","stopped","deleted"],
Self::Finding => &["confirmed","dismissed"],
```

This is the same list that the database's `CHECK` constraint uses. Two representations of one rule — the tests `state_rules_match_legacy_constraint` make sure they stay in lockstep.

The closure check is a one-liner group:

```rust
pub fn is_closed(self, state: &str) -> bool {
    match self {
        Self::Intent => matches!(state, "done" | "exhausted" | "stopped" | "deleted"),
        // Fact | Finding | Goal also close in their terminal states
        _ => false,
    }
}
```

`skeleton` example — actual code is a bit longer, but each arm is exactly this short. `is_closed` is *the* function that both the coverage calculator and the coverage SQL answer to.

The pure **coverage function** that operates on a snapshot mirrors the SQL:

```rust
for (node, anchors) in &self.anchors {
    let Some((kind, state)) = self.nodes.get(node) else { continue };
    if !kind.is_closed(state) { continue; }
    for anchor in anchors {
        if let Anchor::Record(r) = anchor && in_scope.contains(r) { reviewed.insert(*r); }
    }
}
```

Read it like a recipe: *skip nodes that aren't closed, then pass their record anchors into a `BTreeSet`, so duplicates collapse*. The `BTreeSet` is what turns "many closed anchors" into "one reviewed record" — exactly like `DISTINCT` in SQL.

### `crates/arustex-core/src/domain/asset.rs` — the family tree's vocabulary

This file defines `AssetKind`, `AssetRelation`, `Asset`, `NewAsset`, `AssetGraph`, and `AssetGraphIssue`. `NewAsset::validate` is the entry check:

```rust
if self.label.trim().is_empty() {
    return Err(CoreError::invalid("asset label must not be empty"));
}
if self.label.len() > MAX_ASSET_LABEL {
    return Err(CoreError::LimitExceeded("asset label too long".into()));
}
```

Two error classes, same discipline as [Chapter 1](01_domain_model_and_provenance.md): `Invalid` for a bad shape, `LimitExceeded` for a bad size.

The **normalization** is what makes deduplication reliable:

```rust
pub fn normalize_identity(raw: &str) -> String {
    let collapsed = raw.split_whitespace().collect::<Vec<_>>().join(" ");
    collapsed.trim_end_matches('.').to_lowercase()
}
```

Trim, collapse inner whitespace, drop trailing dots, lowercase. Two assets with "  Quarterly   Report. " and "Quarterly Report" get the **same** identity key, so the unique index on `(kind, identity_key)` treats them as one. That's how re-imports don't create ghost duplicates.

The **`AssetGraph::check`** method is the checklist from earlier. Look at one representative case — the containment cycle:

```rust
if let Some(cycle) = self.containment().find_cycle() {
    issues.push(AssetGraphIssue::ContainmentCycle(cycle));
}
```

One line: build the `contains` relationship as a `Digraph`, ask "is there a cycle?", and if so, report it. The other checks (`MultipleParents`, `DuplicateChain`, `DanglingEdge`) are just as short. The whole file reads like a translation of the invariants into Rust.

### `crates/arustex-core/src/domain/graph.rs` — the shared graph toolkit

This is the file both `exploration.rs` and `asset.rs` borrow from. `Digraph` is one small BTreeMap-of-neighbors structure with **two traversals** and **one cycle check**.

The **cycle check** is iterative (an explicit stack, not recursion) precisely so a long chain of 200,000 nodes won't overflow the call stack:

```rust
let mut stack: Vec<(N, Vec<N>)> = vec![(root, self.successors(root).collect())];
let mut path = vec![root];
marks.insert(root, Mark::Active);
// ... DFS loop ...
```

The test `deep_chain_does_not_overflow` literally builds a 200,000-node chain and asserts no crash. That's the "bounded" promise in action.

The **BFS** respects both a depth cap and a node cap:

```rust
if result.len() >= max_nodes { return result; }
```

That single line means "even if there are ten million descendants, stop after `max_nodes`". Depth and node limits together are why `load_exploration` (which uses them) can describe a huge graph without loading it all.

### `crates/arustex-store/src/repository/graphs.rs` — how the SQL side enforces the invariants

The `check_asset_graph` method is the readable half:

```rust
let graph = AssetGraph { /* loaded from rows */ };
Ok(graph.check())
```

It loads a bounded slice of the graph and asks the domain to run the checklist. No new logic — just "fetch, then check".

`add_asset_edge` is where the invariants are **defended at write time**. Two interesting blocks:

- **For `contains`:** first check whether adding the edge would close a cycle via a *recursive query that walks up from the target*, then check whether the target already has a parent:

  ```rust
  if cycle { return Err(CoreError::Integrity("... would create a cycle")); }
  if let Some(parent) = other_parent {
      return Err(CoreError::Conflict("already contained by ..."));
  }
  ```

- **For `duplicate_of`:** make sure the target of the duplicate relationship is *not itself a duplicate*. Otherwise you'd get a `duplicate_of` chain ending nowhere — the "duplicate chain" issue that `check` also detects.

The whole block runs inside a **transaction with an advisory lock** (`pg_advisory_xact_lock`), so two concurrent writes can't both pass the cycle check and then create a cycle together. That's the same "one hand on the key at a time" trick you saw in [Chapter 5](05_findings_approvals_and_operator_review.md) for approvals — a coordination lock keeps a race from forming an illegal state.

### `crates/arustex-store/src/repository/tasks.rs` — where coverage is actually computed

`Store::task_coverage` is the SQL we saw earlier — one query that returns `ReviewCoverage { total, reviewed }`.

The other interesting method here is `set_node_state`. It validates the state (using the *same* `NodeKind::validate_state` you saw above), then updates the row and sets `completed_at` based on whether the new state is closed. And a subtlety:

```rust
completed_at = CASE WHEN $3 THEN COALESCE(completed_at, now()) ELSE NULL END
```

- If we're moving **into** a closed state, record `completed_at` — but don't overwrite it if it was already set (that's the `COALESCE`). So a state machine move from `done` to `done` (rare but legal) doesn't change the finish time.
- If we're moving **out of** a closed state, clear `completed_at` back to `NULL`. (This shouldn't happen in normal flow, but if a future feature ever re-opens an intent, the timestamp stays honest.)

`plan_node` is the intent-creating method that draws the `spawns` edge and anchors all the records in one transaction. Because it's one transaction, you never see a half-planned intent — either the node and all its anchors land together, or none of them do.

## Under the hood: a check that passes, a check that fails

Let's see the *checklist* in action twice.

### Healthy graph

A task has 100 records. Its exploration has:

- one `begin` node (open),
- one `goal` node (open),
- four `intent` nodes: two `done`, one `running`, one `open`,
- two `finding` nodes: one `confirmed`, one `dismissed`.

Every intent reachable from the begin, no cycles, all states valid. `check_exploration` returns an **empty vec** — the checklist passed.

`task_coverage` returns `total: 100, reviewed: 63` — because the two closed intents anchor 25 records each (50), and the two closed findings anchor 13 more (13), totaling 63 *distinct* reviewed records. The `percent()` method floors that to `63`, so the operator sees "63%". Everything's healthy.

### A graph that needs attention

Now suppose a bug introduces an intent that was never connected to the begin (an orphan). Then `check_exploration` returns:

```
[UnreachableIntent(NodeId(917))]
```

The operator's `arustex doctor` (from [Chapter 3](03_daemon_ipc_server_and_services.md)) can print this, pointing straight at the node that needs to be wired up. The graph **does not try to fix itself** — it only reports the issue. That's the "descriptive only" rule at work again: the map shows the problem; it doesn't take action.

## Putting it all together: the refund-totals coverage answer

Let's close the loop on the operator's original question: *"How much have we reviewed?"*

1. **The operator opens the task detail.** The TUI sends `Request::GetTask { id }`. Services fetches `task_detail` — the task, its queue counts, its coverage, and its finding count.
2. **The store runs `task_coverage`.** It counts 100 in-scope records and 63 distinct reviewed records.
3. **`ReviewCoverage`** carries `total: 100, reviewed: 63`. `percent()` gives 63. The TUI shows **"63 / 100 (63%)"**.
4. **Optionally, `arustex doctor` or the daemon's background check** calls `check_exploration` (or `check_asset_graph` for the global view). Both return **empty** when healthy, and a specific issue list when not.
5. **A `TaskStatusChanged` event** (from [Chapter 9](09_durable_events_and_live_sync.md)) updates the TUI when an intent closes — the coverage number moves without the operator having to refresh.

Now the operator can see: *the task is 63% done; 37 records remain; nothing about the graph is malformed*. The graphs have done their job — they've *described* the state of the review, without *doing* anything.

## Summary

In this chapter you learned about ARUSTEX's **two descriptive graphs**:

- **The Exploration Graph** lives **per task**. It's a review map:
  - Nodes have a **kind** (`begin`, `goal`, `intent`, `fact`, `finding`, `hint`, `digest`) and a **state**.
  - **Anchors** pin a node to the records (or assets) it concerns.
  - A node counts as **closed** when it's `done`, `exhausted`, `stopped`, `deleted`, `met`, `abandoned`, `confirmed`, or `dismissed` (depending on kind).
  - **Review coverage** is simply the count of in-scope records anchored to a *closed* node, deduplicated. `ReviewCoverage { total, reviewed }` computes `ratio` and `percent` from that. Empty scope counts as 100%.
- **The Asset Graph** lives **globally**. It's the family tree of your data:
  - Kinds: `organization`, `collection`, `document`, `dataset`, `entity`, `reference`.
  - Relations: `contains` (a forest — one parent, no cycles), `references`, `derived_from`, `duplicate_of` (always points at a canonical asset).
  - Deduplication is on a **normalized identity key**.
- **Bounded graph algorithms** (`Digraph`) do BFS with a depth cap and a node cap, detect cycles iteratively (so deep chains don't overflow the stack), and use the same shared code in both graphs.
- **Invariant validators** produce **specific issues** (`UnreachableIntent`, `ContainmentCycle`, `MultipleParents`, `DuplicateChain`, …) instead of silently failing. Empty issue lists mean the checklist passed.
- **Descriptive, not prescriptive.** Nothing in either graph contacts an external system or takes action. They show relationships and progress — full stop.
- **Coverage math is enforced in two places**: the pure `ExplorationSnapshot::coverage` function in the domain, and the `task_coverage` SQL query in the store. Tests keep the two measuring the same thing.

You now know how ARUSTEX remembers what a task has looked at and how assets relate. In the next chapter, we'll take those findings and coverage numbers and *write them down so people can read them* — first as a printable report, then as a notification to a chat app. See you at [Chapter 7: Reports and Telegram Notifications](07_reports_and_telegram_notifications.md).

