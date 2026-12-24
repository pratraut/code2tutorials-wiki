# Chapter 1: Dual-Graph Knowledge Model

## Why two graphs?

Meet Alice. Alice is a security analyst. A client asks her to check whether the company's website `shop.example.com` has any vulnerabilities. Alice starts probing:

- She finds a login form at `https://shop.example.com/login`.
- She tries a SQL injection payload on it.
- She discovers the payload works — the form is vulnerable.

Now imagine two months later, another client asks Alice to test the *same* company again. Should she rediscover `shop.example.com` from scratch? Of course not — *the domain, the login form, the server IP — these are facts about the world*. They exist regardless of which assessment happened to discover them. But **what she specifically tried in the first assessment** — the exact payload, the exact response — belongs only to that assessment.

ARTEX solves both problems at once by storing knowledge as **two linked graphs**:

| Graph | Question it answers | Shared with? |
| --- | --- | --- |
| **Asset Graph** | "What exists?" | Everyone (global) |
| **Exploration Graph** | "What did we try, learn, and conclude?" | Only one task |

Think of it like a **shared city map** and a **per-project notebook**:

- 🗺️ **Asset Graph** — a map of every building anyone has ever discovered in the city. Anyone can add a building, and everyone benefits from it.
- 📓 **Exploration Graph** — *your* notebook for one project. You pin entries to specific buildings on the map ("knocked on this door → nobody answered"; "tried the back entrance → found a hole").

The magic ingredient is the **pin**: a small connector that says *"this notebook entry is about this building."* ARTEX calls it an **anchor**. Both graphs stay queryable on their own, and the anchor makes them findable from each other.

That's the Dual-Graph Knowledge Model.

---

## The two graphs at a glance

```mermaid
flowchart LR
    subgraph Asset["🗺️ Asset Graph (global, shared)"]
        direction TB
        A1["root_domain<br/>example.com"]
        A2["subdomain<br/>shop.example.com"]
        A3["service<br/>https://shop.example.com"]
        A1 --> A2 --> A3
    end

    subgraph Explore["📓 Exploration Graph (task #42)"]
        direction TB
        E1["intent<br/>test login form"]
        E2["fact<br/>SQLi on /login"]
        E3["finding<br/>SQLi vulnerability"]
        E1 -->|yields| E2
        E1 -->|proves| E3
    end

    E1 -. anchor .-> A2
    E2 -. anchor .-> A3
    E3 -. anchor .-> A3
```

The dashed lines are **anchors**. They're not part of either graph — they're the bridge between them.

Let's walk through each concept one at a time.

---

## Concept 1: The Asset Graph — "What exists?"

The Asset Graph is a library of every *target object* ARTEX has ever discovered. In security terminology an "asset" is a thing you can test: a domain, an IP, an HTTP service, an endpoint.

```sql
-- The asset graph (global, shared across all tasks)
CREATE TABLE assets (
    id BIGSERIAL PRIMARY KEY,
    type TEXT NOT NULL,      -- root_domain|subdomain|ip|service|endpoint|app
    domain TEXT, ip TEXT, url TEXT,
    company_id BIGINT,       -- whose asset? (nullable)
    task_ids BIGINT[]         -- which tasks have "touched" it
);
```

Every row is **one object in the world**. The `type` column tells you what kind it is:

| Type | Example | Meaning |
| --- | --- | --- |
| `root_domain` | `example.com` | An apex domain |
| `subdomain` | `shop.example.com` | A DNS subdomain |
| `ip` | `192.0.2.10` | A network address |
| `service` | `https://shop.example.com` | A listening HTTP(S) service |
| `endpoint` | `POST /login` | A specific URL + method |
| `app` | `Shop Mobile App` | A named application |

The key thing to remember: **the Asset Graph is global and deduplicated**. If Alice and Bob both discover `shop.example.com` in different tasks, there is only **one** row for it. That's the "shared map" idea from our analogy — one building, many visitors.

> 💡 **Why deduplicate?** So that a fact discovered in one task is still meaningful to another. When task #99 later asks "what do we know about `shop.example.com`?", it can find the asset row *and* every exploration entry across the project that ever touched it.

---

## Concept 2: The Exploration Graph — "What was tried and learned?"

The Exploration Graph is the **per-task notebook**. It records everything that happened *inside* one task: the goals, the hypotheses, the results, the conclusions.

```sql
-- The exploration graph (per-task)
CREATE TABLE exploration_nodes (
    id BIGSERIAL PRIMARY KEY,
    exploration_id BIGINT NOT NULL,   -- which task
    kind TEXT NOT NULL,               -- goal|intent|fact|finding|hint|digest
    state TEXT NOT NULL,              -- open|running|done|confirmed|dismissed
    payload JSONB NOT NULL DEFAULT '{}'
);
```

There are six kinds of nodes, but the four you'll see most are:

