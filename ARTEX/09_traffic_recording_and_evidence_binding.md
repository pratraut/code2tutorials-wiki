# Chapter 9: Traffic Recording and Evidence Binding

In [Chapter 8: Session Capture, Trace, and Cancellation](08_session_capture_trace_and_cancellation.md), we built the **flight recorder** — the timeline that answers *"what did the agent do?"* Every tool call, every reply, every cancellation is written into the activity log.

But that recorder has a gap. It can tell you *"the worker called `curl https://shop.example.com/login`"*, but it **cannot prove** what the server actually sent back. Was it a 200? A 500 with a stack trace? Did the response body contain the admin password?

For a security assessment, that's the difference between *"we tried something"* and *"here is the bug."*

This chapter closes that gap.

---

## The problem: evidence that survives the cleanup

Alice is up at 3 AM. Her Worker has just confirmed a serious vulnerability: **SQL injection in the login form at `shop.example.com`**.

The Worker dutifully calls `report_finding` and files the bug. Great.

But here's the thing — the *evidence* of that bug is in a single HTTP exchange the recording proxy captured twenty minutes ago. That exchange is currently sitting in the traffic database — **the disposable one** that gets wiped the moment Alice clears old captures to save disk space.

Think about what could happen:

- Next week Alice cleans up the traffic database. **The proof vanishes.**
- A month later a client asks *"can you show me the exact response that proved this?"* — and it's gone.
- The client's developer pushes back: *"We fixed that bug last year."* Alice needs to prove **which** exchange was the trigger.

The finding record has a paragraph of text describing the bug. But a paragraph isn't proof. **You need the actual bytes** — the request that was sent and the response that came back.

---

## The central use case

Let's write down exactly what we want to happen when a Worker reports that SQL injection finding.

**The Worker's job:**

1. ✅ It has **captured** the vulnerable exchange — a real request/response pair the proxy recorded.
2. ✅ It attaches the **traffic ID** of that exchange to its `report_finding` call.
3. ✅ The finding record is saved.

**What ARTEX must do, automatically:**

1. ✅ **Copy** the exchange's bytes into a place the cleanup can't touch.
2. ✅ **Hash** them, so anyone can verify the copy wasn't tampered with.
3. ✅ **Bind** them to the finding — a durable link: *"this bug was proved by this exchange."*
4. ✅ **Preserve** the origin details — URL, method, status code, headers, capture time.
5. ✅ **Survive** the traffic database being deleted, story cleared, or task archived.

There's also the everyday path: **Alice needs to be able to search the recorded traffic** while the Worker is still running. She shouldn't have to guess *"I wonder if anything interesting has passed through."* She should be able to ask *"show me all the `POST /login` exchanges."*

So there are **two sides to this chapter**:

| Side | Question it answers | Analogy |
| --- | --- | --- |
| **Traffic Recording** | "What did the target *actually* say?" | 🎥 **Security camera archive** — records everything that passes |
| **Evidence Binding** | "Can we *prove* it, forever?" | 🗄️ **Evidence locker** — when a finding is reported, the relevant clip is copied into a sealed, tamper-evident file |

Let's meet them one at a time.

---

## Concept 1: The recording proxy — the security camera

The first half of the chapter is about the **recording proxy**.

Here's the picture: every Worker in ARTEX is a program that talks to targets over HTTP. Before it *sends* a request, it needs to know where to send it. ARTEX tells it: *"there's a proxy at this address — send everything through it."* The Worker sets `HTTP_PROXY=http://127.0.0.1:PORT` and gets on with its work.

```mermaid
flowchart LR
    W["🔨 Worker"] -- "HTTP request" --> P["🎥 Traffic Proxy"]
    P -- "forwards the request" --> T["🌐 Target<br/>shop.example.com"]
    T -- "response" --> P
    P -- "forwards the response" --> W
    P -. record .-> DB[("💾 Traffic Store")]
```

Two things happen on every exchange:

1. **The request is forwarded** to the target and the response comes back to the Worker — **nothing is altered**. The Worker sees the same bytes it would have seen without the proxy.
2. **A copy is saved into the traffic store** — metadata *and* the request/response bodies.

That's the "security camera" part. It doesn't *touch* what flows through — it just **writes it down**.

> 🧠 **Why a proxy and not just "log in the Worker"?** Because the Worker might not *use* a tool we control — it could `curl`, `python3`, `wget`, a browser, anything. The proxy is a single choke point that catches **all** of them in the same format. It's the only place where we know we'll see *every* HTTP byte.

### Fail-open — the camera never breaks the shot

One detail worth knowing: if the proxy **can't** intercept a particular host — some servers have odd HTTP/2 quirks that break the MITM layer — ARTEX doesn't kill the request. It **tunnels it through transparently** — the Worker still reaches the target, the request still succeeds, it's just *not recorded* for that host.

