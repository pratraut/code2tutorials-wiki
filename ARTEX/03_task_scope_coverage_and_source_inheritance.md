# Chapter 3: Task Scope, Coverage, and Source Inheritance

In [Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md), we saw how the Planner writes intents and Workers claim and execute them, all driven by an event loop. But we left one big question unanswered: **before a Worker is allowed to touch anything, who decides *what* it's allowed to touch, and how do we know when we've covered enough?**

That's what this chapter is about. By the end, you'll understand three tightly related ideas:

1. **Task scope** — the "allowed sites" list for a task.
2. **Coverage** — how much of that list we've actually tested.
3. **Source inheritance** — how a new task can *reuse* the scope, assets, facts, and findings of a previous task — without being able to change them.

---

## The problem: three questions before we start

Meet Bob. Bob is Alice's colleague.

Two months ago, **Alice** ran a task (`#42`) against `shop.example.com`. She discovered:

- a subdomain called `api.example.com`,
- a login form at `https://shop.example.com/login`,
- a **fact**: the login form is vulnerable to SQL injection,
- a **finding**: "SQL injection in `POST /login`" (severity: high).

Now the client comes back and asks Bob: *"Please retest that SQL injection. We patched the login form — is it really fixed?"*

With no help, Bob would have to:
- re-enter `shop.example.com` as the target,
- re-discover `api.example.com`,
- remember what Alice already tried and found.

That's wasteful. Worse — Bob might accidentally test something **out of scope** (a random subdomain Alice found in passing) and get into trouble.

So ARTEX gives Bob three answers, one for each question:

| Question | Concept | Analogy |
| --- | --- | --- |
| "What am I **allowed** to test?" | **Task scope** | A project binder that lists the allowed sites |
| "How much of that have I tested?" | **Coverage** | A checklist marking visited pages |
| "What can I learn from Alice's work?" | **Source inheritance** | A new binder that copies pages from Alice's, but can't edit the originals |

That's the whole chapter. Let's walk through each concept, one at a time.

---

## Concept 1: Task Scope — the "allowed sites list"

Every task has a **scope**: a list of rules that define what's in-bounds to test. If an asset doesn't match a rule, it's out of scope — a Worker shouldn't try to reach it.

The scope lives in its own table, `task_scope`:

```sql
-- Simplified: one row per "allowed site" rule.
CREATE TABLE task_scope (
    id        BIGSERIAL PRIMARY KEY,
    task_id   BIGINT NOT NULL,   -- which task this rule belongs to
    kind      TEXT   NOT NULL,   -- company|root_domain|subdomain|ip|cidr|icp|keyword
    domain    TEXT,              -- for domain rules
    net       CIDR,              -- for ip / cidr rules
    company_id BIGINT,           -- for company rules
    value     TEXT,              -- for icp / keyword rules
    source    TEXT               -- auto | agent | manual
);
```

Each row is a **rule**. There are seven kinds:

| Kind | Meaning | Example |
| --- | --- | --- |
| `company` | Everything belonging to a company | "Acme Corp" (pulls in all its assets) |
| `root_domain` | An apex domain (and every subdomain under it) | `example.com` |
| `subdomain` | One specific subdomain | `shop.example.com` |
| `ip` | A single address | `192.0.2.10` |
| `cidr` | A network block | `192.0.2.0/24` |
| `icp` | A Chinese ICP filing number (for company discovery) | `京ICP备12345号` |
| `keyword` | A free-text name to look for | `Shop Co. Ltd` |

### Where do scope rows come from?

There are **three ways** a rule appears — and this matters, because they have different trust levels:

- **`source='auto'`** — created automatically when a task explicitly inserts an asset. If Alice creates a task and lists `shop.example.com` as the target, the system quietly writes a `subdomain` rule for it. This is deliberate and **conservative** — one rule per user-provided asset.
- **`source='agent'`** — created by the Planner's `add_task_scope` tool. Broad rules like `company` or `cidr` usually come from here, after the LLM has confirmed it's safe.
- **`source='manual'`** — created by a human operator in the UI, clicking "add to scope".

There's a subtle rule here that catches beginners: **discovered assets do not auto-expand scope.** If a Worker enumerates subdomains and finds `api.example.com`, that doesn't silently add it to scope. The scope only grows by *explicit* action — a human, the Planner, or a user-supplied asset. Otherwise a bug could blow the assessment wide open before anyone noticed.

### Adding an agent scope row

