# Chapter 8: Session Capture, Trace, and Cancellation

In [Chapter 7: Safety Interception and Review](07_safety_interception_and_review.md), we saw every tool call stop at a security desk, where rules and a human decided whether it may run. But that desk only sees *one call at a time*. It doesn't answer a broader question:

> **When an agent runs and stops — for any reason — what actually happened?**

That's this chapter.

---

## The problem: the silent black box

Alice's task #42 is running overnight. It's now 8 AM, and she opens ARTEX to check on it.

The task status says **`timeout`**. That's all she sees.

Now Alice has questions:

- ❓ *When did it stop?*
- ❓ *What was it doing right before it stopped?*
- ❓ *Did it lose any work? Are the facts it found gone?*
- ❓ *Did the model fail? Did a command hang? Did someone pause it?*
- ❓ *How many tokens did we burn before it stopped?*

Without a record, all she can do is guess. Worse — the next person to look at this task will have **none** of Alice's answers either.

This is not a new problem. **Airplanes have had the answer for decades**: the **flight recorder** (black box).

The recorder doesn't fly the plane. It doesn't steer, doesn't make decisions. But *after the fact*, it tells you **the timeline, the last action, and why the flight ended** — enough to diagnose what went wrong.

ARTEX calls its flight recorder between two names: **`captureRun`** (the wrapper) and **the activity log** (the output). Every agent run — Worker, Planner, MainAgent, Goals — goes through it, so no run is ever a black box.

Let's build it up, one concept at a time.

---

## The big picture

Before we dive in, here's what this chapter is about in one picture:

```mermaid
flowchart LR
    E["⚙️ Engine"] --> C["🎬 captureRun<br/>(flight recorder)"]
    C --> S["📦 Session<br/>(SDK events)"]
    S --> C
    C --> A["📋 Activities<br/>tool_use · text · result ..."]
    C --> X["🛡️ Intercept audit<br/>context for the judge"]
    E -- "cancel(cause)" --> C
```

Three things flow out of the recorder:

- **Activities** — the operator-visible timeline (tool calls, text, usage, and a final `result`).
- **The intercept audit context** — the same picture, passed to the security desk from Chapter 7.
- **The cancellation path** — when the engine (or a user) stops a run, the recorder knows exactly *why*.

Now let's meet each piece.

---

## Concept 1: `captureRun` — the flight recorder

Every agent in ARTEX — Worker, Planner, MainAgent, Goals, chat sessions — runs through the *same wrapper*:

```go
// captureRun wraps ANY agent run — the whole system shares this entry point.
func captureRun(ctx context.Context, opts agentcore.Options, input string,
    emit func(db.Activity)) (string, harness.TerminalReason, error) {
    s := agentcore.NewSession(opts)
    defer s.Close()
    return captureRunSession(ctx, s, input, emit)
}
```

Three things to note:

1. **The signature is tiny.** It takes the run context, the SDK options, the input string, and a callback (`emit`) that receives each activity record as it happens.
2. **It returns three values.** The final assistant text (may be empty if the run was aborted), the `TerminalReason` (why it ended), and any error.
3. **It closes the session via `defer`.** Even if the run errors, the session's temp dir and processes get cleaned up — no leaks.

The *entire rest of ARTEX* — every role we met in [Chapter 4: Agent Roles and ToolSet](04_agent_roles_and_toolset.md) — calls this one function. That's the whole point: **the recorder is the shared boundary**, so every agent's work is visible in exactly one style.

> 🧠 **Why one shared recorder?** Because a Worker and a Planner both make LLM calls, both run tools, both can be cancelled. If each built its own trace, the activities would look different from role to role — and diagnosing cross-role issues would be a nightmare. One recorder → one consistent timeline everywhere.

---

## Concept 2: The six activity records

The activity log is the *output* of the recorder. Every row is one small event in the run's life. There are six kinds:

| Kind | When it's emitted | What it carries |
| --- | --- | --- |
| **`tool_use`** | the model asks to call a tool | tool name + the input JSON |
| **`tool_result`** | the tool returned | tool name + result text + `IsError` |
| **`text`** | the model produced text (coalesced) | the whole reply snippet |
| **`thinking`** | the model thought (coalesced) | the thinking text |
| **`usage`** | the model reported token counts | input / output / cache tokens |
| **`result`** | the run ended | terminal summary + final totals |

