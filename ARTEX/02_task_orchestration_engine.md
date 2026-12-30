# Chapter 2: Task Orchestration Engine

In [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md), we learned that ARTEX stores everything it knows in two linked graphs: the shared **Asset Graph** ("what exists?") and each task's private **Exploration Graph** ("what was tried and learned?").

Those graphs are full of knowledge. But knowledge sitting still doesn't find bugs. Someone has to look at the graph and say: *"the login form hasn't been tested yet — let's test it."* Someone else has to actually *do* that test. Then someone has to notice the new fact that came back and decide what happens next.

That "someone" is the **Task Orchestration Engine**.

## The problem: graphs don't move by themselves

Imagine Alice creates a task with the goal *"find vulnerabilities in example.com"*. At that moment, ARTEX has:
- a **goal** node in the exploration graph,
- one **root asset** (`example.com`) in the asset graph,
- and nothing else.

No intents. No facts. No findings. The graphs are **seeds** waiting to grow.

Something must now decide: *what should we try first? Who should try it? What happens after it reports back?* And that "something" must keep working **even while the user isn't watching** — because a security assessment might run for hours.

## Meet the air-traffic controller

The simplest way to understand the engine is to picture a busy airport.

| In the airport | In ARTEX |
| --- | --- |
| 🗼 Control tower | The **Engine** — decides what's allowed to take off |
| 📋 Flight plans | **Intents** — proposed next steps in the exploration graph |
| ✈️ Pilots | **Workers** — one per flight; each flies one intent |
| 🧭 Dispatcher | The **Planner** — looks at the whole map and plans the day's flights |
| 🛬 Runway slots | **Concurrency slots** — limited; extra flights wait in line |
| ⛔ "Ground all flights" | **Pause** — stop work, but keep the airport open |
| 🌇 End of the day | **Timeout** — every plane must land by then |
| 🚧 Closing the airport | **Delete barrier** — let planes land, then demolish |

The controller never flies a plane itself. It just guarantees the **right** plane flies at the **right** time, and that **nothing** flies when it shouldn't. That's exactly what the engine does.

## The central use case

Let's follow Alice one more time. She creates **Task #42**:

- **Goal**: "Find vulnerabilities in `example.com`"
- **Seed asset**: `example.com` (a root domain)

Here's the minimal journey we want to understand:

1. Two roles wake up: a **Planner** (sees the whole graph) and a few **Workers** (each handles one intent).
2. The **Planner** reads the graph, sees `example.com` hasn't been explored, and writes an intent: *"enumerate subdomains of example.com"*.
3. A **Worker** claims that intent and does the work (DNS lookups, HTTP probes). It records what it found as a **fact**.
4. That write **wakes** the Planner. The Planner reads the new fact, notices `shop.example.com`, and writes new intents: *"test login form"*, *"check `/robots.txt`"*...
5. Other workers **claim** those intents and the loop repeats.
6. Eventually the Planner judges that every goal is met — or a timeout fires — and the task ends.

That's the whole dance. Everything else in this chapter is detail.

---

## Concept 1: Two roles — Planner and Workers

The engine splits work into **two simple jobs**.

### The Planner: *what should happen next?*

The Planner is the **strategist**. It reads the entire exploration graph and the goal, then decides what to try next. It's the only role allowed to create new intents.

Planners run **once per "round"** — one LLM call reads the graph and outputs either new intents or a verdict of "we're done".

### The Workers: *do this one thing*

Workers are the **doers**. Each worker repeatedly does the same three things:

1. **Claim** one open intent (atomic: only one worker can win a given intent).
2. **Execute** it (call tools, visit the target, observe results).
3. **Write the result back** into the exploration graph as facts/findings.

Then it loops and claims the next intent.

### How many workers?

ARTEX starts **3 workers per task** by default. You can change that in settings (`workers`). This number is *per task*, not global — it's the size of that task's little workforce.

```go
// Simplified: Engine.Run starts 1 planner loop + N worker loops per task.
func (e *Engine) Run(ctx context.Context, t *Task) {
    workers := e.m.Workers() // reads setting, default 3
    runTaskRoutine(rt, func(loopCtx context.Context) { e.plannerLoop(loopCtx, t) })
    for i := 0; i < workers; i++ {
        name := fmt.Sprintf("work#%d", i+1)
        runTaskRoutine(rt, func(loopCtx context.Context) { e.workerLoop(loopCtx, t, name) })
    }
}
```