| Kind | What it is | Example |
| --- | --- | --- |
| `goal` | A task objective | "Find vulnerabilities in example.com" |
| `intent` | A hypothesis / exploration direction | "Try SQL injection on the login form" |
| `fact` | A confirmed observation | "The login form accepts `' OR 1=1 --`" |
| `finding` | A confirmed vulnerability | "SQL injection in `POST /login`" |

A `fact` is the *raw observation*. A `finding` is the *reported conclusion* — a verified bug that will appear in the report.

Nodes are connected by edges, forming a **lineage chain**:

```mermaid
flowchart TB
    G["goal<br/>find vulns in example.com"]
    I1["intent<br/>test login form"]
    F1["fact<br/>form accepts SQLi"]
    I2["intent<br/>extract DB via SQLi"]
    FD["finding<br/>/login SQLi"]
    G -->|spawns| I1
    I1 -->|yields| F1
    F1 -->|derived_from| I2
    I2 -->|proves| FD
```

Each edge type has a specific meaning:

- `spawns` — a goal spawns an intent (planner decided what to do next)
- `yields` — an intent yields a fact (worker reported what it learned)
- `derived_from` — a new intent was derived from an earlier fact
- `proves` — an intent proves a finding (a vulnerability is confirmed)

```sql
CREATE TABLE exploration_edges (
    exploration_id BIGINT NOT NULL,
    src_id BIGINT NOT NULL,
    dst_id BIGINT NOT NULL,
    rel TEXT NOT NULL   -- spawns|derived_from|yields|proves|covers
);
```

> 🧠 **Why the lineage matters.** When a vulnerability is reported, you can trace it all the way back through the graph to the *goal* that started it — proving that every finding has a reason for existing. And because every task starts with a single root fact (`state = 'origin'`), every finding has a clean path back to the beginning.

This graph is **private to one task**. Task #42 can't see task #99's intents or facts — those belong to task #99's notebook. The graph isolates each investigation.

---

## Concept 3: Anchors — the bridge

We now have two separate graphs. The Asset Graph knows **what exists**; the Exploration Graph knows **what was tried**. But they don't know about each other yet.

An **anchor** is a tiny row that says: *"this exploration node is about this asset."*

```sql
-- The bridge: which exploration nodes point to which assets.
CREATE TABLE exploration_anchors (
    node_id BIGINT NOT NULL,   -- exploration_nodes.id
    asset_id BIGINT NOT NULL,  -- assets.id
    PRIMARY KEY (node_id, asset_id)
);
```

It's a **many-to-many join table**:

- One fact can be about multiple assets (e.g., a fact about a service that has three endpoints).
- One asset can be referenced by many exploration nodes (e.g., a domain tested in five different tasks).

Anchors enable **bidirectional queries**:

| Query | Example | Direction |
| --- | --- | --- |
| "What assets does this fact concern?" | `SELECT asset_id FROM exploration_anchors WHERE node_id=105` | Exploration → Asset |
| "What was tried/learned about this asset?" | `AssetRefs(7)` — see below | Asset → Exploration |

That second direction is the star of the show. It's how ARTEX answers *"has this asset been tested before, and what did we learn?"*

---

## A complete example

Let's trace Alice's task end to end.

**Step 1 — Alice creates a task.**
A new row appears in `explorations` and a matching `tasks` row. The exploration starts with one root `fact` (state = `origin`) — the entry point for all lineage.

**Step 2 — The planner creates an intent.**
The planner says: *"I want to test the login form."* It inserts an `intent` node into the exploration graph and links it back to the origin fact via a `derived_from` edge.

**Step 3 — The worker executes.**
The worker visits `https://shop.example.com/login`, sends a payload, and observes that `' OR 1=1 --` succeeds. It wants to record this as a `fact`. But a fact by itself is meaningless — *what URL does this fact concern?* So the worker **also** passes the asset id alongside the fact. The system:
- inserts the `fact` node,
- inserts a `yields` edge (`intent → fact`),
- inserts an anchor row (`fact → asset`).

**Step 4 — Later, someone asks "what's known about `shop.example.com`?"**
The UI calls a function like `AssetRefs(asset_id = 7)`. Behind the scenes:

```go
// Simplified — the real function returns full intent/fact/finding rows.
func (s *ExplorationStore) AssetRefs(assetID int64) ([]AssetRef, error) {
    rows, _ := s.db.Query(`SELECT en.id, en.kind, en.state
        FROM exploration_anchors ea
        JOIN exploration_nodes en ON en.id = ea.node_id
        WHERE ea.asset_id = $1 AND en.exploration_id = $2
        ORDER BY en.id DESC`, assetID, s.expID)
    // ...read each row into a small AssetRef...
}
```

The query walks the anchor table backwards: *find every node whose anchor points at this asset*. The result is a list like:

```
[
  { kind: "fact",    state: "confirmed", summary: "SQLi on /login" },
  { kind: "intent",  state: "done",      summary: "test login form" },
  { kind: "finding", state: "confirmed", summary: "SQLi vulnerability" },
]
```

