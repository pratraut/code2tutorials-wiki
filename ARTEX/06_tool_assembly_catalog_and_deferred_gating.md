# Chapter 6: Tool Assembly, Catalog, and Deferred Gating

In [Chapter 5: LLM Provider, Routing, and Failover](05_llm_provider_routing_and_failover.md), we learned how an agent's call reaches a model and what happens when a provider dies mid-task. But we skipped one question that comes **before** the first LLM call:

> **Before the agent starts, what tools does it actually see?**

This chapter answers that. By the end you'll understand three tied-together ideas:

1. **Tool Assembly** — how an agent's tool list is built from several sources.
2. **The Catalog** — the database master list that decides who gets what.
3. **Deferred Gating** — hiding big tool schemas until a skill unlocks them.

---

## The problem: too many tools, and a moving target

Meet **Devon**. Devon is a security analyst who installed a fancy new **browser-automation MCP server** into ARTEX. It gives her agents 40 tools — clicking, typing, screenshots, cookie management, a whole browser *toolbox*.

Now she starts a task: *"Find SQL injection on `shop.example.com/login`."*

What **should** her workers see?

- ✅ The core ARTEX tools (`record_fact`, `insert_assets`, `report_finding`) — *of course*.
- ✅ SDK defaults (`Bash`, `Read`) — the basics.
- ✅ The browser tools — *but only if she needs them*.
- ❌ **Not** 40 tool schemas, each 100 lines of JSON, stuffed into every prompt. That would blow her token budget before the agent even thinks.
- ❌ **Not** tools her agent was never given permission for — like the `delete_assets_by_host` platform tool.

So ARTEX needs three capabilities:

1. **Assemble** tool lists from all the places tools come from.
2. **Govern** them with one master list — disable, bind, override, inject defaults.
3. **Defer** big schemas until someone actually needs them.

That's the chapter.

---

## Concept 1: Tool Assembly — the receptionist's badge desk

**Before** an agent starts, ARTEX runs a routine called **Tool Assembly**. It gathers the approved tools for that specific agent.

Think of it like a **receptionist preparing badges and toolboxes** for each worker coming on shift:

| Where a tool comes from | Analogy | Example |
| --- | --- | --- |
| 🧱 **Built-in domain tools** | Company-owned toolkits | `record_fact`, `add_intent` |
| 🧰 **SDK defaults** | The basic toolbox everyone gets | `Bash`, `Read`, `Write` |
| 📘 **Visible skills** | A skill manual packed into one tool | The `Skill` meta-tool |
| 🔌 **MCP servers** | Externally-rented toolboxes | `mcp__browser__click` |
| 🖊️ **Custom tools** | A tool someone built yesterday | `my_scan.py` |
| 🚦 **Host tools** | Traffic/orchestration tools | `query_traffic` |

Devon's agent could see tools from **all six** sources — but *only* the ones she's actually been granted.

### The assembly flow in one picture

```mermaid
flowchart LR
    Base["🧱 + 🧰<br/>Base tools<br/>(domain + SDK defaults)"] --> Aug
    Extra["📘 🔌 🖊️ 🚦<br/>Extra tools<br/>(skills + MCP + custom + host)"] --> Aug
    Aug["⚙️ AugmentTools<br/>merges lists"] --> Resolve
    Resolve["🗂️ ToolResolve<br/>DB catalog filters + overrides"] --> Out["✅ Final tool list<br/>for this agent"]
```

Two big steps:

- **Augment** — the agent's built-in base list is merged with its *extra* tools (skills, MCP, custom, host).
- **Resolve** — the database catalog has the final say: which tools survive, and what the model *sees* for each one.

> 🧠 **Why two steps?** Because **who builds tools** (code) and **who governs tools** (database) are different concerns. Code knows how a tool works; the catalog declares whether it's *allowed* right now. Separating them means an operator can turn a tool off in the UI **without editing code**.

### The caller's view is simple

Every agent eventually calls one function:

```go
// agent/assembly.go — simplified
func AugmentTools(ctx context.Context, agentKey string, base []actool.CoreTool) ([]actool.CoreTool, DeferredInfo, func()) {
    extra, def, cleanup := ToolAugment(ctx, agentKey)  // skills + MCP + custom
    out := append(append([]actool.CoreTool{}, base...), extra...)
    out = ToolResolve(ctx, agentKey, out)             // catalog filters + overrides
    return out, def, cleanup
}
```