Every task gets its own Planner goroutine and its own pool of Worker goroutines. They all live inside **one shared task context** (`loopCtx`) so that when the task is paused, deleted, or shut down, all of them can be stopped together.

> 🔑 **Key idea:** the Planner *creates* work, the Workers *perform* it. They never do each other's jobs.

---

## Concept 2: The event-driven loop — "wake up when the graph changes"

The most important design decision in the engine is this: **the Planner does not poll.** It waits.

Think of the Planner as a dispatcher sleeping at their desk. A bell rings when something changes:

- the user creates the task,
- a worker finishes an intent,
- the user adds a hint or a new goal,
- the heartbeat timer fires (default: every 10 minutes),
- the user hits "resume".

The bell is a single channel: `t.notify`. Anyone who wants the Planner to re-plan just does `t.Notify()` — a **non-blocking** push into a buffered channel of size 1. If several things happen at once, they collapse into one wake-up. That's called **debouncing**.

```go
// Notify is a non-blocking nudge: "something changed, wake the planner."
func (t *Task) Notify() {
    select {
    case t.notify <- struct{}{}:
    default: // channel already has a pending wake — that's fine
    }
}
```

This is why the engine is described as **event-driven**: nothing burns CPU looping "is there new stuff yet?" The Planner literally sits in a `select` waiting for the channel.

### What happens when the bell rings?

Once the Planner wakes, it waits a small **debounce window** (800 ms by default) to let any other simultaneous changes pile up. Then it runs **one planning round**:

```go
// Simplified: plannerLoop waits for a trigger, then plans once.
for {
    select {
    case <-ctx.Done(): return
    case <-t.notify:   runRound("edge")
    case <-heartbeat.C: runRound("heartbeat")
    }
    resetPlannerTimer(heartbeat, interval) // re-arm the 10-min heartbeat
}
```

- **`edge` trigger** — usually a worker finishing an intent or the user adding something.
- **`heartbeat` trigger** — a periodic safety net: if the graph has been silent for 10 minutes and the task isn't done, re-plan anyway.

Before starting the round, several **guards** fire:

1. Is there an LLM configured? If not, stay idle.
2. Is the task paused? Then do nothing (`paused` is checked here).
3. Is the task being **deleted**? Then do nothing.
4. Is the task already in a **terminal** state (done/failed/timeout)? Then do nothing.
5. Is the task **settling** (in the timeout wind-down)? Then do nothing — the final round is driven by the timeout coordinator, not here.

These guards are what make the loop "safe": a wake-up is always checked, never blindly processed.

### What actually happens in a round

A round is one call to `planner.Plan(...)`. Internally, the Planner:

- reads a small overview of the exploration graph,
- reads any pending **trigger events** (which intents just finished, which findings appeared),
- asks the LLM *"given all this, what should we try next?"*,
- writes the answer back as new intent nodes (or a "goal met" verdict).

For our purposes, the important thing is the **output**: new intents in the graph, which workers will pick up on their next claim attempt.

---

## Concept 3: Intent lifecycle — from "open" to "done" (or one of its cousins)

Every intent is a row in `exploration_nodes` with a **state** column. The engine treats state as a small state machine:

```mermaid
stateDiagram-v2
    [*] --> open: planner creates it
    open --> running: worker claims it
    running --> done: finished normally
    running --> exhausted: hit step/time limit
    running --> blocked: error during run
    running --> paused: user paused mid-run
    running --> stopped: planner killed it, or task ended
    open --> deleted: soft-deleted by user
    paused --> open: user resumed it
    paused --> deleted: hard-deleted by user
```

Let's walk through the important ones:

| State | Meaning | Who moves it there |
| --- | --- | --- |
| `open` | Waiting for a worker to pick it up | Planner (creates), user (resume) |
| `running` | A worker is executing it right now | Worker (claims) |
| `done` | Completed normally | Worker (after execution) |
| `exhausted` | Ran out of steps or time — but *did* something | Worker (on step/time limit) |
| `blocked` | Hit an error — cannot continue | Worker (on failure) |
| `paused` | User paused this specific intent | Server (user action) |
| `stopped` | Killed by planner or task done | Worker (on cancel) |
| `deleted` | User removed it | Server (soft delete) |

### The critical invariant: "at most one worker per intent"