This is called **fail-open**. It means *"a recording gap is acceptable; a broken assessment is not."* The proxy is a security camera, and a camera that takes the whole store offline when it fails is a **worse** camera than none.

---

## Concept 2: Where traffic lives — the archive

When the proxy records an exchange, it writes it into a **SQLite database** (a small, embedded, file-based database — perfect for something that grows with every request). There are **two tables** that matter:

**`exchanges`** — one row per exchange, the index:

- `id`, `ts`, `host`, `method`, `url`, `status`, `content_type`, `req_len`, `resp_len`

**`exchange_bodies`** — the actual bytes, one row per exchange:

- `req_head`, `req_body`, `req_blob`, `resp_head`, `resp_body`, `resp_blob`

That "req_blob" / "resp_blob" pair is the interesting part. Let me explain with a small mental model.

### The two-speed body storage

Small bodies live **inline**. Big bodies **spill** to a file.

Think of a photo album:

- **Small photos (a wallet picture):** you tuck them right inside the album — no fuss, easy to see.
- **Huge photos (a poster):** you don't cram them into a book. You store them in a **folder** and put a **note** in the album: *"big poster — see folder X."*

ARTEX does exactly that. The cutoff is **256 KB**:

- **≤ 256 KB** — the whole body goes into the SQLite column.
- **> 256 KB** — the body is written to a **content-addressed blob file** and the SQLite column holds just a **preview** (8 KB) plus a **hash pointer**.

```mermaid
flowchart TB
    B["📦 Incoming body"] --> S{"How big?"}
    S -- "≤ 256 KB" --> I["Inline in SQLite"]
    S -- "> 256 KB" --> F["Spilled to file<br/>_blobs/sha256/ab/abcdef...bin"]
    F --> N["SQLite keeps preview + 'blob sha256:abcdef…' pointer"]
```

> 💡 **Why bother?** A single 50 MB download would double the size of the SQLite database if you stuffed it inline — and make every query crawl. Spilling keeps the index nimble while the **body still exists** for the rare times you need it.

### Content-addressed = deduplication for free

Blobs are named by their **SHA-256 hash**:

```
_blobs/sha256/ab/abcdef0123456789…bin
```

That means **identical bodies are stored once**. If a Worker fetches the same JS file from `/static/app.js` a hundred times during a scan, there are **100 index rows** pointing at **one blob**. That's deduplication with zero extra code — a natural side-effect of naming files by content.

> 🧠 **Analogy**: a filing cabinet where each document goes into a slot labeled with a **fingerprint of its contents**. Need to file the same document again? The slot already exists — you just add another reference slip. Saves space *and* saves time.

---

## Concept 3: Searching traffic — the search tools

The proxy records thousands of exchanges a night. That's useless unless you can **find one**.

ARTEX hands the Worker three tools:

| Tool | What it does |
| --- | --- |
| **`traffic_search`** | Search by host, URL substring, or body keyword. Returns **lightweight rows** — id, method, URL, status, length. **No bodies.** |
| **`traffic_get`** | Get the *full* request/response text for one id (truncated if large). |
| **`traffic_blob`** | Page through an oversized body that `traffic_get` only gave a preview of. |

Let's see how a Worker actually uses them.

**Step 1 — Search.**

```
traffic_search(host="shop.example.com", contains="login", limit=3)
```

The Worker gets back a small JSON list:

```json
[
  {"id":"1700001234-0007","method":"POST","url":"https://shop.example.com/login",
   "status":500,"resp_len":1842},
  {"id":"1700001234-0005","method":"GET","url":"https://shop.example.com/login",
   "status":200,"resp_len":932}
]
```

Notice: **no response bodies** — just enough to *pick one*.

**Step 2 — Get the full exchange.**

```
traffic_get(id="1700001234-0007")
```

The Worker gets back the raw request and response, roughly:

```
=== REQUEST ===
POST /login HTTP/1.1
Host: shop.example.com
Content-Type: application/x-www-form-urlencoded

username=admin'--&password=x

=== RESPONSE ===
HTTP 500
Content-Type: text/html

... Fatal error: SQL syntax error near ...
```

**Step 3 — Read a big body.**

If the response was huge and `traffic_get` only showed the first ~4 KB with a `…[truncated] @blob sha256:abcdef… (len=204800)` note, the Worker calls:

```
traffic_blob(hash="abcdef…", offset=0, length=8192)
```

and pages through it 8 KB at a time.

### Why the tool description is *so specific*

Notice how the tool description warns the Worker: *"only returns lightweight index... results are non-empty → must use traffic_get to verify... then hand the ID to bind_finding_traffic."*

That's deliberate. If a Worker sees a search hit and **guesses** the finding without verifying, it might file a bug based on an exchange that **doesn't actually support it** — a phantom finding. Forcing the Worker to *look* first (via `traffic_get`) prevents that.