Three things happen:

1. **`ToolAugment`** grabs the agent's *extra* tools (visible skills, visible MCP servers, custom tools).
2. **The base list** (from code) merges with those extras.
3. **`ToolResolve`** applies the DB catalog — drop unbound/disabled tools, override descriptions and defaults.

The agent just gets a **list of tools** back. It never needs to know which sources contributed.

---

## Concept 2: The Catalog — the master access list

The **tool catalog** is a database table called `tools`. Every built-in tool has **one row** — and that row is the master source of truth for **four things**:

1. **Enabled** — is this tool allowed to run at all?
2. **Agent bindings** — which agents may use it?
3. **Description & schema** — the exact text the model sees.
4. **Deferred** — should its schema be hidden until unlocked?

Let's look at the schema:

```sql
-- Simplified: one row per catalog entry.
CREATE TABLE tools (
    key         TEXT PRIMARY KEY,   -- welded to the code handler
    system      BOOLEAN,            -- built-in (true) or custom (false)
    description TEXT,
    schema      JSONB,
    agents      JSONB,              -- e.g. ["worker","planner"]
    enabled     BOOLEAN,
    kind        TEXT,               -- builtin|command|script|http|shell
    deferred    BOOLEAN
);
```

The `key` column is special: it must **match the code's tool name exactly** — because the handler (the Go function that actually runs) is welded to that name. The catalog can't change *what* a tool does — only *whether the model sees it, how it's described, and which agents get it*.

### The four levers, one at a time

**Lever 1: Enabled — the global on/off switch**

```go
// Simplified: disabled tools never reach the model.
if !row.Enabled || !contains(row.Agents, agentKey) {
    continue  // drop it from the tool list
}
```

A tool with `enabled=false` is invisible to **every agent** — a hard off switch for emergencies.

**Lever 2: Agent bindings — who gets the badge**

The `agents` column is JSON: `["worker", "planner"]`. Only agents listed there receive the tool. If Devon's `worker` agent calls `add_intent` (a planner-only tool), it doesn't appear in her tool list — she *cannot* call it.

**Lever 3: Description/schema override — re-word the manual**

Devon can edit the `description` in the UI. When the model sees `record_fact`, it reads *her* words, not the code's default. The *handler* still works the same — only the words change.

**Lever 4: Default injection — "fill in the blanks if the model forgot"**

Some tools have optional params with sensible defaults. The catalog can declare: "if the model leaves `severity` out, use `"medium"`."

```go
// Simplified: defaults fill in omissions, but never overwrite values.
for k, dv := range defs {
    if cur, ok := m[k]; !ok || isEmptyJSON(cur) {
        m[k] = dv  // only set if the model omitted it
    }
}
```

Notice the **conservative rule**: it only injects when the model *omits* the field (or leaves it empty). If the model explicitly passed `list` but not `count`, only `count` gets filled in.

> 💡 **Analogy**: it's like a form the analyst is filling out. The receptionist pre-fills the standard fields (severity = medium, timeouts = defaults) *if the analyst left them blank*. If the analyst wrote something, the receptionist doesn't touch it.

### How the catalog gets *seeded* (and why it doesn't get wiped)

Every startup, ARTEX walks through its built-in tools and inserts a row **if it doesn't already exist**:

```go
// db/tools.go — simplified
func (d *DB) SeedTool(key, desc string, schema, agents json.RawMessage) error {
    _, err := d.Exec(`
        INSERT INTO tools(key, system, description, schema, agents, enabled)
        VALUES ($1, true, $2, $3, $4, true)
        ON CONFLICT (key) DO NOTHING`, key, desc, schema, agents)
    return err
}
```

**The magic line is `ON CONFLICT (key) DO NOTHING`.** If Devon already edited `record_fact`'s description, startup **won't overwrite it** — her edit survives the restart. The seed only fills *brand-new* rows.

That's why the "reset to code default" action exists (`UpsertToolForce`) — an explicit "forget my edits and take the code defaults." Startup uses the gentle path; reset uses the loud one.

### Where the catalog lives

The catalog has two shared concepts:

- **`tools` table** — the definitions (rows).
- **`ToolResolve` hook** — the *runtime* filter/overrider in [server/assembly.go](server/assembly.go).