How do you guarantee two workers don't accidentally grab the same intent? **Atomic compare-and-set.** The database stores the state; two workers try to flip `open` → `running` at the same instant; only one succeeds.

```go
// claimNext tries each open intent until one claim succeeds.
func (e *Engine) claimNext(t *Task, name string) *db.Node {
    fr, _ := t.Store.Frontier(20) // list up to 20 open intents
    for _, in := range fr {
        if ok, _ := t.Store.ClaimIntent(in.ID, name); ok {
            return in // atomic open → running; at most one worker wins
        }
    }
    return nil
}
```

The `ClaimIntent` call is a **single SQL update** of the form:

```sql
UPDATE exploration_nodes
   SET state = 'running', owner = $name
 WHERE id = $id AND state = 'open';
```

If another worker already flipped that row, the `UPDATE` affects 0 rows, the claim "fails", and we try the next one. No locks needed at the application level — the database is the arbiter.

> 💡 **Why is this important?** Without an atomic claim, two workers could both think they own the same intent, double-write facts, and waste LLM tokens. The state transition is cheap protection against a lot of chaos.

### What happens at the end of an intent run

When `worker.Execute(...)` returns, the worker must decide which terminal state fits:

```go
// Terminal state selection (simplified).
state := "done"
switch {
case err != nil:                        state = "blocked"
case reason == harness.ReasonMaxTurns:  state = "exhausted"
case reason == harness.ReasonTimeout:   state = "exhausted"
}
```

Three branches, each meaningful:

- **`done`** — the worker finished what it set out to do. The Planner can treat this as "covered."
- **`exhausted`** — it hit its step limit or time limit *without* finishing. Not a failure, just partial coverage. The Planner learns to try a different angle.
- **`blocked`** — a real error (bad tool output, transient failure after retries). The intent is parked for later inspection.

After the state write, the worker **notifies the Planner**: `t.NotifyDone(intent.ID)`. This is what closes the loop — the Planner wakes on the *next* `select` iteration, sees the freshly-updated graph, and can plan accordingly.

```go
// After the terminal state is written, tell the planner "an intent finished."
t.NotifyDone(intent.ID)
```

You can think of this as the **"echo"** of the whole loop:

> Planner creates intent → Worker claims it → Worker runs it → Worker writes result → Worker tells Planner → Planner re-plans.

---

## Concept 4: Pause and Resume — the two-direction switch

An analyst might want to **pause** a task. Maybe they spotted something suspicious and want to inspect it before letting the AI keep going. Maybe it's dinner time.

Pausing must be **instant** and **safe**:
- The Planner must not start a new round.
- Workers must not claim new intents.
- **But** any in-flight LLM call must be cancelled too — otherwise a slow worker might keep running for minutes after "pause" was pressed.

### The trick: cancel *and* flag

The engine uses **two mechanisms together**:

```go
// Pause: flip the flag AND cancel any in-flight work.
func (e *Engine) Pause(taskID string, cause error) {
    e.paused.Store(taskID, true)     // flag: "don't start new things"
    e.cancelExec(taskID, cause)      // cancel: "stop what's already running"
}
```

The **flag** (`paused`) is what all the loops check at the top of each iteration — `IsPaused(t.ID)` returns true, so the Planner and Workers immediately idle.

The **cancel** reaches into any in-flight `planner.Plan` or `worker.Execute` call and demands it stop. The cancellation carries a **named cause** (a small struct with a `Code` field like `"paused_by_user"`) so the code that catches the cancellation can figure out *why* it was cancelled:

> Was this a user pause? A deletion? A task timeout? A goal-completion kill? Each one needs different cleanup.

That's the **"cancel with cause"** pattern. It's why you'll see `agent.AbortPausedByUser`, `agent.AbortTaskDeleted`, `agent.AbortGoalMet` etc. scattered through the code — these are all just different explanations for the same cancellation.

### Resuming

Resuming is the mirror image:

```go
// Resume: clear the flag and nudge the planner.
func (e *Engine) Resume(t *Task) {
    // Never clear a pause that was installed by deletion —
    // deletion owns the pause barrier until cleanup finishes.
    if e.IsDeleting(t.ID) { return }
    e.paused.Delete(t.ID)
    t.Notify() // wake the planner
}
```

Two things happen:

1. The `paused` flag is cleared.
2. The Planner gets a nudge (`t.Notify()`) so it wakes up and plans the next round.