Let's see how the recorder *switches* between them. Under the hood, it just matches the event kind from the SDK:

```go
switch ev.Kind {
case harness.KindToolUse:      emit(db.Activity{Kind: "tool_use",   ...})
case harness.KindToolResult:   emit(db.Activity{Kind: "tool_result", ...})
case harness.KindText:         addDelta("text", ev.Text)
case harness.KindThinking:     addDelta("thinking", ev.Text)
case harness.KindUsage:        emit(db.Activity{Kind: "usage",      ...})
case harness.KindResult:       emit(db.Activity{Kind: "result",     ...})
}
```

Each branch corresponds to one row in the table above. **The `result` row is special** — it's always written, even on failure or cancellation. It's the last entry in the flight log, and it carries the *why it ended*.

> 💡 **Beginner's tip**: think of the activity log as an event stream — a sequence of "this happened" rows, in order. The UI reads them top to bottom. When debugging, scroll to the bottom: the last `tool_use` before a "silence" is usually where things went wrong.

---

## Concept 3: Coalescing streaming fragments — "glue the sentence back together"

Here's a subtlety worth pausing on.

LLM replies arrive **in fragments**. When the model writes *"classic SQLi works"*, the SDK might send it as ten tiny events:

```
"cl", "ass", "ic ", "SQ", "L", "i ", "work", "s"
```

If we wrote one activity row **per fragment**, Alice's activity log would have ten tiny rows per sentence. That's ugly, wasteful, and hard to read.

So the recorder **buffers** fragments into a single string, and only **flushes** when something changes — the kind switches (text → thinking), a tool call happens, or the run ends:

```go
// addDelta appends a streaming fragment to a buffer.
// It only flushes when the KIND changes, so a whole sentence
// gets glued back together before the row is written.
func addDelta(kind, text string) {
    if tkind != "" && tkind != kind {
        flush()
    }
    tkind = kind
    tbuf.WriteString(text)
}
```

Two things to notice:

- **`tkind`** — the current buffered *kind* (either `"text"` or `"thinking"`). When a new fragment has the *same* kind, we just append. When it changes, we **flush** first — the previous whole message becomes one row.
- **`tbuf`** — the string buffer. Contents accumulate until `flush()` turns it into a `db.Activity{Kind: tkind, Summary: ..., Detail: s}`.

So a sentence that arrives as eight fragments becomes **one** activity row. If the model thinks, then speaks, the log shows *one thinking row*, then *one text row* — a clean timeline.

`flush()` is also called:

- **On tool_use / tool_result**, so the reasoning text before a tool call shows separately.
- **On the terminal `KindResult`**, so the last text is never dropped.
- **On a provider error**, so the partial output is still preserved.

The bottom of the loop has a `flush()` safety call — no fragment can be lost if the stream just ends without a terminal event.

---

## Concept 4: The in-flight tool trace — "the last action"

Now the important piece for diagnosing *hangs*.

Imagine a run stops. What tool was it running at that moment? That's often **the single most useful fact** in the whole story: *"Bash was running `python3 exploit.py` for 43 seconds and hadn't returned."*

The recorder tracks this with a tiny struct called **`runTrace`**:

```go
// runTrace remembers the latest tool call so an interrupted run can say:
// "Bash (nmap -p- 10.0.0.1) was still running when we stopped."
type runTrace struct {
    id, name, input string
    at              time.Time
    pending         bool  // true = started, no result yet
}
```

Two methods drive it:

- **`start(id, name, input)`** — called on every `KindToolUse`. Sets `pending = true`, records *when*.
- **`done(id)`** — called on every `KindToolResult`. Only marks `pending = false` if the **id matches** — so an *earlier* tool's result doesn't accidentally clear a *newer* tool's pending flag.

Why does that matching matter? Because a model might call two tools and the SDK could return results in unpredictable order. If we naively said *"any tool result = no pending tools"*, we'd clear the flag too early. The `id` comparison keeps the tracking honest.

Now when the run stops mid-tool, `pending == true` — and `terminalText` can write:

```
- **中断时正在执行的工具**: `Bash`（已运行 43s，**未返回结果**）
    {"command":"python3 exploit.py"}
```

That's a **single line** that answers *"what was it doing?"* — which is often all Alice needs to know.

> 🧠 **Analogy**: a workshop has a board showing *"tools currently checked out."* When the shop stops for the day, the board tells you exactly which tool was still in someone's hand — and which one never came back.

---

## Concept 5: Terminal reasons — "why did it end?"

The SDK always ends a run with a **`TerminalReason`** — an enum saying how the run finished. The recorder turns it into a friendly hint.

There are **eleven** possibilities in the harness, but the six you'll see most are:

| Reason | What it means (in plain English) |
| --- | --- |
| `completed` | the model finished normally — but won't say anything |
| `max_turns` | hit the step limit; SDK wrapped up |
| `timeout` | hit the wall-clock budget; SDK wrapped up |
| `model_error` | the LLM call failed (network / auth / rate limit) |
| `aborted_streaming` | the run was cancelled while the model was still typing |
| `aborted_tools` | the run was cancelled while a tool was running |

The recorder keeps a lookup table of **all** of them:

```go
// Every terminal reason has one line explaining it to a human.
var reasonHint = map[harness.TerminalReason]string{
    harness.ReasonMaxTurns:  "达到步数上限(MaxTurns)：SDK 已执行收尾并写回事实和资产...",
    harness.ReasonTimeout:   "达到单次运行的墙钟预算(MaxDuration)：到点会打断在跑的工具...",
    harness.ReasonModelError:"模型或 API 调用失败...",
    // ...
}
```

When the run ends with no final text (which is common with `aborted_tools`, `timeout`, or `max_turns`), the recorder calls `terminalText(...)` to build a **two-part output**:

- A **short summary** (fits in one line, e.g. `（运行被中断：任务超时收尾的等待时间已用尽；停在工具执行阶段…）`).
- A **detailed Markdown block** with:
  - **终态** — the reason label (`aborted_tools`, `model_error`, …)
  - **中断原因** — the cancellation cause (see Concept 6)
  - **底层错误** — the underlying `err` if any
  - **已执行**: N 轮 — how many turns it got through
  - **本次运行耗时** — elapsed wall time
  - **累计 token**: input / output / cache — the bill
  - **中断时正在执行的工具** — the in-flight tool from `runTrace`

This is the *récit* of a run — the full flight-log summary in one Markdown block. The UI shows it as the last activity row of a session.

---

## Concept 6: Cancellation with a cause — "why was I stopped?"

Now the deep part. A run can stop not because it finished, but because *something stopped it*.

Maybe the user paused the task. Maybe the user **deleted** it. Maybe the goal was met. Maybe a Worker was **killed by the Planner**. Maybe the server is **shutting down**. Maybe the task **timed out**.

Each of those is a **different story** — and the cleanup code needs to know which one to run:

- `paused_by_user` → return the intent to `open`, so resume can redo it.
- `killed_by_planner` → mark the intent `stopped`, don't redo.
- `task_deleted` → drop results, no with-recovery.
- `goal_met` → keep facts, stop in-flight workers.

Plain `context.Canceled` can't carry that. So ARTEX uses **`context.WithCancelCause`** — a Go feature that lets you attach a *named reason* to a cancellation.

### `AbortCause` — the named reason

Every cancellation site attaches an **`AbortCause`** — a small struct with three fields:

```go
// AbortCause names WHY the context was cancelled.
type AbortCause struct {
    Code  string  // "paused_by_user"
    Short string  // "用户暂停了任务"  — the one-line summary
    Text  string  // full paragraph explaining the situation
}
```

The recorder defines a **fixed set** of them, one per cancellation site. A few you'll see often:

| Code | When it fires |
| --- | --- |
| `paused_by_user` | `POST /api/tasks/{id}/control` with `action=pause` |
| `task_deleted` | `DELETE /api/tasks/{id}` installed its delete barrier |
| `goal_met` | the Planner declared the goal met |
| `killed_by_planner` | the Planner called the `kill_work` tool on this intent |
| `work_paused_by_user` | the user paused a *specific* Worker intent |
| `shutdown` | the process got `SIGINT` / `SIGTERM` |
| `run_hard_timeout` | the run's hard backstop fired |
| `settle_drain_timeout` | the task timeout's 90s drain didn't finish in time |