Let's peek at the heart of `ToolResolve`:

```go
// server/assembly.go — simplified
for _, t := range tools {
    row, known := byKey[t.Name()]
    if !known { out = append(out, t); continue }  // MCP/skill/host → pass through
    if !row.Enabled || !contains(row.Agents, agentKey) { continue }  // drop
    out = append(out, resolve(t, row))  // wrap with overrides
}
```

Three clear branches:

1. **No catalog row** → the tool is an MCP/skill/host tool → **pass it through untouched** (the catalog only governs built-in tools).
2. **Row exists but disabled or not bound** → **drop it**.
3. **Row exists, enabled & bound** → **decorate** it with the DB's description/schema/defaults.

The `resolve(t, row)` helper wraps the tool in a `DecorateTool` decorator — that's the *override layer* we saw above. The tool's handler stays the same; the *model-facing* surface changes.

### A small analogy for the whole catalog

Imagine an office with a **tool checkout desk**:

- Every tool has a **card** in the file cabinet (`tools` table).
- The card says: *is it in stock?* (`enabled`), *who's cleared for it?* (`agents`), *how is it described?* (`description`/`schema`).
- The clerk (ARTEX) checks the badge (agent key) and the card (row).
- If the card says disabled → tool stays in the drawer.
- If the card says "don't let the worker use it" → tool stays in the drawer.
- If the card says *"here are the standard form values"* → clerk pre-fills the form.
- If there's **no card at all** (MCP tool, skill tool) → the clerk doesn't judge — passes it through and lets the MCP server's own instructions ride.

That's the catalog.

---

## Concept 3: Deferred Gating — "hide the manual until someone asks"

Here's where Devon's 40-tool browser server becomes a problem *even for the tools she needs*.

Consider a **serious** tool schema — say, a browser `click` tool with a 100-line JSON Schema (target, coordinates, selector, force, modifiers, etc.). Multiply by 40 tools. **Every single prompt** would carry **thousands of lines of JSON** just to describe tools the agent may not use for hours.

That wastes **tokens**. Worse — it can fill up the context window so the actual task gets cropped out.

**Deferred Gating** fixes this. Here's the idea: **hide the schema for now, but advertise the tool's *name*.** The agent knows it exists. If the model needs it, it **asks the gate to unlock it** — usually by invoking a skill — and only then does the schema come into view.

### What "deferred" looks like

A deferred tool has its **schema withheld** — the model sees only its **name** in a "tools you may unlock" block. To call it, the model must first unlock it.

There are **two ways** a deferred tool gets unlocked:

1. **Global deferred** — the tool is advertised from the start. The model can unlock it anytime by name. No skill required.
2. **Skill-gated deferred** — the tool is hidden from the block entirely. It only appears when a **skill** (a skill in the skills library that names this MCP server) is invoked. Once the skill loads, the tools become advertised and unlocked.

### What the model sees

When there are **global deferred tools**, ARTEX renders a block in the **system prompt**:

```
<available-deferred-tools>
  mcp__browser__click
  mcp__browser__type
  ...
</available-deferred-tools>
```

That block is **just names** — no schemas. The full schema is fetched only when the model wants to *call* one of them.

> 🧠 **Analogy**: imagine a mechanic with a **partitioned tool box**. On top, the daily tools are laid out (screwdriver, wrench). Broken bits and unusual tools sit **behind a translucent lid** — you can *see* their labels ("rivet gun", "torque wrench") but can't reach them without opening the lid. If you need one, you open the lid (ask the gate to show it), and the tool comes to hand. Before that, it doesn't crowd your bench.

### The two layers: names now, schema on demand

Think of "deferred" as **two lists**:

- **`Deferred`** — *all* the deferred tool names (probably all of them are deferred).
- **`GlobalNames`** — the *subset* that should be advertised in the system-prompt block immediately.

The rest are **skill-gated** — invisible until a skill reveals them.

Here's how the server wires those two lists:

```go
// server/assembly.go — simplified
if directVisible && !skillGated {
    globalNames = append(globalNames, t.Name())  // advertised from start
}
// skill-gated tools stay hidden until unlockSkill() reveals them
```

The logic is a small **truth table**:

| Direct view | Skill-gated | Result |
| --- | --- | --- |
| ✅ | ❌ | **Global deferred** — advertises name from session start |
| ✅ | ✅ | **Skill-gated** — skill-gated wins; hidden until skill loads |
| ❌ | ✅ | **Skill-gated** — hidden even though not directly visible |
| ❌ | ❌ | **Not included** — the server isn't reachable for this agent |

> 💡 **The "skill-gated wins" rule** is worth a pause. Even if an agent is *directly* visible to a server, if a visible skill explicitly names that server in its `mcps:` list, the tools become **skill-gated**. The reasoning: a skill manual that says "use the browser server for this task" is a strong *hint* that the tools should be revealed when the skill is used — not before.

### The unlock gate: `UnlockSet`

Both global and skill-gated tools share a **call gate** — a `UnlockSet` tracking which deferred tools are currently unlockable.

```go
// Simplified: build the unlock set from the two name lists.
unlock := actool.NewUnlockSet(globalNames...)  // global ones are unlocked
unlockSkill := func(skillName string) {        // skill-gated ones get unlocked by use
    // ... when the skill loads, add its MCP server's tool names ...
    unlock.Add(serverTools[srv]...)
}
```

Three things:

- **Global deferred tools** are added to `UnlockSet` **immediately** — unlocked from session start.
- **Skill-gated tools** are *not* added — they remain locked.
- When a **skill is invoked**, `unlockSkill` pulls in that skill's MCP server tools and adds them to the unlock set. *Now* they can be called.

The `UnlockSet` is the **runtime gate** the tool harness checks before executing a deferred tool call. It's what turns *"the model knows the name"* into *"the model is actually allowed to call it right now."*

### The skill's side of the bargain

When the model loads a skill (with the `Skill` meta-tool), the skill's **`OnInvoke` hook** fires:

```go
// server/assembly.go — simplified
reg.OnInvoke = func(s skill.Skill) string {
    unlockSkill(s.Name)                            // unlock this skill's MCP tools
    var reveal []string
    for _, srv := range s.MCPs {
        for _, n := range serverTools[srv] {
            if !globalSet[n] { reveal = append(reveal, n) }
        }
    }
    return actool.RenderDeferredToolsBlock(reveal)  // advertise the newly revealed names
}
```

When a skill loads, two things happen:

1. **`unlockSkill`** adds the skill's MCP tools to the `UnlockSet` — they're now callable.
2. **`RenderDeferredToolsBlock`** returns a block of their **names** to append to the conversation — so the model *knows* they exist now.

That's the round trip: **skill → unlock → reveal → call**.

### The critical "replay from history" trick

Here's a subtle gotcha the code handles carefully. **MainAgent** is a **fresh session every turn**. It doesn't carry the previous turn's `UnlockSet` in memory. So on a **resumed** session, if the model says "I unlocked the browser tools earlier — call `mcp__browser__click`," the harness would say *"sorry, that tool isn't unlocked"* — even though the model *remembered* doing so.

The fix: **replay the history**.

```go
// agent/deferred.go — simplified
for _, m := range msgs {
    for _, b := range m.ToolUses() {
        if b.Name != "Skill" { continue }
        if json.Unmarshal(b.Input, &in) == nil && in.Name != "" {
            unlockSkill(in.Name)  // re-run each skill's OnInvoke
        }
    }
}
```

On a resumed session, ARTEX walks the message history and **re-applies every `Skill` tool call**. Each one re-runs `unlockSkill` — so the in-memory `UnlockSet` is **rebuilt** to match what the model had previously unlocked.

Without this trick, every pause-and-resume would **lose all unlocks**. With it, the session picks up exactly where it left off.

---

## Let's solve Devon's case, end to end

Devon's task: *"Find SQL injection on `shop.example.com/login`."* She has:

