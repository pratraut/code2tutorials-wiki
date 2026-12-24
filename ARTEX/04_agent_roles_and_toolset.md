# Chapter 4: Agent Roles and ToolSet

In [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md), we learned how a task decides *what* it's allowed to touch — its scope — and how coverage tracks what's been tested. But someone has to actually *do* the testing. And someone has to decide *what to test next*. And someone has to talk to the human operator.

Those someones are **agents** — and this chapter is all about how they're organized.

---

## The problem: too many jobs for one brain

Imagine you're the only person on a construction site. You have to:

- Talk to the owner and understand what they want built
- Break that down into a checklist of deliverables
- Draw up work orders for each step
- Actually lay the bricks, wire the electricity, install the plumbing
- Write your own permits, hand yourself the toolbox, and remember what you already did

That's **way** too much for one brain. Real construction sites solve this with **roles** — a foreman, a planner, several workers, and a project manager who talks to the owner. Each role has a narrow job, but they all **share the same site, the same materials, and the same blueprint**.

ARTEX does the same thing with LLM agents. It has **four roles**, and they all work over the **same two graphs** we learned about in [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md).

---

## The central use case

Let's walk through **Alice's task #42** from a new angle: *which agent does what*.

Alice sits down and types:

> *"Find vulnerabilities in `example.com`. Here's my description: the login page is the interesting target."*

Behind the scenes, **four kinds of agents** spring into action:

```mermaid
flowchart LR
    U[👤 Alice] --> M[🧑‍💼 MainAgent<br/>talks to Alice]
    G[🎯 Goals<br/>breaks down goals] --> P[🧭 Planner<br/>writes intents]
    P --> W1[🔨 Worker 1]
    P --> W2[🔨 Worker 2]
    P --> W3[🔨 Worker 3]
    M --> P
    W1 --> DB[(🗺️📓<br/>Graphs)]
    W2 --> DB
    W3 --> DB
    P --> DB
    G --> DB
    M --> DB
```

- **Goals** reads Alice's request and writes structured goal nodes: *"Find SQLi in login form"*, *"Enumerate subdomains"*.
- **Planner** reads those goals + the graph, and writes **intents** — one-line directions: *"test login form for SQLi"*.
- **Workers** (there are 3 by default) claim one intent each, run the actual probes, and write **facts / assets / findings** back.
- **MainAgent** sits between Alice and the rest. Alice chats with *it*; it can observe the graph and steer by adding hints or intents.

Notice the key insight: **nobody does everything**. The foreman doesn't lay bricks. The worker doesn't talk to the owner. Each role has a **narrow, well-defined job**, and they coordinate through the shared graphs.

Now let's meet each role one by one.

---

## Concept 1: The four roles

### 🎯 The Goals role — "the project planner"

**What it does:** Turns a human's fuzzy request into a small list of **concrete, checkable goals**.

**When it runs:** **Once**, right after the task is created — before any other agent starts.

**Input:** The human's task goal + description.

**Output:** 1–3 **goal nodes** in the exploration graph. Each goal is a *result to reach*, not a step:

- ✅ `"SQL injection in the login form"` — a result
- ❌ `"scan for endpoints"` — a step, *not* a goal

The Goals role also extracts **operation constraints** from the request (e.g. *"don't touch the production database"*). Those constraints get saved and later injected into the Planner's and Worker's system prompts, so everyone knows the red lines.

```go
// Simplified: the Goals role writes goal nodes straight into the graph.
// Then the task's regular Planner can plan around them.
tsx := &ToolSet{as: assetStore, ts: explorationStore, taskID: taskID, worker: "goals"}
sys := renderSystem("goals", goalsDefaultTmpl, vars)  // its own prompt
```

The code builds a `ToolSet` — a small bundle of tools — bound to the exploration store, then asks an LLM to break the request down. The LLM's response becomes goal nodes.

> 💡 **Why a *separate* role for this?** Because turning *"find bugs"* into *two measurable goals* is a different skill than *"decide what to test next."* Keeping them as separate agents means each gets a focused prompt and focused tools.

### 🧭 The Planner role — "the strategist"

**What it does:** Reads the graph, decides **what should happen next**, and writes **intents** (one-line exploration directions).