> 💡 **This is know-how baked into the prompt.** Very often an LLM agent's biggest failure mode is *guessing from metadata*. A strong tool description that says *"always verify the body before reporting"* turns a subtle instruction into a hard-to-skip step.

### Two-a-day bonus: full-text search handles CJK

The search also does **full-text** search via SQLite's FTS5 extension using a **trigram** tokenizer. Two consequences:

- **Arbitrary substring matching** — `"ssw0r"` finds `"P@ssw0rd"`, and `"root:x"` finds `/etc/passwd` contents.
- **Chinese support** — Chinese text isn't split into words, so a tokenizer that works on *words* (like the default) fails. The trigram tokenizer works on 3-character windows — it doesn't care about word boundaries.

The **minimum query length is 3 characters**, because trigram needs 3. Shorter searches (like `"12"`) silently fall back to **metadata** matching only — an honest limitation, communicated in the tool error rather than a wrong-looking "no results".

---

## Concept 4: Evidence Binding — the evidence locker

Now the other half: dragging the relevant exchange out of the camera archive into a **tamper-evident locker**.

Remember why traffic storage is *disposable*:

- **Disk space** — recorded traffic grows unbounded unless someone clears it.
- **Anonymity** — captured traffic contains credentials, session tokens, PII. After the engagement ends, you don't want it lingering.
- **Task cleanup** — archiving a task or deleting it should release its scratch space.

Every one of those cleanups would **destroy the proof** of a finding.

**Evidence binding** solves this by **copying** the bytes into a **separate directory** when the finding is filed. From that point on, the traffic database can be wiped and the evidence is untouched.

### The subtraction: traffic → binding

Here's the report-time flow. The Worker calls:

```
report_finding(
  vulnclass="SQLi",
  name="SQL injection in POST /login",
  severity="high",
  summary="...",
  traffic_refs=[
    {"traffic_id":"1700001234-0007","role":"proof","note":"the injection succeeds"}
  ]
)
```

**`traffic_refs`** is the important argument. It's a small list — each entry has:

- **`traffic_id`** — which exchange to preserve
- **`role`** — what it's for (**`proof`**, **`baseline`**, **`verification`**, or **`supporting`**)
- **`note`** — a short human comment

The `role` is worth dwelling on for a moment:

| Role | Meaning | Example |
| --- | --- | --- |
| **`baseline`** | *"This is what it looks like normally."* | A 200 on the login page before any payload |
| **`proof`** | *"This shows the vulnerability."* | A 500 with a SQL error after `' OR 1=1--` |
| **`verification`** | *"This show it's fixed."* | The same payload returning 400 after the patch |
| **`supporting`** | *"Background context."* | An exchange documenting the API shape |

So one finding can carry **several pieces of evidence** — *baseline + proof* being the classic pair — and each one shows *why* it matters.

### What the evidence store copies

When the Worker's `report_finding` reaches the platform, the **evidence store** does this:

1. **Opens the traffic exchange** by ID.
2. **Reads** the request header, request body, response header, response body.
3. **Hashes** each body with SHA-256.
4. **Writes** the body to a **separate** directory (`evidence/blobs/<hash>.bin`).
5. **Reads back and verifies** — the new file's hash matches.
6. **Constructs a snapshot record** — the origin info (URL, method, status, headers, hashes, lengths).
7. **Saves the snapshot + a binding** — linking this finding to this snapshot with a role.
8. **Bumps an evidence version** so the finding knows its evidence changed.

Let me unpack a couple of those.

### "Content-addressed" makes the *evidence* self-verifying

The evidence store uses the **same** SHA-256-addressed blob trick as the traffic store — but a **completely separate directory**:

```
traffic store:  <data>/traffic/_blobs/sha256/...
evidence store: <data>/evidence/blobs/<hash>.bin
```

If the traffic store is **deleted**, the evidence directory is untouched — its files keep living under `evidence/blobs`. This is the whole point of the copy.

### A subtle rule: usernames don't matter, hashes do

Since both stores hash bodies the same way, **the hashes match**. So a Worker inspecting the evidence can verify:

- `ReqHash` in the snapshot — recompute the SHA-256 of the request body → must match.
- Same for the response.

If either doesn't match, the **evidence file has been tampered with** — and `verifyFile` returns an error before anything is delivered.

> 🧠 **Analogy**: the evidence locker's copy has a **seal** — a hash printed on the outside. Anyone can recompute the hash of the contents and check the seal. If they don't match, the file was opened (or corrupted) after it was sealed.

### The lock that keeps evidence consistent

Here's a subtlety that trips up beginners: **evidence writes are serialized across the whole process**.