Meanwhile, any worker that was **cancelled mid-intent** during the pause has already written the intent back to `open` state — so it'll be re-claimable on resume. And the worker's LLM conversation is preserved in its transcript, so it continues from where it stopped instead of restarting.

> 🧠 Enforced via **`context.WithCancelCause`**: the task's "execution context" carries its own cancellation function. Every long-running Planner and Worker call receives this context, so one `cancel(cause)` call stops them all.

---

## Concept 5: Timeout — the end-of-day bell

A task can be created with a **timeout** (in seconds): *"give me results within 1 hour"*. When the timeout is set, the engine spawns a **deadline coordinator** — a single goroutine that watches the clock.

The clock is **wall-clock** (real time), not CPU time. That means the deadline keeps counting through pauses, fake retries, and idle loops. If the task hasn't finished by then, the coordinator takes action.

### The ordered settle sequence

The coordinator doesn't just scream "timeout!" — it drives a **gentle wind-down** so that whatever work has already been done is preserved:

1. **Mark the task as settling** — this tells all loops "stop accepting new work".
2. **Wait for in-flight work to drain** — any Planner round or Worker run that's already mid-flight gets up to **90 seconds** to finish cleanly and write results back.
3. **If drain doesn't finish in time** — hard-cancel whatever's left.
4. **Run one final Planner round** — the Planner gets one last chance to say *"actually, goals are met"* before we declare timeout. This is important because sometimes the very last fact was the deciding one.
5. **Write the terminal status** — either `done` (if the final round said goals are met) or `timeout` — using a guarded write that never overwrites an already-terminal status (so a racing `done` from the normal path wins).

```go
// Simplified settlement sequence.
e.markSettling(t.ID)                       // stop accepting new work
for e.inflightCount(t.ID) > 0 {            // wait for in-flight to drain
    if time.Since(start) > 90*time.Second { e.cancelExec(t.ID, ...); break }
    time.Sleep(500*time.Millisecond)
}
met := e.runFinalPlannerRound(ctx, t)      // one last planner call
status := "timeout"; if met { status = "done" }
e.m.SetTaskStatusGuarded(t.ID, status)     // first terminal write wins
```

> 🕰️ **Why the "final planner round"?** Imagine a task that found the vulnerability at minute 59 of a 60-minute budget. Without that final chance to say "we're done," it would be declared `timeout` even though the work was complete. The settle sequence honors the *spirit* of the deadline, not just its letter.

### The `settling` flag

While the coordinator is in this process, it sets a **`settling`** flag on the task. Every loop (Planner, Workers) checks it:

- If `settling`: don't start new work — the deadline has arrived.
- The only thing still allowed is the final Planner round, driven by the coordinator itself.

That's why you'll see `e.isSettling(t.ID)` guards scattered around `plannerLoop` and `workerLoop` in the code.

---

## Concept 6: Deletion barrier + clean shutdown

Deleting a task is the most **dangerous** operation. Two things can go catastrophically wrong:

- A **new Planner round** starts while the database rows are being deleted → FK violation, data corruption.
- An **in-flight Worker** writes back after its parent exploration is gone → orphan rows.

ARTEX prevents both with a **deletion barrier** — a strict "wait for everyone to leave the building, then demolish it" protocol.

### Phase 1: Install the barrier

Before *any* data is touched, `BeginDelete` runs:

```go
// BeginDelete: install the barrier. After this, no NEW task work is admitted.
func (e *Engine) BeginDelete(taskID string) bool {
    e.deleteMu.Lock()
    if _, loaded := e.deleting.LoadOrStore(taskID, true); loaded { return false }
    e.paused.Store(taskID, true) // temporarily pause to stop in-flight work
    e.deleteMu.Unlock()
    e.cancelExec(taskID, agent.AbortTaskDeleted)
    return true
}
```

This does two things:

1. Sets a `deleting` flag — from now on, **any new task-owned operation is refused**.
2. Pauses the task (just like `Pause`) so in-flight Planner/Worker calls are cancelled.

### Phase 2: Gate new operations

Every long-running operation (a Planner round, a Worker execution, a Worker claim) starts by asking permission:

```go
// beginTaskOperation: "am I allowed to run?" Returns false if deletion is in progress.
func (e *Engine) beginTaskOperation(taskID string) bool {
    e.deleteMu.RLock()
    defer e.deleteMu.RUnlock()
    if e.IsDeleting(taskID) { return false }
    atomic.AddInt64(e.inflightCounter(taskID), 1) // track that I'm here
    return true
}
```

Three things:

- **Read lock** on `deleteMu` — so `BeginDelete` can't slip in *right after* we checked (this closes a race window).
- **`IsDeleting`** check — if deletion started, refuse.
- **Increment the inflight counter** — the deletion handler uses this number to know when everyone has left.

When the operation finishes, it calls `defer e.decInflight(taskID)` to decrement.

### Phase 3: Wait for drain

The deletion handler loops until `inflightCount == 0`. Meanwhile, no new operation can enter (the barrier rejects them). Once the count hits zero, everyone is gone — the building is empty.

Now the database rows can safely be removed, the files staged, the assets detached, and so on. (Chapter 14 will cover the *content* of deletion; here, we only care about the **barrier**.)

### Phase 4: Clean shutdown (`StopTask`)

After the database deletion **commits**, the engine has one more job: tear down *every* lingering piece of the task's runtime so no goroutines or memory remain.

```go
// StopTask: cancel the whole runtime, wait for goroutines, clear state.
func (e *Engine) StopTask(taskID string) {
    e.deleting.Store(taskID, true)       // barrier stays installed
    e.cancelExec(taskID, agent.AbortTaskDeleted)
    if rt := e.runtimes[taskID]; rt != nil { rt.cancel() }
    if rt := e.runtimes[taskID]; rt != nil { rt.wg.Wait() } // wait for EVERY goroutine
    e.started.Delete(taskID)             // clear the flags
    e.lastAct.Delete(taskID)
    e.paused.Delete(taskID)
    e.deleting.Delete(taskID)
    // ... (many more maps cleared)
}
```

The `taskRuntime` structure tracks **every long-lived goroutine** (Planner, Workers, deadline coordinator) with a `sync.WaitGroup`:

- `rt.cancel()` cancels the task's root context → every goroutine wakes and exits.
- `rt.wg.Wait()` blocks until they've *actually* returned.
- Then all per-task state (last-activity time, round counters, worker handles, ...) is wiped.

This is what "**clean shutdown**" means: no goroutine leaks, no dangling channels, no memory that references a deleted task.

### What if the deletion **fails** after the barrier was installed?

A **rollback path** (`AbortDelete`) exists:

- If the pause was *temporary* (deletion-only), it's cleared and the task resumes.
- If the task was *already user-paused* before the delete started, the pause is **retained** — no accidental "resume" of something the user explicitly paused.

The barrier's atomicity is tested heavily (see `server/task_delete_barrier_test.go`) because getting this wrong is a subtle source of data corruption.

---

## Concept 7: Concurrency admission — the FIFO queue

The engine also enforces a **global limit on how many tasks can run at once**. By default this is **off**; when enabled, the default cap is **5 running tasks**.

The rule is: **if a new task wants to start but all slots are taken, it goes into a FIFO queue** and waits until one opens up.

### How does a task get admitted?

Every path that starts work on a task — creating one, resuming one, reopening a `blocked` intent — funnels through the same **`admitTask`** function:

```go
// Simplified: admitTask either starts the engine OR queues the task.
if enabled && atCapacity {
    s.engine.Pause(t.ID, agent.Causef("queued_for_admission", ...))
    // persist queued=true via ApplyTaskAdmission
    return true, nil
}
s.startAdmittedTask(t, mode) // start the engine
return false, nil
```

Three potential reasons a task gets queued:

1. **At capacity** — `runningTaskCount() >= limit`.
2. **No LLM ready** — no runnable planner/worker can be resolved for this task right now.
3. **Earlier queued task** — a FIFO guarantee (*"someone else is ahead of you, they run first"*).

Notice that **queuing pauses the engine** (via the same `Pause` we saw earlier). That's crucial — it means the task is *fully stopped*, not "kind of running in the background while it waits." It'll be resumed as soon as it's dequeued.

### How does the queue drain?

A **reconciler** (`reconcileConcurrency`) runs after every lifecycle change (task created, task paused, task deleted, task resumed, ...). It:

1. Sorts all queued tasks by `queued_at` (FIFO). Old rows without a real timestamp fall back to task ID order (monotonic, so still oldest-first).
2. Counts free slots (`limit - runningTaskCount`).
3. Walks the queue **in order** and admits the first eligible task, decrementing the free slot count.

