# Chapter 5: LLM Provider, Routing, and Failover

In [Chapter 4: Agent Roles and ToolSet](04_agent_roles_and_toolset.md), we met the four agent roles — Goals, Planner, Workers, and MainAgent — and saw how each one gets a narrow toolbox. We noticed that every agent's work ends up being **an LLM call**: sending a prompt to a model, getting a reply back.

But we glossed over one huge question: **what if the model says no?**

That's this chapter.

---

## The problem: what if the line is busy?

Alice's task #42 is running. It's 11:30 PM. Workers are probing, Planner is planning. Every agent is calling an LLM hundreds of times per hour.

Then, without warning, the LLM provider answers one of those calls with:

```
402 Payment Required — 余额不足
```

*(Chinese for "insufficient balance".)*

Alice's account ran out of credit. She's asleep. Nobody is around to top it up.

If ARTEX only knew how to talk to one model provider, Alice would wake up to a task that **stopped dead at midnight** with half its work done. That's unacceptable for a security assessment that runs for hours.

**The solution is what this chapter is about:** ARTEX should notice that one provider is dead, **switch to a backup**, and keep going — without Alice doing anything.

Think of the phone system at a company. The receptionist has several lines. When a caller dials the main line and it's clearly dead — busy tone that stays busy, disconnected message — they try the backup line. If a line has been down all morning, they **stop trying it for a while** ("that one's out, save time"). And every call is logged on the bill so the company knows **who called whom, for how long, and at what cost**.

ARTEX's **LLM Provider, Routing, and Failover** system is exactly that phone system.

---

## The central use case, one more time

Let me paint the whole picture before we break it apart.

**Alice has three LLM profiles configured:**

| Profile | What it is |
| --- | --- |
| **A: Anthropic Main** | Alice's main account — her active daily driver |
| **B: OpenAI Backup** | A second account, costs a bit more |
| **C: Local Ollama** | A private model running on her own machine |

**What should happen when Profile A dies?** Here's the checklist:

1. ✅ Alice's **running task** should switch to Profile B — and keep going.
2. ✅ Alice's **other tasks** (running in parallel) should **skip** Profile A too — no point wasting time.
3. ✅ The system should **log** the switch so Alice can see what happened in the morning.
4. ✅ It should **not** try Profile A again every minute — give it a cooling-off window.
5. ✅ It should **not** treat a temporary 429 rate-limit the same as "account ran out of money".

Every concept in this chapter is here to make one line of that checklist true. Let's go through them one by one.

---

## Concept 1: Providers and Profiles — "the lines on the phone system"

First, what actually *is* an LLM Provider in ARTEX?

**An LLM Provider is a client that can talk to one model service.** It needs four things:

```go
// agent/provider.go — simplified
type Config struct {
    Format  llm.Format  // "anthropic" or "openai" — different API shapes
    BaseURL string      // https://api.anthropic.com
    APIKey  string      // sk-... (the secret)
    Model   string      // "claude-opus-4-8"
}
```

- **Format** — some providers use Anthropic's API shape, others use OpenAI's. This picks the right HTTP wrapper.
- **BaseURL** — where the model lives on the internet.
- **APIKey** — the credential.
- **Model** — *which* model (opus? sonnet? gpt-4o?).

That `Config` is the raw address book entry. It says **how to talk to one specific model**.

### Where do profiles come from?

ARTEX can get this `Config` from **two places**:

| Source | Where | When to use it |
| --- | --- | --- |
| **UI profiles** | `llm_profiles` table — set on the settings page | Alice's saved setups (multiple keys, multiple models) |
| **Environment variables** | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `ARTEX_LLM_MODEL`, ... | Developer / Docker setups, quick local runs |

If Alice configures profiles in the UI, they all get saved as rows in `llm_profiles`. Each row is **one line on the phone system** — a name, an endpoint, a key, a model.

```go
// db — simplified schema
CREATE TABLE llm_profiles (
    id         BIGSERIAL PRIMARY KEY,
    name       TEXT,     -- "Anthropic Main"
    format     TEXT,     -- anthropic | openai
    base_url   TEXT,
    api_key    TEXT,
    model      TEXT,
    priority   INT,      -- higher = tried earlier in the fallback chain
    is_default BOOLEAN   -- the "globally active" profile
);
```

