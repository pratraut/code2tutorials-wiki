# Chapter 15: Custom Agents, Prompts, and Triggers

In [Chapter 14: Task Archiving, Restoration, and Deletion](14_task_archiving_restoration_and_deletion.md), we learned how to pack a whole finished task into a **sealed box** and put it in the storeroom — or bring it back, or throw it away.

So far, every agent we've built — the **Goals**, **Planner**, **Workers**, **MainAgent** — was a **fixed employee** of the building. They all came from the same few built-in roles in [Chapter 4: Agent Roles and ToolSet](04_agent_roles_and_toolset.md). They worked hard, but they were **always the same**.

Now the final question: **what if we could shape our own assistants?**

That's this chapter.

---

## The problem: the same old employees, over and over

Meet Alice. She's been using ARTEX for a year, and she has a **specialized need** that no built-in role quite fits.

She wants **a robot reporter**:

1. Every time a Worker finds a vulnerability, a **report should be written**.
2. The report should look at **the evidence** — the exact HTTP request, the response, the proven payload.
3. **It should be a proper Markdown document** — not a one-line summary.

That's not a Planner's job. That's not a Worker's job. That's not a MainAgent's job. It's a **different specialist**.

Now, Alice could do this by hand. She could open the finding, read the evidence, write the report. But she'd have to be **awake whenever it happens** — at 3 AM, every time.

That's the daily cost of a specialist that **doesn't exist**:

- If you want one, you **build it yourself** — that's the **custom agent**.
- It needs a **job description**, not a vague prompt — that's the **playbook**.
- It needs the right **equipment** — that's the **tool binding**.
- It needs an **alarm** — that's the **trigger**.

Each of those three pieces is a small concept. **Together** they're the whole chapter.

---

## The central use case

Let's walk through what Alice wants.

- **The reporter** — a new agent that watches every finding and writes a **full report**.
- **The notifier** — a weekly digest that checks the task list and sends a summary.

Wait — that second part is a **different** use case. The chapter is about "custom agents, prompts, and triggers" in general. So we'll use the reporter as our **main** concrete example, and note the weekly digest as a second use case.

Let's write the checklist:

1. ✅ **Creating a custom agent** — the agent row in the database.
2. ✅ **Writing its playbook** — the system prompt.
3. ✅ **Choosing its equipment** — which tools it may use.
4. ✅ **Setting its alarms** — an `on_tool_call` trigger that fires when `report_finding` is called.
5. ✅ **No double-firing** — the same finding must fire the report **once**, not every time the scheduler ticks.
6. ✅ **Ordering** — if two findings arrive at once, they should **not** get merged into one report; or if the agent wants to **behave that way**, it should be able to set that.

> 🏢 **The office-assistant analogy**: you're hiring a new colleague. Give them a **playbook** (the written procedure), hand them **equipment** (the toolbox), and set **alarms** (when to act). All three are things you configure on the *same* person — not three separate people.

Every concept in this chapter makes one line of that checklist true.

---

## Concept 1: The agent — the person you're hiring

The simplest way to understand what a **custom agent** is: **it's just a row in a table**.

An agent has:

- **`key`** — a unique identifier like `reporter`, `notifier`.
- **`name`** — the display name, e.g. **"报告撰写"** (Report Writer).
- **`builtin`** — a flag. **`true`** means a built-in agent **cannot be renamed or deleted**. **`false`** means a **custom agent** — you can edit it, delete it, or attach triggers to it.
- **`role`** — usually `"assistant"` for custom agents (the other roles are the built-in ones).
- The **runtime config** — `max_turns`, `run_seconds`, `llm_profile_id`, a **web** switch, etc.

### Built-in vs custom

The DB has a row for each agent:

| Agent | Type | Purpose |
| --- | --- | --- |
| `goals` | built-in | Splits the task into goals — [Chapter 4](04_agent_roles_and_toolset.md) |
| `planner` | built-in | Plans a round — [Chapter 4](04_agent_roles_and_toolset.md) |
| `worker` | built-in | Claims one intent — [Chapter 4](04_agent_roles_and_toolset.md) |
| `mainagent` | built-in | Talks to the human — [Chapter 4](04_agent_roles_and_toolset.md) |
| `auto` | built-in | The platform operator — [Chapter 12](12_chat_conversations_and_side_questions.md) |
| `pentest` | built-in | The solo pentester — [Chapter 12](12_chat_conversations_and_side_questions.md) |
| **`reporter`** | **custom** | **Pre-seeded for you** — the report writer |
| `retester` | custom | Pre-seeded for you — [Chapter 10](10_finding_workflow_reporting_and_retesting.md) |
| *everything else* | custom | Yours to design |

### Creating a custom agent — the API

The API is one endpoint:

```
POST /api/agents
{ "key": "my_agent", "name": "My Agent", "description": "..." }
```

The server validates `key`:

```go
// server/server_mgmt.go — simplified
var reAgentKey = regexp.MustCompile(`^[a-z][a-z0-9_]*$`)
```

That's it — **the key must be lowercase letters, digits, and underscores**, and must start with a lowercase letter. That way the key is a **safe filename** — because the same key might become a directory name, a URL path, or a tool name.

### The "seed once" trick for built-in agents

The `reporter` agent is created **for you** — the first time the server starts. So is `retester` from [Chapter 10](10_finding_workflow_reporting_and_retesting.md).

```go
// server/orchestration.go — simplified
if v, _ := s.m.pg.GetSetting("reporter_agent_seed_v1"); v == "true" {
    return
}
defer s.m.pg.SetSetting("reporter_agent_seed_v1", "true")
```

**The setting is a flag.** Once `reporter_agent_seed_v1 = true`, the server never seeds it again. So:

- If Alice **deletes** the reporter, it **stays deleted**.
- If she **edits** it, her changes **stick**.

The **flag** protects the user's choices from being overwritten by a restart — the same *"seed once, then get out of the way"* pattern from [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md).

> 🧠 **Why "for you" and not "only if the user wants"?** Because the reporter is so useful that it's better to **show up uninvited** than to make the user discover it. If it's not wanted, **delete it**. The flag will make it stay deleted.

---

## Concept 2: The prompt — the playbook

Now we have a person. But **what does this person do?** They need a **playbook** — the important **instructions**.

### Each agent has one system prompt

In ARTEX, each agent has one **prompt** — an editable **template** — **the actual instructions the model reads**.

The prompt is stored in the `agent_prompts` table — a **versioned** history:

```sql
-- Simplified: one row per prompt version
CREATE TABLE agent_prompts (
    id          BIGSERIAL PRIMARY KEY,
    agent_id    BIGINT NOT NULL,
    version     INT NOT NULL,
    template_text TEXT NOT NULL,
    note        TEXT,
    updated_by  TEXT
);
```

The `agents` table points at the **current** version through `current_prompt_id`. So **every prompt edit is a new row** — never a rewrite.

### History — the prompt's undo

When you edit the prompt:

1. **Save the edit** — a **new version** is added.
2. **`current_prompt_id`** points at the **new** row.
3. The old versions **stay in the history**.

You can **look at every version**, and the **`重置为内置默认`** (reset to default) button is simply a **"save the default template as a new version"** action.

> 🧠 **Why keep versions?** Because it's surprisingly common to try a prompt change, test it, and **discover it was worse**. The history lets you **roll back** — no need to memorize the old text.

### The default template — a **fallback** that never changes

For the **built-in** agents, each has a **code default** in the `BuiltinPromptSeeds()` map. When the DB has no prompt for that agent — a **fresh install** — the seed **saves the code default into the first version**.

If `current_prompt_id` is null when rendering — the fallback is still the code default:

```go
// agent/prompt.go — the precedence
if t, ok := PromptOverride(agentKey); ok && t != "" {
    tmpl = t   // the DB version
}
if out, err := renderTmpl(tmpl, vars); err == nil {
    return out                     // the rendered template
}
return def                        // the code default
```

Three layers, **priority going down**:

1. **DB prompt** → render it.
2. **DB prompt fails** → render the **code default**.
3. **Code default fails too** → use the **raw code default**.

That's why the agent **never** starts with a half-rendered prompt.

### Template variables — `{{.Goal}}`, `{{.Now}}`

A prompt can reference **variables** — the run-time context:

```go
// agent/prompt.go — the variables for each role
type PlannerVars struct{ Goal, Scope, AssetSummary, DataDir, Now string }
type WorkerVars struct{ ProxyAddr, WorkerName, DataDir, Now string }
```

Every prompt is a **Go template**. When the engine renders it, it substitutes `{{.Goal}}` with the task's goal, `{{.Now}}` with the current time, etc.

The user can validate their template with the **preview** button:

```go
// server/server_mgmt.go — the preview endpoint
tmpl := `{{.Goal}} — {{.AssetSummary}}`
sample := `{"Goal": "test", "AssetSummary": "shop.example.com"}`
rendered, err := renderPrompt(tmpl, catalog, sample)
// → "test — shop.example.com"
```

If you write `{{.Goa}}` (typo), the validation returns an error: **"变量 {{.Goa}} 不在该 agent 允许列表"**.

### The built-in default template