```go
// reconcileConcurrency: promote queued tasks in FIFO order into free slots.
for _, entry := range sortedQueue {
    if slots <= 0 { break }        // no more room
    if entry.task is paused/not-ready { continue } // skip, keep FIFO order
    admit(entry.task); slots--
}
```

Notice the **skip** rule: if a queued task isn't eligible (its LLM is temporarily unavailable), we *skip it* but don't lose its place — the *next* task gets admitted instead. This prevents one bad task from blocking the whole queue.

### Where the DB and the runtime agree

The trickiest part of concurrency admission is keeping **two sources of truth** in sync:

- The **PostgreSQL row** (`tasks.status`, `tasks.queued`, `tasks.queued_at`, `tasks.queue_mode`)
- The **in-memory Engine** (`paused` map, `started` map, runtime goroutines)

To avoid split-brain, the code routes **all admission transitions through one function** (`ApplyTaskAdmission`) which does a single atomic `UPDATE` and then reflects the committed state into the in-memory `Task` struct. If the DB refuses (e.g. a concurrent transition changed the row first), the in-memory change is rolled back. Tests called `Test...Lifecycle...` exercise these edge cases aggressively.

---

## Walk through the use case

Let's put it all together for **Alice's task #42**.

**Step 1 — Task created.**
`createTask` inserts the `tasks` and `explorations` rows, then calls `admitTask(task, "bootstrap")`. Concurrency is off (or a slot is free), so the task is admitted and `startTaskEngine` begins.

**Step 2 — Goals are decomposed.**
Before the engine loops start, one LLM call turns the raw goal into 1–3 structured goals (`createGoals`). This runs *before* the loops so the Planner can't plan before the goal node exists.

**Step 3 — Engine starts.**
`Engine.Run` spawns 1 Planner goroutine and 3 Worker goroutines. If the task had no seed intent, the Planner gets an immediate nudge (`t.Notify()`).

**Step 4 — First planning round.**
The Planner wakes, waits 800 ms for debounces, checks its guards (LLM ready? not paused? not deleting? not terminal?), and calls `planner.Plan`. The LLM reads the graph, sees `example.com` untouched, and outputs an intent node: `{kind: "intent", state: "open", payload: "enumerate subdomains"}`.

**Step 5 — Workers claim and execute.**
Worker #1 is idle. Its `claimNext` calls `Frontier(20)`, lists the one open intent, calls `ClaimIntent` which atomically flips `open` → `running`. Now Worker #1 owns the intent. It calls `worker.Execute`, which runs tools (DNS, HTTP, etc.), writes facts and anchors to the exploration graph, and returns.

**Step 6 — Worker reports back.**
Worker #1 picks a terminal state (`done`, since it completed), writes it to the intent, and calls `t.NotifyDone(intent.ID)`. The `done` trigger joins the pending-triggers list and the Planner's `notify` channel gets a signal.

**Step 7 — Next planning round.**
The Planner wakes again. It drains the trigger list (*"Worker #1 finished intent #7 — it discovered `shop.example.com`, `api.example.com`, and two open ports"*). It reads the fresh graph and, seeing new assets, creates new intents: *"test login form"*, *"scan ports on api.example.com"*, and so on.

**Step 8 — Cycle repeats.**
Workers #2 and #3 claim intents. Their writes wake the Planner. The graph grows. Coverage grows. Eventually a finding is recorded or the goals are met.

**Step 9 — Task ends.**
Two possible endings:
- **Goals met**: the Planner's next round returns `met = true`. The engine cancels in-flight workers (they're now pointless), writes `status = "done"`, and the task becomes terminal.
- **Timeout fires**: the deadline coordinator runs its settle sequence, the final planner round is asked "are we done?", and either `done` or `timeout` is written.

Either way, all the loops see the terminal status and go quiet. The task rests.

---

## Under the hood

### The full loop, one picture