The **`priority`** and **`is_default`** columns are the crux of routing — they decide the order profiles are tried.

> 💡 **Beginner's tip**: think of `llm_profiles` as your company's **phone directory**. Each row is one phone line — with a number (endpoint), a password (key), and a nickname (`name`). Some are marked "active" (the one that rings first), the rest are backups in priority order.

---

## Concept 2: Routing precedence — "which line rings first?"

Now suppose Alice has three profiles configured. When a Worker needs to call a model, **which one does it use?**

ARTEX has a **strict, three-level precedence order**:

```mermaid
flowchart TD
    Call["LLM call from a role"] --> B{"Agent binding?"}
    B -->|yes| Use1["Use bound profile (exclusive)"]
    B -->|no| C{"Task LLM chain?"}
    C -->|yes| Use2["Use active task profile"]
    C -->|no| Use3["Use global fallback"]
```

Let's walk through each level.

### Level 1: Agent binding — "this role is pinned to a model"

Sometimes Alice wants to **pin** a specific model to a role. For example: *"The Planner always uses Claude — I trust it for planning."* She sets a **binding** on the Planner role.

When the Planner calls an LLM, it goes **straight to the bound profile**. No chain, no fallback.

**Bound profiles are exclusive by default** — the whole point of pinning is "this role uses *this* model, period". There's a setting (`llm_pool_bind_fallback`) that lets a bound profile *also* fall back to the pool if it fails — but that's off by default.

### Level 2: Task LLM chain — "the task's own ordered list"

Each **task** can have its own ordered list of profiles. Alice picks these in the task settings page: *"This task starts with Profile A, then falls back to B."*

If Profile A's account runs out of credit, **the task chain advances** to Profile B. Specifically, the `tasks.active_llm_profile_id` column is updated to point at B — so every future call for this task uses B.

The task chain grows *per task*. Task #42 might prefer Anthropic; Task #77 might prefer OpenAI — they each have their own list.

### Level 3: Global fallback — "the last resort"

If neither a binding nor a task chain is set, we fall all the way through to **the globally active profile** — the one with `is_default = true` — or, if no UI profile is active, to **the environment-configured provider**.

This is the safety net. Every task has *something* to fall back on.

### Where the code implements it

```go
// server/task_llm.go — simplified
// Precedence: agent binding → task chain → global
func (r *taskLLMRuntime) current() (taskLLMSelection, error) {
    if prov, cfg, ok := r.s.agentBindingProvider(r.agentKey); ok {
        return taskLLMSelection{provider: prov, retry: cfg.Retry}, nil
    }
    if len(pt.LLMProfileIDs) > 0 {
        // pick the currently active one from the task chain
        return r.taskChainSelection(pt)
    }
    return r.s.globalProvider()
}
```

Three `if`s, in the same order as the diagram. **First level that resolves wins.**

> 🧠 **Why this order?** Because **specificity should beat generality**. Binding a specific role is a *conscious override* — Alice went out of her way to set it. Task chain is a *task-level preference* — respect it when there's no binding. Global is the *safety net* — used only when nothing more specific applies.

---

## Concept 3: Two kinds of failure — "busy line" vs. "dead line"

Now the crucial part. When a call fails, **should we fail over?**

Not every failure means the same thing. Let me show you the four categories:

| Failure type | Example | Meaning | Failover? |
| --- | --- | --- | --- |
| **Quota exhausted** | 402 / "余额不足" / "insufficient_quota" | Account is empty | ✅ **Advance task chain** (permanent) |
| **Transient** | 429 / 5xx / network | Provider is wobbling now | ✅ **Try next provider** (this call only) |
| **Deterministic** | 401 / 403 / 404 | Key or model is broken | ✅ **Try next + trip breaker** (skip for a while) |
| **Bad request** | 400 / 413 | The *request* is wrong | ❌ **Don't fail over** — it'll fail everywhere |

For example:

- A 429 says *"you're going too fast"* — try again later, or use a different key for now.
- A 402 says *"you're broke"* — this isn't a blip, it's a **state**. Permanently switch.
- A 400 says *"your request is malformed"* — every provider will reject it. Don't waste calls.
- A 401 says *"your key is bad"* — this provider won't work until Alice fixes it. But *other* providers are fine.