Why? Because writing evidence touches **two** things simultaneously — a **file** (a copy in `evidence/blobs/`) and a **row** (a `traffic_evidence_snapshots` row in PostgreSQL). If two reports ran concurrently, one could write a blob while another added a row that **references** it, and if the transaction rolled back, you'd have a **dangling blob** (harmless, GC cleans it later) — *or* an **orphan row** pointing at a missing blob (**very bad**).

ARTEX prevents that with a **global advisory lock** — a PostgreSQL feature that a `SELECT` in a transaction can hold:

```sql
SELECT pg_advisory_xact_lock(7337741004)
```

One simple line, held until the transaction ends. Every evidence writer waits for it, so **only one is in flight at a time**, and the file-plus-row pair is **always consistent**.

> 🧠 **Analogy**: a single-occupant evidence chamber. You can't file two reports in the same locker room at the same time — the door only fits one person. That's fine because the write is *fast* — just a hash + a copy + a row. The lock exists to keep the room tidy, not to bottleneck.

---

## Concept 5: Tamper-evident snapshots — the sealed file

A **`TrafficEvidenceSnapshot`** is the metadata record that lives in PostgreSQL. It contains:

- The **origin**: `SourceTrafficID`, `URL`, `Method`, `Status`, `ContentType`, `CapturedAt`
- The **heads**: `ReqHead` and `RespHead` (the raw HTTP request/response headers, as strings)
- The **hashes**: `ReqHash` and `RespHash` (the SHA-256 of each body)
- The **lengths**: `ReqLen` and `RespLen`
- An **ID**: the snapshot's own hash — `TrafficSnapshotID`

That **`ID`** is the interesting part. It's computed as **SHA-256 of the snapshot's metadata** (URL, method, status, hashes, heads, lengths — everything *except* the ID and created-at timestamp).

```mermaid
flowchart LR
    M["📋 Snapshot metadata<br/>url, method, status,<br/>req/resp hashes, heads, lengths"] --> H["SHA-256"]
    H --> ID["snapshot id<br/>abcdef0123…"]
```

That means **every unique captured exchange has a unique, deterministic ID**. If the same exchange is bound to two findings, they **share** the same snapshot row — deduplicated by the ID. If a binding attempt uses *different* metadata, it produces a *different* ID — no silent confusion.

> 🧠 **Analogy**: each snapshot has a **contents label** — a tiny fingerprint of the "story" it tells. The same story always produces the same label. Two identical stories collapse into one filing. A tampered story produces a different label — so it can never *impersonate* the original.

### What `Normalize` does before hashing

One important detail: **before hashing**, the snapshot text is **cleaned** of invalid UTF-8:

```go
func (s TrafficEvidenceSnapshot) Normalize() TrafficEvidenceSnapshot {
    s.URL = utf8Clean(s.URL)
    s.ReqHead = utf8Clean(s.ReqHead)
    // ...all text fields...
    return s
}
```

Why? Because a server might answer with a **GBK-encoded header** or contain a **NUL byte** — either of which would make PostgreSQL abort the `INSERT` (and roll back the whole finding). By **normalizing once** at hash time, the **same bytes** go into the ID and into the database — so:

- The **ID matches the stored row** — no mismatch on retrieval.
- **Malformed target data never takes down a finding.**

This is the "raw wire bytes" principle: *don't fight malformed data — normalize it once, and make sure everyone downstream sees the same normalized form.*

---

## Concept 6: Versions and optimistic concurrency

A finding's evidence can change:

- Alice **adds** another binding.
- She **removes** a wrong one.
- She **re-orders** them (`proof` first, `supporting` later).

Each change is a write to the same list. If two browsers have the same finding open and both edit it — chaos.

ARTEX solves this with **optimistic concurrency control**. Each finding has a **`evidence_version`** integer. Every write checks it:

```go
// Simplified: bump only if the version matches what the client saw.
res, err := tx.Exec(`UPDATE findings
         SET evidence_version = evidence_version + 1
         WHERE id = $1 AND evidence_version = $2`, id, version)
```

If the update matches **zero rows**, the version is stale — someone else edited first — and the API returns **`409 Conflict`**: *"流量证据已变更，请刷新后重试"* (*"evidence changed, please refresh"*).

> 💡 **Why "optimistic"?** Because you don't lock ahead of time; you just try, and **fail fast** if you lost the race. That keeps the common case (one user editing) fast — and the rare case (two users editing at once) honest.

There's also a **`report_evidence_version`** — a *snapshot* of what version the report was written against. If the report references *"this evidence"* and evidence has since changed, the report is marked stale:

```sql
-- Simplified: "report was written against version N"
UPDATE findings SET report_evidence_version = $1
WHERE id = $2
```

That's the seed of a later question — *"can I trust this report?"* — and it's the whole `evidence_version → report_evidence_version` pair.

---

## Concept 7: GC — why "copy" isn't enough

Remember: the evidence store has *its own* directory. As findings are created, snapshots are saved, and *some* findings get deleted or their bindings removed.