```mermaid
sequenceDiagram
    participant U as User
    participant E as Engine
    participant P as Planner
    participant W as Worker
    participant G as Graph

    U->>E: create task #42
    E->>G: seed root asset (example.com)
    E->>P: start planner loop
    E->>W: start 3 worker loops

    Note over P: wakes on notify
    P->>G: read graph overview
    G-->>P: goal + 1 asset
    P->>G: create intent "enumerate subdomains"

    Note over W: worker #1 claims
    W->>G: claim intent (open to running)
    W->>G: write facts (subdomains, ports)
    W->>G: set intent done

    W->>P: NotifyDone(intent #7)
    Note over P: debounce 800 ms
    P->>G: read graph + trigger "intent #7 done"
    G-->>P: new facts
    P->>G: create intents "test login", "scan API"

    Note over W: workers #2 and #3 claim the new intents

    Note over P,G: Planner continues processing until all goals are met
    P->>G: verify all goals met
    P-->>E: met=true
    E->>E: cancel execution, set status=done
```

### The state-making decisions, one file at a time

Here's how the concepts above map to actual files:

| Concept | File | Where to look |
| --- | --- | --- |
| Planner + Worker loops | `server/engine.go` | `plannerLoop`, `workerLoop`, `runIntent` |
| Event-driven wake-up | `server/engine.go` | `plannerLoop` (the `select` around `t.notify`) |
| Intent claim | `server/engine.go` | `claimNext` |
| Pause + Resume | `server/engine.go` | `Pause`, `Resume`, `execContextFor` |
| Timeout | `server/engine_timeout.go` | `deadlineCoordinator`, `settleTask`, `runFinalPlannerRound` |
| Deletion barrier | `server/engine_timeout.go` + `server/engine.go` | `beginTaskOperation`, `BeginDelete`, `StopTask` |
| Concurrency admission | `server/goals.go` + `server/manager.go` | `admitTask`, `reconcileConcurrency`, `ApplyTaskAdmission` |
| Task-level control APIs | `server/task_control.go` | `applyTaskControl`, `applyIntentControl` |
| Task session state | `server/manager.go` | `Task`, `taskLifecycleState` |

### A couple of code moments worth pausing on

**1. Why `cancel` needs a *cause*.**

Every cancellation in the engine carries a small **AbortCause** instead of just `context.Canceled`. This lets the worker's cleanup code look at *why* it stopped and decide what to do:

```go
// Simplified: different causes mean different cleanup.
switch context.Cause(workCtx).Code {
case "paused_by_user":
    // Return intent to 'open' — resume will pick it up again.
case "killed_by_planner":
    // Move intent to 'stopped' — do NOT rewrite results.
case "task_timeout_settling":
    // Move intent to 'exhausted' — the timeout is which ended us.
}
```

**2. Why the `defer decInflight` pattern is everywhere.**

Look at any path that does real work for a task:

```go
if !e.beginTaskOperation(t.ID) { return } // check barrier + increment
defer e.decInflight(t.ID)                 // always decrement on the way out
// ... do the work ...
```

The `defer` guarantees the counter goes down even if the work panics. Combined with the delete barrier, this means **deletion can always reach `inflight == 0`** — no matter what flow the work is in when the user hits "delete".

---

## Wrapping up

Let's recap what we've learned:

- The **Task Orchestration Engine** is the "air-traffic controller" for each task: it decides what work is allowed to start, when, and safely stops it.
- It has **two roles**: a **Planner** that creates intents from graph state, and **Workers** that claim and execute one intent at a time.
- The loop is **event-driven**: workers write to the graph → they call `Notify` → the Planner wakes (debounced) → new intents come out → workers claim them → repeat.
- **Intents** move through a small state machine (`open` → `running` → `done` / `exhausted` / `blocked` / `paused` / `stopped` / `deleted`), with **atomic claims** preventing double-work.
- **Pause** stops work instantly by *both* flipping a flag *and* cancelling in-flight LLM calls with a **named cause**.
- **Timeout** runs an ordered **settle sequence** — stop new work, drain in-flight work, ask the Planner one last time, write the terminal status.
- **Deletion** installs a **barrier** that (a) refuses new task operations and (b) waits for in-flight ones to leave — before the database rows are touched.
- **Concurrency admission** caps how many tasks run at once and queues the rest in **FIFO order**.
- **Clean shutdown** (`StopTask`) tears down every goroutine, waits for them, and clears engine state so nothing leaks after a task is deleted.

This is the machinery that turns "knowledge in two graphs" into "work that actually happens".

In the next chapter, we'll zoom in on one of the most important inputs to the Planner: **what is in scope for this task, and what does coverage look like?** That's covered in [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md).

➡️ **[Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md)**