**When it runs:** **Repeatedly.** Every time the graph changes — a worker finishes an intent, Alice adds a hint, the heartbeat timer fires — the Planner wakes up and plans one round.

**Input:** A snapshot of the whole graph (`graph_overview`) + the goals + any hints the human added.

**Output:** Zero or more new **intent nodes**, *or* a verdict that the goals are met.

**What it does *not* do:** It doesn't actually *run* the tests — that's the Worker's job. The Planner writes *what to do*; someone else does the doing.

The Planner's prompt spells out a whole decision process, but the key rules are:

- *Don't duplicate an existing open/running intent.*
- *If no directions exist to explore but the goal isn't met → **you must emit at least one intent**.* (Otherwise the task stalls.)
- *Mark a goal as met with `prove_goal` when you see evidence for it.*

```go
// Simplified: the planner's main loop — do ONE planning round.
met, reason, err := p.Plan(ctx, taskID, assetStore, explorationStore, goal, triggers, emit)
```

`Plan` is the Planner's single round. It calls the LLM once, the LLM reads the situation and either emits new intents or calls `prove_goal` for arrived-at goals. If the *last* goal just got marked met, `GoalMet` flips to `true` and the engine ends the task.

### 🔨 The Worker role — "the doer"

**What it does:** Claims **one intent** and completes it with real tools (Bash, HTTP requests, DNS queries, whatever it takes).

**When it runs:** Whenever an intent is `open` in the frontier. A task has **3 worker goroutines** by default (configurable).

**Input:** One claimed intent (a single line: *"test login form for SQLi"*) + its target asset IDs, and a read-only snapshot of the graph for context.

**Output:** **Facts, assets, and findings** written back into the exploration graph, plus a one-line summary.

**What it does *not* do:** It doesn't decide *what else* to test. It doesn't plan. It doesn't chase side leads — it just notes them in its facts so the Planner can pick them up.

```go
// Simplified: one worker executes exactly ONE intent, then stops.
reason, writes, err := w.Execute(ctx, name, taskID, assetStore, explorationStore, intent, ...)
```

`Execute` runs the LLM in a loop, giving it a specific set of tools. The worker calls real tools, writes observations into the graph, and when the intent is done, returns. **No loop back to another intent** — the worker "clock out," and another worker (or this same worker in a fresh claim) handles the next one.

> 🧠 **Why one intent per run?** Because the Planner is the one deciding *what to do next*, based on the *complete* graph. If workers claimed multiple intents in a row they'd make independent decisions without seeing each other's progress — leading to duplicates and wasted work.

### 🧑‍💼 The MainAgent role — "the human's interface"

**What it does:** Chats with the human operator. Observes the graph (read tools) and **steers** the task — but only through *explicit* levers: adding hints, adding goals, adding intents, steering running workers.

**When it runs:** Whenever the human sends a message.

**Input:** The human's message + a snapshot of the graph (for context).

**Output:** A conversational reply + zero or more steering actions:

- 📝 `add_hint` — *"focus on SQLi in the login form"* → Planner's next round sees it
- 🎯 `set_goals` — *"also find XSS"* → new goal node, task resumes
- ➡️ `add_intent` — *"test that URL right now"* → high-priority intent injected
- 🎮 `steer_work` — *"worker on intent #7, stop what you're doing and try Y"* → whisper into a running worker

The MainAgent's prompt is very direct: *"You are the human's interface. You observe, you steer, you reply. You do NOT autonomously explore."*

```go
// Simplified: MainAgent handles one human message.
reply, err := m.Chat(ctx, taskID, seg, assetStore, explorationStore, goal, message, emit, notify, resume, ...)
```

`Chat` runs one conversational turn: the LLM sees the human's message, uses read tools to build an answer, and may make zero or more steering-tool calls. The response comes back as `reply`.

Now, that's the four roles. But how do they *actually call* different tools? That's the **ToolSet**.

---

## Concept 2: ToolSet — the shared toolbox with role-specific drawers

Every agent (Planner, Worker, MainAgent, Goals) does its work by calling **tools** — small functions like `list_assets`, `record_fact`, `add_intent`. These are the *graph operations* we introduced in [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md), wrapped up as LLM-callable functions.