Without cleanup, orphans accumulate:

- Snapshots that **no binding points to** (bound, then the binding was removed).
- Blobs that **no snapshot references** (written, but the transaction failed before it was recorded).

**The collector** (called `Collect`) runs hourly and does three things:

1. **Marks** snapshots as `unreferenced_at = now()` when their last binding vanishes.
2. **Deletes** snapshots that have been unreferenced for **at least 24 hours**.
3. **Sweeps** blob files whose hashes have no live reference, **also after 24 hours**.

Why the **24-hour grace period**? Because evidence writes touch the file **before** the row. Between those two moments — a millisecond apart — a blob exists that no snapshot references *yet*. Without the grace, a GC running at exactly that moment would delete the blob **out from under** the transaction it was written for.

> 🧠 **Analogy**: the museum's garbage truck runs once an hour — but won't take a box that's been in the hallway for **less than a day**. That leaves plenty of time for it to *actually be in use*. The 24-hour rule is the safety margin that makes garbage collection *safe* against transaction races.

---

## Let's solve Alice's case, end to end

It's 3 AM. Alice's Worker just confirmed the SQL injection. Watch what happens.

**Step 1 — The proxy recorded everything.**

The Worker was probing `shop.example.com/login` all night. Every request/response is already in the traffic database, indexed and hashed. The **vulnerable exchange** has id **`1700001234-0007`** — a `POST /login` that returned 500 with a SQL error.

**Step 2 — The Worker verifies the exchange.**

The Worker does:

```
traffic_search(host="shop.example.com", contains="/login", limit=5)
```

It spots `1700001234-0007` with `status:500`. It calls:

```
traffic_get(id="1700001234-0007")
```

Reads the body: it sees the SQL error text. **That's the bug.**

**Step 3 — The Worker reports the finding with evidence attached.**

The Worker calls:

```
report_finding(
  vulnclass="SQLi",
  severity="high",
  summary="Boolean-based blind SQLi in POST /login",
  traffic_refs=[
    {"traffic_id":"1700001234-0007","role":"proof",
     "note":"500 response leaks SQL syntax error"},
    {"traffic_id":"1700001234-0005","role":"baseline",
     "note":"200 response from a normal login attempt"}
  ]
)
```

**Step 4 — The evidence store copies both exchanges.**

Under the evidence advisory lock:

- For **`1700001234-0007`** (proof):
  - read req + resp bodies from traffic store,
  - hash them,
  - write into `evidence/blobs/sha256/...` (private copy),
  - verify,
  - build **snapshot A** (with `ReqHash`, `RespHash`, origin info),
  - compute its **snapshot ID**.
- For **`1700001234-0005`** (baseline): **same steps** → **snapshot B**.

**Step 5 — Bindings + version.**

Two **`finding_traffic_bindings`** rows appear, both pointing at the new finding:

- `binding 1` → snapshot A, role=`proof`
- `binding 2` → snapshot B, role=`baseline`

`evidence_version` bumps **0 → 1**.

**Step 6 — The traffic database can now be wiped.**

Alice runs *"Clear traffic"* the next morning. **Everything** in the traffic database is deleted: `exchanges`, `exchange_bodies`, all FTS rows, all blobs. The recording proxy continues on its clean slate.

**But** the two evidence blobs live in `evidence/blobs/`. The two snapshot rows live in `traffic_evidence_snapshots`. Both bindings live in `finding_traffic_bindings`. **Nothing was lost.**

**Step 7 — Two months later, the client asks for proof.**

Alice opens the finding and clicks **"View evidence"**. The API:

- Reads **snapshot A** (or B) from PostgreSQL.
- Reads the blob files from `evidence/blobs/` — **verified by `verifyFile`**.
- Returns the request + response.

She sends it to the client. It's the **actual wire bytes** the server returned on that day — the **hash** proves nothing was altered.

**Step 8 — Wash, rinse, repeat.**

Six months later, the client asks a follow-up. Alice binds a **new** exchange (the patched response — role `verification`). The finding now has **three** pieces of evidence: baseline, proof, verification. The story is complete.

**Step 9 — The GC eventually cleans up.**

If Alice later *deletes* the finding, the bindings go away. The snapshots become unreferenced. **24 hours later**, the GC deletes them from `traffic_evidence_snapshots`, and **24 hours after that**, the blob files are removed. **The evidence store never grows unbounded.**

That's the full system in action.

---

## Under the hood

Let's watch the evidence **binding** path end to end.

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as Evidence Store
    participant T as Traffic Store
    participant DB as Database

    W->>S: report_finding(traffic_refs=["ex-1"])
    S->>DB: BEGIN + pg_advisory_xact_lock
    S->>T: ReadEvidence("ex-1")
    T-->>S: req/resp bodies + meta
    S->>S: hash req & resp
    S->>S: writeBody (verify + rename)
    S->>DB: INSERT snapshot (dedup by hash)
    S->>DB: INSERT binding (finding+snapshot+role)
    S->>DB: bump evidence_version
    S->>DB: COMMIT
    S-->>W: finding recorded
