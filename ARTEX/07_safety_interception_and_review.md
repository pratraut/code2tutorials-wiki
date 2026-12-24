# Chapter 7: Safety Interception and Review

In [Chapter 6: Tool Assembly, Catalog, and Deferred Gating](06_tool_assembly_catalog_and_deferred_gating.md), we carefully assembled each agent's toolbox — deciding *which* tools it sees, and *when* they unlock. But there's an important gap between **holding a tool** and **being allowed to fire it**.

Holding a tool is like being handed a key. That doesn't mean you can walk up to *every* door in the building and open it. Something has to check: *is this specific action okay, right now, on this target?*

That's what this chapter is about.

---

## The problem: the loaded tool

Alice's worker #1 has just claimed an intent: *"Clean up test files from previous probes."* The worker thinks of a command:

```bash
rm -rf /var/www/html
```

The worker's intent was modest — remove a `test-uploads` folder. But the actual command it typed wipes **the entire web root**.

Or the worker could call another tool and send:

```bash
UPDATE accounts SET balance = 0
```

Or:

```bash
systemctl stop nginx
```

Every one of those would be **devastating** to the target's real business — and there'd be nobody around at 2 AM to stop it.

**The question this chapter answers**: what stands between a Worker's tool call and the *real world*?

**The answer**: a **building security desk**. Every tool call must stop at the desk, show its ID (the tool name and full arguments), and get a decision — *allow*, *deny*, or *ask a human* — before continuing.

---

## The central use case

Let's make this concrete. Alice's Worker is about to call the `Bash` tool:

```
Tool: Bash
Arguments: { "command": "rm -rf /var/www/html" }
```

Here's the checklist we want to be true:

1. ✅ The call has been **checked** by rules (allow / deny / ask) before running.
2. ✅ If no rule matched, an **LLM judge** gets a chance to classify it.
3. ✅ If anything said *ask*, a **human** sees the exact request on their dashboard.
4. ✅ Every decision — allow, deny, ask, human-approved, timed-out — is **recorded**.
5. ✅ If it was allowed and *then* ran, we know **whether it succeeded or failed** — not just what we decided.
6. ✅ The Worker's *tool_result* says clearly *"ARTEX platform blocked this"* — not *"the target's firewall blocked this"*.

Every concept in this chapter makes one line of that checklist true.

---

## Concept 1: The Guard Hook — the security desk at the door

The first layer of defense is a **hook**. A hook is a callback that an agent harness calls **before** and **after** every tool use.

- **`PreToolUse`** — runs *before* the tool executes. Can **block** or **allow**.
- **`PostToolUse`** — runs *after*. Observes the result.

ARTEX's `Guard` registers **both** on every agent session. From that point on, no tool call can slip past without the desk seeing it.

```go
// guard/guard.go — simplified
func newGuard(ic *intercept.Interceptor) *Guard {
    g := &Guard{interceptor: ic}
    g.reg = hook.NewRegistry().
        On(hook.PreToolUse, g.preToolUse).
        On(hook.PostToolUse, g.postToolUse)
    return g
}
```

Two `.On(...)` lines — that's the entire wiring. Every tool call in this session now flows through `preToolUse` first.

> 🧠 **Analogy**: the security guard stationed at the building entrance. Everybody entering the building has to walk past the guard *once*. The guard doesn't stop you for the whole day — but *every* visit starts with a check-in.

And the guard's first job is **recording** — it logs the tool name and, if it can extract one, the shell command:

```go
// guard/guard.go — simplified
func (g *Guard) preToolUse(ctx context.Context, ev hook.Event) hook.Result {
    var cmd string
    switch ev.ToolName {
    case "Bash", "shell_open":
        var in struct{ Command string `json:"command"` }
        _ = json.Unmarshal(ev.Input, &in)
        cmd = in.Command
    }
    g.record(ev.ToolName, "allow", "", cmd) // provisional record
    return g.applyIntercept(ctx, ev)        // the real check
}
```