Notice the pattern: **every cancellation path in the codebase has a name**. `grep canceled` will find none that don't have a corresponding `AbortCause` — the test `TestAbortCausesAreWellFormed` enforces uniqueness and minimum-length text on every entry.

### `AbortReason` — reading the cause back

When the recorder wants to explain why a run stopped, it calls **`AbortReason(ctx)`**:

```go
// AbortReason reads the named cause back out of a cancelled context.
func AbortReason(ctx context.Context) (code, short, text string, ok bool) {
    c := context.Cause(ctx)
    if c == nil { return "", "", "", false }  // not cancelled
    var ac *AbortCause
    if errors.As(c, &ac) { return ac.Code, ac.Short, ac.Text, true }
    // fallback: deadline_exceeded, canceled_no_cause, other ...
}
```

Three branches:

1. **The named cause was attached** (`*AbortCause`) → return its code/short/text. This is the *good* path — full story.
2. **A plain `context.DeadlineExceeded`** → return `code="deadline_exceeded"`. *"The caller set a deadline but didn't attach a named cause."*
3. **A plain `context.Canceled`** → return `code="canceled_no_cause"`. A *diagnostic* fallback — this means a caller forgot to name its reason.

Branch 3 exists precisely so that **forgotten cancellations show up loudly** in the log instead of silently hiding. If you ever see `canceled_no_cause` in a terminal detail, you've found a **missing** `AbortCause` — a small contribution to the codebase discipline.

### Where it lands in the flight log

When the run ends with `aborted_tools` or `aborted_streaming`, `terminalText` pulls the cause into the detail block:

```
- **中断原因** (`task_timeout_settling`): 任务到达 timeout 后等待正在运行的 Worker 优雅收尾，
  但 90 秒 drain 宽限仍不足，因此执行硬取消...
```

A single line explains **why** to a human who never touched the code.

> 🧠 **Why bother with all this naming?** Because *"the run was cancelled"* is almost never enough to diagnose a problem. *"The run was killed by the Planner because the direction was wrong"* — that's' the actual answer Alice can act on.

---

## Concept 7: Run budgets — "how long am I allowed to run?"

The recorder has two clocks to watch:

- **The run's own budget** — the `MaxDuration` passed in the SDK options for *this* agent run.
- **The task's deadline** — the task-level timeout from [Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md) — an *absolute* wall-clock time (e.g. `23:59:59 UTC`).

The tricky part: which one wins?

**Whichever is shorter.** If the run's own budget is 30 minutes and the task has 5 minutes left, the run gets **5 minutes** — not 30. Otherwise, a single long run could **overstay the task deadline** and leave orphaned work after the timeout.

That folding is done by a small helper called `clampMaxDuration`:

```go
// clampMaxDuration folds the task's deadline into this run's own budget.
func clampMaxDuration(deadlineUnix int64, ownBudget time.Duration) (time.Duration, bool) {
    if deadlineUnix <= 0 { return ownBudget, false } // no deadline → no clamping
    remaining := time.Until(time.Unix(deadlineUnix, 0))
    if remaining < time.Second { remaining = time.Second }
    return remaining, true  // the task deadline always binds
}
```

Three things to notice:

1. **`deadlineUnix <= 0`** — the "no task timeout" case. Returns the own budget unchanged.
2. **`remaining < time.Second`** — the **floor**. Go's harness treats `MaxDuration = 0` as "unlimited" — so we never pass a value of 0 or below. The floor is 1 second.
3. **The returned `clamped` boolean** — tells the run *"the task deadline is the binding constraint"* — so it can use the right *wrap-up words* (task-timeout vs run-timeout).

The `TaskClock` struct carries **two more** small bits of state into the run:

- **`DeadlineUnix`** — the task's absolute deadline.
- **`Final`** — a flag saying *"this is the coordinator's final planner round"* (from [Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md)).

The recorder reads `TaskClock` from the context — via the same `WithTaskClock` / `taskClockFrom` pattern used for `RunInfo` — and clamps accordingly.

### The hard-timeout backstop