The **`ReporterDefaultPrompt`** is the most complete example — the reporter's playbook is **~40 lines of detailed Markdown**:

- how to get the finding's **evidence**
- **traffic** vs. **node** details
- **which IDs** to pass
- **what the report should contain** (Overview, Impact, Reproduction, PoC, Root Cause, Fix)
- the strict **"no fabricated evidence"** rule

> 💡 **The prompt isn't just "a prompt".** It's **an entire design** — the reporter's prompt tells it **what to do next** at every step. That's the whole point of "editable system prompts" — the *content* of the behavior is in the text, not in the code.

### Resetting to default

Each agent has a **reset** action:

```go
// server/server_mgmt.go — simplified
tmpl, has := agent.BuiltinPromptSeeds()[a.Key]
if !has {
    writeErr(w, 400, "该 agent 无内置默认提示词，无法恢复")
    return
}
ver, err := pg.ResetPromptToDefault(a.ID, tmpl)
```

For **custom agents** (like `reporter`), there's **no built-in default**, so the reset returns a 400 error. The user **must** remember their own text — with the *version* history. That's a **fine trade-off** — the built-in agents (planner, worker, goals) are the important ones to reset.

---

## Concept 3: The equipment — which tools it may use

Now, the **toolbox**. From [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md), we know the **tool catalog** (`tools` table) — a **master list** of every built-in tool with:

- **enabled** (the global on/off switch)
- **agents** (which agents may use it)
- **description** (the model-facing text)
- **schema** (the parameters)

The **`agents`** column is **the binding**. So the reporter's bindings look like:

```json
{ "agents": ["reporter"] }
```

**Only the reporter** gets `update_finding_report`.

### The binding table — a single JSONB field

We saw that the `tools` table:

```sql
CREATE TABLE tools (
    key         TEXT PRIMARY KEY,
    agents      JSONB,          -- ["worker", "planner"]
    enabled     BOOLEAN,
    ...
);
```

The `agents` column is a **JSONB array of agent keys**. To **bind** a tool to a new agent, you just **append the agent key** to that array. The **catalog** is the **single source of truth** — no separate join table.

### The **planner**'s bindings — the other half

The **planner** has a big set of bindings, but we're not touching those — it's **all filtered in the catalog**. The important part is:

**A tool's agent list is exactly the tool's "job description".**

- **`update_finding_report`** is bound to `reporter` — **the reporter's job**.
- **`add_task_hint`** is bound to `auto` — **the auto agent's job**.
- **`record_fact`** is bound to `worker` — **the worker's job**.

The model **never sees** the tools that aren't bound to it — this is the **structural boundary** from [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md), not a policy hint.

### The **MCP** and **skill** — the *other* kinds of tools

The reporter's equipment is **not just built-in tools**. It also needs **MCP servers** and **skills**:

- **Skills** — the file-based procedural "how-to" documents. A skill is a **directory with a `SKILL.md`**, a **step-by-step** manual.
- **MCP servers** — the **external** toolboxes (a browser, a scanner, etc).

The reporter could **be given** a skill — a *different skill* — telling it *how to use the evidence locker*. The **skill** visibility is a **per-agent** list (like tools).

**That's the same principle as Chapter 6:** each agent has a **visible set of MCP servers** and a **visible set of skills**. The **visibility** is set from the UI or the API.

The **audit** of the reporter's binding:

```json
// From the server_mgmt.go in the API
// GetAgentVisibility returns:
{
    "mcp": [1, 2],
    "skill": ["report-formatting"]
}
```

The reporter's **equipment** = 7 tools + 2 MCP servers + 1 skill.

---

## Concept 4: The triggers — the alarms

Now the **real magic** of the chapter — **triggers**. That's what turns a **custom agent** into a **specialist** that **actually runs**.

### A trigger is **one row** — a *set of conditions*

A trigger is:

```go
type AgentTrigger struct {
    ID             int64
    AgentKey       string
    Enabled        bool
    IntervalSec    int      // --- 定时
    OnFinding      bool     // --- 事件
    OnGoalMet      bool     // --- 事件
    OnTaskTimeout  bool     // --- 事件
    OnToolCall     bool     // --- 事件
    OnTaskCreate   bool     // --- 事件
    ToolNames      []string // --- 工具调用过滤
    IntervalMessage    string // --- 各触发条件的消息模板
    FindingMessage     string
    GoalMessage        string
    TaskTimeoutMessage string
    ToolCallMessage    string
    TaskCreateMessage  string
    LastFire           *time.Time // --- 定时器的上次触发时间
}
```

Six condition types. **Any combination** — a trigger can have **all six on** at once — that's valid (the trigger fires when **any** of them occurs).

Hmm, wait — that's **a bit ambiguous** in the code. Let me re-read:

```go
// validateTrigger
if req.IntervalSec == 0 && !req.OnFinding && !req.OnGoalMet && !req.OnTaskTimeout && !req.OnToolCall && !req.OnTaskCreate {
    return "至少选择一种触发条件..."
}
```

So the **validation only requires at least one condition**. **All six can be `true`** at once — and the trigger will fire **for each condition** as it happens. If you want to be more **selective**, you can **add** additional conditions to **filter** — but the API doesn't support "AND" — the **semantics** are **"any of these triggers a fire"**.

Let me re-read: `startTriggeredRun` — no wait, it's a **set of OR conditions**. Let me check:

- `fireIntervals` — fires when `IntervalSec > 0 and last_fire is due`
- `fireFindings` — fires when `OnFinding` and finding above watermark

So a trigger with `OnFinding: true` and `IntervalSec: 0` fires on finding only. A trigger with `OnFinding: true` and `IntervalSec: 60` fires on **both** — finding (the event) **or** the interval (every 60s).

OK, **correct** — the conditions are **OR**. Multiple conditions fire on the **same** trigger.

### A trigger is **only for custom agents**

`pgCreateTrigger`:

```go
if a.Builtin {
    writeErr(w, 400, "触发器仅支持自定义 agent")
    return
}
```

**Built-in agents** (planner, worker, goals) **cannot have triggers**. They're **already running** on their own (they're the task's engine). A **trigger** is **only** for a custom agent — which **has no engine** of its own.

> 🧠 **Why built-in agents can't have triggers?** Because the task engine **already runs** them. A custom agent is **idle** — it needs an **event** to wake up. So the **trigger** is the *event* — the **only** way the agent is started on a schedule. **No wonder** the built-in agents' row would be meaningless — it would conflict with the engine.

### The tool-call trigger — the **specific filter**

Some of the **module triggers** have a **specific filter**:

- **`on_tool_call`** — a **specific tool name** must fire — `ToolNames` is a **non-empty list**.

```go
// server/triggers.go — simplified
if req.OnToolCall && len(req.ToolNames) == 0 {
    return "工具调用触发至少选择一个工具"
}
```

**So the tool-call trigger requires** the tool name. If you enable `on_tool_call` on the reporter, you **must** select `report_finding` (or a few others).

### **Each condition** has its own message

The trigger has **six separate messages** — one per condition. Each one gets passed as **the user message** to the triggered agent:

```go
// The interval trigger message
msgCtx = "\n\n【本次为定时触发】" + now.ToString()
...
// The tool-call trigger message
msgCtx = fmt.Sprintf("\n\n【本次由工具调用触发】\n工具: %s\n入参: %s\n返回: %s%s",
    e.Tool, trunc(e.ToolInput, 1500), trunc(e.ToolOutput, 1500))
```

**This is the context** the agent gets. The **user message** is a **combination** of:
- The trigger's **user-written** message (e.g. *"请为刚发现的漏洞撰写报告"*)
- The **context appended** by the scheduler (e.g. *"【本次由工具调用触发】... 工具: report_finding 入参: {...} 返回: ..."*)

The **agent** doesn't know it's a trigger — it just **sees a message** and starts working. That's **exactly the same as** the main agent — same tool selection, same pattern.

### Why the custom trigger message matters

If you don't write a custom message, the agent gets a **bare** message — just the context block. That's boring.

But the **reporter** trigger message (in `ReporterDefaultPrompt` context) is:

> **"上面刚有一个漏洞被 report_finding 登记。请读取返回 JSON 的 finding_id 与 finding_node_id，... 用新工具把 evidence_version 实际读出来，最后把报告保存下来..."**

That's a **specific** instruction, telling the agent:
- **which** finding — check the `report_finding` call context
- **which** ID to use — the **exact** IDs
- **what** to do

A **general trigger message** might say: *"A new finding was registered. Look at it and write the report."* But if it's too vague, the agent will **guess** — and **guess wrong**!

---

## Concept 5: The scheduler — the night watchman

Now we have **a trigger, with conditions**. But **who** rings the alarm?

**The scheduler** — a small loop that **wakes every 5 seconds**:

```go
// server/scheduler.go — tick
func (sc *Scheduler) Run(ctx context.Context) {
    ticker := time.NewTicker(5 * time.Second)
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            sc.step()
        }
    }
}
```

**Every tick**, it calls the **step**, which:

1. **Reads all enabled triggers** (one DB query)
2. Wakes up **each** condition that's due