- The built-in domain tools (bound to worker/planner).
- The SDK defaults (`Bash`, `Read`).
- A custom tool `my_payload_generator.py` she wrote yesterday.
- A 40-tool browser MCP server — **skill-gated** by a `browser-pentest` skill.
- A `delete_assets_by_host` platform tool — **not bound** to workers (it's a global admin tool).

**Step 1 — Worker #1 wakes up to claimher first intent.**

Before the worker touches the LLM, `AugmentTools` runs for agentKey `"worker"`.

**Step 2 — Base tools are assembled.**

The worker's base list = **built-in domain tools** (from `ToolSet.WorkerTools()`) + **SDK defaults** (`Bash`, `Read`, `Write`, `Edit`, etc.).

**Step 3 — Extra tools are fetched.**

`ToolAugment("worker")` does several lookups:

- Visible **skills** → the `browser-pentest` skill becomes a **`Skill` meta-tool** (one tool, not 40).
- **MCP servers** → the browser server is **reachable**, but every one of its 40 tools is **skill-gated** (the `browser-pentest` skill names it in its `mcps:` list).
- **Custom tools** → `my_payload_generator.py` is loaded as a normal callable tool.

The per-tool visibility table for the browser tools becomes: `skillGated=true`, so **none** of the 40 tools go into `GlobalNames`. They're all in `Deferred` (names withheld).

**Step 4 — `ToolResolve` applies the catalog.**

For each tool in the merged list, `ToolResolve` looks up its catalog row:

- **`record_fact`** — enabled, bound to worker → **kept**, decorated with Devon's DB override.
- **`delete_assets_by_host`** — enabled, but bound only to `auto` → **not bound to worker → dropped**.
- **`Bash`** — SDK default, **no catalog row** → **passed through**.
- **`Skill` meta-tool** — built by augment, no catalog row → passed through.
- **40 browser MCP tools** — no catalog rows (they're MCP) → **passed through**, but they're **deferred**, so their schemas will be withheld.

**Step 5 — The final tool list is a `CoreTool[]`.**

The worker sees:

- **Kept domain tools** (with Devon's overridden descriptions):
  - `record_fact`, `insert_assets`, `report_finding`, `list_assets`, `list_findings`, `get_worker_trace`, ...
- **SDK defaults**: `Bash`, `Read`, `Write`, `Edit`, ...
- **The `Skill` meta-tool** — one tool, loads skills.
- **The custom tool** `my_payload_generator`.
- **40 deferred MCP tool names** — *names only, not schemas*.

**Step 6 — The system prompt is built.**

The `DeferredInfo` says:

- `GlobalNames` = `[my_payload_generator]` (a global deferred — callable from start).
- `Deferred` = the 40 browser tools (all of them), plus the custom tool.
- `UnlockSkill` is wired to the `browser-pentest` skill.

The system prompt includes a small `<available-deferred-tools>` block with **just the names**:

```
<available-deferred-tools>
  my_payload_generator
  mcp__browser__click
  mcp__browser__type
  ... (all 40)
</available-deferred-tools>
```

Wait — did I say all 40 in the block? **No** — the skill-gated 40 are **hidden**, not advertised. Only `my_payload_generator` (a global deferred) goes in the block. The model **can't see** the 40 browser tool names.

**Corrected**: the block is:

```
<available-deferred-tools>
  my_payload_generator
</available-deferred-tools>
```

Because `globalNames` was `[my_payload_generator]` at this point — the browser tools are skill-gated, so they're not advertised.

**Step 7 — The worker runs.**

It sees the intent *"test login form for SQLi"*. It calls `Bash` to run a payload. It uses `record_fact` to record the observation. It's making progress.

**Step 8 — Later, the worker decides it needs a browser.**

The worker was told (in the skill catalog — not visible yet) that a `browser-pentest` skill exists. Actually — wait. **The `Skill` meta-tool** *does* advertise the skill by name. So the worker calls `Skill(name="browser-pentest")`.

**Step 9 — The unlock fires.**

`Skill.OnInvoke` for `browser-pentest` runs:

- `unlockSkill("browser-pentest")` adds the 40 browser tools to the `UnlockSet` → they're now **callable**.
- `RenderDeferredToolsBlock(reveal)` returns the 40 browser tool names as a block → **now the model sees their names** in the conversation.

The conversation gets a new block like:

```
<available-deferred-tools>
  mcp__browser__click  (newly unlocked)
  mcp__browser__type   (newly unlocked)
  ... (all 40)
</available-deferred-tools>
```

**Step 10 — The worker calls a browser tool.**

Now that they're unlocked, `mcp__browser__click(...)` executes. Its **full 100-line schema** is fetched, on demand, only for this call. The 39 other browser tools stay **hidden from prompt length** — only the ones actually called pay the token cost.

**Step 11 — Resume challenge.**

Suppose Devon pauses task #42 and comes back after lunch. When the worker session resumes:

- The knowledge history has a `Skill(name="browser-pentest")` call from before pause.
- `seedUnlockFromHistory` walks the messages and re-runs `unlockSkill("browser-pentest")` → the 40 tools are unlocked **again**.
- The worker can call `mcp__browser__click` immediately without re-invoking the skill.

The paused-and-resumed state is **preserved**, exactly as the model remembers.

**Step 12 — Devon tweaks the catalog.**

At 3 PM, Devon decides to **disable** `my_payload_generator` — her custom tool was misbehaving. She flips `enabled=false` in the UI.

On the **next** `ToolResolve` (next worker run), the tool gets dropped from the list. The model no longer sees it. **No restart, no re-deploy** — the catalog is live.

That's the whole system in action.

---

## Under the hood

Let's trace **one tool assembly** from top to bottom, focusing on the interaction between the augment step, the catalog, and the deferred gate.

```mermaid
sequenceDiagram
    participant W as Worker
    participant A as AugmentTools
    participant S as Server
    participant DB as Catalog DB
    participant G as Unlock Gate

    W->>A: build tools for "worker"
    A->>S: ToolAugment → fetch skills + MCP + custom
    S->>DB: agent_visibility → visible MCP servers
    S-->>A: extra tools + DeferredInfo
    A->>DB: ToolResolve → ListTools (catalog rows)
    DB-->>A: rows (enabled, agents, desc, schema)
    A->>A: drop unbound, decorate overrides
    A-->>W: final tools + UnlockSet + GlobalNames
    W->>G: call deferred tool? check UnlockSet
    G-->>W: unlocked ✅ (or rejected ❌)
```

Five participants, minimal flow. The **two DB hits** are the crux:

- **`agent_visibility`** — answers *"which extra tools does this agent see?"* (skills + MCP).
- **`tools`** — answers *"which built-in tools does this agent see, and how are they described?"*

Everything else is **pure function of those two answers**.

### Reading the assembly code

Let's look at the two most important code paths.

**The base+extra merge (`AugmentTools`):**

```go
// agent/assembly.go — simplified
if ToolAugment != nil {
    extra, def, cl = ToolAugment(ctx, agentKey)
    if len(extra) > 0 {
        out = append(append([]actool.CoreTool{}, base...), extra...)
    }
}
if ToolResolve != nil {
    out = ToolResolve(ctx, agentKey, out)
}
```

Notice two things:

1. **`base` is copied first, then `extra` is appended.** This preserves ordering — base tools (domain + SDK) come before extras. That matters when the model decides what to call first; base tools appear earlier in its tool-list summary.
2. **`out` is reassigned** by `ToolResolve`. The catalog **may filter** — some tools in `out` may be removed. Reassigning (`out = ...` instead of mutating in place) is a safety feature: **if the catalog errors and returns the original list, the caller still sees the base**.

**The catalog filter (`ToolResolve`):**

```go
// server/assembly.go — simplified
for _, t := range tools {
    row, known := byKey[t.Name()]
    if !known {
        out = append(out, t)  // MCP/skill/host → pass through
        continue
    }
    if !row.Enabled || !contains(row.Agents, agentKey) {
        continue              // unbound/disabled → drop silently
    }
    out = append(out, resolve(t, row))  // decorate with DB overrides
}
```

The three branches are worth noticing:

- **`!known`** — an MCP/skill/host tool has **no catalog row**. It passes through **untouched** — no overrides, no defaults. Its description is whatever the MCP server sent.
- **`!row.Enabled || !contains(...)`** — the **drop path**. This is the single most-important branch: it's where **"the catalog has the final say"** actually happens. Note that it's `continue` — *no error, no log*; the tool simply doesn't appear.
- **`resolve(t, row)`** — the **decorate path**. It calls `DecorateTool` from `agent/toolcatalog.go`, which returns an `overriddenTool` — a wrapper that **delegates the handler** to the original but **overrides the model-facing description and schema**.

The catalog's *four levers* (enable, bind, override, inject) all live in **these two branches** — the drop branch handles enable+bind, the decorate branch handles override+inject.

**The deferred wiring (`wireAgentAugment`):**

```go
// server/assembly.go — simplified
unlock := actool.NewUnlockSet(globalNames...)
unlockSkill := func(skillName string) {
    if s, ok := reg.Get(skillName); ok {
        for _, srv := range s.MCPs {
            unlock.Add(serverTools[srv]...)
        }
    }
}
```

Three key points:

1. **`NewUnlockSet(globalNames...)`** — this is the *first half* of the gate. Global deferred names are unlocked from the start. If `globalNames` is empty, the set starts empty.
2. **`unlockSkill`** — the function that later skills will call to add their tools. It looks up the skill by name, iterates its `mcps` field, and adds every tool from those servers.
3. **The closure identity** — `unlockSkill` is closed over `unlock` (a `*UnlockSet` pointer) and `serverTools` (a map of server-name → tool-names). Every time `unlockSkill(skillName)` is called, it mutates the *same* `UnlockSet` the harness is checking. That's how the gate **actually gates**.

### A subtle bit: what happens if the model calls an **undeferred** tool that got deferred as a side effect?

Imagine the browser server's `click` was skill-gated, but the skill was **never invoked**. The model doesn't see `mcp__browser__click` in the deferred block. If the model **guesses** the name and tries to call it anyway:

- The harness checks the `UnlockSet` → `click` is **not** in it → **the call is rejected** with a "tool not unlocked" error.
- The error message tells the model *"first load the skill that exposes this tool."*

This *gentle rejection* is much safer than allowing the call — it prevents the model from "accidentally" using a tool that a skill was meant to introduce. And the model sees an actionable error rather than a silent failure.

### The three tables that make it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `tools` | DB | catalog rows (enabled, agents, desc, schema, deferred) |
| `agent_visibility` | DB | which MCP servers and skills each agent may see |
| `UnlockSet` | Memory | runtime deferred-tool unlock state (per session) |
| `tool_calls` | DB | usage ledger (which tool called how many times) |

The critical insight: **`tools` is the *policy* layer, `UnlockSet` is the *state* layer**.

- The `tools` table says *"is this tool allowed at all, for this agent, with what description?"* — that's **static policy**.
- The `UnlockSet` says *"is this specific deferred tool unlocked *right now*?"* — that's **dynamic state** that changes as skills are invoked.

A deferred tool requires **both**: the catalog must show it's bound to this agent (policy), *and* the `UnlockSet` must have it unlocked (state). If **either** fails, the tool isn't available.

---

## Wrapping up

Let's recap what we've learned:

- **Tool Assembly** builds an agent's tool list from **six sources** (built-in domain, SDK defaults, skills, MCP servers, custom tools, host tools) — before the agent starts.
- **The Catalog** (`tools` table) is the **master access list**. Its four levers — *enable*, *bind to agents*, *override description/schema*, *inject defaults* — are the way an operator governs tools **without editing code**.
- **`ToolResolve`** is the runtime hook that applies the catalog: drop disabled/unbound tools, decorate kept ones. **MCP/skill/host tools pass through untouched** — the catalog only governs built-ins.
- **Deferred Gating** hides big schemas to save tokens. Tools come in two flavors: **global deferred** (advertised names from start) and **skill-gated** (hidden until a skill is invoked).
- **Two lists** — `Deferred` (all names, hidden behind the gate) and `GlobalNames` (the ones advertised immediately) — plus an **`UnlockSet`** are what implement the gate at runtime.
- **Unlocking** happens via **skills** — a skill's `OnInvoke` hook adds its MCP tools to the `UnlockSet` and returns them as a new deferred block.
- **History replay** (`seedUnlockFromHistory`) re-runs every `Skill` call from the message log on resumed sessions — so pausing and returning doesn't lose unlocks.

The tools the agent sees **demonstrate** what ARTEX is willing to let it do. The catalog is **policy**. The gate is **state**. Deferred is a **token-saving compromise** that balances *"the agent should know what's available"* against *"don't spend 10,000 tokens on tool schemas it won't use."*

Together they turn a list of all possible tools into **a carefully curated toolbox for this one agent, at this one moment**.

In the next chapter, we'll look at what happens **when a tool actually runs** — the checks that decide whether a call should be allowed, blocked, or shown to a human for review. That's covered in [Chapter 7: Safety Interception and Review](07_safety_interception_and_review.md).

➡️ **[Chapter 7: Safety Interception and Review](07_safety_interception_and_review.md)**