The soft budget above is what the harness *tries* to enforce. It's not a guarantee:

- The SDK can **talk** about wrapping up — but if a tool is genuinely stuck (an infinite `curl` or a frozen `python`), the SDK can't force it to return.
- So there's also a **hard timeout** (`AbortRunHardTimeout`) — a *deadline that cannot be argued with*. It kills the whole run **after** the soft budget plus a grace window has expired.

That's why `run_hard_timeout` is the *named* cause with a hint that says *"check the last unfinished tool"*. It is the strongest signal that something went wrong.

> 🧠 **Analogy**: the soft budget is the *"five-minute warning"* bell — the meeting should wrap up. The hard timeout is the *fire alarm* — the building is being evacuated *now*.

---

## Concept 8: Usage that survives a failure

Here's a subtle but **very important** point that trips up beginners.

Suppose a run gets cancelled partway through (the user paused it at 2 AM). What happens to the **token count**?

**Naive answer**: "The run didn't finish — so we don't know how much it cost. Just discard it."

**ARTEX's answer**: *"No! The model already reported usage — we captured it."*

Look at the test file's two bedrocks:

- `TestCaptureRunPersistsUsageOnProviderFailure` — the provider sends `input 11 / output 7 / cache_read 3 / cache_write 2` *before* it errors out. The recorder captures those numbers and *still writes a `result` row* with them.
- `TestCaptureRunPersistsUsageOnCancellation` — the run is cancelled mid-stream after emitting the same numbers. Same result: the `result` row carries them.

How does that work? The recorder keeps a **`lastUsage`** pointer, updated on every `KindUsage` event:

```go
// lastUsage tracks the most recently reported token counts —
// so the final result row still carries them if the run aborts.
if ev.Usage != nil {
    u := *ev.Usage
    lastUsage = &u
}
```

Then on the **error/abort paths**, the result row is built with `activityWithUsage(...)`:

```go
// Even on error, we still flush the last-known usage —
// so the bill is complete.
rec(activityWithUsage(
    db.Activity{Kind: "result", IsError: true, Summary: "执行出错: " + err.Error()},
    lastUsage))
```

The `activityWithUsage` helper simply copies the four token fields from the `llm.Usage` pointer into the `db.Activity` struct. If it's `nil`, it returns the activity unchanged — no panic.

> 💡 **Why does this matter?** Because you can't audit *"was this task expensive?"* if failures and cancellations silently lose their token counts. The usage is a fact — it happened whether the run finished or not. Recording it on *every* path keeps the bill **complete**.

---

## Alice's morning mystery, solved

Let's return to Alice and her `timeout` task. It's 8 AM. She opens the activity view.

**What she sees:**

The last two rows in the task's activity log:

```
1. tool_use       Bash  {"command":"python3 exploit.py --mode=blind"}
   ─ [43 seconds pass with no tool_result] ─
2. result         （运行被中断：任务超时收尾的等待时间已用尽；停在工具执行阶段，
                   已运行 7 轮 / 12m30s，未完成）
```

Expanding the `result` row, she reads:

- **终态**: `aborted_tools`
- **中断原因** (`settle_drain_timeout`): *"任务到达 timeout 后等待正在运行的 Worker 优雅收尾，但 90 秒 drain 宽限仍不足，因此执行硬取消..."*
- **中断时正在执行的工具**: `Bash`（已运行 43s，**未返回结果**）
- **已执行**: 7 轮模型回合
- **本次运行耗时**: 12m30s
- **累计 token**: 输入 1,200 / 输出 340 / 缓存读 0 / 缓存写 0

**What Alice now knows — in one glance:**

1. **Where it stopped** — `Bash` was running `python3 exploit.py --mode=blind`.
2. **Why it stopped** — the task's deadline hit; the 90s drain couldn't finish this Worker; it was hard-cancelled.
3. **What was lost** — probably nothing important: the previous 6 turns' facts were already written (and the SDK had 90 seconds to write them).
4. **What to do** — increase the task timeout, or add a shorter per-run `MaxDuration` so this kind of hang doesn't steal the whole budget next time.

Without the flight recorder, Alice would have *nothing* — just an empty `timeout` status. With it, she has a **complete story** and a concrete next step.