Here's the function the Planner's tool calls:

```go
// AddAgentScope parses a (kind,value) pair and records it as task scope.
func (s *AssetStore) AddAgentScope(taskID int64, kind, value, reason, source string) (TaskScope, error) {
    ts := TaskScope{TaskID: taskID, Kind: kind, Source: source, Reason: reason}
    // ... parse the value into Domain / Net / CompanyID / Value fields ...
    if err := s.upsertTaskScope(ts); err != nil { return ts, err }
    return ts, nil
}
```

It parses the input (e.g. "IPv4 → `/32` CIDR") and **upserts** it — inserting an identical rule twice just updates the existing row. That's why the Planner can freely add rules without worrying about duplicates.

### What does "in scope" actually mean?

Scope rows aren't literal — they're **membership rules**. A `root_domain` rule for `example.com` puts `shop.example.com` in scope, even though the rule only mentions the apex. The database encodes each kind with a matching predicate:

- `company` → asset's `company_id` matches
- `root_domain` → asset's `root_domain` matches
- `subdomain` → asset's `domain` matches
- `ip`/`cidr` → asset's IP is inside the network
- `icp` → asset's ICP value (whitespace-normalized) matches

Later, when we look at **coverage**, we'll see these predicates joined together into one SQL query.

---

## Concept 2: Coverage — the "visited pages checklist"

Now Alice has a task with a scope. How does she (or the Planner) know *"how much of this have we actually tested?"*

**Coverage** answers exactly this. It's two numbers and a ratio:

- **Denominator** — how many assets match the scope?
- **Tested** — how many of those have at least one **fact anchor** in this task's exploration?

> 💡 **Remember anchors?** Back in [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md), we said an **anchor** is the little row that connects an exploration node to an asset. A fact anchored to an asset literally means *"we made a confirmed observation about this asset."* That's exactly the "we visited this page" mark.

So the coverage number is basically:

```
Tested ÷ Denominator  =  "How much of what's in scope have we actually tested?"
```

### The SQL that computes it

There's a shared "in-scope assets" recipe, `covTargetCTE`, that joins `assets` against `task_scope` using the matching predicates from Concept 1. Coverage then takes that list and marks which entries are in the `tested` set:

```sql
-- Simplified: for each asset type, count total vs tested.
SELECT type,
       COUNT(*)                                        AS total,
       COUNT(*) FILTER (WHERE id IN (SELECT asset_id FROM tested)) AS tested
FROM target
GROUP BY type;
```

- `target` = every asset matching any scope rule for this task.
- `tested` = every asset with a `kind='fact'` anchor in this exploration.
- `COUNT(*) FILTER (...)` counts how many of `target` are also in `tested`.

The result is a small table like:

```
type         | total | tested
-------------+-------+--------
root_domain  |     1 |      1
subdomain    |    12 |      8
service      |    34 |     21
endpoint     |    98 |     57
```

From these, ARTEX computes `denominator = 146`, `tested = 87`, `pct = 59.6%`. The UI shows a nice bar chart; the Planner uses it to decide *"what's still untested?"*

### An important caveat

Coverage is called a **"rough reference figure"** in the code — not a precise security metric. Testing one endpoint twice doesn't count as "more coverage"; testing a subdomain's login form doesn't guarantee its manager endpoints are safe. Coverage is a *backlog indicator*, not a proof.

That's also why there's a companion query, **`ListUntestedAssets`**, that returns actual *"here's what you haven't looked at yet"* rows. Workers use it to pick their next intent.

### What about the "coverage_enabled" toggle?

Some tasks don't need coverage tracked at all. Each task has a `coverage_enabled` boolean (default: on). When it's off:

- The **asset context is still visible** — you still see hosts and assets in the overview.
- But the coverage **metrics** (denominator, tested, pct) are suppressed.

The reasoning is simple: some tasks aren't doing broad scanning — they're doing targeted retests or manual work. Showing a "coverage 12%" bar for them would be misleading.

---

## Concept 3: Source Inheritance — "copy pages from Alice's binder"

Now back to Bob. He creates task #77 with a goal: *"Retest the login form SQL injection from task #42."*

What Bob ideally gets:
- **Alice's scope** — so his task knows `shop.example.com` and everything under it is allowed.
- **Alice's assets** — so he can jump straight to the login form.
- **Alice's facts and findings** — so he has full context for what he's retesting.
- **Alice's worker traces** — so he can see *how* the original finding was confirmed.