### The `shouldFailover` check

Here's the code that decides whether an error is *worth moving on*:

```go
// llmpool/pool.go — simplified
func shouldFailover(err error) bool {
    switch code := statusOf(err); {
    case code == 0:      return true   // network failure
    case code == 400:    return false  // bad request — fails everywhere
    case code == 429:    return true   // rate limit — try next
    case code >= 500:    return true   // server error — try next
    }
    return false
}
```

Notice the **explicit "no" for 400**. This is a common pitfall: if you just "failover on any error", a slightly-too-long prompt will get sent to five providers, all five will reject it with 400, and you've wasted five calls to learn the same lesson. So 400 stops here.

### The special case: quota exhaustion

**Quota exhaustion** is a **different beast** — it's handled by the **task LLM chain** at a higher level, not by the pool.

Why the separation? Because:

- **The pool** handles "this endpoint hiccupped *right now*" → try the next profile for *this* call only.
- **The task chain** handles "this account is *dead forever*" → permanently advance the whole task to the next profile.

The quota check is **deliberately strict** — it looks for very specific phrases:

```go
// agent/provider.go — simplified
markers := []string{
    "insufficient_quota", "quota_exceeded",
    "credit balance", "insufficient balance",
    "余额不足", "额度不足", "欠费",
}
for _, m := range markers {
    if strings.Contains(msg, m) { return true }
}
```

**Why so strict?** Because a **normal 429 rate-limit** often gets described as "quota exceeded" by providers (especially Google-style responses). If we treated *every* "quota" mention as quota exhaustion, we'd burn through all profiles on a temporary blip.

> 🧠 **Analogy**: getting a *busy signal* means "this line's overloaded right now — try again in a minute." Getting a *"this number has been disconnected"* message means "stop trying this line — it won't come back by itself." Two different signals, two different responses. The phone system listens carefully.

---

## Concept 4: The Pool — "the failover chain"

Now let's look at the mechanism that **does the failover for us** for transient errors.

**The Pool** is a `llm.Provider` decorator — a wrapper that walks an **ordered list of members** until one works. From the caller's point of view, there's still just one `Provider` — it just happens to be a chain underneath.

Here's the mental model:

```
Worker → Pool → [Profile A, Profile B, Profile C]
         |          |
         |          └─ try A → fail?
         |                     try B → fail?
         |                     try C → works! return C's answer
         |
         └─ looks like a single provider to the Worker
```

The Worker never sees the pool. It just asks for a call. The Pool does the failover dance behind the curtain.

### Building the chain

The Pool's chain is built from `llm_profiles`, ordered like this:

1. **The active profile first** — the one-enabled one
2. **Then the rest by priority (highest first)**
3. **Excluded profiles skipped** — profiles flagged `pool_exclude` are omitted

```go
// server/llmpool.go — simplified
// chain order: active first, then priority DESC
members := []*llmpool.Member{head}
for _, p := range profs {
    if p.ID == headID { continue } // head already added
    if p.PoolExclude { continue }  // flagged as "don't fall back to me"
    members = append(members, s.poolMember(p, p.Priority))
}
```

Each **Member** is one profile in the chain — with an ID, name, model, priority, and a `Rank` (the ordering key).

### Walking the chain — with the safe window

Now here's the most important subtlety in the whole chapter: **when is it safe to fail over?**

The Pool handles **streaming** responses. A streaming response sends many **events** over time — like bullet points being typed out. Halfway through, the model has already said half an answer.

Look at the rule:

> **You may only abandon a member BEFORE it has yielded any event.** Once text has reached the caller, re-sending the same request to another model would **duplicate output** and corrupt the conversation history.

```go
// llmpool/pool.go — simplified
for ev, err := range m.Prov.Stream(ctx, req) {
    if err != nil && !emitted && shouldFailover(err) {
        failed = err
        break // SAFE: nothing reached the caller yet
    }
    emitted = true
    yield(ev, err) // once we yield, output is committed
}
```