She scrolls up to see earlier turns — each is one row: `tool_use`, `tool_result`, `text`, `thinking`, `usage`. She can follow the run turn by turn like a book.

That's the goal of the whole chapter.

---

## Under the hood

Let's watch one cancelled run from start to finish.

```mermaid
sequenceDiagram
    participant E as Engine
    participant C as captureRun
    participant S as Session
    participant P as Provider
    participant A as Activities

    E->>C: captureRun(ctx, opts, input, emit)
    C->>S: NewSession + Prompt
    S->>P: stream request
    P-->>S: message_start (input=13, cache_read=5)
    S-->>C: text delta "已生成的半段"
    C->>C: buffer delta
    P-->>S: message_delta (output=9, cache_write=4)
    S-->>C: usage event
    C->>C: remember lastUsage = (13,9,5,4)
    E->>E: cancel(AbortPausedByUser)
    E-->>C: ctx.Done()
    C->>A: emit result (terminal text + usage 13/9/5/4)
```

Five participants, one clean story. The **cancel path** is the interesting bit:

1. Somebody (the Engine, a HTTP endpoint, the user) calls `cancel(AbortPausedByUser)` on the context.
2. `ctx.Done()` fires inside `s.Prompt`'s event loop.
3. `s.Prompt` yields an error — the recorder checks `ctx.Err() != nil` — and takes the **abort branch** instead of the **provider-error branch**.
4. The abort branch builds a `terminalText` from the *cause* and emits its `result` activity, carrying `lastUsage`.

So *"the user paused"* becomes *"the flight record says: paused by the user, was in a tool, at minute 11, cost 22 tokens."*

Now let's look at the code — piece by piece, all from `agent/capture.go`.

### Step 1 — wrapping the run with an intercept trace

The very first line of `captureRunSession`:

```go
ctx, auditTrace := intercept.WithTrace(ctx, input, approvalHistory(s.Messages()))
defer auditTrace.Finish()
```

That small line is what **stitches together** the recorder and the security desk from [Chapter 7: Safety Interception and Review](07_safety_interception_and_review.md). The `auditTrace` is the object that later feeds the intercept judge — it captures the *user message* and the *conversation context* around any tool call that got asked about.

Three things and you're done:

- **`WithTrace`** — installs the trace into the context.
- **`defer auditTrace.Finish()`** — always closes the trace, even on panic.
- The `approvalHistory(s.Messages())` — the *current* conversation, so the judge can look at what the analyst said.

### Step 2 — the event loop

The heart of the recorder is a **single `for` loop over `s.Prompt`'s event stream**:

```go
for ev, err := range s.Prompt(ctx, input) {
    if err != nil {
        flush()
        if ctx.Err() != nil { /* ABORT branch */ }
        /* else PROVIDER-ERROR branch */
    }
    switch ev.Kind { /* ... emit one activity ... */ }
}
```

Three structural facts to notice:

1. **`for ev, err := range`** — Go's `iter.Seq2` streaming iterator (from `norma/llm`). One loop = one turn of the agent.
2. **`flush()` first** — before handling any error, we make sure the current text buffer isn't lost.
3. **Two error branches**:
   - **`ctx.Err() != nil`** — the run was *cancelled*. Emit a `result` with `terminalText` (the *cause* is available), carrying `lastUsage`. Return `ctx.Err()`.
   - **`ctx.Err() == nil`** — the *provider* failed (network, rate limit, auth). Emit a `result` with `IsError: true`, also carrying `lastUsage`. Return `err`.

The two branches are the difference between *"the user said stop"* and *"the model said stop."* Both end the run — but the operator should know which happened.

### Step 3 — the event switch

Inside the switch, each event kind produces its one activity. Two of the trickier branches:

**`KindToolUse`** — the model wants a tool. We emit a `tool_use`, **but we also track the tool's `id` in `toolNames`** so the *result* can label itself:

```go
toolNames[ev.ToolUse.ID] = ev.ToolUse.Name   // "tu_1" → "Bash"
lastTool.start(ev.ToolUse.ID, ev.ToolUse.Name, in)  // in-flight tracker
rec(db.Activity{Kind: "tool_use", Tool: ev.ToolUse.Name, ...})
```