```

Four participants: the **Worker**, the **Evidence Store**, the **Traffic Store**, and the **Database**. The **advisory lock** serializes the whole write across the process — evidence writes never interleave.

### Code dive

Let me walk through the four most important pieces of code — keeping each block short.

#### 1. `record()` — the proxy's write

This is the traffic-side entry point. The `sink` addon fires it after every response completes.

```go
func (t *Traffic) record(f *mproxy.Flow) {
    t.wmu.Lock()
    defer t.wmu.Unlock()
    host := f.Request.URL.Hostname()
    id := fmt.Sprintf("%d-%04d", time.Now().Unix(), t.seq.Add(1)%10000)
    reqB := t.spill(f.Request.Body, f.Request.Header.Get("Content-Type"))
    respB := t.spill(f.Response.Body, f.Response.Header.Get("Content-Type"))
    // ...insert into exchanges + exchange_bodies + fts...
}
```

Six lines, three important things:

1. **`t.wmu.Lock()`** — the *writer lock* — held for the whole write. The proxy's `record` and `DeleteHost` share this lock, so a **concurrent delete can't tear the write in half**.
2. **The `id` is `<timestamp>-<seq>`** — it embeds the capture time, so `id` also serves as a *stable sort key*.
3. **`t.spill(...)`** picks inline vs. blob for each body (see the next snippet).

#### 2. `spill()` — where a body goes

This is the "photo album" decision we sketched earlier.

```go
func (t *Traffic) spill(body []byte, contentType string) storedBody {
    if len(body) <= maxInlineBody {                 // 256 KB
        return storedBody{inline: body, index: indexText(body)}
    }
    sum := sha256.Sum256(body)
    h := hex.EncodeToString(sum[:])
    // write to _blobs/sha256/<first 2 hex chars>/<hash>.bin (skip if exists)
    return storedBody{inline: preview(body, blobPreview), hash: h, index: indexText(body)}
}
```

Three decisions:

- **Path split** — `<sha[0:2]>/<hash>.bin`. That 2-hex-char directory keeps any single directory small (256 buckets × 8 KB files → way fewer entries per directory than dumping them all in one place).
- **Idempotent write** — if the file exists, it's a *no-op* (content-addressed = identical bytes = the same file). That's the **dedup** in action.
- **The inline preview is a friend** — even spilled bodies get an 8 KB inline sample so `traffic_get` can show *something* useful without a download.

#### 3. `prepare()` — the evidence copy

This is on the **evidence** side — it turns a traffic ID into a `PreparedTrafficEvidence` — a snapshot + binding, ready to insert.

```go
func (s *Store) prepare(ctx context.Context, refs []TrafficRef) ([]PreparedTrafficEvidence, error) {
    refs, _ = NormalizeTrafficRefs(refs)
    var out []PreparedTrafficEvidence
    err := s.Traffic.ReadEvidence(ctx, ids(refs), func(e traffic.EvidenceExchange) error {
        rh := s.writeBody(e.Request, e.ReqLen, e.ReqHash)
        ph := s.writeBody(e.Response, e.RespLen, e.RespHash)
        v := db.TrafficEvidenceSnapshot{ /* origin info */ ReqHash: rh, RespHash: ph }
        v = v.Normalize()
        v.ID = db.TrafficSnapshotID(v)
        out = append(out, db.PreparedTrafficEvidence{Ref: refOf(refs, e.ID), Snapshot: v})
        return nil
    })
    return out, err
}
```

Three things to notice:

1. **`ReadEvidence` holds the traffic writer lock** while it calls our callback. That means no `DeleteHost` can slip in and delete the source blob **between** "we found the exchange" and "we copied its bytes."
2. **`writeBody` returns the hash** — and it also **writes the file** and **verifies it**.
3. **`v.ID = TrafficSnapshotID(v)`** — the **snapshot's own hash**, computed **after** normalization. This becomes the dedup key.

#### 4. `writeBody()` — the copy with a seal

This is the heart of the evidence copy: reads a body, hashes it, checks the expected length and hash, and moves it into place **atomically**.

```go
func (s *Store) writeBody(r io.Reader, expectedLen int64, expectedHash string) (string, error) {
    f, _ := os.CreateTemp(staging, "body-")
    h := sha256.New()
    n, _ := io.Copy(io.MultiWriter(f, h), r)
    if n != expectedLen { return "", err }         // incomplete copy → reject
    hash := hex.EncodeToString(h.Sum(nil))
    if expectedHash != "" && expectedHash != hash { return "", err } // tamper → reject
    f.Sync(); f.Close()
    path := filepath.Join(s.Dir, "blobs", hash[:2], hash+".bin")
    return hash, os.Rename(f.Name(), path)
}
```

Five things worth pointing out:

- **Writes to a staging directory first** (`.staging/body-...`) — the file is **invisible** until the final rename.
- **`io.MultiWriter`** — the same bytes flow **both** to the file **and** into the SHA-256 hasher, so we hash exactly what we wrote.
- **Two sanity checks** — the byte count matches (`n != expectedLen`), **and** the hash matches (`hashed != expected`). **Either** failing aborts the copy.
- **`f.Sync()` then `Rename`** — a durable **atomic** move. Either the blob exists at the final path with complete bytes, **or it doesn't exist at all**. Never a half-written file.
- **If the destination already exists**, `Rename` leaves it untouched — the store **verifies the existing file** and reuses it. **Dedup** again.

#### 5. `AddFindingTrafficTx` — snapshot + binding

This is where the *snapshot* maps to a *finding*, and where the *version* bumps.

```go
func AddFindingTrafficTx(tx *sql.Tx, findingID int64, prepared []PreparedTrafficEvidence) error {
    pos := maxPosition(tx, findingID) + 1
    changed := false
    for _, item := range prepared {
        InsertEvidenceSnapshotTx(tx, item.Snapshot)             // idempotent (ON CONFLICT DO NOTHING)
        tx.Exec(`UPDATE traffic_evidence_snapshots SET unreferenced_at=NULL WHERE id=$1`, item.Snapshot.ID)
        res, _ := tx.Exec(`INSERT INTO finding_traffic_bindings(finding_id,snapshot_id,role,note,position)
VALUES($1,$2,$3,$4,$5) ON CONFLICT(finding_id,snapshot_id) DO NOTHING`, ...)
        n, _ := res.RowsAffected(); if n > 0 { changed = true; pos++ }
    }
    if changed { bumpEvidenceVersionTx(tx, findingID) }
    return nil
}
```

Four small rules:

- **`InsertEvidenceSnapshotTx`** uses `ON CONFLICT DO NOTHING` — the same snapshot ID reused across findings is **harmless**.
- **`unreferenced_at=NULL`** — if the snapshot was *just* created by this binding, clear its "unreferenced" flag. If the finding was **re-attaching** a previously-detached snapshot, this also **rescues it** from GC.
- **`ON CONFLICT(finding_id, snapshot_id) DO NOTHING`** — you can bind the same snapshot to the same finding **only once**. The pair is a natural key.
- **The version bump happens only if *something* changed** — a "please add the same thing again" doesn't bump the version (which would create false conflicts).

#### 6. `TrafficSnapshotID` — the sealed identity

This is the deterministic hash that gives each unique snapshot its **identity**.

```go
func TrafficSnapshotID(snapshot TrafficEvidenceSnapshot) string {
    snapshot = snapshot.Normalize()
    snapshot.ID = ""
    snapshot.CreatedAt = time.Time{}
    raw, _ := json.Marshal(snapshot)
    sum := sha256.Sum256(raw)
    return hex.EncodeToString(sum[:])
}
```

Three things:

1. **Normalize first** — malformed bytes don't affect the hash (or its reproducibility).
2. **Zero out `ID` and `CreatedAt`** — they're not part of the *identity*, just of the *instance*.
3. **Hash the JSON** — two snapshots with the same URL, method, status, heads, and body hashes get the **same ID**. Two snapshots that differ in *any* meaningful field get **different** IDs.

> 🧠 **Why does this matter?** Duplicate bindings naturally **deduplicate** — two Workers who bind *the same vulnerable exchange* to two different findings produce the **same snapshot row**, not two copies. That's free storage savings **and** a single source of truth for that exchange.

---

### A look at the **server** endpoints

The evidence isn't only created — it's also **read**. The main routes:

| Endpoint | What it returns |
| --- | --- |
| `GET …/findings/{id}/traffic` | The **list** of bindings + snapshot metadata (no raw bodies) |
| `GET …/findings/{id}/traffic/{bid}` | **Detail** — binding + small previews of req/resp |
| `GET …/findings/{id}/traffic/{bid}/body?side=request` | One side (request or response), **paged** 8 KB at a time |
| `GET …/findings/{id}/traffic/{bid}/body?download=1` | The **whole** body, as a file download |

The **download** path is the interesting one — a large file needs to **stream** to the client without blocking evidence writes for seconds. So the design carefully separates:

- **`store.WithBinding`** — takes the evidence lock and invokes a **callback**. Use *this* when you need the *metadata*.
- **`store.Binding`** — *reads the metadata, releases the lock, and returns*. Use *this* when you'll then **stream** the body.

The comment in the code spells it out: *"verifyFile+io.Copy is O(body size)... a slow client holding WithEvidenceTx would block every evidence write process-wide."* So the endpoint resolves the binding **first**, **then** opens the body — reading a file doesn't need the lock, because the file is **immutable** (content-addressed).

That's a tiny but critical trivia: **content-addressed files are immutable, so you don't need a lock to read them**.

---

## Under the hood — a second look: versioning and cleanup

Two more code snippets cover the parts we haven't seen yet.

**Version bump** — the optimistic-concurrency mechanism.

```go
// Bump version. If your version doesn't match, you'll see zero rows
// affected → caller gets 409 Conflict.
_, err := tx.Exec(`UPDATE findings
    SET evidence_version = evidence_version + 1
    WHERE id = $1 AND evidence_version = $2`, id, version)