The `emitted` flag tracks whether **any** event has been delivered to the caller. If `emitted == false` and we get a failover-eligible error, we can safely break out and try the next member. If `emitted == true`, the failure is surfaced to the caller — they'll handle it (usually by resuming the conversation).

> 🌟 **The lucky break**: the failures we care about most — 402 no credit, 401 bad key, 429 rate-limited, 5xx server error — happen **before** the body is streamed, during *request establishment*. So they **always** land in the safe window. The rule is real, but the interesting failures never break it.

### What about non-streaming calls?

Non-streaming calls are **atomic** — they either return *the whole answer* or fail with an error. No partial output can be duplicated. So the Pool can fail over **anytime**:

```go
// llmpool/pool.go — simplified Complete
msg, sr, usage, err := m.Prov.Complete(ctx, req)
if err == nil { return msg, sr, usage, nil }
if !shouldFailover(err) { return ..., err } // give up
// otherwise, try the next member
```

No `emitted` flag needed — always safe.

### The "last resort" rule

Now a small but important detail: what if **every** member gets filtered out? (All breakers open, or all windows too small.) The Pool has a fallback of its own:

```go
// llmpool/pool.go — simplified
if len(open) == 0 {
    return p.members[:1] // probe the head anyway
}
```

Even when **every** member looks unhealthy, the Pool still **probes the head member**. Because:

- **Stalling the engine is worse than one more failed call.**
- Sometimes the breaker is stale — the profile may have recovered without anyone noticing.
- The next failure just re-trips the breaker with a fresh (longer) cooldown.

A reasonable rule: *"when all else fails, try something."*

---

## Concept 5: The Circuit Breaker — "this line is dead, stop trying it"

Now, imagine Profile A keeps failing. Every call tries it, fails, then tries the next. That's **wasted time** — and it's **wasted tokens** on the failing attempts.

The **circuit breaker** solves this. It remembers *"this profile has been failing"* and **skips it** for a while.

Think of the circuit breaker as a small **status board** next to each profile:

- 🟢 **Green** — the profile works
- 🟡 **Yellow** — it failed once, but not enough to skip
- 🔴 **Red** — it's in a **cooling-off window**; skip it until then

### The state per profile

```go
// llmpool/health.go — simplified
type State struct {
    Fails     int       // consecutive failures, reset by success
    Trips     int       // how many times tripped (for backoff ladder)
    OpenUntil time.Time // when the cooling-off window ends
}
```

Each failure increments `Fails`. When the breaker "trips", `OpenUntil` gets set to `now + cooldown` — and the profile is **skipped** by `Pool.order` until that time.

### The cooldown ladder

Cooldown time **grows** with each trip:

```go
// llmpool/health.go — simplified
var backoff = []time.Duration{
    time.Minute,      // 1st trip  → 1 minute
    5 * time.Minute,  // 2nd trip  → 5 minutes
    30 * time.Minute, // 3rd+ trip → 30 minutes
}
```

Why the ladder?

- A **rate-limited** profile recovers in ~1 minute.
- A **broken config** (bad key, no credit) stays broken for hours.
- If the profile keeps failing, cool off longer.

> 🧠 **Why the ladder?** A flat 1-minute cooldown would mean a broken profile gets retried every minute forever — a tiny tax on every request. A flat 30-minute window would mean a rate-limit takes half an hour to recover. The ladder gives both.

### Hard vs. soft failures

Not all failures trip on the first occurrence:

- **Hard failures** (401, 402, 403, 404) — deterministic — **trip on the first occurrence**. The profile won't work until a human fixes it.
- **Soft failures** (429, 500, network) — transient — **trip after 3 in a row**. Might be a blip.

```go
// llmpool/health.go — simplified
if hard || st.Fails >= softTripAfter {
    st.Trips++
    st.OpenUntil = time.Now().Add(cooldown(st.Trips))
    st.Fails = 0 // reset for the half-open probe
}
```

This is the difference between *"that key is definitely broken"* and *"that key is having a moment"* — and it changes how politely we treat it.

### The process-wide registry

Here's the killer feature: **the circuit breaker is shared across ALL tasks**. It's called the **`Registry`** — a single, process-wide map:

```go
// llmpool/health.go — simplified
type Registry struct {
    mu sync.Mutex
    m  map[int64]*State // profile_id → state
}
```