Later, when `KindToolResult` arrives, the recorder looks up `toolNames[ev.ToolResult.ToolUseID]` — that's how the tool_result row knows `Tool: "Bash"` even though the SDK only sent *the id*, not the name.

**`KindResult`** — the last event. This is where the **finalText**, **reason**, and **final usage** are all captured, and the `result` activity is emitted:

```go
if ev.Terminal != nil {
    finalText = ev.Terminal.Text
    reason    = ev.Terminal.Reason
    u := ev.Terminal.Usage
    rec(db.Activity{Kind: "result", IsError: ev.Terminal.Err != nil,
        Summary: ..., Detail: ..., InputTokens: &u.InputTokens, ...})
}
```

Note the de-dup nuance: the recorder **drops the buffered tail** when it equals `Terminal.Text`. Otherwise, the final answer would appear *twice* — once as a `text` activity, once on the `result` row. The check is `tkind == "text" && strings.TrimSpace(tbuf.String()) == strings.TrimSpace(ev.Terminal.Text)` — simple and correct.

### Step 4 — `firstLine` and Unicode safety

The recorder caps summaries with `firstLine(s, 200)`:

```go
func firstLine(s string, max int) string {
    s = strings.TrimSpace(s)
    if before, _, found := strings.Cut(s, "\n"); found { s = before }
    if utf8.RuneCountInString(s) > max { s = string([]rune(s)[:max]) + "…" }
    return s
}
```

Three small decisions that matter:

- **Stop at the first newline** — the summary should fit on one line.
- **Count in *runes*, not bytes** — so a Chinese text isn't split mid-character. The test `TestFirstLineCapsByRuneNotByte` guards this.
- **Cap at `max` characters + `…`** — the cap is what makes summaries writeable to a short DB column.

Without this, a 2-million-character tool output would end up as the `Summary` field, and every list page in the UI would slow to a crawl.

### Step 5 — a bonus: `captureRunSession`

There's a variant — `captureRunSession` — that takes an **existing** `*Session` instead of creating one. That's used for one specific case:

> **A settlement round** (from [Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md)) that reuses the worker's *accumulated context* after the main run hit `max_turns`.

The caller's session already has *miles* of context accumulated — the intent, the previous turn's facts, the tool history. Instead of starting fresh, the recorder wraps one more `Prompt` on the same session and continues from where the previous run left off.

### The state that makes it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `tbuf` + `tkind` | `captureRunSession` (locals) | the current text buffer + its kind, for coalescing |
| `toolNames` | local map | tool_use id → name, for labelling tool results |
| `lastTool` | `runTrace` | the most recent tool call (id, name, input, at, pending) |
| `lastUsage` | local pointer | the freshest token counts — survives abort |
| `auditTrace` | `intercept` (from ctx) | the conversation context for the intercept judge |
| `reason` | local enum | the harness's `TerminalReason` — set on `KindResult` |

That's the *whole* state — one small struct and a few locals. The recorder isn't stateful across runs; every run starts a fresh record.

### Where each piece lives

| Concept | File | Where to look |
| --- | --- | --- |
| `captureRun` / `captureRunSession` | `agent/capture.go` | the two entry points, event loop, `addDelta` / `flush` |
| `firstLine`, `blocksText` | `agent/capture.go` | summary formatting / tool-result text extraction |
| `approvalHistory` | `agent/capture.go` | the conversation → intercept context |
| `runTrace` | `agent/terminalreason.go` | `start` / `done`, the in-flight tool |
| `terminalText` | `agent/terminalreason.go` | summary + Markdown detail block |
| `reasonHint` | `agent/terminalreason.go` | terminal reason → human-friendly hint |
| `AbortCause`, `AbortReason` | `agent/cancelcause.go` | named cancellation reasons |
| `TaskClock`, `clampMaxDuration` | `agent/taskclock.go` | the run's budget, clamped to the task deadline |
| `RunInfo`, `WithRunInfo` | `agent/runinfo.go` | run attribution (task id, intent id, session id) |
| Usage-on-abort tests | `agent/capture_usage_test.go` | the two `TestCaptureRunPersistsUsage...` tests |
| Cause tests | `agent/terminalreason_test.go` | `TestAbortReasonFallbacks`, `TestAbortCausesAreWellFormed` |