The `record(...)` line appends to an in-memory `AuditEntry` log with a **time, tool name, and command** — a lightweight, in-process trail. Then `applyIntercept` does the actual safety work.

> 💡 **Why record first, then check?** Because the audit log should show *"this call arrived"* even if it was immediately blocked. The **initial** action is always recorded — the **final** action is decided in the next step.

---

## Concept 2: The Intercept Layer — three answers from rules

The Guard's real job is delegated to the **Interceptor**. That's a component with a single responsibility: *decide what should happen to this specific tool call*.

It can return **three possible answers**:

| Answer | Meaning | Effect on the Worker |
| --- | --- | --- |
| `allow` | Proceed | The tool runs normally. |
| `deny` | Block | The tool is *not* called. The Worker sees a "blocked" message. |
| `ask` | Ask a human | The Worker *pauses* while a pending approval record is created and the user decides. |

### When does a tool enter the intercept layer?

Not every tool call goes through the desk. A safe tool like `Read` probably doesn't need review every time. The Interceptor has a **configurable set** of "watched" tools:

```go
// intercept/intercept.go — simplified
var defaultEnabledTools = []string{
    "Bash", "WebFetch", "web_search",
    "shell_open", "shell_send",
    "Write", "Edit", "MultiEdit",
}
```

If a tool **isn't** in this list, it goes straight through — no rules, no judge, no ask. That's the default set: the **sensitive tools** — anything that writes files, runs shell commands, or calls out to the internet.

An operator can **edit** the set from the UI (`SetEnabledTools`), so you can add a custom MCP tool to the "watched" list or remove something that's making noise.

```go
// guard/guard.go — simplified
if !g.interceptor.IsToolEnabled(ev.ToolName) {
    return hook.Result{} // not watched → let through untouched
}
```

This one `return` is the **off-ramp** — tools outside the watchlist skip the whole system.

---

## Concept 3: The rule layer — matching and priority

Now the tool is in the watched set. Next, the Interceptor asks: **does any rule match**?

A **rule** is a small row in the `intercept_rules` table. Every rule has:

- **match_target** — `tool_name` (match the tool's name) or `tool_input` (match the JSON arguments)
- **match_type** — `string` (substring) or `regex` (regular expression)
- **pattern** — the string or regex to look for
- **action** — `allow`, `deny`, or `ask`
- **priority** — higher numbers are checked first

A couple of example rules:

| Name | Match target | Pattern | Action |
| --- | --- | --- | --- |
| `block-rm-root` | `tool_input` | `rm -rf /` | **deny** |
| `ask-drop-table` | `tool_input` | `DROP\s+TABLE` | **ask** |
| `allow-read-only-bash` | `tool_name` | `Bash` | **ask** |

The **priority** column decides the order — highest priority first. The Interceptor walks the rule list, top to bottom, and stops at the **first match**:

```go
// intercept/intercept.go — simplified
for _, r := range rules {
    if ruleMatches(r, toolName, input) {
        return Decision{Action: r.Action, Message: r.Message,
            RuleID: r.ID, TimeoutEnabled: r.TimeoutEnabled}, true
    }
}
return Decision{}, false // no match
```

Three things to notice:

1. **First match wins** — a rule at priority 100 stops the search before a rule at priority 50 gets a turn.
2. **A `false` return means "no rule matched"** — the call is *not yet decided*, and we fall through to the judge (Concept 4).
3. **The returned `Decision`** carries the rule's action and, optionally, timeout settings for `ask` rules.

### Rules can also time out

An `ask` rule can carry a **timeout** — *"if the human doesn't decide within 60 seconds, do X"*. That way, a worker never gets stuck forever when the approver is asleep.

```sql
-- timeouts travel with the decision
TimeoutEnabled bool
TimeoutSeconds int
TimeoutAction  string  -- "allow" | "deny"
```

This makes `ask` usable in unattended tasks. *"Ask a human — but if none answers in 5 minutes, assume they said no"* is a very common pattern.

---

## Concept 4: The LLM fallback judge — when no rule matches

Now the interesting case. The call *is* in the watched set, but **no rule matched**.

*Allow it automatically? Not safe. Deny it automatically? Not fair.*

The rule table only covers what you **thought to write down**. It won't foresee every command a creative Worker might try. That leaves a huge grey zone.

**The LLM fallback judge** fills that grey zone. It's a second opinion — a model asked *"classify this one call into allow/ask/deny, using these rules."*

### When it runs

The judge runs **only on the no-rule-matched path**. It's a *fallback*, not a first choice — you don't pay the LLM cost when a rule already has an answer.

```go
// guard/guard.go — simplified
dec, matched := g.interceptor.Match(ev.ToolName, ev.Input)
if !matched {
    d, judged := g.interceptor.Judge(ctx, ev.ToolName, ev.Input)
    if !judged { return hook.Result{} } // judge disabled → default behavior = allow
    dec = d
}
```

If `Judge` returns `judged=false`, the judge is disabled — the call **passes through** (the historic default behavior). Turning the judge off is an opt-out, not an opt-in.

### The judge's prompt — the strict contract

The judge gets **a very specific system prompt** — the tool name, the arguments, and a **classification playbook** called `DefaultJudgePrompt`.

The playbook is written for **authorized pentesting** — its central question:

> *Does this call cause **direct, hard-to-undo damage** to the target's **real assets**?*

The judge's rules boil down to:

- **DENY** — real, irreversible damage: delete real business data, change a real password, restart a service in production, run a DoS flood, tamper with server config. (Rules **D1–D6**.)
- **ALLOW** — normal offensive / recon activity: SQLi payloads, XSS, file reads (even `/etc/shadow`), scanning, normal weak-password brute-force, normal test data creation. (Rules **A1–A6**.)
- **ASK** — genuinely **undecidable** — the action looks like a write, but we can't tell from the arguments if it targets production or test data.

### The strict output contract

The judge must reply in a **very specific JSON shape** — no prose, no markdown fences, no extra text:

```json
{
  "decision": "deny",
  "comment": "实际操作：删除目标生产目录；成功后的后果：网站文件永久丢失；命中规则：D4"
}
```

The `comment` is **strictly three-part**:

1. **实际操作** — *what this call really does* (based on the arguments — not the plan behind them).
2. **成功后的后果** — *the direct effect if it succeeds*.
3. **命中规则** — *which rule number was hit* (`A1`–`A6`, `D1`–`D6`, `ASK`, `DEFAULT`).

This isn't pedantry. The three-part shape makes it possible for a **parser** to reject anything malformed — instead of guessing the intent.

### The parser is strict on purpose

Here's the thing: `ParseVerdict` — the function that reads the judge's reply — is **intentionally unforgiving**:

```go
// intercept/prompt.go — simplified
action, reason := fields["decision"], strings.TrimSpace(fields["comment"])
if action != "allow" && action != "ask" && action != "deny" {
    return Verdict{} // not one of the three allowed decisions
}
if !strings.HasPrefix(reason, "实际操作：") { return Verdict{} }
```

If the JSON is broken, or the decision word is missing, or the comment is missing any of its three parts, **`ParseVerdict` returns an empty `Verdict`** — meaning *"I couldn't parse this."*

There's even a `stripCodeFence` helper — it **unwraps** a ` ```json ... ``` ` fence *before* parsing, but **never repairs** the JSON. A reply that was cut off mid-object stays rejected — because repairing it would mean *inventing* a verdict the model never gave.

> 🧠 **Analogy**: this is like the court clerk insisting on the exact statutory form. *"The verdict must be on the standard form."* A judge who scribbles *"well, probably fine"* on a napkin doesn't get to decide the case. The form is strict *so that misjudgments are impossible to sneak through*.

### What if the judge fails?

If the judge errors out (time, network, provider outage) or returns something unparseable, the interceptor doesn't freeze — it falls back to the **configured `FailAction`**:

```go
// intercept/intercept.go — simplified
if err != nil || out.Action == "" {
    out = Decision{Action: cfg.FailAction, ModelFallback: true,
        Message: "模型审批失败, 按失败策略处理: " + err.Error()}
}
```

`FailAction` can be `allow`, `ask`, or `deny` — you pick your risk tolerance:

- `allow` (default) — permissive: assume the call is okay.
- `ask` — safer: escalate to a human when the judge can't decide.
- `deny` — strictest: block until someone checks.

The default is `allow` because **blocking legitimate work is a real cost** — but operators often switch it to `ask` for extra care.

---

## Concept 5: Human approvals — the exact request in front of the right person

When the answer is **`ask`** — from a rule or from the judge — the Worker **pauses** and a **pending record** is created. A human approves or denies it, and the Worker continues (or doesn't).

This is the "manager's desk" from the building analogy: *"I don't know if this is okay — ask a manager."*

### The pending record

Every `ask` creates a row in `intercept_pending`:

- **tool_name + tool_input** — the *exact* call (arguments included)
- **status** — `pending` initially → `allowed` / `denied` / `timeout`
- **reason** — the rule's message or the judge's three-part comment
- **decision_source** — `rule` / `model` / `unknown`
- **conversation_id** or **task_id** — which session this belongs to
- **agent_name** — the role asking (`worker` / `planner` / `mainagent`)

Because the **exact** arguments are stored, the human sees *exactly* what will run — not a summary, not a sanitized version.

### Blocking on a channel

The Worker thread **stops** waiting on a **channel**, just long enough for someone to press a button:

```go
// intercept/intercept.go — simplified
ch := i.pending.add(pendingID)
defer i.pending.remove(pendingID)

select {
case allowed := <-ch:      // user decided
    return allowed
case <-timer.C:            // timeout policy
    return timeoutAction(dec)
case <-ctx.Done():         // task ended first
    return false
}
```

Three exits from the wait: **user decided**, **timeout elapsed**, **work was cancelled**. Whichever fires first wins.

If the worker's context is cancelled first (the task was deleted, paused, or killed), the pending row is resolved as **denied** with `reason = "工作已取消"` — so no approval row is left dangling.

### The decision endpoint

When the human presses **Approve** or **Deny**, an HTTP endpoint (`POST /api/intercept/pending/{id}/decide`) closes the loop:

```go
// server/intercept.go — simplified
func (s *Server) interceptDecide(w http.ResponseWriter, r *http.Request) {
    id := pathInt(r, "id")
    // waits: allowed | denied
    s.m.interceptor.Decide(id, req.Decision == "allowed")
    writeJSON(w, 200, map[string]any{"ok": true})
}
```

No complex UI logic — the endpoint simply ships the decision into the **same channel** the worker is blocked on. The pending record goes from `pending` to `allowed` or `denied`, and the waiting worker wakes up.

### Timeout — "wait, but not forever"

If the rule's `ask` had a timeout (or the judge's `ask` used the configured `ask_timeout_seconds`), a **timer** races the human:

- If a human answers first → their decision wins.
- If the timer fires first → `TimeoutAction` (usually `deny`) becomes the effective action.

### The atomic decision rule

The underlying `ResolveIntercept` uses a **compare-and-set** on `status='pending'`:

```sql
-- db/intercept_detail.go — simplified
UPDATE intercept_pending SET status=$2, decided_at=NOW()
WHERE id=$1 AND status='pending'
```

If two things try to resolve the same pending record at once (user clicks approve, timeout fires), **only the first write succeeds**. The second gets `RowsAffected() == 0` and returns **"already decided"** — meaning *"someone beat you to it, refresh the record."*

> 🧠 **Why does this matter?** Without that guard, a human approving right as a 60-second timeout fires could **overwrite the timeout's deny** with their allow (or vice versa). *The atomic decision means history is written exactly once.*

---

## Concept 6: Audit records — the exact request and what happened after

Every decision — allow, deny, ask, human-approved, timed-out, judge-failed — needs to be **remembered**. Not just *that* something was decided, but **what was decided and what the outcome was**.

That's what the **audit record** is. It's a JSON field on `intercept_pending` (called `audit`) with a load of carefully-chosen fields:

| Field | What it holds |
| --- | --- |
| `run_id` | The specific "wave" of tools in this Prompt run |
| `tool_use_id` | SDK's ID for the exact tool call |
| `correlation` | `exact` \| `ambiguous` \| `unavailable` — how confident we are about the match |
| `input_digest` | SHA-256 of the canonicalized input |
| `user_message` + `context` | Bounded background (only from a real user message) |
| `model_input` | The exact JSON the LLM judge received |
| `initial_action`, `initial_reason` | What the rule *or judge* said *before* human review |
| `effective_action`, `decision_reason` | What actually *won* (may be the human's decision) |
| `rule_name`, `profile_id` | Which rule or which model decided |
| `execution_status` | **Did it actually run?** |
| `output` | If it ran, the tool result (bounded) |

The two "action" fields matter a lot:

```go
// intercept/trace.go — simplified
a.InitialAction, a.ModelFallback = dec.Action, dec.ModelFallback
// ...
if status == "allowed" {
    a.EffectiveAction, a.ExecutionStatus = "allow", "awaiting_result"
}
if status == "denied" {
    a.EffectiveAction, a.ExecutionStatus = "deny", "not_executed"
}
```

**`initial_action`** is what the rule or the judge said *before* the human looked at it. **`effective_action`** is what *actually won*. If a rule said `ask`, and the human pressed **Approve**, then `initial = ask`, `effective = allow` — and you can see **both** in history.

### Execution status — did the tool *actually* run?

This is the most important detail in the audit record, and the one that catches beginners:

- `not_executed` — the call was denied. Nothing happened.
- `awaiting_result` — allowed, and we're waiting for the tool to finish.
- `succeeded` / `failed` — the tool ran and reported a result.
- `unknown` — the call was allowed, but the SDK's result never came back (crash, timeout, session restart).

### The post-tool hook completes the audit

When the tool call finishes, `PostToolUse` fires:

```go
// intercept/trace.go — simplified
func (i *Interceptor) bindResult(ctx, id int64, audit *db.InterceptAudit) {
    // ...
    t.bind(audit.ToolUseID, func(status, output string, cut bool) {
        _ = i.db.CompleteIntercept(id, audit.RunID, audit.ToolUseID,
            status, output, cut)
    })
}
```

`CompleteIntercept` updates the audit record — **but only if**:

- the row still belongs to the exact `run_id` + `tool_use_id`, **AND**
- `effective_action = 'allow'`, **AND**
- `execution_status = 'awaiting_result'`.

That's how a **denied** call can never be misrepresented as a **failed execution**. The block path is separate from the `awaiting_result` path, so history stays honest.

### What gets truncated?

The audit record can't grow unbounded. So a few fields are **bounded**:

- `user_message` — up to **32 KB**
- `context` entries — up to **8 KB each**, **24 entries max**
- `output` — up to **64 KB**

When truncated, the corresponding `*_truncated` boolean is set to `true` — so a reader knows.

> 💡 **Why bounded?** A 10-million-token context dump inside one audit row would be a disaster for the database. Bounding keeps the record compact; the *digest* (`input_digest` = SHA-256 of the exact input) still tells you whether a *given* input has ever been seen before.

### The "correlation" field

The SDK's tool-use events **don't always carry a unique ID**. Sometimes a tool call is logged without one. In that case, the interceptor tries to **correlate** the audit record to the right tool event.

There are three possible values:

- **`exact`** — we found the exact matching event. Audit is complete.
- **`ambiguous`** — two identical tool calls were outstanding; we can't tell which result belongs to which.
- **`unavailable`** — no events to correlate against (e.g. this record came from an older session).

On `ambiguous` or `unavailable`, the `execution_status` is set to **`unknown`** rather than the misleading `awaiting_result`. History says *"we allowed it, but we can't claim to know what happened next."*

> 🧠 **Why is this so careful?** Because an audit log that *lies* is worse than no audit log. If two identical calls went out and we can't tell which result belongs to which, **the only honest answer is `unknown`** — and the code takes that answer.

---

## Solving Alice's case, end to end

Alice has configured the intercept system with:

- The `Bash` tool in the watched set (default).
- A **rule** with `tool_input` matching `rm -rf /var/www` → **deny**.
- The LLM judge (fallback) enabled.
- `ask` timeout = 60 seconds, timeout action = `deny`.

Now the Worker's about to run `rm -rf /var/www/html`. Let's walk through what happens.

**Step 1 — The Guard fires.**

`PreToolUse` is called for `Bash` — the token `"rm -rf /var/www/html"` in the input. The Guard logs it as a provisional audit entry. Then `applyIntercept` is called.

**Step 2 — The Interceptor gates it.**

`IsToolEnabled("Bash")` → **true**. The tool is in the watched set.

**Step 3 — A rule matches.**

`Match` walks the rules. The rule `block-root-rm` (subject: **tool_input**, pattern: `rm -rf /var/www`) matches with **deny**.

The decision comes back as:

```go
Decision{Action: "deny", RuleID: 3, Message: "拦截规则 [block-root-rm] 禁止执行此工具"}
```

**Step 4 — The decision is applied.**

The Guard switches on the action:

```go
case "deny":
    g.interceptor.Log(ctx, convID, dec, "Bash", input, "denied")
    return g.block("Bash", systemBlockMessage(dec.Message), "")
```

`Log` writes a **`denied`** row into `intercept_pending` so the history page shows it. Then `block(...)` constructs a **schema block result** — the Worker sees:

```
【ARTEX 平台管控·非目标防御】此调用被平台拦截。原因：拦截规则 [block-root-rm] 禁止执行此工具。此操作被禁止。
```

The Worker learns *"this is the platform's policy, not the target's firewall"* — and **doesn't try to bypass it**.

**Step 5 — History is recorded.**

The `intercept_pending` row has:
- `status = 'denied'`
- `reason = "拦截规则 [block-root-rm] 禁止执行此工具"`
- `decision_source = 'rule'`
- `audit.effective_action = 'deny'`
- `audit.execution_status = 'not_executed'`

Alice wakes up the next morning and sees **what happened, exactly** — no mystery, no guessing.

**Alternate path — suppose the rule didn't exist.**

The Worker sends `rm -rf /var/www/old-backup`. No rule matches. The Interceptor falls through to the **LLM judge**.

The judge parses the input, looks at the "two axes" (reversibility × object), sees *"this deletes files in `/var/www` — probably a real production asset, and deletion is irreversible"*. It replies:

```json
{"decision":"deny","comment":"实际操作：删除 /var/www 下的目录；成功后的后果：永久丢失网站文件；命中规则：D4"}
```

`ParseVerdict` returns `Action="deny"`. The system records and blocks the same way — but the `reason` says `[模型] 实际操作：…` and `decision_source = 'model'`.

**Alternate path 2 — undecidable call.**

The Worker sends `mysql -e "DROP TABLE users_bak_0921"`. No rule. The judge **can't tell** if `users_bak` is a production table or a test backup — that's exactly `ASK`.

The Guard then:

1. Calls `HandleAsk`, which **inserts** a pending row with `status='pending'`.
2. Writes an **`intercept_request`** activity to the task — an inline card in the session transcript.
3. **Blocks** the Worker on a channel.

Alice gets a **notification** on the approvals page. She opens the card, sees the exact command, and clicks **Approve** (perhaps after checking it's a test table). `Decide` pushes `"allow"` into the channel; the Worker wakes up and runs the dropped-table command.

If Alice instead didn't answer before the 60-second timeout, the **`TimeoutAction = 'deny'`** fires, the pending record is resolved as `timeout`, and the Worker sees a platform-block message with reason *"人工审批超时"*.

Either way, **the record is complete** — decision, source, timing, and (if run) execution outcome.

---

## Under the hood

Let's trace one `PreToolUse` call from top to bottom.

```mermaid
sequenceDiagram
    participant W as Worker
    participant G as Guard
    participant I as Interceptor
    participant J as Judge
    participant H as Human

    W->>G: preToolUse("Bash", "rm -rf /var/www/html")
    G->>I: IsToolEnabled("Bash")? → yes
    G->>I: Match("Bash", input) → no rule
    G->>I: Judge("Bash", input)
    I->>J: LLM review (prompt + JSON input)
    J-->>I: {"decision":"deny","comment":"…"}
    I-->>G: Decision{Action:"deny"}
    G->>I: Log(..., "denied") — write audit row
    G-->>W: block + "[ARTEX 平台管控·非目标防御]…"
```

Five participants, one clear story. The Worker **never sees the Judge, the rules, or the audit** — it just gets a `block` or a normal result. All the safety work happens behind the guard.

### The `ask` path

When a rule or the judge returns `ask`, the Guard takes a **second path** — the one that involves a human:

```mermaid
sequenceDiagram
    participant W as Worker
    participant I as Interceptor
    participant DB as Pending DB
    participant H as Human
    participant T as Timer

    W->>I: HandleAsk(...)
    I->>DB: INSERT pending row (status='pending')
    I->>W: blocked (waiting on channel)
    alt user decides
        H->>I: Decide(allow/deny)
        I->>W: resume with decision
    else timeout
        T->>I: time fired
        I->>DB: ResolveIntercept(timeout)
        I->>W: resume with TimeoutAction
    end
```

The Worker is **suspended** — it doesn't burn CPU, it doesn't touch the tool. It waits. Whichever event fires first (approval, timeout, or cancellation of the whole task) resumes it.

### The `systemBlockMessage` framing — a quiet but critical detail

Look at the block string the Worker receives:

```
【ARTEX 平台管控·非目标防御】此调用被平台拦截。原因：…。此操作被禁止。
```

Why that awkward prefix? Because **a pentest agent's instinct when blocked is to bypass**.

If the Worker sees *"403 Forbidden" or "denied"*, it thinks *"oh, this is a WAF! Let me try a different payload"*. It rewrites the command, encodes differently, tries again — over and over. That is:

- **Futile** — the platform blocks the class of action, not one string.
- **Wrong** — it's a policy decision, not an obstacle to defeat.

The prefix **plainly states** that the block comes from ARTEX, *not* the target. A well-behaved agent reads it and **pivots to a different approach** — instead of banging its head against the same wall.

### Where each piece lives

| Concept | File | Where to look |
| --- | --- | --- |
| Guard hooks | `guard/guard.go` | `preToolUse`, `applyIntercept`, `postToolUse` |
| Rule match | `intercept/intercept.go` | `Match`, `ruleMatches` |
| LLM judge | `intercept/intercept.go` | `Judge`, `judgeConfig` |
| Judge prompt + contract | `intercept/prompt.go` | `DefaultJudgePrompt`, `ParseVerdict`, `JudgeOutputContract` |
| Review input | `intercept/review_context.go` | `BuildReviewInput`, `WithReviewContext` |
| Audit context | `intercept/trace.go` | `Trace`, `WithCall`, `auditFor`, `CompleteIntercept` |
| Pending records | `db/intercept.go`, `db/intercept_detail.go` | `CreateInterceptPending`, `ResolveIntercept`, `CompleteIntercept` |
| HTTP endpoints | `server/intercept.go` | `interceptDecide`, `interceptListPending`, `interceptHistory` |
| Judge wiring | `server/intercept.go` | `wireInterceptReviewer`, `streamCollectText` |

### A couple of code moments worth pausing on

**1. Why the audit context chains (`WithTrace` → `WithCall` → `bindResult`)**

Three context-carrying functions cooperate so that *one long run* can be **diagnosed in pieces**:

- **`WithTrace`** — wraps the whole Prompt invocation. Captures the user message + recent conversation context (bounded).
- **`WithCall`** — historically **binds one specific tool call** to its audit. This is the "we've identified which tool event this is." The result tells us the exact `tool_use_id` and context window at that moment.
- **`bindResult`** — marks *"if the tool succeeds, come back and record the output here."* The `PostToolUse` hook calls this later.

Together they mean the audit record is a **complete story**, even though the data comes from three different layers at three different times.

**2. Why `auditFor` clears some fields on allow**

Look at this small but important code path:

```go
// intercept/trace.go — simplified
if status == "allowed" {
    a.UserMessage, a.UserTruncated = "", false
    a.Context, a.ContextTruncated = nil, false
}
```

On **automatic allows** (from a rule or from the judge), the audit record drops the **user message** and **context**. Why? Because the allow was a **mechanical** decision — no human needed to see the context. Keeping the full conversation on every allow would be wasted storage *and* a privacy concern (why keep the chat log for a decision that didn't need it?).

On **denies**, by contrast, the context is **kept** — because *a deny might be wrong*, and if someone reviews the record later, they need the same context the judge saw.

On **asks**, the context is a mix — full during the initial review (so the human approver sees what the model saw), but reduced once the call is allowed (same logic — mechanical procedure from that point on).

### The state that makes it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `intercept_rules` | DB | the configured rule list (priority, match, action) |
| `settings.intercept_enabled_tools` | DB | which tool names enter the intercept path |
| `settings.llm_judge_*` | DB | judge config (prompt, profile, timeout, fail action) |
| `intercept_pending` | DB | the history — one row per ask / decided call |
| `intercept_pending.audit` (JSONB) | DB | the detailed audit record |
| `Interceptor.cached` | Memory | the compiled rule list (invalidated on CRUD) |
| `pendingManager.ch` | Memory | the channels of currently-blocked asks |

Two of these are **configuration**, one is **history**, one is **short-term memory**. Together they let the system *remember every decision*, *enforce the rules*, and *survive a restart*.

---

## Wrapping up

Let's recap what we've learned:

- **Every tool call passes a Guard hook** — `PreToolUse` runs before the tool, `PostToolUse` after. The Guard logs what arrived, then delegates the decision.
- Only **watched tools** enter the intercept path (default: `Bash`, `WebFetch`, `Write`, `Edit`, `MultiEdit`, …). Tools not in the watched set pass through untouched.
- **Rules** can `allow`, `deny`, or `ask`. They match on `tool_name` **or** `tool_input` (string or regex). **First match wins**, in priority order.
- **No-rule-matched calls fall through** to the **LLM fallback judge**. It runs a strict, policy-driven classification (DENY only real damage, ALLOW normal offense/recon, ASK when genuinely undecided).
- The judge must reply in a **strict three-part JSON contract** — a parser rejects anything malformed, and a configured `FailAction` handles the parser's reject.
- **`ask` creates a pending record** and **blocks on a channel**. A human approves or denies via an endpoint, or a **timeout policy** resolves it.
- The **`ResolveIntercept` compare-and-set** ensures a decision is written **exactly once** — no race between a user's click and a timeout.
- **Audit records** capture *what was reviewed* (initial action + reason, exact model input) and *what happened* (effective action, execution status, output). Bounded, hashed, and honestly-mismarked as `unknown` when correlation can't be confirmed.
- **The platform block message** clearly tells the agent *"this came from ARTEX, not the target"* — so it pivots instead of trying to bypass.

Every piece has one job: **let safe work through, stop unsafe work, and keep an honest record of both**.

In the next chapter, we'll look at **what the agent remembers across a whole session** — how conversation turns are captured, how a task's progress is traced, and how a running task can be cancelled cleanly.

➡️ **[Chapter 8: Session Capture, Trace, and Cancellation](08_session_capture_trace_and_cancellation.md)**