The `m` map is **one shared dictionary** — every task, every agent, every pool instance reads from it.

Think about what this gives you:

- **Task #42** discovers Profile A is out of credit at 11:30 PM. It trips Profile A.
- **Task #99** (running 3 seconds later) tries to call Profile A. The Pool checks the Registry, sees the breaker is open, and **skips Profile A immediately**.
- Task #99 didn't waste time or tokens confirming what Task #42 already taught the system.

> 🧠 **Analogy**: it's like the receptionist's whiteboard. One receptionist finds out that "line 2 is dead." They write it on the whiteboard. Every other receptionist on shift sees it. Nobody has to re-discover line 2 is dead.

The registry also **persists to the database**, so cooling-off windows **survive a server restart**. If a profile is out for 30 minutes and the server restarts at minute 10, the breaker is still open — no accidental re-probing.

### Half-open probing

A nice detail: when the cooldown expires, the breaker **doesn't reset to zero failures**. It goes to a "half-open" state — the next request **tries the profile once**:

- **If it works** → the profile is fully trusted again (failures cleared, breaker closed).
- **If it fails** → the breaker trips again, with a **longer** cooldown.

That's why `st.Fails = 0` runs when the breaker trips — it's the "start probing fresh" signal after the cooldown expires.

---

## Concept 6: Five layers of retry — "patches before failover"

Before failing over, we should **try the current provider again** a few times. Maybe it was just a hiccup.

ARTEX has **five distinct retry layers** — each one patches a **different gap**. You don't need to memorize them all — just understand that *each layer prevents a different class of failure from bubbling up*.

| Layer | Retries | Default | Lifetime |
| --- | --- | --- | --- |
| **① Connect** | Network connect failure (before request sent) | 3 times | Per request |
| **② Empty** | Response with zero content blocks | 2 times | Per request |
| **③ Stream** | Stream died before any output was yielded | 2 times | Per request |
| **④ Breaker** | *Threshold, not a retry* — how many failures to trip the breaker | 3 | Process-wide |
| **⑤ Intent** | Whole intent re-run after worker returned `model_error` | 2 times | Per intent |

These are all **configurable from the UI's retry settings page**. Each layer has an **attempt count** and an **interval** — sometimes an exponential ladder, sometimes a fixed wait.

### The policy structure

```go
// db/llmretry.go — simplified
type LLMRetryPolicy struct {
    Connect RetryRule  // SDK connection retries
    Empty   RetryRule  // SDK empty-response retries
    Stream  RetryRule  // our safe-window retries
    Breaker RetryRule  // circuit breaker thresholds
    Intent  RetryRule  // whole-intent re-run
}
```

Layers ①–③ are **per-request** — they happen inside one LLM call, invisible to the caller. Layer ⑤ is **per-intent** — it happens *after* a worker returns `model_error`, and it re-runs the whole intent from scratch.

### Profile-level overrides

The global policy is a **default**. Each **profile** can override parts of it:

```go
// server/llmretry.go — simplified
// Profile-level override layered on top of global settings
func resolveRetry(override RetryOverride, global LLMRetryPolicy) RetryConfig {
    connect := override.Connect.Or(global.Connect) // "or" = fall back
    // same for empty and stream
    return RetryConfig{ConnectAttempts: connect.Attempts, ...}
}
```

The `.Or()` pattern is a **widely-used trick** in this codebase:

- If the profile sets a value → use it.
- Otherwise → try the global policy.
- Otherwise → use the built-in default.

So a profile that only wants to change the *interval* still inherits the *attempt count* from the global policy.

> 💡 **Beginner's tip**: the three-level fallback (`profile → global → built-in`) is the **same idea** as the routing precedence (`binding → task chain → global`). In both cases, we try the most specific answer first, then fall back to more general ones. This "layer things, fall back gracefully" pattern appears **everywhere** in ARTEX — get used to spotting it.

---

## Concept 7: Usage metering — "the phone log"

The last piece. Every LLM call is **logged for cost and diagnosis**.

The **`llm_usage`** table is like a **phone bill**:

- One row per call — **success or error**
- Records: which task, which worker, which model, which profile, how long, how many tokens in/out