```

Two lines and a `WHERE` clause. The whole of optimistic concurrency lives in that clause.

**Traffic deletion — but evidence stays.**

When Alice clears the traffic store (`DeleteAll`), the code:

```go
// Simplified: DELETE from exchanges + exchange_bodies + ex_fts,
// sweep blob files, VACUUM to reclaim, then...
if err := t.gcBlobs(); err != nil { return ... }
if err := t.compactIndex(); err != nil { /* log — not fatal */ }
```

It **does not touch** `evidence/blobs/`. Structure aside, the two directories are **completely independent**. The **evidence copy** is the only reason a finding can outlive the traffic that proved it.

---

## A bonus: archive import / export

Two words about a small extra feature: `traffic/archive.go`.

When you **archive a task** (Chapter 14 will explain fully) or **move it** between servers, the traffic database's contents can be **exported** to a portable JSON snapshot and **imported** on the other side.

The export:

- Reads the exchanges for **exact hosts** (not a substring — pick `example.com` and you get `example.com` *and* its subdomains, not `example.com.cn`).
- Copies **blobs** into a directory next to the JSON.
- Writes a **`traffic.json`** manifest.

The import:

- **Skips** rows that already exist (`INSERT OR IGNORE`).
- **Verifies** each blob's **SHA-256 against the manifest** — if a blob is corrupt, the import **fails** rather than silently corrupting the archive.
- Rebuilds the **FTS** index for the imported rows.

This isn't the same as **evidence binding** — this is about **complete-fidelity** backup/restore of the *traffic*, where evidence is about **partial** copies for specific findings. Different tools, different jobs. But they share the **same safety idea**: *content hashes are checked on restore, so nothing bad gets in.*

---

## Wrapping up

Let's recap what we've learned.

- **The recording proxy** is a **security camera** for HTTP. Workers route their requests through it; the proxy **forwards unchanged** and **records a copy**. **Fail-open** — if interception breaks, requests still succeed (just unrecorded).
- **Traffic lives in SQLite** (an index + body tables) plus a **content-addressed blob store**. Small bodies are **inline** (≤256 KB); large bodies **spill** and keep a **hash pointer**. **Content-addressing** deduplicates for free.
- **Three search tools** — `traffic_search` (lightweight), `traffic_get` (full body), `traffic_blob` (paged large bodies) — give Workers a way to *find* what they need. **Full-text search** uses trigram tokenization: arbitrary substrings, CJK-friendly, 3-character minimum.
- **Evidence binding** copies the exchange's bytes into a **separate directory**, so the disposable traffic can be wiped while **the proof remains**.
- **Every snapshot has a hash-based ID**, and **every body has a hash**. The **snapshot's metadata hash** proves the origin record wasn't fabricated; the **body hashes** prove the bytes weren't tampered with.
- **The four roles** — `baseline`, `proof`, `verification`, `supporting` — describe **why** a piece of evidence is attached. One finding can carry **many** pieces — that's the shape of a good vulnerability report.
- **Normalize once before hashing** so malformed headers don't blow up the INSERT. Both the snapshot and its hash see the same cleaned bytes.
- **Optimistic concurrency** (`evidence_version`) prevents lost updates. A stale write bumps zero rows — the caller sees **409 Conflict**.
- **The 24-hour GC grace period** and **the global evidence advisory lock** are two separate safety nets: one for *called* file hygiene, one for *concurrent* file hygiene.

Every piece has a job:

- **The proxy** — records everything.
- **The SQLite store** — makes it searchable.
- **The evidence store** — makes it *survive*.
- **The hash** — makes it *trustworthy*.
- **The GC** — makes it *sustainable*.

Together they turn *"we saw a bug once"* into *"here is the byte-for-byte proof, and it hasn't changed."*

In the next chapter, we'll look at the **finding lifecycle** — how those fresh, evidence-backed findings get **reported, retested, and eventually closed**. That's covered in [Chapter 10: Finding Workflow, Reporting, and Retesting](10_finding_workflow_reporting_and_retesting.md).

➡️ **[Chapter 10: Finding Workflow, Reporting, and Retesting](10_finding_workflow_reporting_and_retesting.md)**