Here's the important twist: **different roles get different tools**.

Think of the ToolSet as a **shared toolbox** with several drawers, and each role is only handed the keys to the drawers it needs:

| Role | Can use these drawers | Cannot use these drawers |
| --- | --- | --- |
| **Worker** | `record_fact`, `insert_assets`, `report_finding`, `list_assets`, `get_worker_trace` | `add_intent`, `prove_goal`, `add_hint`, `set_goals` |
| **Planner** | `add_intent`, `prove_goal`, `list_facts`, `list_findings`, `kill_work`, `steer_work` | `record_fact` (only `report_finding` for own confirmations) |
| **MainAgent** | `add_hint`, `add_intent`, `set_goals`, `steer_work`, `list_assets` | `report_finding` (mostly) |
| **Goals** | `set_goals`, `set_constraints`, `add_task_scope` | almost everything else |

Why? Because **a tool is a permission**. If Workers could call `add_intent`, they'd start planning after themselves — breaking the clean separation. If the Planner could call `record_fact`, it could accidentally "commit" observations it never actually made. **The tool list *is* the role's job description.**

### The `ToolSet` struct

Here's how the ToolSet looks in code (simplified):

```go
// ToolSet bundles the graph stores + per-run state into one object
// that hands out the graph tools to an LLM agent.
type ToolSet struct {
    ts        *db.ExplorationStore  // exploration graph (this task)
    as        *db.AssetStore        // asset graph (shared)
    worker    string                // role name: "planner", "worker", "human", ...
    taskID    int64                 // which task this ToolSet is bound to
    ownerNode int64                 // "who" this run writes as (intent id / root)
    writes    WriteCounts           // counters for facts/assets/findings
}
```