What Bob should **NOT** get:
- Any ability to *change* Alice's task.
- Any of Alice's **live** work (intents still running when he starts).
- Nothing from *Alice's* sources (her own grandparent tasks) — only her own direct work.

This is exactly what **source inheritance** gives him.

### How it works: a single relation row

When Bob creates task #77 with `source_task_ids = [42]`, ARTEX inserts **one row** into `task_relations`:

```sql
-- Simplified: the whole inheritance relationship is one row.
INSERT INTO task_relations(task_id, source_task_id) VALUES ($current, $source);
```

That's it. There's **no copying of nodes, scopes, or assets.** Everything stays in the source, and the current task *reads* from it. Every read on the current task runs a query that unions its own rows with its direct sources' rows.

> 🧠 **Why "no copying"?** So the source stays the single source of truth. If Alice's task is later deleted, the relation disappears and Bob's inherited view *vanishes with it* — no orphaned data. And if Alice adds another fact tomorrow, Bob's task sees it immediately — no staleness. It's also cheaper: no big copy step on task creation.

### Two important boundaries

**Boundary 1: Direct sources only.**

```mermaid
flowchart LR
    A["grand task #12"] -->|source of| B["Alice's task #42"]
    B -->|source of| C["Bob's task #77"]
    A -. "invisible (2 hops away)" .-> C
```

Task #77 can see `#42`, but not `#12`. The relation table is queried with **one join**, never recursively. That keeps inheritance simple and predictable — otherwise a chain of ten tasks would drag in a huge cascade of work.

**Boundary 2: Read-only.**

Every write function on the exploration store is bound to *one* exploration:

```go
// Writes stay inside this exploration's expID — passing an inherited id is a no-op.
func (s *ExplorationStore) SetNodeState(id int64, state string) error {
    _, err := s.db.Exec(`UPDATE exploration_nodes SET state=$1
                         WHERE id=$2 AND exploration_id=$3`, state, id, s.expID)
    return err
}
```

Notice the `AND exploration_id=$3` clause. If Bob's task tries to flip Alice's fact to `dismissed`, **zero rows update** — the database doesn't find a matching row in Bob's exploration. So writes to inherited content silently fail. The source stays untouched.

That's the binder analogy from the description, finally real: **a new binder can read pages copied from the old binder, but writing on the copy doesn't touch the original.**

### What exactly is inherited (and what isn't)?

Not every kind of node crosses the source boundary. The rules look arbitrary at first, but they're carefully chosen:

| What | Inherited? | Why |
| --- | --- | --- |
| **Scope rows** | ✅ yes | Every inherited scope row is a rule Bob can honor (and his coverage denominator uses them). |
| **Assets** (in scope or anchored by a fact) | ✅ yes | Everything the source tested or listed is relevant. |
| **Facts** (any state) | ✅ yes | Raw observations — needed for context. |
| **Findings** | ✅ yes | The point of the retest, usually. |
| **Terminal intents** (`done` / `blocked` / `exhausted` / `stopped`) | ✅ yes | Work the source *finished*, worth reviewing. |
| **Worker traces** of terminal intents | ✅ yes | *How* it was proven — very useful for a retest. |
| **Live intents** (`open` / `running`) | ❌ no | Still changing. Including them would make results non-reproducible. |
| **Planner transcripts / main transcripts** | ❌ no | Internal strategy chatter — not meant to be shared as context. |

Look at the last row of the "no" list — that's a security-style boundary. If Bob could read Alice's *Planner* transcript, he'd see her whole decision tree, including things she considered and rejected. That's often sensitive. So the code intentionally hides planner rows from inherited views; only worker traces of terminal intents (which are the real "events") come through.

### How a read combines local and inherited data

Take the simplest read: `ListByKindWithSources` — "give me the facts." Under the hood, it calls the local list, then asks each direct source for its list, and returns them combined:

```go
// Simplified: local first, then each direct source, marked as inherited.
func (s *ExplorationStore) ListByKindWithSources(kind string, limit int) ([]*Node, error) {
    out, _ := s.ListByKind(kind, limit)            // my facts
    sources, _ := s.DirectSourceStores()
    for _, src := range sources {
        nodes, _ := src.Store.ListByKind(kind, limit)
        for _, n := range nodes { out = append(out, markInheritedNode(n, src.Task.TaskID)) }
    }
    return out, nil
}
```