Every business fact about the URL is now visible, drawn from whichever task produced it.

---

## Under the hood

Here's what happens, step by step, when a worker records a new fact and anchors it to an asset:

```mermaid
sequenceDiagram
    participant W as Worker
    participant A as Asset Store
    participant E as Exploration Store
    participant U as UI
    W->>A: UpsertSubdomain("shop.example.com")
    A-->>W: asset_id = 7
    W->>E: AddNode(fact, anchors=[7])
    E-->>W: node_id = 105
    U->>E: AssetRefs(7)
    E-->>U: [intent 99, fact 105]
    U->>A: GetByIDs([7])
    A-->>U: subdomain 7 details
```

There are two "writes" and two "reads" in the flow:

- **Writes**: the worker first upserts an *asset* (writing to the shared map) and then inserts an *exploration node with an anchor* (writing to its own notebook).
- **Reads**: the UI can query the exploration side to find *"what was learned about this asset"*, and separately query the asset side to find *"what is this asset, exactly"* — then join the two in the UI.

> 🔁 **The anchor is written as part of the node's insert**, inside a single transaction. If the anchor insert fails, the whole node insert rolls back. There is no way to have a fact that "forgets" which asset it's about.

---

## A peek at the code

The two micro-operations that make up the dual-graph model are small and easy to read.

**Inserting a node with anchors:**

```go
// Simplified AddNode — the real one takes more params (payload, state, priority).
func (s *ExplorationStore) AddNode(kind string, anchors []int64) (int64, error) {
    tx, _ := s.db.Begin(); defer tx.Rollback()
    var id int64
    tx.QueryRow(`INSERT INTO exploration_nodes(kind) VALUES ($1) RETURNING id`, kind).Scan(&id)
    for _, a := range anchors {
        tx.Exec(`INSERT INTO exploration_anchors(node_id, asset_id) VALUES ($1,$2) ON CONFLICT DO NOTHING`, id, a)
    }
    return id, tx.Commit()
}
```

Three things to notice:

1. **One transaction** wraps the node insert *and* every anchor insert. Either all of them succeed or none of them do.
2. **`ON CONFLICT DO NOTHING`** makes anchor insertion idempotent — retrying the same add is harmless.
3. The **same `id`** returned from the node insert is used as the anchor's `node_id`. That's how the two graphs get stitched together.

**Adding an anchor later:**

```go
// Anchor records one node→asset edge. Idempotent.
func (s *ExplorationStore) Anchor(nodeID, assetID int64) error {
    if nodeID <= 0 || assetID <= 0 {
        return nil
    }
    _, err := s.db.Exec(`INSERT INTO exploration_anchors(node_id, asset_id)
        VALUES ($1,$2) ON CONFLICT DO NOTHING`, nodeID, assetID)
    return err
}
```

Sometimes a node is created without knowing yet which asset it's about (e.g., a fact added in passing). This function lets you attach the anchor after the fact, safely. The `nodeID <= 0 || assetID <= 0` guard means *"if either id is missing, silently do nothing"* — a defensive pattern that keeps callers from having to check.

---

## How the two graphs work together: coverage

Once a fact is anchored to an asset, an interesting number becomes computable: **coverage**.

> Given a task's declared scope (say, all subdomains of `example.com`), how many of those assets have we actually tested?

In the Asset Graph you can list every in-scope asset. In the Exploration Graph you can list every fact. And **anchors** connect the two. So a simple join answers the question:

```sql
-- Simplified: count of in-scope assets that have been tested
SELECT COUNT(*) FILTER (WHERE asset_id IN (SELECT asset_id FROM tested))
FROM target_assets;
```

Where `tested` is "assets that have at least one anchored fact in this exploration." This becomes the **coverage percentage** shown in the UI.

The full story — what counts as "in scope," how auto-scope rows are created, and the difference between `source='auto'` and `source='agent'` — is covered in [Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md). For now, the important takeaway is: **the anchor table makes it possible**.

---

## Wrapping up

Let's recap what we've learned:

- **ARTEX stores knowledge in two graphs** that serve different purposes.
- The **Asset Graph** is a shared, global map of everything that exists: domains, IPs, services, endpoints.
- The **Exploration Graph** is a per-task notebook of everything that was tried, learned, and concluded.
- **Anchors** connect the two, letting you jump from a fact to its assets *or* from an asset to everything ever written about it.
- The separation gives us **reuse** (assets are discovered once, used many times) *and* **isolation** (each task's exploration is private).
- The anchor table is deliberately small and simple — a `(node_id, asset_id)` many-to-many join — but it's what turns two graphs into one *model*.

In the next chapter, we'll look at how a task actually moves forward — how goals are decomposed, how the planner decides what to do, and how workers claim and finish intents.

➡️ **[Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md)**