- **`ts`** — the exploration graph store (this task's notebook).
- **`as`** — the asset graph store (the shared map).
- **`worker`** — a label like `"planner"` or `"worker"` so activities can be tagged by role.
- **`taskID`** — which task the tools write to.
- **`ownerNode`** — the exploration node that writes attach as lineage: for a Worker, its *claimed intent*; for the Planner, the task root.

### Getting the tool list for a role

Each role has a function that returns its **approved tools**:

```go
// Simplified: the tool list IS the role's job description.
func (t *ToolSet) WorkerTools() []actool.CoreTool {
    return []actool.CoreTool{
        t.listFindings(), t.addFinding(), t.recordFact(),
        t.insertAssets(), t.listAssets(), t.getWorkerTrace(),
        // ... (notice: no add_intent, no prove_goal, no set_goals)
    }
}

func (t *ToolSet) PlannerTools() []actool.CoreTool {
    return []actool.CoreTool{
        t.graphOverview(), t.addIntent(), t.proveGoal(), t.goalMet(),
        t.killWorkTool(), t.steerWorkTool(), t.listFacts(),
        // ... (notice: no record_fact, no insert_assets)
    }
}
```

When a Worker is created, its `ToolSet` is built and `WorkerTools()` is called. When a Planner is created, `PlannerTools()` is called. Same underlying `ToolSet`, **different drawer of tools**. The LLM literally only *sees* the tools that its drawer contains — it can't call something it wasn't given.

> 🔐 **Why this matters so much:** A single prompt can't enforce separation of concerns. If the LLM is given every tool, it will sometimes *choose the wrong one* (e.g. a Worker might try to call `add_intent` because "it makes sense"). By handing each role only the tools it should use, we enforce the boundary *structurally* — the Worker can't spawn new work because it literally has no tool to spawn work with.

---

## Concept 3: Writes flow through the ToolSet — with guards

Let's look at one concrete tool — `record_fact` — to see how a Worker's write becomes a graph node.

```go
// Simplified: record_fact calls the exploration store to add a fact node.
func (t *ToolSet) recordOneFact(it factItem, defaultIntent int64) (int64, error) {
    intent := pid(it.IntentID)
    if intent <= 0 { intent = defaultIntent }
    // (guard: intent_id must be a valid intent in this task)
    id, err := t.ts.AddNode(db.KindFact, payload, 5, "confirmed", t.worker, assetIDs)
    if intent > 0 {
        _ = t.ts.Link(intent, db.RelYields, id) // intent → yields → fact
    }
    return id, nil
}
```

Three things to notice:

1. **The fact is a fresh node** in the exploration graph (`db.KindFact`).
2. **A `yields` edge** is created from the intent that produced it (`t.ts.Link(intent, db.RelYields, id)`).
3. **The `assetIDs`** can be passed alongside — the fact gets *anchored* to those assets (recall [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md) — that's what makes coverage computable later).

So a single Worker call *"record_fact(summary='login form accepts SQLi', intent_id=7, asset_ids=[7])"* writes:

```
node: fact, payload: {summary: "login form accepts SQLi"}, state: confirmed
edge: intent#7 → yields → fact#105
anchor: fact#105 → asset#7
```

That's why coverage can later answer *"have we tested this asset?"* — because the fact is now **anchored** to it.

### The permission guard: `writeExpTool`

Not every tool is callable everywhere. For example, a planner bound to a task can call `add_intent` (it needs the exploration store). But the same `ToolSet` logic might be used from a server-level registry where there is no task — in that case calling `add_intent` would crash. So every task-bound tool is wrapped with a guard:

```go
// needExploration wraps a handler so it refuses to run without an exploration store.
func (t *ToolSet) needExploration(name string, run func(context.Context, json.RawMessage) (actool.Result, error)) func(context.Context, json.RawMessage) (actool.Result, error) {
    return func(ctx context.Context, in json.RawMessage) (actool.Result, error) {
        if t.ts == nil {
            return actool.Errorf(name + " 需要任务上下文，当前 agent 不在某个任务内运行。"), nil
        }
        return run(ctx, in)
    }
}
```

- If the tool *does* have a task's exploration store → it runs normally.
- If not → it returns a friendly error *"needs a task context"* instead of crashing.

This means the *same* tool name can be used across roles and servers safely. A mis-bound tool becomes a soft error, not a panic.

---

## Concept 4: The `ownerNode` — who "owns" what a run writes

Here's a subtle detail worth pausing on. When a Worker writes a fact about `shop.example.com`, **which exploration node is that fact's parent in the graph?**

The answer is `ownerNode`. Each role sets it to something appropriate:

| Role | `ownerNode` | Why |
| --- | --- | --- |
| Worker | Its **claimed intent** (`intent.ID`) | Facts flow *from the intent that produced them* → `yields` edge |
| Planner | The **root fact** (task's origin) | Planner-emitted assets/concepts are anchored to the task start |
| MainAgent / Goals | The **root fact** (or unset) | Human-added things live at the top level |

When a Worker calls `insert_assets` and registers a new service, the code does:

```go
// anchorOwner records a lineage edge from this run's owner to the new asset.
func (t *ToolSet) anchorOwner(assetID int64) {
    if t.ts != nil && t.ownerNode > 0 && assetID > 0 {
        _ = t.ts.Anchor(t.ownerNode, assetID)
    }
}
```

That single call is what makes the fact *traceable*. Later, when you see a finding, you can walk the graph back to the intent that produced it, and back to the goal, and equal to the *human's original request*. That's the **lineage** we saw in [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md) — it exists because every write knows who its `ownerNode` is.

---

## Let's solve Alice's case, end to end

**Task:** *"Find vulnerabilities in `example.com`."*

**Step 1 — Goals runs (once).**

The `Goals` role is given `set_goals` and `set_constraints` tools. It splits the request into:

- Goal 1: *"Identify SQL injection vulnerabilities on example.com."*
- Goal 2: *"Identify XSS vulnerabilities on example.com."*
- Constraint (allow): *"Only test assets under `example.com`."*

Both goals land as `kind=goal` nodes in the exploration graph.

**Step 2 — The engine starts 1 Planner + 3 Workers.**

Each worker gets its own `ToolSet` (with `WorkerTools()`), and the Planner gets a `ToolSet` with `PlannerTools()`. Their `taskID` is `42`; the worker's `ownerNode` will be set *when it claims an intent*.

**Step 3 — Planner wakes, reads `graph_overview`.**

The overview shows: two goals, one asset (`example.com`), zero intents. The Planner thinks "nothing to work on yet, the goal isn't met" and emits:

- Intent #1: *"Enumerate subdomains of example.com"* (asset_ids: `[asset#1]`)

**Step 4 — Worker #1 claims Intent #1.**

`claimNext` calls `ClaimIntent(1, "work#1")` — an atomic `UPDATE ... WHERE state='open'`. Now Intent #1 is `running` and owned by Worker #1. Worker #1's `ToolSet.ownerNode` is set to `1` (the intent's id).

Worker #1 runs a Bash scan, finds `www.example.com` and `shop.example.com`, and calls:

- `insert_assets([{type: "subdomain", domain: "www.example.com"}])`
- `insert_assets([{type: "subdomain", domain: "shop.example.com"}])`
- `record_fact(summary: "Found 2 subdomains", intent_id: 1, asset_ids: [new assets])`

Because `ownerNode = 1`, each new asset gets anchored to Intent #1 (*"this asset came from that intent"*). The fact gets a `yields` edge from Intent #1.

**Step 5 — Worker #1 done → Planner wakes.**

The Worker sets Intent #1's state to `done` and calls `NotifyDone(1)`. The Planner wakes up (debounced ~800ms), reads the new facts, and immediately sees the new assets and the newly discovered subdomains. It emits:

- Intent #2: *"Test `shop.example.com/login` for SQLi"* (asset_ids: `[shop.example.com]`)
- Intent #3: *"Check `/robots.txt` on `www.example.com`"*

**Step 6 — Workers #2 and #3 claim and execute.**

Same flow. Worker #2 runs the SQLi test, discovers that `' OR 1=1 --` works, and calls `report_finding` (an intent-time-finding tool, which the Worker has, and which is anchored to the intent). Worker #3 checks `/robots.txt` and calls `record_fact`.

**Step 7 — Worker #2's finding → Planner wakes mid-flight.**

`report_finding` calls `notifyFinding(2, "SQL injection in /login")`. The Planner wakes, sees the finding, and now knows the SQLi goal is met. It calls `prove_goal(goal_id=1, evidence_id=finding_id, reason="confirmed"). That goal becomes `met`.

**Step 8 — Alice chats with MainAgent.**

Alice types *"great — focus on admin endpoints next."* The MainAgent's `Chat` runs, uses `graph_overview` to see the current state, then calls `add_hint("Focus on admin endpoints on shop.example.com")`. That writes a hint node and nudges the Planner (which will see the hint next round).

**Step 9 — Clean ending.**

The Planner keeps emitting intents until both goals are `met`, at which point `t.GoalMet = true` and the engine's next round sees it. The task status becomes `done`. All workers idle. The graphs are complete.

**Step 10 — Bob (retest, from Chapter 3).**

Bob creates task #77 with source inheritance from #42. His Planner sees Alice's findings as **read-only inherited context**. His Workers get the same `WorkerTools()`, but since inherited nodes are read-only (see [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md)), they can only write to Bob's *own* exploration. The role boundary holds.

---

## Under the hood

Let's trace one Worker run more carefully.

```mermaid
sequenceDiagram
    participant E as Engine
    participant W as Worker
    participant TS as ToolSet
    participant G as Graph

    E->>W: Execute(intent={id:7, "test login"})
    W->>W: build ToolSet(ts, as, ownerNode=7)
    W->>W: tool list = WorkerTools() + default + Bash
    W->>G: read graph (for context)
    loop agent turns
        W->>TS: call e.g. record_fact(...)
        TS->>G: AddNode(fact) + Link(7, yields, fact)
        G-->>TS: node_id=105
    end
    W-->>E: return (reason, writes={Facts:1, Assets:2, Findings:1})
```

Five participants, minimal flow. The key handshake is at the top:

- **Engine grants a task to a Worker** (a specific intent node).
- **Worker builds a `ToolSet`** — bound to this exploration, this asset store, this intent as `ownerNode`.
- **Worker calls tools** → tools write to the graph.
- **Worker returns** the terminal reason + a breakdown of what it wrote.

Now let's see the actual construction of a Worker's agent session:

```go
// Simplified: worker's tool list — wires asset store, task, coverage, callbacks.
tsx := NewToolSet(ts, name)                // exploration store + name ("work#1")
tsx.SetTaskID(taskID)                      // task #42
tsx.SetAssetStore(as, as.Companies())      // asset + company stores
tsx.SetOwnerNode(intent.ID)                // facts attach to this intent
tsx.SetNotifyFinding(notifyFinding)        // wake planner mid-flight on finding

base := append(tsx.WorkerTools(), extra...) // role-specific tools
base = append(base, defaultToolsExcept(...) ) // SDK defaults (Bash, Read, etc.)
```

Three layers of tools:

1. **Worker's graph tools** — from `WorkerTools()`.
2. **Extra host tools** — e.g. traffic query, OASt scanner (pluggable).
3. **SDK defaults** — Bash, Read, Write, Edit, etc. (minus a few we exclude).

The `ToolSet` wires the callbacks that let a tool *reach out* when something happens:
- `SetOwnerNode` — anchors writes to this intent.
- `SetNotifyFinding` — report_finding nudges the Planner immediately.

Then the Worker's system prompt gets a few more things appended:

```go
// The intent is the worker's ONLY job — lock it into the system prompt.
sysBody := workerSystem(w.proxyAddr, w.proxyCACert, w.workDir, runDir)
sysBody += renderIntentTask(intent)                    // "your ONE job is: ..."
sysBody += "\n\n本意图 asset_ids 对应的目标资产：\n" + targetAssetsJSON
```

That's the key design decision: **the intent is baked into the system prompt**, not the first user message. Because the system prompt is rebuilt on every turn, the intent is **always** in context — it can't get compacted away in a long run.

### The Planner's scratchpad — a small bonus

One thing worth knowing about the Planner: it keeps a **`TodoStore` per task** (`todos map[int64]*actool.TodoStore`). Planner runs are fresh sessions every time — no memory of what it decided last round. But the *todo list* survives across wake-ups.

```go
// One persistent planning scratchpad per task, reused across rounds.
func (p *Planner) todoFor(expID int64) *actool.TodoStore {
    p.todoMu.Lock()
    defer p.todoMu.Unlock()
    s := p.todos[expID]
    if s == nil {
        s = actool.NewTodoStore()
        p.todos[expID] = s
    }
    return s
}
```

Why? Because serial exploit chains are common in pentesting: *"get a session → use it to fetch admin config → use leaked creds to reach RCE."* Each step depends on the previous. If the Planner recomputed the whole chain every round, parallel workers would each claim different steps and collide.

The `TodoStore` lets the Planner **write down the chain once** (*"step 3: use leaked creds"*), and across rounds only *dispatch the next executable step*. That's the "跨唤醒共享的规划待办" — the *cross-wake-up planning todo*.

---

## Wrapping up

Let's recap what we've learned:

- ARTEX has **four agent roles**, each with a narrow job:
  - **🎯 Goals** decomposes the request into checkable goals + operation constraints (runs once, at task creation).
  - **🧭 Planner** reads the graph and writes intents (runs repeatedly on graph changes).
  - **🔨 Workers** claim one intent each and execute it with real tools (a pool of ~3 per task).
  - **🧑‍💼 MainAgent** talks to the human and steers — hints, goals, intents, steering.
- A **ToolSet** is the shared toolbox that hands each role **a different set of tools**. The tool list *is* the role's job description — Workers can't `add_intent`, Planners can't `record_fact`, etc.
- The tool boundary is enforced **structurally** — a Worker literally *cannot* call a tool its drawer doesn't contain. This prevents role drift far better than prompt instructions alone.
- Every write is anchored to the role's **`ownerNode`** — for a Worker, the claimed intent — so every fact traces back to the intent that produced it, and every intent traces back to a fact that motivated it.
- The **Planner keeps a small persistent todo** (`TodoStore`) across wake-ups, so a serial exploit chain can be planned once and dispatched step-by-step over multiple rounds.

That's how the four roles and the shared toolbox turn "knowledge in two graphs" into "a team of specialists actually finding bugs together."

In the next chapter, we'll look at the **LLM connection itself** — how each agent's calls go to a real model, how multiple providers are configured, and what happens when one provider fails over to another.

➡️ **[Chapter 5: LLM Provider, Routing, and Failover](05_llm_provider_routing_and_failover.md)**