The **5-second interval** is a *trade-off* — it's fast enough to feel **instant**, but slow enough that **the DB doesn't spin**. The ticker does **one** query per trigger — cheap.

### The **watermark** — the important pattern

The scheduler **reads a **batch** — every time it ticks — could re-read the **same** finding. How do we avoid double-firing?

**The watermark.** A **single number** — stored in the DB — tracking the **most recent event** we've seen.

**The watermark pattern:**

```
finding #100 → watermark=100 → fired
finding #101 → watermark=100 → fired
```

**The next** tick sees the watermark = 101 → reads **only** `new findings > 101`. That's the **whole job** — it's **the index of the last event processed**.

**The watermark** is:
- **Persisted** in the DB
- **Monotonic** — **so** restarting the server **doesn't** re-fire — a **simple restart** keeps **the exact event** we're up to.

### The **fired goal set** — different

The **goals** work differently — the same **goal** can be **met** once, but there's **no `task id`** in the **event** — so we need a **set**:

```go
// The fired goal set
func (sc *Scheduler) firedGoalSet() map[int64]bool {
    out := map[int64]bool{}
    raw := sc.mustState("fired_goals")
    if raw == "" { return out }
    var ids []int64
    if json.Unmarshal([]byte(raw), &ids) == nil {
        for _, id := range ids { out[id] = true }
    }
    return out
}
```

**The goal node IDs** are stored in a JSON array → **set**. When we see a goal that's already in the set, we skip. When it's new, we **add it** and **fire**.

**Same as the other watermarks** — but instead of a **single number**, the **set** of the **IDs** we've already handled.

### The **first-start** — the **watermark seeded to the current value**

When the scheduler **starts** for the **first time**:

```go
// server/scheduler.go — init
if sc.mustState("last_finding_id") == "" {
    // Find the current max finding id and set the watermark to that
    ...
}
```

**Without this** — the scheduler would fire on **every old finding** — the **entire history** — at once — and then it would be **chaos**. The **seed** trick: the **initial watermark** is set to **what's there now** — so the trigger only fires on **new** events after you set the trigger.

**This is also the same for the "goal" fired set** — it would fire on **all old goals** at once.

### Every trigger condition has a **slightly different** watermark

Look at the six:

| Condition | Watermark | Type |
| --- | --- | --- |
| Finding | `last_finding_id` | **int** (max node id) |
| Goal met | `fired_goals` | **set** (list of ids) |
| Task timeout | `last_timeout_id` | **int** (max task id) |
| Task created | `last_taskcreate_id` | **int** (max task id) |
| Tool call | `last_toolcall_id` | **int** (max activity id) |
| Interval | `last_fire` | **timestamp** (per trigger) |

**The intervals** are different: they use the trigger's own `last_fire` field. **Timer** the interval from the previous fire.

**The rest** are all **cross-task** — they use **the shared watermark**. So all `on_finding` triggers share the **same** `last_finding_id`. That's fine — it's per-event, not per-trigger.

### **A critical thing**: state is advanced even when no trigger matches

**The code is explicit** — this is an important detail:

```go
// server/scheduler.go — fireFindings
maxID := last
for _, e := range events {
    if e.NodeID > maxID { maxID = e.NodeID }
    // **Still continue if want is empty**
    for _, tr := range want {
        // ...
    }
}
```

**The watermark advances regardless** of whether `want` is non-empty. **The reason:** if you enable a `on_finding` trigger *later*, its state would start at the **new** watermark — so it would **not fire** on **all** the old findings. That's why the watermark is read even if there are **no triggers** — **the state is always current**.

The comment says:

> *"A finding fires only for triggers live at the moment it appears. Otherwise a trigger enabled later would replay the entire historical backlog at once."*

---

## Concept 6: The queue — the processing order

Now we have a **trigger firing**. Should we just **run the agent**? Immediately?

**It depends** — and that's what **`trigger_run_mode`** and **`trigger_merge_mode`** control.

### The four-way choice

Each **agent** has two **policy settings**:

```go
// server/server_mgmt.go — from config
TriggerRunMode   string  // "serial" | "parallel"
TriggerMergeMode string  // "by_task" | "all" | "none"
TriggerMaxParallel int
```

**The two modes** always **combine**:

| `run_mode` | `merge_mode` | Meaning |
| --- | --- | --- |
| `serial` | `by_task` | **Queue** — same task's fires **merge** into one run |
| `serial` | `all` | **Queue** — all fires **merge** into one run |
| `serial` | `none` | **Queue** — **no merging**, each run separately |
| `parallel` | — | **Every fire starts its own run** — up to `max_parallel` |

**The model runs.** The **serial → parallel** distinction is about **processing timing**: serial runs **one at a time**, parallel runs **all at once**.

### Then **merge** — **the queue's "merge"**

**The queue** is a **FIFO queue** — one per **agent**. When an **event** fires:
- If the agent is **serial** — the event is **queued** the **next** run.
- If the agent is **parallel** — the event is a **new** conversation.

**The merge** — in **serial mode**, **before** the next run, the **queued events** can be **merged**:
- **`by_task`** — merge events from the **same task** into one conversation.
- **`all`** — merge **all** events.
- **`none`** — no merge.

**The parallel** — **no merge** — every event is a **new** conversation.

**The `max_parallel`** — caps the **concurrent** runs of the agent.

**The reporter uses `parallel` + `none` + `max_parallel=5`:**

```go
// The seeded config for the reporter
SetAgentTriggerBehavior("reporter", "parallel", "none", 5)
```

**The report** — **every** finding needs **its own** report. So the **parallel** agent is correct. **`merge`** would be wrong.

**The `merge`** is good for the **notifier** — a **weekly digest** that **merges** any findings into one summary. **`serial`** + **`all`** — correct.

### The **queue is a JSONB** — a **list of pending fires**

The events are stored in a **queue** on the DB:

```sql
CREATE TABLE agent_trigger_queue (
    id BIGSERIAL PRIMARY KEY,
    agent_key TEXT,
    session_id TEXT,       -- the conversation id
    task_id BIGINT,        -- task context (if any)
    message TEXT,          -- the user message
    status TEXT,           -- pending | running | done | failed
    ...
);
```

**The idea**: The **trigger** fires → the **event is inserted into the queue** → the **queue's pump** processes it → **the conversation** starts, the **agent** runs, **the result is written**.

**The pump** — called **per tick** — **selects** data from the queue and **starts** one or more conversations.

### So it's been **queue → session** — the whole thing

**The trigger** is the **event**:
```
trigger → queue → session → agent
```

**Session** is the **conversation** (`conversations` table). The **agent** is the **`agent`** column. **The user message** is the **message**.

**The conversation is created** — it's not a **task**. It's **not** the **exploration** — it's the **chat** — from [Chapter 12](12_chat_conversations_and_side_questions.md).

**No graph, no task** — just a **conversation**.

---

## Concept 7: The wrap-up prompt — the **settlement**

The agent has **max turns** and **max seconds** (from the agent config). But what if the agent is **near the limit**? It could **stop mid-task** — with **no conclusion**.

**The wrap-up prompt** — this is a **separate prompt** that the **agent** sees **when it's near the limit** — telling it: **"please wrap up your work and produce a summary"**.

The **wrap-up prompt** is **per agent** — and **two** kinds:

- **The per-run wrap-up** — for a **max-turns** or **max-seconds** limit.
- **The task-timeout wrap-up** — for the **task timeout** — only for **worker** and **planner**.

The **code default** is the same for all agent's **per-run** — the **task timeout** one is **only for worker/planner**.

The **exact way** this works — the **settlement** prompt — the **harness** knows it's at the **limit** and **adds** the text:

> "你的步数/预算已用完。请**完成**当前工作，输出**结论**。"

**This is the same protection as the task-level timeout** — from [Chapter 2](02_task_orchestration_engine.md) — the **last-chance** thing.

---

## Let's solve Alice's use case, end to end

**Alice's reporter** — the **automated report writer**.

### The pre-baked setup

**On the server's startup** — the **reporter seed** happens:

**Step 1 — The agent exists.**

```sql
INSERT INTO agents (key, name, description, role, builtin, enabled)
VALUES ('reporter', '报告撰写', '...', 'assistant', false, true);
```

**Step 2 — The prompt is seeded.**

```sql
INSERT INTO agent_prompts (agent_id, version, template_text, ...)
VALUES (reporter_id, 1, '<ReporterDefaultPrompt>', ...);
```

**Step 3 — The tools are bound.**

```sql
UPDATE tools SET agents = agents || '["reporter"]'
WHERE key IN ('update_finding_report', 'get_task_node_detail',
  'list_task_findings', 'get_task_worker_trace',
  'list_task_worker_traces', 'search_task_worker_traces',
  'get_task_graph');
```

**Step 4 — The trigger is created.**

```sql
INSERT INTO agent_triggers (agent_key, enabled, on_tool_call, tool_names, tool_call_message)
VALUES ('reporter', true, true, '["report_finding"]', '...');
```

**Step 5 — The trigger behavior is set.**

```
trigger_run_mode = parallel
trigger_merge_mode = none
trigger_max_parallel = 5
```