### A couple of code moments worth pausing on

**1. Why `RunInfo` is attached to the context, not passed as a parameter.**

Look at the `RunInfo` struct:

```go
type RunInfo struct {
    TaskID        int64
    ExplorationID int64
    IntentID      int64
    SessionID     string
}
```

The comment in `runinfo.go` is refreshingly honest:

> *"Tool assembly only receives (ctx, agentKey) — the task/exploration ids live in the caller's arguments, not the ctx — so anything wired at assembly time has no way to attribute a call to a task."*

That's why `RunInfo` exists: it's a **thread-local**, conveyed by the context, so tools that don't take task ids as parameters still *know which task they're working for*. The recorder attaches `RunInfo` before calling the SDK. Later, other layers can `RunInfoFrom(ctx)` and know the task.

It's the same pattern as `TaskClock` — attach the metadata to the context, let downstream read it. Small stack, big payoff in decoupling.

**2. Why every abort cause has a text that's longer than its short form.**

The test `TestAbortCausesAreWellFormed` enforces:

```go
case utf8.RuneCountInString(abort.Text) <= utf8.RuneCountInString(abort.Short):
    t.Errorf("%s detail must be longer than short text", abort.Code)
```

That seems trivial — but it's a rule with teeth. It forces the *author* of every cause to write **two texts**: a **short** one for inline summaries, and a **longer** explanation for the detail block. If a future cause is added with just a code and no explanation, this test fails — the author must *write* the human-readable message before their code lands.

Small enforcement, huge readability payoff.

---

## Wrapping up

Let's recap what we've learned:

- **The recorder** — every agent run (Worker, Planner, MainAgent, Goals) is wrapped by **`captureRun`**, which turns raw SDK events into a readable **activity log**. This is the flight recorder: it doesn't steer the plane, it preserves the timeline.
- **Six activity kinds** — `tool_use`, `tool_result`, `text`, `thinking`, `usage`, `result`. Every tool that's called, every reply that's produced, every token that's billed — they all appear in the log.
- **Coalescing** — streaming deltas are buffered and only flushed when the kind changes (text → thinking, text → tool_use), so a sentence isn't chopped into ten rows.
- **The in-flight tool** — `runTrace` remembers *which tool was pending* when a run stopped. The `terminalText` detail block names it, including *how long it had been running* and *its exact arguments*.
- **Terminal reasons** — the harness declares *why* a run ended (`completed`, `max_turns`, `timeout`, `model_error`, `aborted_tools`, …). Each has a hint, so a human reading the log knows what it means.
- **Cancellation with a cause** — instead of a bare `context.Canceled`, ARTEX attaches a named **`AbortCause`** (`paused_by_user`, `task_deleted`, `goal_met`, `killed_by_planner`, …). The recorder reads it back via `AbortReason` and writes it into the terminal detail — so *"why did it stop"* is a real answer, not a shrug.
- **Run budgets** — a run's own `MaxDuration` is folded against the **task deadline** (`clampMaxDuration`) so a run never overstays its welcome. A hard timeout backstop (`run_hard_timeout`) kills the run if a tool genuinely hangs.
- **Usage survives failure** — `lastUsage` is captured on every `KindUsage`, and *every* exit path (normal, error, abort) writes the final token counts into the `result` row. **The bill is always complete.**

Every piece has a job:

- **`captureRun`** — turns black boxes into flight logs.
- **`runTrace`** — answers *"what was it doing when it stopped?"*
- **`TerminalReason`** — answers *"how did it stop?"*
- **`AbortCause`** — answers *"why did it stop?"*
- **`TaskClock`** — answers *"how much time was left?"*
- **`lastUsage`** — answers *"how much did it cost?"*

Together, they turn *"the task ended"* into a complete, human-readable story that an analyst can act on the next morning.

In the next chapter, we'll look at another record layer — **traffic** — how request and response bytes get captured, hashed, and bound to findings as evidence, so a bug is never just an assertion but a **retraceable proof**.

➡️ **[Chapter 9: Traffic Recording and Evidence Binding](09_traffic_recording_and_evidence_binding.md)**