```go
// db/llm_usage.go — simplified
type LLMUsage struct {
    TaskID       string  // task #42
    Worker       string  // "worker" / "planner" / "mainagent"
    Model        string  // "claude-opus-4-8"
    ProfileName  string  // "Anthropic Main"
    InputTokens  int
    OutputTokens int
    CacheRead    int
    LatencyMs    int
    Status       string  // "ok" or "error"
}
```

With this table, Alice can ask:

- **"How many tokens did task #42 use?"** — sum by `task_id`
- **"How much did my Anthropic profile cost across all tasks?"** — group by `profile_name`
- **"What's my daily spend trend?"** — group by date
- **"Did any calls fail this week?"** — filter by `status='error'`

```go
// db/llm_usage.go — simplified
// Per-task token breakdown by model
func (d *DB) TokenByModel(taskID string) ([]ModelTokenStat, error) {
    return d.Query(`
        SELECT model, COUNT(*), SUM(input_tokens), SUM(output_tokens)
        FROM llm_usage WHERE task_id = $1
        GROUP BY model`, taskID)
}
```

The critical thing: **metering is always on**. Even when the full request/response debug recorder (`llm_records`) is off, `llm_usage` **keeps logging** every call. That means cost tracking is **complete** — even for failed or interrupted runs.

> 🧠 **Why always-on?** Because you can't decide *"was this expensive?"* from a partial ledger. Cost is a **first-class concern** — Alice needs to know how much her task is burning, even if she never turns on the debug logging.

---

## Alice's full story, end to end

Let's put every concept together and watch Alice's task #42 survive a midnight failure.

**Setup**: Alice has three profiles:

| Profile | Priority | Model | Notes |
| --- | --- | --- | --- |
| A: Anthropic Main | **active (default)** | claude-opus-4-8 | Daily driver |
| B: OpenAI Backup | Priority 10 | gpt-4o | Backup |
| C: Local Ollama | Priority 5 | llama-3 | Fallback to local |

Her task #42's chain is `[A, B, C]`.

**Step 1 — Everything works.**

For twenty minutes, the Planner and Workers call Profile A. Every call succeeds. Facts appear. Findings accumulate.

**Step 2 — The 402 arrives.**

At 11:30 PM, the Planner makes a call. The response comes back:

```
402 Payment Required — 余额不足
```

The worker's `taskLLMRuntime.current()` had picked Profile A (task chain active). The call went through the Pool. The Pool saw the 402, checked the **safe window** — nothing emitted yet — and broke out of Profile A's stream. It moved to the next member and tried Profile B.

**Step 3 — The task chain advances.**

Meanwhile, the **task-level** handler (`task_llm.go`) also noticed the 402:

- `isQuotaExhaustedError(err)`? **Yes** — "余额不足" is in the strict marker list.
- Is this from a **task chain** (not a binding or global fallback)? **Yes**.
- So it calls the DB to **advance the task chain**: `ActiveLLMProfileID` now points at Profile B.

Every future call for **this task** uses Profile B by default. Profile A is marked quota-exhausted for this task.

**Step 4 — Activity log records the switch.**

A line appears in the task Activities:

```
[llm-failover] task 42: Anthropic Main (anthropic / claude-opus-4-8) 
                额度不足，后续调用切换到 OpenAI Backup (openai / gpt-4o)
```

Alice sees this in the morning and knows exactly what happened.

**Step 5 — The circuit breaker learns.**

The Pool also **tripped the breaker** for Profile A:

```
[llmpool] 配置 "Anthropic Main"(claude-opus-4-8) 已熔断：402 余额不足
```

Profile A's `OpenUntil` = now + 1 minute. Any **other task** running right now will see this and **skip Profile A immediately**.

**Step 6 — Other tasks skip Profile A.**

Task #99, which is also running, calls `Pool.order(...)`. Its code checks `Registry.IsOpen(A)` — **true** (breaker open). It skips Profile A. It goes **straight to Profile B**. No wasted calls.

**Step 7 — The breaker half-opens.**