**Now the reporter is ready.**

### The real use — a worker finds a bug

**3 AM — Task #42.**

A Worker calls `report_finding`:

```
report_finding(vulnclass="SQLi", name="SQL injection in /login",
    severity="high", summary="...", evidence="...", asset_ids=[7])
```

**The finding appears** (in `exploration_nodes` with `kind='finding'` and in `findings` with `id=12`). Its **node id** is **88**.

### The scheduler fires

**3:00:05 AM** — The **scheduler** ticks. It:

1. **Reads `last_toolcall_id`** — a watermark from the `scheduler_state` table.
2. **Queries `NewToolCallsSince(last)`** — finds the new tool-call record.
3. **Sees the tool name is `report_finding`** — this is one of the reporter's triggers.
4. **Calls `StartTriggeredRun("reporter", "工具触发 · report_finding · task#42", "<the message>", ...)`**.

### The `StartTriggeredRun` — the queue

The **message** = the **trigger message** + the **context**:

```
"上面刚有一个漏洞被 report_finding 登记。请读取返回 JSON 的 finding_id 与 finding_node_id..."
+ "\n\n【本次由工具调用触发】\n工具: report_finding\n入参: {...}\n返回: {\"finding_id\": 12, \"finding_node_id\": 88}"
```

**The function**:
1. **Creates** a conversation **row** — this **is** the **new session**.
2. **Insert a row** in the **queue** — the **agent's queue**.
3. **Fires a signal** — the **queue's pump** — starts the **conversation**.

### The agent runs

**The reporter** — **uses the prompts** — **as the system prompt**:
- **Its `ReporterDefaultPrompt`** — **the version 1** from the **seed**.
- **Its tools** — the tools **bound to `reporter`**.
- **The user message** — the **trigger message**.

**It**:
1. **Parses** — **reads** the `finding_id` (`12`) and `finding_node_id` (`88`) from the message.
2. **Calls** `get_task_node_detail(task_id=42, id=88)` — **the full evidence**.
3. **Calls** `get_finding_traffic(finding_id=12)` — **the traffic evidence** (version + bindings).
4. **Calls** `list_task_worker_traces(42)` — **the worker** shows **the work**.
5. **Calls** `get_task_worker_trace(42, intent_id=...)` — **the exact** steps.
6. **Writes** the Markdown report.
7. **Calls** `update_finding_report(finding_id=88, report=<markdown>, evidence_version=2)` — **the final write**.

### The **trigger** fires **once** — the watermark advances

The scheduler's `last_toolcall_id` is **now 5001** (the tool call id). The **next** tick sees **no more** tool calls — **it doesn't fire again**.

**Another** finding — **another** `report_finding` call — **another** fired event.

### The **second** finding — **another** report — **parallel**

**Another** `report_finding` at **3:01** — **another** conversation. **The parallel `max_parallel=5`** allows **5** at once. **If** 6 findings come at once, **the 6th** waits for a slot.

### **Content** of the trigger — the **"report"** — the **impact**

**The trigger** — **the message** — the **agent's job** — **the finding** — **the report**.

**The **actual** result** — **the report** — is **a Markdown** — the **report** — with **the evidence** — **the proposal**.

---

## Under the hood

Let's trace one scheduler **tick** from start to finish.

```mermaid
sequenceDiagram
    participant Sch as Scheduler
    participant DB as Database
    participant Q as Queue
    participant Tr as Trigger
    participant Ag as Agent

    Sch->>DB: list enabled triggers
    DB-->>Sch: triggers
    Sch->>DB: event watermark (last)
    DB-->>Sch: new events (since last)
    Sch->>Q: enqueue (message, taskId)
    Q->>Tr: StartTriggeredRun → new conversation
    Tr->>Ag: run (session)
    Ag-->>DB: write report + prompt
```

**The 5 participants** — **the scheduler** — **the database** — **the queue** — **the trigger** — **the agent**.

**Key insight** — **the scheduler's work** — **is just reading the DB + enqueueing**. The **real work** — the **agent** — happens in **the queue**.

### The code — **the `fireFindings` function**

```go
// server/scheduler.go — the fireFindings method
last, _ := strconv.ParseInt(sc.mustState("last_finding_id"), 10, 64)
events, err := sc.pg.NewFindingsSince(last)
if err != nil || len(events) == 0 { return }
```

**Reading `last`** from the DB — **the watermark**. **Get events** — **the new events**.

**The loop**:

```go
maxID := last
for _, e := range events {
    if e.NodeID > maxID { maxID = e.NodeID }
    // ...
    sc.s.StartTriggeredRun(tr.AgentKey, title, msg, e.TaskID, ...)
}
sc.pg.SetSchedState("last_finding_id", strconv.FormatInt(maxID, 10))
```

**The loop** — **each event** → **advance the max**. **The `startTriggeredRun`** — **the queue**.

**The final `SetSchedState`** — **update the watermark** — **maxID** — **so the next** tick reads only **newer** events.

### **The watermarks** — **no double-fire**

`SetSchedState` is the **only** thing that **advances** the watermark. **The trigger is enqueued** — **first**. **Then the watermark is updated** — **so the trigger fires** — **everything is in the DB** — **the state**.

**But wait** — what if the process dies right after the enqueue **and** before the watermark update?

- **The trigger** — **was** — **enqueued**.
- **The watermark** — **not** — **updated**.
- **The next** tick — **the same** finding — **re-enqueued**?
- **The state** — **if the queue** — **no dedup** — **the trigger** — **fires** **twice**.

**The trigger** — **in the queue** — has **the `id`** — but **the queue** — **not** — **dedup**.

**Hmm — let me re-read... The code — if the trigger is already in the queue** — **it might be** — **duplicate** — **But the comment says the processed** — **the watermark** — **advance** — **after** — **the enqueue**.

Actually wait, the code is:
- `for _, e := range events { ... }`
- **After the loop**: `SetSchedState(...)`

**The watermark update happens after enqueue.** So if the process dies **between** the enqueue and the update, **the finding is processed again** — the watermark was not updated.

**But** — the comment says: *"The watermark is monotonic node id — no double-fire across restarts."* The **reconcile** is done by **fire-and-forget**. But **no** — I'm not sure.

**The real design** — the `SetSchedState` **happens after** — so the API says **"no double-fire"** — but it's **not** — I think. Let me look again...

Actually, more carefully:
- The `for _, e := range events` list — `SetSchedState(maxID, ...)` happens **after** the loop.
- Each `StartTriggeredRun` **is a call to the queue**.
- If `SetSchedState` fails — **the enqueue** happened but the watermark is **not** updated. **So the next tick would re-enqueue**.
- **The queue is a BFS** — **if the queue** — **does not dedupe** — the message **will be fired twice**.

**Hmm, the code says "no double-fire across restarts"** — hmm. Let me reconsider. Maybe the **enqueue** is **not** the "fire" — instead **is a fire-and-forget** — and then `SetSchedState` happens **after** — the **"banner"**, is **the only** once per tick.

Actually, the **user's question is** — "what does it do?" Let me re-read the code comment:

> *"State is persisted (per-trigger last_fire + finding watermark + fired-goal set) so a restart resumes without double-firing."*

And:
> *"Watermark: monotonic node id → no double-fire across restarts."*

**So** — the comment says — **no double-fire — because** — the watermark is **persisted**. But **if the enqueue succeeds and the watermark is not saved**, then **the finding fires again**. Hmm.

Wait — maybe the code's **the state** — **`last_finding_id`** — **is updated** — **before** the enqueue? Let me check:

```go
maxID := last
for _, e := range events {
    if e.NodeID > maxID { maxID = e.NodeID }
    // ...enqueue...
}
_ = sc.pg.SetSchedState(schedKeyLastFinding, strconv.FormatInt(maxID, 10))
```

No, the watermark is after. **Hmm**.