- The current task's facts come back with `Inherited = false`.
- Each source's facts come back with `Inherited = true` and `SourceTaskID = 42`.

The UI uses that flag to render inherited facts **with a lock icon** (showing they're not editable) and a small "from task #42" chip.

### How a coverage view combines them

Here's the truly neat part: coverage *also* unions this way. `TaskCoverageWithSources` doesn't just sum two numbers — it applies the coverage SQL to the **combined world** of both tasks:

- **Scope** = `current task's scope` ∪ `direct sources' scopes`
- **Target assets** = anything matching either scope, plus anything anchored by a fact in either exploration
- **Tested** = assets with a fact anchor in either exploration

So when Bob creates task #77:

- Alice's scope rules carry over → Bob's task knows `shop.example.com` and `api.example.com` are allowed.
- Alice's 87 tested assets count as tested → Bob's starting coverage is **87 / 146 = 59.6%**, not 0%.
- The 59 untested assets Alice left behind are still visibly untested → Bob can pick them up.

That's the "visited pages checklist that copies marks from the previous binder" in action.

---

## Let's solve Bob's case, end to end

**Bob creates task #77 with source task #42.**

**Step 1 — The relation is created.**
`CreateTaskWithOptions(... SourceTaskIDs: []int64{42})` inserts a `task_relations(77, 42)` row. Nothing else changes on task #42.

**Step 2 — Bob opens his task's overview.**
The UI calls the same "graph overview" the Planner uses. It pulls:

- **Scope**: `ListTaskScopeWithSources(77)` → returns 3 rows: 2 from Alice (marked `task_id = 42`) and 1 from Bob's own auto-created asset.
- **In-scope assets**: from the coverage SQL union → 146 assets.
- **Coverage**: `TaskCoverageWithSources(77)` → 87 tested, 146 total, 59.6% — inherited from Alice.
- **Untested backlog**: `ListUntestedAssetsWithSources(77)` → 59 assets to look at.
- **Facts, findings, terminal intents**: `ListByKindWithSources(...)` → Alice's, tagged `inherited = true`.

**Step 3 — Bob's Planner picks a target.**
The Planner reads the combined overview. The recent finding "SQL injection in `POST /login`" (inherited from #42) is right at the top. The Planner creates a **local** intent: *"retest SQL injection on `POST /login`."*

Notice: this intent is Bob's own. It was created by Bob's Planner, in Bob's exploration, editable only by Bob. The inherited finding it references is read-only. Different scopes, different roles.

**Step 4 — A Worker runs.**
The Worker lists assets via `listAssets` with a `task_id==77` filter. Because the query unions with direct sources, Alice's assets appear — but Bob's Workers clearly see "inherited" flags and won't try to modify them.

**Step 5 — Bob finds the bug is fixed.**
The Worker records a **new local fact**: *"the login form now returns 400 on the SQLi payload; appears patched."* That fact is anchored to the login endpoint — Bob's exploration, not Alice's.

**Step 6 — Alice's task is untouched.**
Alice's `#42` still has: the original fact ("vulnerable"), the original finding ("high severity"), the original scope. Nothing was flipped, edited, or resent. The two explorations are now permanently linked through the relation row, but each holds its own story.

That's the whole dance.

---

## Under the hood

Let's trace one concrete read — using Bob's task to look up an inherited fact — from top to bottom.

```mermaid
sequenceDiagram
    participant B as Bob
    participant S as Server
    participant C as Current Task
    participant SR as Source Task
    B->>S: GET /tasks/77/facts
    S->>C: ListByKindWithSources("fact")
    C->>C: ListByKind("fact") — Bob's own facts
    C->>C: DirectSourceStores() — finds task #42
    C->>SR: ListByKind("fact") — Alice's facts
    SR-->>C: [fact 105, fact 108] (marked inherited)
    C-->>S: [fact 201 local, fact 105, fact 108]
    S-->>B: facts list with "from task #42" chips
```

Five participants, one read. Every "with sources" function looks like this — local first, then a loop over `DirectSourceStores()`.

### How to read a "with sources" file

Look at the file `db/exploration_sources.go`. It contains a family of `*WithSources` functions, all with the same shape:

```go
// Every WithSources read follows the same recipe:
//   1. query the current exploration
//   2. query each direct source
//   3. mark inherited rows and merge
func (s *ExplorationStore) DirectSourceStores() ([]DirectSourceStore, error) {
    rows, _ := s.db.Query(`
        SELECT source.id, source.exploration_id
        FROM tasks owner
        JOIN task_relations relation ON relation.task_id=owner.id
        JOIN tasks source ON source.id=relation.source_task_id AND source.deleted_at IS NULL
        WHERE owner.exploration_id=$1`, s.expID)
    // ... read rows into DirectSourceStore structs ...
}
```

Three things to notice:

1. **Direct, not recursive.** Only one `JOIN task_relations` — no `WITH RECURSIVE`. Alice's own source (Bob's grandparent) never appears.
2. **Deletion is guarded.** The `AND source.deleted_at IS NULL` means if the source task is deleted, its rows vanish immediately from every inherited view — no stale data.
3. **Queried fresh every time.** `DirectSourceStores()` doesn't cache. Slightly more SQL, but no chance of drift.

### Why "inherited facts" have a lock

Whenever a `Node` is returned from a source store, the code calls `markInheritedNode(n, sourceID)`:

```go
func markInheritedNode(n *Node, taskID int64) *Node {
    n.SourceTaskID = taskID
    n.Inherited    = true
    return n
}
```

Those two fields travel with the node through the API. The UI uses `inherited` to show a lock icon and `source_task_id` to render the "from task #42" chip. **Neither field is checked by write code** — the write protection is enforced at the SQL layer (see next section). The flag is purely presentation.

### The write-protection trick, one more time

It bears repeating because it's the most important subtlety of the whole concept. Every write method on `ExplorationStore` includes `exploration_id=$this_exp` in its `WHERE` clause:

```go
// "Set state, but only on rows that belong to THIS exploration."
_, err := s.db.Exec(`UPDATE exploration_nodes SET state=$1
                     WHERE id=$2 AND exploration_id=$3`,
                     newState, nodeID, s.expID)
```

When Bob's task passes in Alice's fact id, the `WHERE` matches **zero rows** — no error, just no-op. That silent no-op is intentional: it means buggy code can't accidentally try to mutate inherited content and crash; the mutation just doesn't happen.

### A subtle piece: which inherited intents shine through?

Remember — inheritance does *not* include Alice's open or running intents. The `ListByKindWithSources` helper filters them out:

```go
if kind == KindIntent {
    if !inheritedIntentTerminal(node.State) { continue }
}
```

where `inheritedIntentTerminal` returns `true` only for `done`, `blocked`, `exhausted`, `stopped`. So Bob's view shows *finished* work from Alice, but not the work she's still doing right now. That keeps inherited snapshots stable even as the source keeps moving.

### Bonus: what `SourceTaskID` gets rendered

The same provenance appears in a lot of places — every fact, finding, scope row, activity, and asset-link carries a `SourceTaskID` when it's inherited. The UI surfaces this as:

- a **"from task #42"** chip on every row,
- a **lock icon** in inherited editors,
- a **"related tasks"** card in the task overview.

The `related_tasks` section in the overview also includes a **bounded** summary of each source's recent facts, findings, and *terminal* intents. Bounded — because otherwise a source with 10,000 recent facts would drown out Bob's overview.

---

## Wrapping up

Let's recap:

- **Task scope** (`task_scope`) is the "allowed sites" list. Rules can be `company`, `root_domain`, `subdomain`, `ip`, `cidr`, `icp`, or `keyword`. Rules are **membership** (a root_domain pulls in all subdomains) and grow **conservatively** — auto from user-supplied assets, manually from an operator, or by the Planner via `add_task_scope`.
- **Coverage** is a *reference figure* computed by joining `task_scope` against `assets` (denominator) and against fact anchors (tested). It answers *"how much of what's allowed have we actually checked?"* — as a checklist, not a proof.
- **Source inheritance** lets a task read **scope, assets, facts, findings, and terminal worker traces** from its **direct** sources — nothing else, and nothing recursively. It's one relation row, no copying, and every read is *live* against the source.
- Inherited data is **read-only** — every write is scoped by `exploration_id` in SQL, so pointing a write at an inherited id silently does nothing.
- Live source intents and planner transcripts are **hidden** so inherited snapshots stay predictable and don't leak strategy.

In the next chapter, we'll look at the **roles and tools** that make Workers actually *do* things inside the scope we just described — how an agent is wired up, what tools it can call, and what each one is allowed to touch.

➡️ **[Chapter 4: Agent Roles and ToolSet](04_agent_roles_and_toolset.md)**