After 1 minute, the breaker cooldown expires. The next request tries Profile A once. It still fails (Alice hasn't paid). The breaker **trips again** — this time for **5 minutes**. Then 5 → 30 → 30.

**Step 8 — Alice fixes it the next morning.**

Alice loads her Anthropic credit. She clicks "立即恢复" (reset) in the UI for Profile A. `Registry.Reset(A)` clears the state. Profile A is green again. The next call uses it as the preferred line.

**Step 9 — The bill.**

At the end of the day, `llm_usage` has rows for every call:

```
model           | calls | input_tokens | output_tokens
claude-opus-4-8 |   412 |      1,024,500 |      58,200
gpt-4o          |    87 |        218,400 |      12,600
```

Task #42's usage card shows: "Anthropic 74%, OpenAI 26%". Alice sees exactly where her tokens went — and can prove her task kept running through the outage.

That's the whole system in action. Every piece did its job.

---

## Under the hood

Let's trace one LLM call from a Worker to a model and back — focusing on the failover layer as the 402 arrives.

```mermaid
sequenceDiagram
    participant W as Worker
    participant R as TaskRouter
    participant P as Pool
    participant PA as Profile A
    participant PB as Profile B

    W->>R: Stream(request)
    R->>R: pick A (task chain active)
    R->>P: Stream(request)
    P->>PA: Stream(request)
    PA-->>P: error 402 (余额不足)
    Note over P: safe window — nothing emitted
    P->>P: Trip A (hard failure, 1min cooldown)
    P->>PB: Stream(request)
    PB-->>P: events flowing...
    P-->>W: events flowing...
    Note over R: also saw 402 → advance task chain A→B
```

Five participants, clear flow. Two responses to the same event — because there are **two layers** with **two scopes**:

- **The Pool** acts process-wide: trips Profile A's breaker (benefits every task).
- **The TaskRouter** acts task-wide: advances the task chain (benefits only this task).

They work independently, and their actions don't conflict — one is broader than the other.

### Reading the failover code in detail

Let's look at the two most important code paths.

**The Pool's `Stream` — the failover loop:**

```go
// llmpool/pool.go — simplified
for i, m := range order {
    emitted := false
    var failed error
    for ev, err := range m.Prov.Stream(ctx, req) {
        if err != nil && !emitted && shouldFailover(err) {
            failed = err
            break // SAFE: nothing yet
        }
        emitted = true
        yield(ev, err)
    }
    if failed == nil { return }
    p.health.Trip(m.ID, failed.Error(), isHardFailure(failed))
}
```

The **three-condition guard** on the failover break:

1. `err != nil` — there's an error, obviously.
2. `!emitted` — **nothing has been sent to the caller yet** (the safe window).
3. `shouldFailover(err)` — the error is **eligible for failover** (not a 400).

Only when **all three** are true do we `break` and try the next member. Otherwise, the error is handed to the caller — they'll handle it.

**The Pool's `order` — how members are chosen:**

```go
// llmpool/pool.go — simplified
func (p *Pool) order(req) []*Member {
    var open []*Member
    for _, m := range p.members {
        if p.health.IsOpen(m.ID) { continue }         // breaker open: skip
        if m.WindowTokens > 0 && est > m.WindowTokens { continue } // too small
        open = append(open, m)
    }
    if len(open) == 0 {
        return p.members[:1] // last resort: probe head
    }
    return rotateGroups(open, p.rr.Add(1)-1)
}
```

Two filters before trying:

- **Circuit breaker open** → **skip** (this profile is in a cooling-off window)
- **Context window too small** → **skip** (this request will 400 on length anyway)

And the **last-resort rule**: if every member got filtered out, **probe the head anyway** — because stalling the engine is worse than one more failed call.

**The `rotateGroups` — load spreading:**

```go
// llmpool/pool.go — simplified
// Same-rank members take turns going first
func rotateGroups(in []*Member, n uint64) []*Member {
    // ... for each run of equal-ranked members:
    // rotate by `n` so different members lead on different calls
}
```

If Alice configures **two profiles with the same priority** (say both priority 10), they get **rotated** — Profile X leads on request 1, Profile Y on request 2. This **spreads load** across duplicate keys for free.

> 💡 **Why rotate?** Duplicate-priority profiles usually mean "I have two backup keys, use them equally." Rotating them means neither gets hammered while the other sits idle.

**The task router's quota check:**

```go
// server/task_llm.go — simplified
if selection.profileID == 0 || !isQuotaExhaustedError(err) {
    yield(err); return // pass through
}
// it IS a quota error on a task-chain profile
transition, _ := hooks.exhaust(selection, err)
if transition.NextProfileID == nil {
    return ErrChainExhausted // chain empty — hard stop
}
// loop and retry on the next profile
```

Three logical checks before advancing the chain:

- Was this a **task chain** profile (not a binding or global fallback)? Otherwise, **don't touch task state** — bindings are exclusive.
- Is the error **actually quota exhaustion** (strict check)? Otherwise, let it through — it's probably transient.
- Is there a **next profile** to fall back to? Otherwise, mark the chain exhausted — the task stops.

Each check has an important reason. If we skipped the first check, a bound profile's failure would try to advance a chain that doesn't exist for that task. If we skipped the second check, a transient 429 would **burn through every profile** quickly. If we skipped the third, we'd retry the last profile forever.

### The state that makes it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `llm_profiles` | DB | profile definitions (endpoint, key, model, priority) |
| `tasks.llm_profile_ids` | DB | per-task chain |
| `tasks.active_llm_profile_id` | DB | where the chain currently is |
| `tasks.llm_failover_state` | DB | "ok" / "exhausted" — audit signal |
| `Registry.m[profile.id]` | memory | breaker state per profile |
| `llm_health` | DB | persisted breaker state (survives restart) |
| `llm_usage` | DB | one row per call, always-on |
| `llm_records` | DB | full request/response (gated debug) |
| `settings.llm_retry_policy` | DB | the 5 retry layers, global config |

A small amount of state, well-organized. The critical insight: **memory + DB together**:

- The **Registry** is fast (in-memory map) but **backed by DB** so state survives restarts.
- The **task chain pointer** lives in DB (authoritative) but gets **mirrored into memory** (`Task` struct) so hot-path reads don't hit the database.

This is the standard pattern in ARTEX — *"make reads fast, but never lose the truth on restart."*

---

## Wrapping up

Let's recap what we've learned:

- **Providers** are clients that talk to one model — configurable from UI profiles or environment variables. A **`Config`** describes one connection (format, endpoint, key, model).
- **Routing precedence** is **specificity order**: `agent binding → task LLM chain → global fallback`. The most specific answer wins.
- **Failure types matter**. Quota exhaustion (402, "余额不足") is **permanent** — advance the task chain. Transient errors (429, 5xx, network) are **temporary** — try the next provider for *this* call. Bad requests (400) **should never fail over** — they'll fail everywhere. Deterministic errors (401, 403, 404) trip the breaker **immediately**.
- **The Pool** wraps a **process-wide chain** of members and walks it on failure. The **safe window rule** says: only fail over **before any output is emitted**. Non-streaming is always safe.
- **The Circuit Breaker** tracks each profile's health. **Hard failures** trip on the first occurrence; **soft failures** need 3 in a row. Cooldown **grows**: 1 min → 5 min → 30 min. **Shared across all tasks** — one task's discovery saves every other task. Persists across restarts.
- **Five retry layers** patch different gaps: Connect, Empty, Stream, Breaker, Intent. Configuration comes from **profile override → global policy → built-in default** — the same layered fallback pattern as routing.
- **Usage metering** is always-on — one row per call (success or failure) → cost tracking is **complete**, groupable by model, profile, task, or worker.

Every piece has a job:

- **Task chain** — handles "this account is dead"
- **Pool** — handles "this endpoint hiccupped"
- **Circuit breaker** — prevents wasting retries on a dead line
- **Retries** — patch small gaps before deeper failover
- **Metering** — logs everything for cost and diagnosis

Together they let Alice's task **keep running** through a midnight outage — automatically.

In the next chapter, we'll look at what happens **inside one Worker's tool call** — how tools are assembled from all these sources, when they're allowed to run, and why some tools wait in a "deferred" state before becoming visible. That's covered in [Chapter 6: Tool Assembly, Catalog, and Deferred Gating](06_tool_assembly_catalog_and_deferred_gating.md).

➡️ **[Chapter 6: Tool Assembly, Catalog, and Deferred Gating](06_tool_assembly_catalog_and_deferred_gating.md)**

