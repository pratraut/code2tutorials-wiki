# Chapter 13: Cold-Node Compaction and Digests

In [Chapter 12: Chat Conversations and Side Questions](12_chat_conversations_and_side_questions.md), we built the "quiet side desk" — a way for a human to ask questions without disturbing a running task. We spent that chapter keeping *side* context small and bounded.

Now we zoom back into the **main task's own notebook**. Because there's a second "too much context" problem hiding right in the middle of the exploration graph — and it grows quietly, one Worker fact at a time.

---

## The problem: the endless wall of notes

It's 3 AM. Alice's task #42 has been running for **six hours**. Workers have done a lot. Let's count the paper:

- **180 facts** — *"found subdomain"*, *"port open"*, *"login form accepts SQLi"*, *"SQL error returned"*, …
- **60 intents** — most settled (`done`), a few `blocked`, one or two still running.
- **Some findings**, goals, hints, and the root `begin` node.

Every time the Planner wakes up (every time a Worker writes something), it reads a **graph overview** to decide what to do next. That overview lists the whole exploration graph.

**180 facts + 60 intents = a very long overview.** By hour six, the Planner is drowning in its own history.

Here's the painful part: **most of that history is settled and irrelevant.** Nobody is going to touch intent #12 (which timed out two hours ago) or fact #34 (an unremarkable DNS lookup). They are *cold*. But they're still sitting in the overview, crowding out the few things that actually matter.

The Planner's context window is finite. If the overview keeps growing linearly with task time, then **the more work has already been done, the harder it becomes to do the next thing** — which is exactly backwards.

We need a way to **summarize the cold part** of the graph — while keeping the hot part fully visible, and while making sure **nothing is ever lost**.

---

## The central use case

Alice's Planner wakes up at 3 AM. Here's the checklist we want to be true:

1. ✅ The **recent** work (the last few rounds, all the live branches, everything near the current frontier) is **fully visible** — full summaries, full state, no compression.
2. ✅ The **old, settled** work is **folded** — replaced by a small handful of compact **digest** paragraphs.
3. ✅ Every folded fact can still be **expanded back** to the original detail in one call — no information is permanently lost.
4. ✅ If a folded node later **comes back to life** (a new intent references it), it **becomes visible again** — the digest no longer hides it.
5. ✅ The folding is **conservative** — it never folds something a live branch depends on, and it waits a few rounds before deciding something is really cold.
6. ✅ Nothing gets folded twice, and re-folded regions **merge cleanly** into one digest when they later connect.
7. ✅ A **broken compression call** never loses the originals — the nodes are still there, just filed into the digest later.

Think of the **case-file archive** from the description: at some point a law firm stops keeping every paper note in the hallway. They **bundle a connected set of old case notes** into a **summary folder** and file it. The detailed papers are still in the cabinet — you can look them up any time — but the planner glancing down the hallway sees the *summary folder* instead of a **wall of notes**.

Every concept in this chapter makes one line of that checklist true.

---

## Concept 1: Hot and Cold — "which notes are in play?"

Before we can fold anything, we have to decide **what's cold**.

A node is **hot** if *anything in the current work still depends on it*. The rule is deliberately simple:

> 🔥 A node is **hot** if it is (a) a **live intent**, (b) an **ancestor** of a live intent, or (c) a **direct child** of a live intent.

Let's unpack those three cases.

**A live intent** — an `intent` in state `open`, `running`, or `paused`. That's the current frontier: the Planner still plans *around* it, Workers are still working on it. It stays.

**An ancestor of a live intent** — walk *up* the graph from every live intent. Every fact or intent that a live intent descends from is part of the live branch. The Planner needs to know the history that led here.

**A direct child of a live intent** — a live intent's fresh facts. A Worker that's *running* right now is producing facts as we speak; those facts belong to the live branch.

Everything else — any `fact` or `intent` that isn't in those three groups — is **structurally cold**. It's a top candidate for folding.

```mermaid
flowchart TB
    subgraph Live["🔥 Live branch (hot)"]
        I1["intent #12 (done)"] --> I2["intent #50 (done)"]
        I2 --> F1["fact #51"]
        I2 --> I3["intent #77 (running)"]
        I3 --> F2["fact #88"]
    end
    subgraph Dead["❄️ Structurally cold"]
        F3["fact #20"]
        I4["intent #14 (done)"] --> F4["fact #21"]
    end
```

In this picture:

- **I3 (#77)** is live → it and its direct child **F2 (#88)** are hot.
- **I2, I1** are ancestors of I3 → hot.
- **F1 (#51)** is a child of I2 but not a direct child of a *live* intent, and not on the path to one → **cold**.
- **F3 (#20)** and the **I4 → F4** chain are disconnected from any live branch → **cold**.

> 🧠 **Why this rule?** Because a live branch is *actively being worked on*. Folding anything on it would hide facts the Planner still needs. Everything *else* is history.

**Only `intent` and `fact` can be folded.** Goals, findings, hints, the root node — they stay visible always. (Findings, in particular, are the case-file-of-record from [Chapter 10: Finding Workflow, Reporting, and Retesting](10_finding_workflow_reporting_and_retesting.md); they must never disappear into a summary.)

> 💡 **A note on edges.** The code treats *every* relation (`yields`, `derived_from`, `spawns`) the same way for reachability — `From → To` is always "parent → child", and "ancestor" means *"there's a chain of From→To edges up to here"*. There's one exception: the `covers` edges that bind a **digest** to its members are *derived*, not causal — so they are filtered out when building the graph. Otherwise folding a node would create a `covers` edge back into the hot set and **un-fold itself**.

---

## Concept 2: The Debounce — "wait before you assume it's really cold"

Now, suppose the Planner just finished an intent — the last node of a branch becomes cold. Should we fold it *right this second*?

**No.** And here's why.

The Planner's next round might **re-use** that just-finished intent: derive a new intent from it, or reference one of its facts. If we folded it immediately, the Planner would be looking at a digest — and the **detail** it needs would be one expand call away. Churn.

So ARTEX uses a **debounce**: a node must be *continuously cold* for **R rounds** before it becomes eligible to fold. `R = 6`.

Think of it like a **quiet period** at a news desk:

- A story comes in. The editor waits to see if it's really old news.
- Six rounds pass with no new activity involving it — *then* it goes into the archive.
- If anything touches it *before* that (a new intent derives from it), the counter resets.

### How the debounce is tracked — one tiny stamp

The database stores one small column per node: **`cold_since_round`**. It's the round *when* the node **first went cold** — **not** the round it was *last seen* cold.

That's the trick:

```
Round 40: node goes cold       → stamp := 40
Round 41: still cold           → do NOT re-stamp
Round 42: still cold           → do NOT re-stamp
...
Round 46: round(46) - 40 = 6 ≥ R → eligible ✅
```

Re-stamping every round would keep resetting the age. **Stamping once** preserves *how long* it's been cold.

And if the node **revives** (becomes hot again), the stamp is **cleared** — so if it goes cold again later, the clock starts over.

The whole debounce bookkeeping is a small `stampOp`:

```go
// set = stamp; !set = clear.
type stampOp struct{ ID, Round int64; Set bool }
```

One `stampOp` per change. Set when a node first goes cold; cleared when it revives. There's **no re-stamp** for a cold node that's already stamped — that's what makes "how long it's been cold" survive across rounds.

> 🧠 **Analogy**: a **parking meter**. Put a coin in the first time you park (stamps the time you arrived). Don't re-put a coin every minute — that would keep resetting the meter. When you leave (drive away / reactivate), the meter clears; when you park again, a fresh coin.

---

## Concept 3: Grouping — "fold connected cold nodes together"

Now we have a set of **eligible-cold** nodes: cold long enough (≥ R rounds), and eligible to fold.

**Should every single cold node be folded individually?**

No. If you fold each fact into its own paragraph, you'd have **180 one-line digests** — no better than 180 facts.

Folding is useful when the **summary is smaller than the sum of its parts** — i.e. when there's a **connected set of things to summarize together**. So the first job is **grouping**: partition the eligible-cold set into **connected blocks**.

Two rules:

**Rule ① — fold connected cold nodes.** If cold node A has a real exploration edge to cold node B (`A → B` or `B → A`), they belong to the same block. That's how an intent and all the facts it produced end up folded **together** — *"this intent yielded these four facts"* is a meaningful thing to summarize.

**Rule ② — rescue the "shared-parent singletons".** Two leftover singletons that share **a common direct parent** — even without an edge *between* them — get grouped too.

Rule ② exists for a very common shape: the **flat fan-out**. An intent that settled (maybe `exhausted`) produced fourteen facts. Those fourteen facts all have the same parent — the intent — but no edges between each other. Under rule ①, each is a lone singleton. Under rule 2, they collapse into **one block** of fourteen.

> 💡 **The rescue only touches leftovers.** Rule ② **never** pulls nodes out of a block that already has ≥2 members — nor does it re-shuffle. It only looks at the *components of size 1* left over from rule ①, and rescues those.

### The union-find — the classical way to "group things"

Both rules are implemented with a small, standard data structure called **union-find** (or "disjoint-set union"). You don't need to know its internals — just what it does:

- Start with **each node in its own little group**.
- Look at a pair of nodes that should be **the same group** → **merge** their groups.
- At the end, read off **which nodes ended up together**.

That's the whole picture:

```mermaid
flowchart LR
    subgraph "Rule ① — real edges"
        A1["fact #20"] --- B1["fact #21"]
        A1 --- C1["fact #22"]
    end
    subgraph "Rule ② — shared parent (leftover singletons)"
        P["parent #50 (hot, anchor)"] --> S1["fact #51"]
        P --> S2["fact #52"]
        P --> S3["fact #53"]
        P --> S4["fact #54"]
    end
```

**Rule ①** first unions all cold↔cold edge pairs. **Rule ②** then checks the leftover size-1 components; if a group of them **all** share a parent, they get unioned too.

### The min-block rule (K = 2)

After grouping, **only blocks of size ≥ K** survive. `K = 2` is the default — which means **a single cold node is never folded**, ever.

The reasoning: **folding one node into a digest of one node is pointless** — a "summary" of one fact is the same size as the fact. And it would cost an LLM call to produce. So a **lone cold child** — the leftover that rule ② couldn't rescue because it has no siblings — stays in the graph, unfolded. That's fine; it's small.

> 💡 **Compact summary of the whole concept**: *"fold connected things; fold siblings under the same parent; never fold a lone node."*

---

## Concept 4: The Anchor — "the hot parent is context, not a member"

Look at the shared-parent shape again:

```
parent #50 (hot, exhausted intent)
  ├── fact #51   (cold)
  ├── fact #52   (cold)
  ├── fact #53   (cold)
  └── fact #54   (cold)
```

We want to fold `#51..#54` into **one digest**. But the parent `#50` is **hot** — it's the ancestor of the still-running intent #77 that came out of it. We can't fold #50.

**But the compressor (the LLM that writes the digest) needs to know *what #51..#54 came from*.** Otherwise it's summarizing "an orphan set of facts" without context — and might write *"four facts about… something"*.

**The anchor** solves this. It's the **external parent** — `#50` — fed to the compressor as **context** but *never* a member:

- The digest's **`members`** = `[#51, #52, #53, #54]` — the covers edges point only here.
- The digest's **`anchors`** = `[#50]` — mentioned in the prompt, not folded.

> 🧠 **Analogy**: the archivist bundling old case notes alongside the *case header*. The header (the parent intent) is *referenced* by the summary folder — *"these notes came from investigation X"* — but the header itself isn't a "member" of the bundle. It stays on the desk because it's still in use.

**The compress prompt is very explicit about this**:

- It says *"these are the members to compress"* for the members.
- It says *"these are **common parents / context anchors** — **not members**, just context for understanding where these results came from"* for the anchors.

That distinction is preserved all the way into the digest payload (`member_ids`, `anchor_ids`) — and into the **signature**, which means **an anchor's content version is part of the digest signature**. We'll see why in Concept 7.

---

## Concept 5: The digest — "summarize the block with an LLM"

Now the block is formed. We need to turn it into a single paragraph — the **digest body** — with an LLM call.

### What goes into the compressor

The compression input is a small **connected-subgraph dump** — literally just rendered text:

```
【成员节点（要压缩的）】：
- #51 [fact/confirmed] Found login form at /login
- #52 [fact/confirmed] Form accepts ' OR 1=1 --
- #53 [fact/confirmed] SQL error returned on injection
- #54 [fact/confirmed] app returns HTTP 500 with stack trace

【成员之间的血缘边（父→子）】：
- #51 产出/派生→ #52
- #52 产出/派生→ #53

【共同父 / 上下文锚（不是成员，只用于理解这些结果从哪个意图探出）】：
- #50 [exhausted] Test the login form for SQL injection
```

Three sections. Members first, then the causal edges **among** them, then the anchors as context — with the anchors explicitly labelled *"not members"*.

### The compression prompt — the six rules

The LLM call is one short `Complete` — `Thinking: "disabled"` (a pure summarization, so no need for extended reasoning), `MaxTokens: 1500`. Its system prompt has **six** rules:

1. **Synthesize, don't enumerate.** Follow the causal edges — *"this fact produced that intent, which yielded those conclusions"* — into a narrative. **Don't re-list each summary.**
2. **Keep distinctions.** Different conclusions get said differently. Don't mush them into a vague sentence.
3. **Preserve evidence strength.** Facts with `confidence: observed` vs `inferred` — mark that an *inferred* negative or doubt is *just a guess*, not a conclusion.
4. **Keep ids.** Each conclusion gets the source node ids in parentheses — *"… (#12, #28)"* — so the Planner can `node_detail` any source by id.
5. **Don't invent.** Write only what's actually in the input — no extrapolation.
6. **Length adapts.** Short if there's little to say; longer if many distinct conclusions — but the body should be **noticeably shorter** than the sum of all the input summaries.

> 💡 **Rule 4 is the load-bearing one.** Without node ids in the digest, an expansion from the digest would be a hunt. With them, the Planner reads *"this region concluded the login form is vulnerable (#52, #52, #54)"* and can `node_detail(52)` to see the original fact, **in one call**.

### What the digest node looks like

A digest is a normal `exploration_nodes` row, kind `digest`, with a payload like this:

```json
{
  "body": "Login form at /login accepts SQLi... (#51,#52,#53)",
  "member_ids": {"facts": [51,52,53], "intents": []},
  "anchor_ids": [50],
  "generation": 1,
  "signature": "a1b2c3..."
}
```

Plus **`covers` edges** from the digest node to each member — one per member:

```
digest #90 ─ covers → fact #51
digest #90 ─ covers → fact #52
digest #90 ─ covers → fact #53
```

These `covers` edges are the **source of truth** for "which digest folds node X". The `member_ids` payload field is a **restore cache** — convenient, but the edges are authoritative.

> 🧠 **Why both** — edges *and* payload? Because the `covers` edges are **what the folding is** (the digest *covers* these members — and that's a graph relationship, queryable, validatable). The payload copy is a **fast lookup** for `expand_digest`, so we don't need to join the edges table on every expand.

**The digest's own `state` is `active`.** A digest that gets superseded (we'll get there) moves to `superseded` — a marker that says *"this digest used to cover something, but it's been replaced."* Its node is **kept**, so `node_detail` can still resolve it — but its `covers` edges are **removed**, so it no longer folds anything.

---

## Concept 6: Minor vs Major — "two sizes of compaction"

There are **two** ways compaction can run — and it matters which we pick.

### Minor — "tiered append"

**Minor compaction** folds **the not-yet-covered eligible-cold set** into **new digest segments**. It doesn't touch existing digests.

- New cold nodes appear at the frontier.
- Once enough of them accumulate, minor folds *just those new cold nodes* into a *new* digest.
- The old digests stay as they are.

**Why "tiered append"?** Because the graph grows at the frontier — new cold nodes pile up **downstream** of where we folded before. Folding *new* clusters into *new* digests is cheap and simple.

### Major — "re-derive from source"

**Major compaction** re-derives **all blocks** from the **whole** eligible-cold set — **ignoring the existing digests** — and then **reconciles** against them.

**Why would we ever want to do that?** Two reasons:

**Reason A — merging fragments.** Small minor digests can merge **later** into one big digest. Suppose minor folded `{a, b}` and later `{c, d}` — but a **new edge** now connects `b` to `c`. Those two digests are now really one region. Major sees the whole graph, groups all four into **one** block, and replaces the two fragments with a single digest.

**Reason B — later-connected blocks.** Rule ② might have folded `{x, y}` as **siblings**. But later, an edge `y → x` appears (a new intent derived from the fact). Now major sees the whole thing as one block — which it is.

> 🧠 **Analogy**: minor is *"add a new file folder to the filing cabinet"*. Major is *"spread all the folders across the desk, re-sort them into proper bundles, and re-file"*. You do major **less often** — it's more work — but it's how the filing stays clean.

### The trigger — when to run which?

The Compactor has two thresholds:

| Trigger | Default | Meaning |
| --- | --- | --- |
| **minor** when *uncompressed eligible-cold* ≥ `N` | **20** | enough new cold nodes have piled up — fold them |
| **major** when *active digests* ≥ `M` | **8** | there are now this many digest fragments — merge them |

Each planner round counts both. **No trigger is met → no compaction.** A quiet task does no compaction work.

- **Minor is lighter.** It uses the whole eligible-cold set, groups it, and folds — no supersession.
- **Major is heavier.** It re-derives the *whole* grouping from the source graph, supersedes the stale digests, and folds the *new* blocks.

> 💡 **One extra nuance**: after a minor fold, if the number of **active digests** has just crossed `M` (say minor folded three new blocks, taking us from 6 to 9), the code **immediately** runs a major in the **same** background job. So fragmentation stays bounded.

---

## Concept 7: The signature — "did this block actually change?"

Here's a **big performance question** with major compaction.

Major re-derives every block from source. If it *re-compressed* every block every time — that's a lot of LLM calls, for blocks whose text hasn't changed at all.

**The answer**: compute a **signature** (a hash) per block, and compare against the **signature of the existing digests**.

```go
// A hash over the sorted member ids + each member's content_version,
// plus the anchor ids + versions.
func blockSignature(b block, cv map[int64]int) string {
    // sha256 over "m:<id>:<version>;" and "a:<id>:<version>;"
}
```

Three things feed the signature:

- **The member ids**, in sorted order — a different member set → different signature.
- **Each member's `content_version`** — a member's *content* changed → different signature.
- **The anchor ids and their versions** — an anchor's summary/state change → **affects the body** → different signature.

**Then major compares.** For each new block:

- **Signature matches an existing digest** → reuse that digest. **No LLM call.**
- **No match** → compress afresh.

And **for every existing digest whose signature doesn't appear** among the new blocks → **supersede it** (drop its `covers` edges, mark `superseded`).

```go
// Sketch of the major reconcile:
for _, b := range blocks {
    sig := blockSignature(b, cvers)
    desired[sig] = true
    if _, ok := bySig[sig]; ok { continue }  // reuse — skip LLM
    toCreate = append(toCreate, b)
}
// Supersede stale digests whose sig is no longer in desired
```

Three things to notice:

1. **`desired`** is the set of all block signatures that *should* be active. Anything not in `desired` is stale.
2. **Supersede happens FIRST.** Its comment says: *"a member is never covered by both an old and a new digest"*. If you created the new digest *before* superseding the old one, there could be a moment where a member is covered by **two** digests — a torn state. So the supersede happens **before** the new creates.
3. **The stale digest's node is kept** — the `SupersedeDigests` method only removes its `covers` edges and flips its `state` from `active` to `superseded`. It's still resolvable via `node_detail`.

> 🧠 **Analogy**: the archivist reads each folder. If **what's in it** matches a folder already filed **and** the metadata label (member ids + versions) matches — reuse the existing filed copy. If not — file a new copy, and mark the old one *"superseded — keep the folder for its historical record, but it no longer refers to the current contents."*

**The `generation` counter** doubles as a dedup safety. Fresh folds get `generation = 1`. A major merge that consumes *any* existing digest featuring a member gets `max(generation of overlapping digests) + 1`. So *"this digest is a merge of earlier fragments"* is recorded — and it's a useful thing to read in `expand_digest`'s output.

---

## Concept 8: Expansion — "bring back the papers"

Folding is only safe if **nothing is lost**. The two halves of that promise:

### Half 1 — The folded node is *hidden* in the overview

When the Planner builds its graph overview, the cold region is **not** list-sized facts — it's a `cold_digests` block:

```json
{
  "cold_digests": [
    { "id": 90, "body": "Login form accepts SQLi... (#51,#52,#53)", "member_count": 3 },
    { "id": 91, "body": "Enumerated 8 subdomains... (#12,#28,#41)", "member_count": 4 }
  ]
}
```

**`cold_digests`** is a **flat** list — **not the members**, just the digest bodies with an id. So the Planner sees the **summaries** but not the folded facts. That's the whole point of folding.

Digests are **ordered newest-first** — sorted by the *freshest member id* (member ids are monotonic, so max member id ≈ latest creation time). The idea: a digest near the live frontier is *more likely relevant* than a very old one. There's a **cap** (default 8 shown) — any digest over the cap is listed only by id in a small `more` array, so they stay reachable via `expand_digest`.

### Half 2 — The folded node is one call away

The Planner **can** always look inside a digest. There are **two "restore levels"** to match the way a human opens a file:

**Level 1 — `expand_digest(id)`**. Returns the **member list** — each entry a compact summary (`id`, `summary`, `state`, `confidence`). This is the **digest → detail dossier** step.

```json
// The shape of one member inside expand_digest
{ "id": 52, "summary": "Form accepts ' OR 1=1 --", "state": "confirmed",
  "confidence": "observed" }
```

**Level 2 — `node_detail(member_id)`**. Given one member from the list, this gives **the full chain** — the complete payload, the full evidence, the anchor details. This is the existing per-node tool from [Chapter 9: Traffic Recording and Evidence Binding](09_traffic_recording_and_evidence_binding.md).

So the "expand chain" is:

```
cold_digests  →  expand_digest(90)  →  node_detail(52)
   summary          member list           full detail
```

> 🧠 **Analogy**: the summary folder in the hallway has a **sticky note** on it listing *"Contents: Exhibit 1, Exhibit 2, Exhibit 3 (see index)"*. To see one Exhibit — you pull it from the cabinet (`node_detail`).

**An important subtlety**: **`expand_digest` is a *distinct tool* from `node_detail`.** Why not just reuse `node_detail`? Because `expand_digest` returns a **list of members** — a different thing than "one node's full detail." New tool, new name, new contract.

### The revival check — "if it's alive, it's not really folded"

Here's the last piece of the folding promise.

Suppose `#51` was folded into digest `#90`. Then a new intent `#200` derives from `#51`. What happens?

- `#51` is now an **ancestor of a live intent** — **hot**.
- The `covers` edge (`#90 → #51`) still exists — *"the digest still claims it."*
- **But the overview must show `#51` as a plain hot node — not hide it inside the digest.**

The code handles this **at render time**, not at fold time:

```go
covered, _ := store.CoveredMembers()   // #51 → #90
return func(id int64) bool {
    _, isCovered := covered[id]
    return isCovered && !hot[id]        // hidden ⟺ covered AND not hot
}
```

Read that line carefully. *"A member is hidden **if and only if** it is covered **and** it is **not hot**."* A **revived** member — covered by a digest, but now hot — is **shown** in its own right. The `covers` edge is left alone; the digest says *"I cover these"*, but the render filter says *"show it anyway because it's hot"*.

> 💡 **Why not just *remove* the `covers` edge when a node revives?** Because revival doesn't erase history. If the node goes back to cold later, **the digest should still cover it** — it was *its digest* after all. The render-time check means the fold is always *"the current truth"* — no need for a re-fold.

**Anything that is covered but no longer cold** — a node that *revives* — also stops being hidden in **source tasks** (read-only inheritance for [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md)). The same `hiddenMembersFor(store)` predicate is used in both overviews — *"whatever the current task hides, the related task hides the same way."*

---

## Solving Alice's case, end to end

Let's follow the compaction on **task #42** — six hours in.

**Step 1 — The graph has grown.**

The task has accumulated:

- 180 facts
- 60 intents (most done, two running)
- 4 findings
- 1 goal

The Planner has been running since hour zero. **No compaction has happened yet** (nothing cold yet — every node is on some live branch).

**Step 2 — A branch finishes.**

The Planner's current round finds the last intent `#77` now `done`. Its ancestor chain stops having live descendants. Nodes `#50..#52` (`#50` was the intent that produced `#51`, `#52`) are now **structurally cold**.

**Step 3 — The `maintain` step (every planner round).**

Every round, after the Planner plans, `Compactor.OnPlannerRound` runs. It:

- bumps `explorations.round_no` (say, to round **41**)
- reloads the whole graph
- computes the `hotSet` (currently: one remaining live branch)
- computes `structCold` = all foldable nodes not in the hot set
- computes `stampOps` — **stamps** `#50, #51, #52` with `cold_since_round = 41`, **clears** any stamp on a node that revived
- writes the ops

Then it checks the two thresholds. Currently `uncompressed = 3` — **under N = 20**. Nothing to do yet.

**Step 4 — Five rounds of debounce pass.**

Round 42, 43, 44, 45, 46. The `cold_since_round` of `#50..#52` stays at `41`. Every round's `maintain` sees them still cold, does **not** re-stamp.

**Step 5 — The debounce expires.**

At round **47**: `47 - 41 = 6 ≥ R`. `#50..#52` are now **eligible**.

The code counts **uncompressed eligible-cold** (nodes that are eligible and not yet covered by any active digest): `3`.

Still `< 20`. But wait — more branches have been colding. By round 47, there are actually **22** such nodes spread across 5 branches.

**Step 6 — Minor compaction triggers.**

`uncompressed (22) ≥ N (20)` → **`needMinor`**. `tryStart` takes the task's lock (not running, not within the 60s cooldown). It spawns the background job.

**Step 7 — The background minor folds.**

`minor` runs:

- loads the graph **again** (fresh)
- computes the eligible-cold set
- groups with **union-find**:
  - Rule ①: cold↔cold edges — connect the facts to their upstream intent
  - Rule ②: leftover shared-parent singletons — rescue the flat fan-out
- min-block rule drops lone nodes
- **5 blocks** form, one per branch

**Step 8 — Each block gets compressed.**

For each block:

- `buildCompressionInput` — members, internal edges, anchors
- `compress` — **one LLM call** (thinking disabled, `MaxTokens=1500`)
- body returned: e.g. *"Login form at /login accepts SQLi payloads (observed: #52, #53). Confirmed stack trace leaks DB driver version (#54). (Inferred) form likely vulnerable to time-based SQLi — verify in the retest."*
- **Re-read the graph**, check liveness: **none of these members revived** → all 5 stay members
- `AddDigest(payload, members)` — writes one `digest` node and `covers` edges

Five **new** digest nodes appear in the graph (say `#90, #91, #92, #93, #94`). Their `covers` edges point to the 22 members. The member nodes' `payload` is untouched.

**Step 9 — The overview is now short.**

The next `graph_overview` shows:

- **hot region** (fully visible): the 3 live branches' intents and facts — maybe 40 nodes
- **cold_digests** (folded): 5 digest bodies — 5 lines instead of 180

The Planner can now *breathe*. It reads the summary paragraph about SQLi, sees the original ids in parentheses, and — if it needs detail — calls `node_detail(52)`.

**Step 10 — More cold nodes accumulate.**

Rounds 48 through 75. More branches settle. Another 22 cold nodes become eligible.

The next `OnPlannerRound`, the `uncompressed (22) ≥ N (20)` → **minor** again. Five more digest segments form.

**Step 11 — Active digests reach M = 8.**

After the 3rd minor, `activeDigests == 8`. Now both thresholds are crossed. `OnPlannerRound` starts the background job with `needMajor = true`.

**Step 12 — Major merges and reuses.**

Major:

- reloads the whole graph
- re-groups **all** eligible-cold nodes (not just the not-yet-covered ones)
- two of those groups, previously folded as separate minor segments `#92` and `#94`, are now **connected by a new edge** (a Planner derived an intent that links them)
- **signature compare**: 4 of the newly-derived blocks have the **same signature** as existing active digests → reused, **no LLM call**
- the merged block is new → **compressed afresh** with one LLM call (a **merged** body covering all its members)
- **supersede** `#92` and `#94` — remove their `covers` edges, mark them `superseded`
- add the new merged digest with its own `covers` edges

Result: **4 active digests** now, one of which merges what used to be two.

**Step 13 — Later, a revival.**

Alice asks the Planner (via MainAgent) to *"check that login form one more time"*. The Planner creates an intent `#300` derived from `#52` (which was covered by digest `#91`).

- `#52` is now an **ancestor of a live intent** → **hot**.
- **Render-time check**: `hiddenMembersFor(store)` sees `#52` covered but hot → **shows it** in the overview.
- **The digest `#91`** is still active — but its *hidden* membership is now one less (or, in the rare case a whole digest is now all-hot, it's still active but shows zero hidden members — the digest body may tell the Planner about a region that no longer needs summarizing).
- **`hiddenMembersFor` is recomputed every overview.** So the next Planner round sees `#52` as a plain hot fact again.

**Step 14 — `#52` stops reviving.**

Alice's intent `#300` finishes and settles. `#52` and `#300` are again cold. `#52` — which was never *removed* from `#91`'s `covers` edges — is now hidden again behind the digest. (If `#300` itself becomes cold and eligible, it will fold **into a new digest or into `#91`**, eventually, at the next minor/major.)

That's the whole loop. The archive grows up, the front is always readable, and **nothing ever gets lost**.

---

## Under the hood

Let's trace **one compaction** end to end — from the Planner waking up through the digest landing.

```mermaid
sequenceDiagram
    participant P as Planner round
    participant C as Compactor
    participant G as Graph (db)
    participant L as LLM
    participant D as Digests (db)

    P->>C: OnPlannerRound(ts)
    C->>G: BumpRound + load graph
    G-->>C: nodes + edges
    C->>C: hotSet / structCold / stampOps
    C->>G: ApplyStampOps (stamp cold_since_round)
    C->>G: count uncompressed, active digests
    alt thresholds met
        C->>C: tryStart (per-task mutex + cooldown)
        C-->>P: returns (planner not blocked)
        C->>L: compress block (body)
        L-->>C: summary paragraph
        C->>G: re-read (liveness recheck)
        G-->>C: fresh hot set
        C->>D: AddDigest + covers edges
    else below threshold
        C-->>P: returns (no-op)
    end
```

Five participants. The key split: **`maintain` is synchronous** — it runs in the planner's own round (bookkeeping the Planner does anyway). **`go compress` is background** — the planner does *not* wait for any LLM call; the folding happens while the Planner moves on to plan the *next* round.

That's why the code calls this a *"一次 planner round 内的维护 + 一次后台折叠"*: **cheap bookkeeping** on the Planner's time, **expensive compression** off its time.

### Code dive — the four most important pieces

**1. `hotSet()` — who's hot**

```go
// Walk upstream from every live intent, marking ancestors + direct children.
hot := map[int64]bool{}
var stack []int64
for _, n := range g.nodes {
    if isLiveIntent(n) { stack = append(stack, n.ID) }
}
for len(stack) > 0 {
    id := stack[len(stack)-1]; stack = stack[:len(stack)-1]
    if hot[id] { continue }
    hot[id] = true
    stack = append(stack, g.parents[id]...)  // ancestors
}
```

Three details to notice:

- **Iterative, not recursive.** A deep chain (livе intent → parent → parent → …) would blow the call stack in a recursive version. The stack-based version tolerates **deep chains and even cycles**.
- **`if hot[id] { continue }`** — the visited check is *inside* the loop, so a node reached twice doesn't double-add its parents.
- **After the walk**, the "direct children of live intents" rule fills in the frontier — a small extra loop (skipped above for brevity).

**2. `computeStampOps()` — the debounce bookkeeping**

```go
for id := range structCold {
    if coldSince[id] == nil {  // just went cold → stamp now
        ops = append(ops, stampOp{ID: id, Set: true, Round: roundNo})
    }
}
// Clear any stamp on a node that's no longer cold (revived).
for id, cs := range coldSince {
    if cs != nil && !structCold[id] {
        ops = append(ops, stampOp{ID: id, Set: false})
    }
}
```

Two loops and a `nil` check:

- **The stamp loop** only stamps **nodes with no stamp** — an already-stamped node is left alone. That's what makes "how long cold" work: the earlier stamp *persists*.
- **The clear loop** is the *revival* path — a node that has a stamp but is no longer cold (something bumped it into the hot set) has its stamp removed.

`sort.Slice(ops, ...)` at the end sorts by id — deterministic for tests.

**3. `group()` — the union-find**

```go
uf := newUnionFind(set)
// ① real cold↔cold edges
for from := range set {
    for _, to := range g.children[from] {
        if set[to] { uf.union(from, to) }
    }
}
// ② leftover singletons sharing a common parent
comps := uf.components()
for _, ids := range comps {
    if len(ids) != 1 { continue }  // only rescue singletons
    // ...index singletons by their parent(s), union each sibling set...
}
```

The two-pass structure is the key:

- **Rule ① unions all edge-pairs** — no filtering. After this, `comps` gives the initial components.
- **`if len(ids) != 1 { continue }`** — rule ② **only touches size-1 components**. A block of 2+ that already formed is **untouched** — the rescue can't re-shuffle.
- The parent index `byParent` is built from each singleton's **base parents** (`g.parents[s]`), **skipping digest nodes** (`if g.nodes[par].Kind == db.KindDigest { continue }`). The assumption: a digest is a *derived* view layer, not a real causal parent.

That second skip is important. If a singleton's only parent were a digest, then rule ② might group it with unrelated digests' siblings. It's filtered out to keep "parent" meaning "causal parent."

**4. `foldBlock()` — with the liveness recheck**

```go
body, err := c.compress(ctx, g, b, nodeByID)   // the LLM call
if err != nil { log; return }
fresh, _, _ := loadColdGraph(ts)               // ← re-read!
freshHot := fresh.hotSet()
members := keepNotHot(b.Members, freshHot)     // drop revived members
if len(members) < c.params.K { return }        // dissolved → skip
ts.AddDigest(payload, members)
```

The **recheck** is the whole point:

- **`loadColdGraph(ts)` is called a second time** — after compression. The world may have changed during the LLM call (Planner makes new intents, Workers write new facts).
- **`keepingNotHot`** filters the block's members down to those still cold in the *fresh* graph. If a member revived while we were compressing, it's **dropped from the digest**.
- **`len(members) < K`** — if the drop leaves fewer than 2 members, the whole block is **abandoned** — the LLM's body is discarded, and those nodes stay in the graph (to be re-folded later, maybe).
- **Only *that* digest is affected** — no harm to any other part of the graph.

> 💡 **Why bother with the recheck?** Because *compression takes time*. A digest that folded a **revived** node would hide a fact the Planner is now actively working on. The recheck makes *"a digest never covers a hot node"* a **hard invariant**, not best-effort.

---

### A second look — `expand_digest` and the restore chain

The restore path — `expand_digest` — has one small subtlety: it must find the digest **in either the current task or a source task**. That's the [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md) rule, applied to digests.

```go
func (t *ToolSet) resolveDigest(id int64) (*db.Node, *db.ExplorationStore, int64) {
    if n, _ := t.ts.GetNode(id); n != nil && n.Kind == db.KindDigest {
        return n, t.ts, 0  // current task
    }
    for _, s := range srcs {
        if n, _ := s.Store.GetNode(id); n != nil && n.Kind == db.KindDigest {
            return n, s.Store, s.Task.TaskID  // read-only, source task
        }
    }
    return nil, nil, 0
}
```

Three details:

- **Look in the current task first**. If found, `sourceTaskID = 0` — the digest is local.
- **Then walk the direct source stores** — the same `DirectSourceStores()` from [Chapter 3](03_task_scope_coverage_and_source_inheritance.md). If found, `sourceTaskID` is returned — and the response is marked `inherited: true` (read-only).
- **Not found anywhere** → a friendly error, *"#N is not a digest node"*.

And the response carries the member list built by **`digestMemberEntry`** — **the same shape** as `recent_facts` and `recent_done_intents`. That's a deliberate consistency: *"the list shape the Planner sees on the `expand_digest` side matches the shape it sees on the `recent_*` side."*

---

### The state that makes it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `explorations.round_no` | DB | the planner-round counter (bumped per round) |
| `exploration_nodes.cold_since_round` | DB | the debounce stamp (set once, cleared on revival) |
| `exploration_nodes.content_version` | DB | bumped when a node's content changes (signature input) |
| `exploration_nodes.kind = 'digest'` | DB | the digest nodes themselves |
| `exploration_nodes.state` (`active`/`superseded`) | DB | whether the digest is live |
| `exploration_edges.rel = 'covers'` | DB | the digest → member links (source of truth) |
| digest `payload` (member_ids/anchor_ids/generation/signature) | DB (JSONB) | the restore cache + metadata |
| `Compactor.running` | Memory | per-task "currently compacting" flag |
| `Compactor.lastRun` | Memory | per-task cooldown timestamp |

Notably — **the digest is just a normal node** in the same `exploration_nodes` table. That's why the same tools can reason about both "folded" and "hot" content. **The digest isn't a special kind of object — it's a node *kind*, like fact or intent.** And there's a **`node_detail`** path that resolves it and (for superseded digests) still shows it — historical digests don't disappear, they just stop "covering" anything.

---

## Wrapping up

Let's recap what we've learned:

- **Cold nodes accumulate as tasks run**, and if left unfolded they drown the Planner's overview. **Compaction** folds **connected cold clusters** into **digest nodes** — summarizing them with an LLM so the Planner sees short paragraphs instead of a wall of facts.
- **Hot vs Cold** is one simple rule: a node is **hot** if it's a **live intent**, an **ancestor** of one, or a **direct child** of one. Everything else (any `intent`/`fact` not on a live branch) is **structurally cold**.
- **The debounce (`R = 6` rounds)** — a node must be **continuously cold** for a few rounds before it folds. `cold_since_round` **stamps once** — it's not re-stamped every round, which is what preserves "how long it's been cold."
- **Grouping** — union-find over cold nodes: **Rule ①** joins cold nodes with a **real exploration edge**; **Rule ②** rescues **leftover singletons that share a parent** — so **flat fan-outs** still fold. Min-block size `K = 2` — **a lone cold node never folds**.
- **Anchors** — **external parents** (often **hot**) passed to the compressor as **context**, **never as members**. They feed the compression prompt so the summary knows *where these results came from*; they don't appear in `covers` edges.
- **The digest** — a normal `exploration_nodes` row, kind `digest`, state `active`. Its **`covers` edges** to members are the **source of truth**; `member_ids` payload is a restore **cache**. Its **`signature`** is a hash of member ids + content versions + anchor ids + versions.
- **Minor vs major** — **minor** folds the *not-yet-covered* eligible cold set into new segments (tiered append). **major** re-derives the whole grouping from source and **merges fragments** — reusable blocks get **matched by signature and skipped (no LLM)**, stale digests get **superseded** (covers edges removed, state flipped). **Supersede first, create after** — so no member is ever covered by **two** digests.
- **Triggers** — minor when **uncompressed eligible-cold ≥ N (20)**; major when **active digests ≥ M (8)**. **Cooldown 60 s**, **one compaction per task at a time**, **5-minute hard cap**. Background only — the Planner **never waits**; it does the cheap `maintain` bookkeeping itself, compression runs **after** the planner round returns.
- **The liveness recheck** — after the LLM compresses a block, the graph is **re-read**. Any block whose members **revived** is **dropped** — the digest is only committed for members that are **still cold**. If that leaves fewer than `K`, the whole digest is discarded.
- **Rendering** — the overview shows `cold_digests` (flat bodies with id + member count, newest-first, capped). Members that **revive** (become hot) **stop being hidden** — `hiddenMembersFor(store)` tests `isCovered && !hot`. So a digest can cover a node without hiding it. **No re-fold needed** — the render-time check just *shows the hot one*.
- **Expansion** — `expand_digest(id)` returns the member list (compact, same shape as recent facts). `node_detail(member_id)` gives the full picture. **Cross-task** — `resolveDigest` searches current + direct source stores, and marks inherited, read-only.
- **Nothing is ever lost** — the member nodes are untouched (only covered; state/content remain); a superseded digest's node is **kept**; a revived member is **shown again**.

Every piece has a job:

- **hotSet / stampOps** — decide what's cold, and only after a wait.
- **union-find grouping** — fold *connected* cold nodes (not lonely ones).
- **anchors** — give the compressor *context*, not *members*.
- **signature** — reuse digests that haven't changed.
- **supersede-first** — never double-cover a member.
- **recheck-after-compress** — a digest never hides a hot node.
- **expand_digest chain** — detail always one call away.
- **render-time revival check** — a covered-but-hot node still shows.

Together they turn *"endless wall of notes"* into *"a clean, foldable, expandable archive"* — one that the Planner can read at a glance even six hours in.

In the next chapter, we'll take this folding idea one step further — the **whole task, not just the cold nodes**: how ARTEX hands a task **off to the archive**, **brings it back**, and finally **deletes it** — safely, reversibly, and with all the bookkeeping we've built up over the last twelve chapters taken into account. That's covered in [Chapter 14: Task Archiving, Restoration, and Deletion](14_task_archiving_restoration_and_deletion.md).

➡️ **[Chapter 14: Task Archiving, Restoration, and Deletion](14_task_archiving_restoration_and_deletion.md)**