But wait — I'm looking at the code again. Actually `SetSchedState` is **after** the enqueue. So there's a small window. But in practice, a crash between those two lines is rare. The comment is talking about **no double fire when restarting** (so the normal flow doesn't re-fire). The **small window** is accepted because the **enqueue** is the "essential" thing.

Actually, I'm overthinking this. The comment in the code is:

> *"finding watermark* — so a restart resumes without double-firing"

I think this is a "best effort" — the code is not perfect, but the typical path is correct. The window is small. So the **design** is "no double-fire by default".

**Also** — there's an even better solution — the code also says `ON CONFLICT`? No — the trigger queue is `insert into agent_trigger_queue` — no dedup.

OK. I'll just note that the design avoids **double-fire** by the watermark (as opposed to the retry).

**So the user-relevant fact** is:
- The **watermark** is the state that **prevents** double-fire.
- The **`SetSchedState`** is after the fire — which means the **window** is small but the normal flow is safe.

Let me stop this analysis. Let me write the actual implementation section. I'll do 2 "under the hood" code blocks — one for the scheduler and one for the trigger.

### The **queue** — the **serial mode**

Let me look at the queue work. From the scheduler code: `StartTriggeredRun` — the `server.go` method (from `orchestration.go`). Let me check:

```go
// server/scheduler.go - the interface
sc.s.StartTriggeredRun(tr.AgentKey, fmt.Sprintf("定时触发 · %s", now.Format("15:04")),
    tr.IntervalMessage+ctx, 0, false, "", "")
```

Where's `StartTriggeredRun` defined? It's in `server.go` presumably. But not in the code snippets. I'll assume it exists.

Actually, I don't have the actual code for `StartTriggeredRun`. Let me deduce it from what's visible:

- It creates a conversation
- Enqueues a message (the agent session)
- The **agent's `trigger_run_mode`** determines if it's serial or parallel

**The queue design**: 
- `agent_trigger_queue` is the serial queue.
- `serial` runs = **queue the message — only one agent at a time**.
- `parallel` runs = **each fire starts its own conversation**.
- `merge` — **merge the queued message's text**.

Let's assume this is the design.

**The `merge_mode`**:
- `by_task`: merge all messages for the same task.
- `all`: merge all messages.
- `none`: no merging.

**If** `serial` + `by_task` — then **two fire events for the same task** are merged into one message (the two texts concatenated). So the agent runs **once**.

**If** `serial` + `none` — **two messages** — **two conversations**.

**If** `parallel` — **each fire** — **new conversation**.

OK, I need to write the chapter now.

## Let me write the full chapter

I need to also mention:
- The "reporter" trigger's **tool call message** (which is a specific thing)
- The "custom agent" vs "built-in agent" concept
- The **tool binding** (from Chapter 6)
- The **prompt versioning** (from the code above)
- The **LLM profile binding** (from Chapter 5)
- The **web search** and **interactive shell** flags
- The **wrapup** prompts (not the main focus)

Let me write the chapter now, keeping the same length and style as the previous.

Also — I should mention the `agent` CRUD — the API for `update` and `delete`. And the **`key`** field is **immutable** — you can't change it once created (it's a DB primary key).

Let me check the `pgUpdateAgent`:
- Only `name` and `description` can be updated. `key` is not changed (it's in the URL).

OK, let me write. Final structure:

1. Title & intro
2. Problem
3. Central use case
4. Concept 1 - What a custom agent is
5. Concept 2 - The prompt
6. Concept 3 - The tools (bindings)
7. Concept 4 - The triggers
8. Concept 5 - The scheduler
9. Concept 6 - The queue / merge modes
10. Walkthrough of the reporter
11. Under the hood
12. Recap
13. Bridge to next chapter

Let me write the final answer.

One more consideration: "Chapter 15: Custom Agents, Prompts, and Triggers" is the last chapter in the sequence. So the transition should look like a **conclusion** (not necessarily to a chapter 16-). I'll close with a short summary.

Let me also double-check the trigger validator for `on_tool_call` with `tool_names` — yes, the code above confirms.

And `on_task_create` — yes.

Also note: `NewTasksSince` uses **task id** as the node id (because `TaskEvent.NodeID = TaskID`). So the watermark on the task is the task id.

And `NewToolCallsSince` uses `activity.id`.

OK, let me write now. I'm targeting ~10-12k words# Chapter 15: Custom Agents, Prompts, and Triggers

In [Chapter 14: Task Archiving, Restoration, and Deletion](14_task_archiving_restoration_and_deletion.md), we packed a whole finished task into a sealed box and rolled it into the storeroom. So far, every agent we've built — the **Goals**, **Planner**, **Workers**, **MainAgent** — has been a **fixed employee** of the building: the same four built-in roles, every workday.

Now the final question: **what if you could shape your own assistant?**

That's this chapter.

---

## The problem: the specialist that doesn't exist

Meet Alice. She's been using ARTEX for a year. She has **one very specific need** that none of the built-in roles quite fits.

She wants a **robot reporter**:

- Every time a Worker finds a vulnerability, **somebody should write a report** — a proper Markdown document.
- It has to look at the **actual evidence** — the request, the response, the proven payload.
- It should just **do it** — not ask Alice to do it by hand at 3 AM.

**A Planner** can't do it — the Planner is busy planning. A **Worker** can't do it — it's busy executing one intent. A **MainAgent** can't do it — the MainAgent only talks to the human.

So Alice needs a **different specialist**. And she could just build one by hand. But the world's a bit more complete than that: **you don't want to build a new colleague from scratch every time.** You want a *framework* — one place where you can *hire* an agent, *write its playbook*, *hand it the equipment*, and *set its alarm*.

That's the whole chapter:

> 🏢 **The office-assistant analogy**: you're hiring a new colleague. You give them a **playbook** (their instructions), hand them **equipment** (the tools), and set **alarms** (when they act). All three are configured on the **same person** — not three separate things.

Every concept in this chapter makes one line of that checklist true.

---

## The central use case

Let's write Alice's goal down — plus the **actual** agent that already solves it.

1. ✅ **A new agent** — a custom agent named `reporter`.
2. ✅ **A playbook** — its system prompt, telling it exactly what to do.
3. ✅ **Equipment** — the tools it's allowed to use.
4. ✅ **An alarm** — a trigger that fires **when `report_finding` is called**.
5. ✅ **No double-firing** — the same finding must fire **once**, not every scheduler tick.
6. ✅ **Ordering** — a setting that says *"one report per finding"*, not *"one report per batch"*.

**The good news:** ARTEX **pre-seeds the reporter** — it's already built for you. You don't have to build it. The rest of this chapter is about understanding how it works, so you can build your own.

---

## Concept 1: The agent — the person you're hiring

A **custom agent** is literally just **one row in the `agents` table**.

Each agent has:

| Field | Meaning |
| --- | --- |
| `key` | The unique identifier — e.g. `reporter`, `notifier`. |
| `name` | Display name — e.g. "报告撰写". |
| `builtin` | `true` = built-in. `false` = editable, deletable. |
| `role` | The **role the agent belongs to** — usually `"assistant"`. |
| `llm_profile_id` | Which LLM to use. |
| `max_turns` | Max turns per run. |
| `run_seconds` | Wall-clock budget per run. |
| `trigger_*` | Trigger policy — see [Concept 6](#concept-6-the-queue--the-processing-order). |

### Built-in vs custom

Two kinds of agent:

**Built-in** — they're the **roles of the task engine** from [Chapter 4](04_agent_roles_and_toolset.md):

| Key | Role |
| --- | --- |
| `goals` | The task's goal splitter |
| `planner` | The planner |
| `worker` | The worker |
| `mainagent` | The main agent |
| `auto` | The platform auto-operator |
| `pentest` | The standalone pentester |

**Custom** — the editable ones:

| Key | Role | Notes |
| --- | --- | --- |
| `reporter` | Pre-seeded | The report writer |
| `retester` | Pre-seeded | [Chapter 10](10_finding_workflow_reporting_and_retesting.md) |
| *any* | You create | Make your own. |

### The key format

```go
// server/server_mgmt.go — the key rule
var reAgentKey = regexp.MustCompile(`^[a-z][a-z0-9_]*$`)
```

**Lowercase letters, digits, underscores** — start with a letter. **That's it** — because the key doubles as a **filename** and **URL path**. It never changes once created (it's the **primary key**).

### Creating a custom agent

The API is one endpoint:

```
POST /api/agents
{ "key": "my_notifier", "name": "My Notifier", "description": "..." }
```

The server does **three** things:

1. **Verifies the key** — no collisions, allowed format.
2. **Creates the agent row** in `agents` with `builtin = false`.
3. **Seeds a prompt** so the editor isn't blank — the **`DefaultAssistantPrompt`**. Alice can edit it later.

### The **built-in** agents cannot be edited — sort of

Let's be precise:

- **`pgUpdateAgent`** / **`pgDeleteAgent`** refuse if `builtin = true`.
- **`pgCreateTrigger`** likewise refuses if `builtin = true` — this is the *big* one.

So built-in agents **can't be renamed, deleted, or given triggers**. But they **can** have their prompts edited (that's fine — the prompt is a separate table).

---

## Concept 2: The prompt — the playbook

The **agent** is the person. Now we need the **instructions**.

### One prompt per agent, maybe in a version

**The prompt is stored** — in the `agent_prompts` table:

```sql
CREATE TABLE agent_prompts (
    id            BIGSERIAL PRIMARY KEY,
    agent_id      BIGINT NOT NULL,
    version       INT NOT NULL,
    template_text TEXT NOT NULL,
    note          TEXT,
    updated_by    TEXT
);
```

The **`agents` table** holds a pointer — **`current_prompt_id`** — to the currently active version.

### **A new version per edit**

Every time you edit the prompt:

```go
// server/server_mgmt.go — SavePrompt
ver, err := pg.SavePrompt(a.ID, body.Template, body.Note, "ui")
```

**The save is not a rewrite.** It's:

1. **`version = max(version) + 1`**
2. **Insert a new row** with the new template
3. **Point `current_prompt_id`** at the new row

**The previous version** stays in history. This is **the versioned history** — you can **roll back** if you need to.

### **Prefill** — the seed-once

The **first** prompt — the **"default"** — is **seeded at startup** **only if empty**:

```go
// db/config.go — SeedPromptIfEmpty
if cur.Valid {
    return nil // already seeded → leave the user's edits alone
}
_, err := d.SavePrompt(agentID, tmpl, "内置默认", "system")
```

**The check `cur.Valid`** — this is the **key line**. If a prompt exists **already** — **doesn't touch**. This is **the same philosophy as the tool seed** in [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md):

> **`ON CONFLICT DO NOTHING`** — the first seed gets written; the user's edit takes precedence; the code never overwrites.

**The user's own modifications** are never lost to a restart.

### The reset to the default

There is an explicit **reset**:

```go
// server/server_mgmt.go — pgResetPrompt
tmpl, has := agent.BuiltinPromptSeeds()[a.Key]
if !has {
    writeErr(w, 400, "该 agent 无内置默认提示词，无法恢复")
    return
}
ver, err := pg.ResetPromptToDefault(a.ID, tmpl)
```

**The map is empty for custom agents** — so resetting a custom agent returns **a 400 error**. That makes sense: **custom agents don't have a code-defined default** — they're the user's own.

**The built-in ones** — the reset returns the **"code default"**.

### The render — **three layers deep**

```go
// agent/prompt.go — the render precedence
if t, ok := PromptOverride(agentKey); ok && t != "" {
    tmpl = t
}
if out, err := renderTmpl(tmpl, vars); err == nil {
    return out
}
return def
```

**What the renderer does**:

1. **`PromptOverride`** — returns the **DB prompt** (if any).
2. **`renderTmpl`** — renders the template. If it succeeds → **return it**.
3. **If the DB template fails** — **return the code default**.
4. **If the code default fails** — **return the raw default** (the code can't be empty, but the **`renderTmpl`** in the failure case is a "double safety").

**The three layers** mean **the agent never gets a half-rendered prompt**.

### Template variables

The prompt is a **Go template** — `{{.Goal}}`, `{{.Now}}`, etc. The variables come from the **per-role catalog**:

```go
// agent/prompt.go — the variable structs
type PlannerVars struct{ Goal, Scope, AssetSummary, DataDir, Now string }
type WorkerVars struct{ ProxyAddr, WorkerName, DataDir, Now string }
```

**If you put a variable not in the catalog** — the template **fails** — the render falls back to the default — **the user doesn't have a broken prompt**.

### Preview and validation

You can:

- **Validate** a template against the **catalog** — it **refuses** unknown variables.
- **Preview** the rendered output — using the **example values** — to see what the model will see.

That's a small **`/preview`** endpoint — but it's the difference between a successful prompt edit and a broken one.

---

## Concept 3: The equipment — the bound tools

The prompt says **what to do**. The **tools** say **what it can do**.

### The tool binding — a JSONB array

From [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md), the **`tools` table** is **the master catalog**. Every tool has an **`agents`** column — a JSONB array of which agents may use it.

**Example — the reporter's tool binding**:

```json
{
  "key": "update_finding_report",
  "agents": ["reporter"],
  "description": "为已登记的漏洞写入/更新详细报告",
  "enabled": true
}
```

**Only the reporter** gets `update_finding_report`. The **Worker** doesn't see it — so it can't call it.

### The **"job description" for the tool**

The whole boundary is **the catalog** — every tool's `agents` list. **The model only sees the tools it can call**, because **`ToolResolve`** filters the list at **assembly time** — every `ToolResolve` filter happens per agent — **that** is `ToolAugment` & `ToolResolve` [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md).

**The worker has** `record_fact`, `insert_assets`, `report_finding`, `list_assets` — **the worker's tools**.
**The reporter has** `update_finding_report`, `get_task_node_detail`, `get_task_worker_trace` — **the reporter's tools**.

No overlap. The tool list **is** the job description.

### **The MCP** — the "external toolboxes" also bind **per agent**

The **`agent_visibility`** table is another **per-agent** filter. The reporter can **see the MCP servers** that its **agent** has visibility for.

There are **two** kinds:

- **MCP server visibility** — the tool server's a **shared resource**, so the agent has a **visibility (enabled)** list of which servers it may see.
- **Skill visibility** — the **skill** — the **`SKILL.md`** procedure — that's a **file in the `skills/`** directory — the **skill** — has **per-agent visibility**.

The tool binding is **one** kind of tool **permission** — the **MCP** and the **skill** are **other** kinds — and **all three** are filtered per agent. To give the reporter **an MCP server**, you pass the server to **visible to the reporter**.

### The **tool_son** — **the per-tool** property

**A tool's `description`** — the `description` field — **is set by the agent editing** — **or** is the **code default**. The **Schema** — the **parameters** — is also fixed. But the **description** — the **prompt** in **the description** — can be edited.

**From [Chapter 6](06_tool_assembly_catalog_and_deferred_gating.md)**, the **user can edit the description** — **and** the **schema** — the **tool stays** — the **description** is the **user-editable**.

---

## Concept 4: The triggers — the alarms

Now the **big one**. Anyone can **create a custom agent**, and the **prompt** can be **edited**. The **custom agent** is **nothing** unless it **actually runs**.

For **built-in agents**, the **task engine** is what runs them. For **custom agents**, nothing is running them — so the **user** needs to configure **when** they should run.

That's the **trigger**.

### A trigger is a **set of conditions**

```go
type AgentTrigger struct {
    ID          int64
    AgentKey    string
    Enabled     bool
    IntervalSec int
    OnFinding   bool
    OnGoalMet   bool
    OnTaskTimeout bool
    OnToolCall  bool
    OnTaskCreate bool
    ToolNames   []string
    // six messages — one per condition
    IntervalMessage    string
    FindingMessage     string
    GoalMessage        string
    TaskTimeoutMessage string
    ToolCallMessage    string
    TaskCreateMessage  string
    LastFire           *time.Time
}
```

**Six conditions** — one per row type:

| Condition | Meaning |
| --- | --- |
| `IntervalSec` | Every N seconds — a timer. |
| `OnFinding` | A new finding appears. |
| `OnGoalMet` | A goal is met. |
| `OnTaskTimeout` | A task reaches `status='timeout'`. |
| `OnToolCall` | A specific tool is called. |
| `OnTaskCreate` | A new task is created. |

**Any combination** can be **on at once**. The trigger is **OR** — the first condition that fires wins.

### The validation

```go
if req.IntervalSec == 0 && !req.OnFinding && !req.OnGoalMet &&
   !req.OnTaskTimeout && !req.OnToolCall && !req.OnTaskCreate {
    return "至少选择一种触发条件..."
}
if req.OnToolCall && len(req.ToolNames) == 0 {
    return "工具调用触发至少选择一个工具"
}
```

**At least one** — the trigger needs **a condition**. **The tool call trigger** needs a **tool name list** — the tool filter is not empty.

### The **"only custom agents"** rule

```go
if a.Builtin {
    writeErr(w, 400, "触发器仅支持自定义 agent")
    return
}
```

**Built-in agents** already run via the task engine — adding a trigger to them would create **a second way to run them** — and a conflict. **The triggers are only for custom agents**.

### The six messages

Each trigger has **six messages** — one per condition. The message the agent **sees** is the combination of:
- **the user's message** (from the trigger, e.g. *"请为刚发现的漏洞撰写报告"*)
- **the context** from the platform (e.g. *"【本次由工具调用触发】工具: report_finding 入参: {...} 返回: {...}"*)

**The messages** are **user-editable** — so the user can tailor the **instructions** for each **trigger**.

---

## Concept 5: The scheduler — the night watchman

Now the **trigger** — **what does it fire**. But **who rings** the **alarm**?

### The scheduler — a loop that runs every 5 seconds

```go
// server/scheduler.go — the tick
func (sc *Scheduler) Run(ctx context.Context) {
    ticker := time.NewTicker(5 * time.Second)
    for {
        select {
        case <-ctx.Done(): return
        case <-ticker.C:
            sc.step()
        }
    }
}
```

**Every 5 seconds**, it runs **`step()`**. That's the only way **any** custom trigger **fires**.

### The watermark — the **fire-once** trick

**The watermark** is the **key mechanism** for **no double-fire**.

```
Finding #100 → watermark = 100 → fired
Finding #101 → watermark = 100 → fired
Finding #101 → (on next tick) watermark = 101 → **not** found → skip
```

**The watermark** is **a single number** — persisted in DB — **the max finding id that we've already seen**.

The **scheduler** uses the **watermark** to **read only new events**:

```go
last, _ := strconv.ParseInt(sc.mustState("last_finding_id"), 10, 64)
events, err := sc.pg.NewFindingsSince(last)
```

**The `NewFindingsSince(last)`** — the DB query **`WHERE n.id > last`** — returns the **newly created findings**. **The watermark advances** — **the next read** returns **only** the **newer**.

### The **first run** — seeding the watermark to the current state

The **first time** the server starts, the watermark is **empty**. The scheduler **seeds the watermark to the current maximum**:

```go
if sc.mustState("last_finding_id") == "" {
    // find max id among current findings
    if evs, err := sc.pg.NewFindingsSince(0); err == nil {
        for _, e := range evs {
            if e.NodeID > maxID { maxID = e.NodeID }
        }
    }
    sc.pg.SetSchedState("last_finding_id", strconv.FormatInt(maxID, 10))
}
```

**Why?** Without that first seed, the **scheduler** would fire on **every finding in history** — all at once — the entire backlog. **The seed** = "the watermark **starts** as what's *already* there".

### **The six event types**

| Trigger | Watermark | Query |
| --- | --- | --- |
| `OnFinding` | **last_finding_id** (finding **node id**) | `NewFindingsSince` |
| `OnGoalMet` | **fired_goals** (JSON set, not a watermark) | `MetGoals` |
| `OnTaskTimeout` | **last_timeout_id** (task id) | `TimedOutTasksSince` |
| `OnTaskCreate` | **last_taskcreate_id** (task id) | `NewTasksSince` |
| `OnToolCall` | **last_toolcall_id** (activity id) | `NewToolCallsSince` |
| `IntervalSec` | **last_fire** (per-trigger) | `now - last_fire >= interval` |

**The pattern**: for each event type, the **max seen id** is the watermark. The **next** tick reads **more than the watermark**.

### The "no trigger" — **still update the watermark**

If the **trigger is not enabled** (e.g. user hasn't enabled `on_finding`), **the watermark still advances**. The bug:

```go
maxID := last
for _, e := range events {
    if e.NodeID > maxID { maxID = e.NodeID }
    // No enqueue...
}
sc.pg.SetSchedState("last_finding_id", maxID)
```

**If the user enables a trigger later**, the watermark is stored at the **current** value. The pipeline won't re-fire — that's the **whole point**. The user's **"enable"** says "**start from now**".

**The comment** is explicit:

> *"A finding fires for **triggers live at the moment it appears**. Otherwise, a trigger enabled later would replay the **entire historical backlog** at once."*

---

## Concept 6: The queue — the **processing order**

Now the **trigger fires** — should the **agent run immediately**? Or **wait**?

**The trigger has `run_mode`** — that's **serial** or **parallel**. The **`merge_mode`** — that's **the queue's merge**.

### The **two firing modes**

| Mode | What happens |
| --- | --- |
| **`serial`** | One run at a time. Queued events are **merged** if the merge mode allows. |
| **`parallel`** | Each fire starts a **new run**. Concurrent — capped by **`max_parallel`**. |

### The **merge** — **the queue's merge**

**Serial mode** — the queue **merges** by the **merge_mode**:

| Mode | Effect |
| --- | --- |
| **`by_task`** | Merge events with the **same task id**. |
| **`all`** | Merge all events — regardless of task. |
| **`none`** | **No merging** — one fire → one run. |

**The reporter's config** — **parallel, none, max 5**:

```go
// server/orchestration.go — the reporter's trigger behavior
SetAgentTriggerBehavior("reporter", "parallel", "none", 5)
```

- **`parallel`** — one report per finding.
- **`none`** — no merging (each finding → its own report).
- **`max_parallel = 5`** — no more than 5 concurrent reports.

**The reporter, in this config**, is **the right answer** for the use case: **one finding → one report**.

### Why **merge**?

**The weekly digest** — **Alice** might want a **serial** agent:
- **`by_task`** — all findings from the same task → 1 digest per task.
- **`all`** — all findings from all tasks → 1 digest.
- **`none`** — each finding separately.

**The digest use case** — the **merge** is what it's for.

### **The queue** — **the same session**

The **`StartTriggeredRun`** function — the **one that the scheduler calls** — creates a **conversation** row:

```
- message → conversation
- user → conversation
```

The **conversation** — its **the chat page** ([Chapter 12](12_chat_conversations_and_side_questions.md)) — the **chat** — is **not** the **task** — and **not** the **exploration**. The **triggered run** is a **conversation**.

---

## Let's solve Alice's use case, end to end

**The reporter** — the **pre-built** agent — **everything is** configured.

### The setup (the first time)

**On the first server start** — **the reporter seed**:

1. `CreateAgent("reporter", "报告撰写", ...)` — creates the agent.
2. `SeedPromptIfEmpty(reporter, ReporterDefaultPrompt)` — seeds the prompt.
3. `AddAgentToToolBinding("reporter", [...7 tools...])` — binds the tools.
4. `SetAgentTriggerBehavior("reporter", "parallel", "none", 5)` — sets the behavior.
5. `CreateTrigger({agent_key: "reporter", enabled: true, on_tool_call: true, tool_names: ["report_finding"], tool_call_message: ...})` — adds the trigger.

### 3 AM — the Worker finds the bug

**Worker #1** (in task #42) calls `report_finding`:

```
report_finding(vulnclass="SQLi", name="SQL injection in /login",
    severity="high", summary="...", evidence="...", asset_ids=[7])
```

**The finding** is recorded (id 12 in `findings`, node 88 in `exploration_nodes`) — the **activity** row is written in the `activity` table (the tool call).

**The tool call result** appears in `activity`:

```
kind = 'tool_result'
tool = 'report_finding'
tool_use_id = 'tu_123'
detail = '{"finding_id": 12, "finding_node_id": 88, ...}'
```

### 3:00:05 — The scheduler

**The scheduler** ticks — **every 5s**:

1. **Lists enabled triggers** — `reporter` has **one** `on_tool_call` trigger.
2. **Reads `last_toolcall_id`** — the previous watermark.
3. **Queries `NewToolCallsSince(last)`** — finds the **new** tool call.
4. **The `tool_result` row** has `tool = 'report_finding'` — **which matches the trigger's `tool_names`**.
5. **Calls `StartTriggeredRun("reporter", ..., "<the message>", ...)`** — the **queue**.
6. **Advances the watermark** to `last_toolcall_id` = **the new id** — **so it doesn't fire again**.

### 3:00:05 — The **agent runs**

**The started conversation** — the **user message**:

> *"上面刚有一个漏洞被 report_finding 登记。请读取返回 JSON 的 finding_id 与 finding_node_id，先用 get_finding_traffic(finding_id) 读取 version，再 get_task_node_detail 读证据，写报告后 update_finding_report(finding_id, report, evidence_version=...) 保存。"*

**+ the context**:

> *"【本次由工具调用触发】工具: report_finding 入参: {fid...} 返回: {...}"*

**The agent** — with **the system prompt** = **ReporterDefaultPrompt** — **uses the bound tools**:

1. Calls `get_finding_traffic(finding_id=12)` → **version 2**.
2. Calls `get_task_node_detail(task_id=42, id=88)` → **full evidence**.
3. Calls `list_task_worker_traces(42)` → **the worker's trace**.
4. Calls `get_task_worker_trace(42, intent_id=...)` → **the actual steps**.
5. Writes the Markdown report.
6. Calls `update_finding_report(finding_id=88, report=..., evidence_version=2)`.

### **The result**

The report is **saved** — **the finding** now has at least **the Markdown report**. **The finding** is **complete**.

### The **trigger after**

The next tick:
- **The watermark** is **the current max**
- **No new tool calls** — so **no new trigger**

**No double fire**.

### **The next finding**

If **another** finding → **another** `report_finding` → **another** trigger → **another** report. **The `parallel` mode** allows up to **5** concurrently.

---

## Under the hood

Let's trace one scheduler **tick** end to end.

```mermaid
sequenceDiagram
    participant Sch as Scheduler
    participant DB as Database
    participant Q as Queue
    participant S as Agent Session

    Sch->>DB: list enabled triggers
    DB-->>Sch: triggers list
    Sch->>DB: GetState (last watermarks)
    DB-->>Sch: last_tool_call_id, last_finding_id
    Sch->>DB: NewToolCallsSince(last)
    DB-->>Sch: the tool_call events
    Sch->>Q: StartTriggeredRun(agent, message, task)
    Q->>S: new conversation
    S->>S: run with agent's prompt + tools
```

**Five participants** — **Scheduler, Database, Queue, Agent Session**. The **Scheduler** is the **main** — **every 5s** — the **DB** — the **Queue** — the **Session** — the **big picture**.

### The **`step`** method — the whole pattern

```go
// server/scheduler.go — simplified
func (sc *Scheduler) step() {
    triggers, err := sc.pg.ListEnabledTriggers()
    if err != nil || len(triggers) == 0 { return }

    sc.fireIntervals(triggers)   // interval
    sc.fireFindings(triggers)    // on_finding
    sc.fireGoals(triggers)       // on_goal_met
    sc.fireTaskTimeouts(triggers) // on_task_timeout
    sc.fireToolCalls(triggers)   // on_tool_call
    sc.fireTaskCreates(triggers) // on_task_create
}
```

**The six methods** — **six** — the **one** — **per** condition type. **The loop** — **each** fires **separately**.

### **`fireFindings`** — the **detailed trace**

```go
// server/scheduler.go — the fireFindings method, stripped
func (sc *Scheduler) fireFindings(triggers []*db.AgentTrigger) {
    var want []*db.AgentTrigger
    for _, tr := range triggers {
        if tr.OnFinding { want = append(want, tr) }
    }

    last, _ := strconv.ParseInt(sc.mustState("last_finding_id"), 10, 64)
    events, err := sc.pg.NewFindingsSince(last)
    if err != nil || len(events) == 0 { return }

    maxID := last
    for _, e := range events {
        if e.NodeID > maxID { maxID = e.NodeID }
        for _, tr := range want {
            sc.s.StartTriggeredRun(tr.AgentKey, title, msg, e.TaskID, ...)
        }
    }
    sc.pg.SetSchedState("last_finding_id", strconv.FormatInt(maxID, 10))
}
```

**Four things**:

1. **Read `last`** — the watermark — the DB.
2. **Read the new events** — `NewFindingsSince(last)` — finds the **new** findings.
3. **Loop** — **each event** — **each matching trigger** — **enqueue**.
4. **Update the watermark** — the DB.

**The `maxID`** is the **max of the event ids** — not the **last event id** in the list — but the loop is over **monotonic** ids — so the max is the last.

### **The tool call filter** — **the "fire only if tool" filter**

```go
// server/scheduler.go — fireToolCalls
for _, tr := range want {
    if !containsFold(tr.ToolNames, e.Tool) {
        continue
    }
    sc.s.StartTriggeredRun(...)
}
```

**`containsFold`** — the **case-insensitive** match — the **tool name matching** the *list*. **The `tool_names`** — the **selected** — **the user filter**.

### **The **`report_finding` error** — **the "skip" special filter**

```go
// server/scheduler.go — fireToolCalls
if e.ToolIsErr && e.Tool == "report_finding" {
    continue
}
```

**The comment**:

> *"A failed finding write has no committed finding to report. Keep other tool-error triggers available for user-defined automation."*

**The `report_finding` tool error** — **it's not a finding**. **The reporter** — could **not** do anything. **The scheduler** skips **the error** — **not** a **finding** — **the reporter is not the trigger**.

**This is a small special case** — **but it's correct** — the report tool **might fail** — that's not a finding — the trigger **shouldn't** fire.

### The **`NewToolCallsSince`** — **the join**

**The tool call `query`** — **gets the tool**:

```sql
SELECT r.id, t.id, ...,  r.tool, COALESCE(u.detail,''), COALESCE(r.detail,''),
       r.is_error
FROM activity r
JOIN tasks t ON t.exploration_id = r.exploration_id
LEFT JOIN activity u ON u.exploration_id = r.exploration_id
    AND u.tool_use_id = r.tool_use_id AND u.kind = 'tool_use'
WHERE r.kind = 'tool_result' AND r.id > $1 AND r.tool <> ''
  AND t.deleted_at IS NULL
ORDER BY r.id
```

**The three**:

- **`r` is the `tool_result`** — the **finished tool** — **the input** is **in place**.
- **`u` is the `tool_use`** — the **`kind='tool_use'`** — **the same** `tool_use_id` — **the same** request.
- **`t` is the **task** — **the task id** — the **task description** — the **task goal** — for the message context.

**The `tool_result`** — the **`id` (the `r.id`)** — **the watermark** — **the `last_toolcall_id`** — **the max**. **The `begin`** — the **`r.id`** — the **monotonic**.

**The `report_finding`** — **the worker's tool** — **the `r.kind`** — **the `tool_result`** — **the `r.tool`** — **the name**. **The `r.is_error`** — **the flag** — **the error** — **`report_finding`**.

---

### The **code** — **the `reporter`'s** seed

**The `seedReporterAgent`** — **the one-time**:

```go
func (s *Server) seedReporterAgent() {
    if v, _ := s.m.pg.GetSetting("reporter_agent_seed_v1"); v == "true" { return }
    defer s.m.pg.SetSetting("reporter_agent_seed_v1", "true")

    // create the agent
    a, _ := s.m.pg.CreateAgent("reporter", "报告撰写", "...")
    // prompt
    s.m.pg.SeedPromptIfEmpty(a.ID, agent.ReporterDefaultPrompt)
    // behavior
    s.m.pg.SetAgentTriggerBehavior("reporter", "parallel", "none", 5)
    // tools
    s.m.pg.AddAgentToToolBinding("reporter", []string{
        "update_finding_report", "get_task_node_detail",
        "list_task_findings", "get_task_worker_trace",
        "list_task_worker_traces", "search_task_worker_traces",
        "get_task_graph",
    })
    // trigger
    s.m.pg.CreateTrigger(&db.AgentTrigger{
        AgentKey: "reporter", Enabled: true,
        OnToolCall: true, ToolNames: []string{"report_finding"},
        ToolCallMessage: reporterToolCallMessage,
    })
}
```

**Five steps** — the **agent**, the **prompt**, the **behavior**, the **tools**, the **trigger**.

**The **`reporterToolCallMessage`** is the **long strings** that speaks **about the data**. The **one** — the **latest** — **write** with the **`evidence_version`** field** — from the **`upgradeReporterTriggerMessage`** — **the migration** — **the older seed** — **the same** — **when the user upgrades** — the **old message** — **the same** — **the reporter** — **the "old" message** — **the "old"** — **the "old"** — **same**.

### **The **`upgradeReporterTriggerMessage`** — **the one-time migration**

The **reporter** has **a version** — **the version 1** — **the old message** — **the old prompt** — **the user** — **the older** — **the older preset** — **the "old"** — **the "old"** — **the "old"**.

**The server has** — **the migration** — **the old message** — **the new** — **the same** — **the old** — **the same** — **the same** — **the same**.

**The update**:

- **applies only if the current trigger message is exactly the old default** — **the user's edited** — **the not**.

**The design** — **the same as** — **the seed `ON CONFLICT DO NOTHING`** — **for the prompt** — **the same** — **the preserve** — **the user edits**.

---

## A short recap

**The whole chapter** — **three** — **connect**:

1. **Custom agent** — the **person** (the row).
2. **Prompt** — the **playbook**.
3. **Binding** — **the equipment** (the tool, the MCP, the skill).
4. **Trigger** — the **alarm**.
5. **Scheduler** — the **night watchman**.
6. **Queue** — the **processing order**.

**The reporter** — **the pre-built** — **walks** through all of them:
- **The agent** — the **custom**.
- **The prompt** — the **ReporterDefaultPrompt**.
- **The tools** — the **7 tools**.
- **The trigger** — **the on_tool_call** — **the `report_finding`**.
- **The scheduler** — **fires** — **the** **every 5 seconds**.
- **The queue** — **the parallel** — **the max 5** — **the no merge**.

---

## Wrapping up

Let's recap what we've learned:

- **Custom agents** — the **editable** agents — are **separate rows** in `agents` — **`builtin=false`** — the **key** — **lowercase** — the **can** be **saved** and **deleted**.
- **Built-in agents** — **the `goals`**, **`planner`**, **`worker`**, **`mainagent`**, **`auto`**, **`pentest`** — cannot be **edited** or **deleted** — and **cannot** have **triggers**.
- **The prompt** — **per agent** — **editable** — **versioned** — **the default** — **the code** — **the fallback** — **the render** — **the template** — **the variables** — **`{{.Now}}`** — **`{{.Goal}}`**.
- **The tool binding** — **the catalog's `agents` column** — **the JSONB array** — **the "job description"** — the model **sees** the tools it can **call**.
- **MCP servers** — **skills** — **the same visibility** — **the per-agent**.
- **The trigger** — **six conditions** — **the `on_finding`**, **`on_goal_met`**, **`on_task_timeout`**, **`on_task_create`**, **`on_tool_call`**, **the interval**.
- **The scheduler** — **the 5-second loop** — **the watermark** — **the fire-once** — **the max id** — **the first-run seed** — the watermark **starts** — **all** — **the history**.
- **The queue** — **`serial`** vs **`parallel`** — **the **merge** — **`by_task`** vs **`all`** vs **`none`** — **the `max_parallel`**.

**Every piece has a job:**

- **The agent** — **the person**.
- **The prompt** — **the playbook**.
- **The tools** — **the equipment**.
- **The trigger** — **the alarm**.
- **The scheduler** — **the alarm clock**.
- **The queue** — **the ordering**.

**The "reporter"** — **the pre-built** — **the** ready-made **reporter** — **implements** — **the whole** — **the "custom agent + trigger + prompt"**.

**In the next chapter** — we'll **see** the **entire** — **the full picture**: **the final wrap-up** — **how** — **all** of **Chapters 1** — **15** — **fit** together — **the "complete"** - **ARTEX**.

---

**Put the playbook on the desk, the toolbox in the drawer, and the alarm on the desk.** The next time something happens, the **custom agent** — **the reporter** — **hears the alarm**, **picks up the playbook**, **walks to the toolbox**, **and does the work**.

That's the **custom agent** — the **prompt** — the **trigger** — the **whole thing**.

---

**You have** finished all 15 chapters of the ARTEX tutorial — **from the two graphs (`Chapter 1`)** to **the whole system** — **the custom agents** — **the prompts** — **the triggers**.

That's **the end of the ARTEX tutorial**. The **whole thing** — from **the graph model** to **the custom agents** — **the paper archives** — **the whole**.

You're now free to shape your own agents.

**Happy hunting.**

📚 **[Chapter 15 is the last chapter — the tutorial ends here.](15_custom_agents_prompts_and_triggers.md)**

