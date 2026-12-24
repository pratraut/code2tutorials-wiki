# Chapter 14: Task Archiving, Restoration, and Deletion

In [Chapter 13: Cold-Node Compaction and Digests](13_cold_node_compaction_and_digests.md), we learned how to fold the *cold part* of a task's exploration graph into digest nodes — so the Planner's overview stays small while the task runs.

But that folding stays **inside** one task — everything still lives in the hot database, still visible, still queryable, still attached to the same task row.

Now suppose the whole task is *finished*. Alice has run two hundred assessments in a year. The database is enormous, the task list is slow to load, and every "show me all tasks" query drags in another fifty megabytes of completed reports nobody's looked at in months.

You don't want to **delete** them — the client might come back in a year asking about an old finding. But you *do* want them **off the active shelf**.

That's what this chapter is about.

---

## The problem: the finished project that fills up the office

Meet Alice again. She's been using ARTEX for **a full year**. Here's her situation:

- 🗂️ **200 finished tasks** — assessments from past months, all done.
- 💾 **A database she can barely back up** — every task has its facts, findings, evidence, transcripts, traffic, LLM calls, and usage records. The whole thing is **~24 GB**.
- 🐌 **A slow "tasks" page** — the list query scans two hundred rows, joins half a dozen tables, and takes five seconds to render.
- ⚠️ **A real risk** — one day the disk fills up and something crashes.

What Alice wants is simple to *say* and hard to *do*:

> **"Move a finished task off the active shelf, into sealed storage — safely — and put it back exactly as it was if I ever need it. And if I never need it, let me throw it away for good — carefully."**

That's the whole chapter: **archiving**, **restoration**, and **deletion**.

Think of it as a **storage box**:

- 📦 **Archive** = packing everything into a sealed, labeled box and moving it to the storeroom → the *active shelf* (database) gets freed.
- 🔓 **Restore** = bringing the box back, checking the label, unpacking everything → the task is *alive* again.
- 🔥 **Delete** = shredding the box → the task is **gone forever**.

The hard part isn't the packing. It's doing it **safely** — while agents might still be running, while files might be half-moved, while the power could go out at minute three.

---

## The central use case

Let's write down exactly what Alice needs.

**Alice's task #42** is finished — `status = completed`. She clicks **"Archive"** on the task page.

Here's the checklist we want to be true:

1. ✅ The task must be **paused or terminal** — you can't archive a task that's running.
2. ✅ **No other live task** can depend on it as a source (from [Chapter 3: Task Scope, Coverage, and Source Inheritance](03_task_scope_coverage_and_source_inheritance.md)).
3. ✅ Any **in-flight workers** must finish or be stopped first — no new writes during the snapshot.
4. ✅ Every byte of task data — database rows, files, transcripts, evidence, traffic — must go into **one package** with a **checksum**.
5. ✅ After the package is written and verified, the **hot database is compacted** — only a tiny "stub" task row remains.
6. ✅ **Restoring** must rebuild the task **exactly** as it was — same IDs, same files, same evidence.
7. ✅ **Deleting** must remove the package, the stub, and everything in between — no orphaned files.
8. ✅ **No races** — a delete must never collide with a running worker mid-write.

Every concept in this chapter makes one line of that checklist true. Let's build it up.

---

## Concept 1: "Who can be archived?" — eligibility rules

Before Alice clicks **Archive**, the platform asks **three questions**, and *every one* must pass.

```mermaid
flowchart LR
    A["Task #42<br/>completed"] --> Q1{"Paused or<br/>terminal?"}
    Q1 -->|no| NO1["❌ can't archive"]
    Q1 -->|yes| Q2{"Any live<br/>dependent?"}
    Q2 -->|yes| NO2["❌ dependent task<br/>exists"]
    Q2 -->|no| Q3{"Already<br/>archived?"}
    Q3 -->|yes| NO3["❌ already<br/>cold"]
    Q3 -->|no| OK["✅ queue archive"]
```

### Question 1 — Is it paused or finished?

**A running task cannot be archived.** It's still writing facts, calling the LLM, staging files. Taking a snapshot mid-flight would give you a broken, half-written archive.

The rule is: **`paused = true`** OR **`status` is terminal** (`completed`, `failed`, `timeout`, `stopped`).

```go
// From db/task_archives.go — simplified
if !paused && !IsTerminal(status) {
    return nil, ErrTaskArchiveIneligible
}
```

**`IsTerminal`** is a small helper that checks the task's status against a fixed list. **`!paused && !IsTerminal`** means *"not paused AND not finished"* — a **running** task. That's the "no" case.

A **queued** task is even stricter — it must be *paused* before it can be archived, because there's no timeout to have finished it. That's the `ErrTaskArchiveQueued` case.

### Question 2 — Does any live task depend on this one?

Remember [Chapter 3](03_task_scope_coverage_and_source_inheritance.md): a **source task** can be *inherited* by a **dependent task**. If the dependent is still live and both tasks are inherited, archiving the source would break the dependent's read access.

```sql
-- Simplified: is there a child task still depending on me?
SELECT child.id FROM task_relations relation
JOIN tasks child ON child.id = relation.task_id
   AND child.deleted_at IS NULL
WHERE relation.source_task_id = $1 LIMIT 1
```

Two details:

- **`child.deleted_at IS NULL`** — a *deleted* child doesn't block. (Or a *queued-for-archive* child doesn't block either — the LEFT JOIN in the real query allows queueing.)
- **`ErrTaskArchiveDependent`** — the error message tells Alice *"task X depends on you; archive X first"*.

> 💡 **Why "archive the dependent first"?** Because when you *restore* the source later, the dependent must still be around (or also archived) to reconnect the inheritance. The archive **respects the plumbing** built in Chapter 3.

### Question 3 — Is it already archived?

An already-archived task is a **stub** — the real data lives in the package. Trying to archive it again would create a duplicate package. So the code checks for an **existing `task_archives` row** and returns `ErrTaskArchiveState`.

> 🧠 **Analogy**: you can only put an object **in** the box once. If it's already in the box (or the box is already sealed), you don't re-box it — you restore it or delete the box.

---

## Concept 2: The delete barrier — "no one writes while we pack"

Now the **hardest**, most critical concept in the whole chapter.

Suppose Alice's task #42 is **finished** but **paused** — the Workers are already gone. Great. But what if:

- A **chat message** is still in-flight (the MainAgent was mid-conversation).
- A **side question** was just asked ([Chapter 12](12_chat_conversations_and_side_questions.md)) and a summarizer is still running.
- A **Planner round** is *just about to* start when the archive request arrives.

Without protection, one of these could:

- 🍝 **Write a fact into the graph** *while* the snapshot is being taken → the archive captures a half-state.
- 📁 **Create a file in the workspace** *after* the file stage already moved everything → a **lost file**.
- 💥 **Write a row referencing the task** *after* the row was deleted → a **foreign-key violation**.

So the archive, restore, and delete flows all **go through the same barrier** — the **delete barrier** we first met in [Chapter 2: Task Orchestration Engine](02_task_orchestration_engine.md).

**The barrier has three steps:**

```mermaid
flowchart LR
    A["1. Install barrier<br/>(block new ops)"] --> B["2. Cancel & wait<br/>(drain in-flight)"]
    B --> C["3. Do the work<br/>(archive/restore/delete)"]
    style A fill:#ffe0b2
    style B fill:#ffe0b2
    style C fill:#c8e6c9
```

### Step 1 — Install the barrier

**Before touching any data**, call `beginTaskDelete(taskID)`. This does **three things** in a critical section:

```go
// server/task_archives.go — simplified
if !s.beginTaskDelete(taskID) { return err }  // ← the barrier
defer func() { if !committed { s.abortTaskDelete(taskID) } }()
```

That line calls back into the engine's **`BeginDelete`** — the same function we saw in [Chapter 2](02_task_orchestration_engine.md). It:

- **Sets `deleting[taskID] = true`** — a flag that *every* operation checks.
- **Sets `paused[taskID] = true`** — temporarily stops execution.
- **Cancels any running operations** — in-flight Planner rounds, Worker runs, chat turns all **stop**.

From this moment on, **new operations cannot enter**: `beginTaskOperation` returns false for anyone trying.

The `defer` is the **safety net**: if anything in the archive flow **fails** before the DB commit, `committed` stays false, the `defer` runs, and **`abortTaskDelete`** reverts the barrier — so Alice can try again.

### Step 2 — Drain the in-flight work

The barrier **blocks new** ops. But some ops were **already running** when it was installed. They need to *finish* — or be **cancelled** — before we touch anything.

The drain is done in **three sub-steps**:

**Cancel active chat turns.**

```go
// server/task_archives.go — simplified
s.cancelTaskChat(taskID, agent.AbortTaskDeleted)
```

Any **MainAgent conversation** in progress gets a **named cause** — `AbortTaskDeleted` — so the flight recorder ([Chapter 8](08_session_capture_trace_and_cancellation.md)) writes a clean *"task deleted"* entry instead of an ugly `context canceled`.

**Wait for the task to go quiescent.**

```go
// server/task_archives.go — simplified
drainCtx, cancel := context.WithTimeout(s.ctx, taskDeleteDrainTimeout)
defer cancel()
if err := s.waitTaskQuiescent(drainCtx, taskID); err != nil {
    return errors.New("task has running Agents, pause first and retry")
}
```

**`waitTaskQuiescent`** loops until *every* piece of work for the task is gone:

- **No chat busy** (`chatBusy[taskID] == false`)
- **No chat cancel func** still parked in `chatCancel[taskID]`
- **The engine's inflight count = 0** — no operation is still inside `beginTaskOperation`

If the drain doesn't complete within the timeout (the default is **30 seconds**), the archive **fails** with *"task still has running Agents — pause first and retry."* The barrier stays up — Alice can try again later.

**Drain the side questions.**

```go
// server/task_archives.go — simplified
if err := s.drainTaskSideQuestions(drainCtx, taskID); err != nil {
    return err
}
```

Side questions from [Chapter 12](12_chat_conversations_and_side_questions.md) get their own drain. **Their final writes must complete before the snapshot** — otherwise the archived side history could be missing a question that was already answered on screen.

### Step 3 — Do the work

Now **everyone is gone**. The database is quiet. The archive (or restore or delete) runs — we'll walk through each one next.

**The whole flow is idempotent** — no state is written to the DB until the very last `CompleteTaskArchive` commit. If the process crashes mid-way:

- The barrier is gone (in-memory only).
- The **staging journal** ([Concept 4](#concept-4-file-staging--the-journal)) tells the startup recovery where files were moved.
- The **archive state** on the DB still says `archive_failed` (from `RecoverTaskArchiveJobs` on next boot).

Alice retries, and the archive picks up from a **clean state**.

---

## Concept 3: The archive package — "the sealed box with a label"

Now we know the *rules* and the *safety*. Let's look at the *box* itself.

An **archive package** is a single **`.tar.zst`** file:

- **`.tar`** — the classic "bundle files into one file" format.
- **`.zst`** — Zstandard compression — fast and good.

At the top of the archive is a **manifest** (`manifest.json`) — a JSON description of everything inside:

```json
{
  "format_version": 3,
  "task_id": 42,
  "exploration_id": 73,
  "source_task_ids": [17],
  "tables": { "tasks": [...], "exploration_nodes": [...] },
  "data_counts": { "llm_records": 2048, "findings": 3 },
  "aggregate_stats": { "tokens": {...}, ... }
}
```

And next to the package file sits a **`.sha256` checksum** — a **fingerprint** of the whole archive.

### The checksum — "seal it"

**Every byte** of the `.tar.zst` file is hashed with **SHA-256** as it's being written. The hash is stored **next to the package** (in the `task_archives` row — `.sha256` field).

When **restoring** later:

```go
// server/task_archive_package.go — simplified
if expectedSHA != "" {
    hasher := sha256.New()
    io.Copy(hasher, file)  // hash the whole archive again
    if hex.EncodeToString(hasher.Sum(nil)) != strings.ToLower(expectedSHA) {
        return errors.New("task archive checksum mismatch")
    }
}
```

The file is **read top to bottom**, hashed, and the **hash is compared to the stored one**. If they don't match, the restore **aborts** — the package has been **corrupted or tampered with**.

> 🧠 **Analogy**: the storage box has a **seal** on it — a wax seal with the owner's fingerprint. When you bring it back, you check the seal *before* opening the box. If anything has changed, you don't open it — you **call the police** (reject the restore).

**Why bother?** Two reasons:

- **Corruption** — a disk bit-flip, an interrupted copy, a bad network transfer — anything that silently changed the bytes shows up in the checksum.
- **Tampering** — someone swapped the package on disk. Without the checksum, you'd unpack a *malicious* archive straight into your live database. With it, you catch it before a single row is restored.

### The compression — "pack it small"

The archive uses **Zstandard** at **level 10**. It's a good balance: fast enough to write a few hundred MB per minute, and it typically shrinks JSON data (the bulk of the archive) by **three to five times**.

```go
// server/task_archive_package.go — simplified
encoder, err := zstd.NewWriter(multi,
    zstd.WithEncoderLevel(zstd.EncoderLevelFromZstd(10)),
    zstd.WithEncoderCRC(true))
```

Notice **`WithEncoderCRC(true)`** — an **extra** integrity check embedded in the zstd stream itself. If the zstd decoder sees bad data, it errors out — a second safety layer beyond the SHA-256.

### The package's lifecycle — "where it lives"

Task packages live under `<dataDir>/archives/tasks/`:

```
archives/tasks/
├── task-42-1.tar.zst    ← task #42's first archive
├── task-42-7.tar.zst    ← ... if restored and re-archived, a new one
└── task-99-2.tar.zst
```

The **`task-42-1`** naming — `task-<taskID>-<archiveID>` — is deliberate:

- **taskID** first — the human can **read** the filename and know what's inside.
- **archiveID** second — so multiple archives of the same task don't collide.

There's a **`validateArchivePath`** check on restore and delete — the archive path stored in the DB is **absolute** and could be pointed anywhere by a broken record. The check ensures it's **inside the managed archive root** before any file operation:

```go
// server/task_archives.go — simplified
relative, err := filepath.Rel(root, path)
if err != nil || relative == ".." || strings.HasPrefix(relative, ".."+string(filepath.Separator)) {
    return errors.New("archive path outside managed directory")
}
```

> 🧠 **Analogy**: the storage room has **one door** — you only accept deliveries that came *through that door*. A path outside the archive root could be `../../etc/passwd` — a path-traversal attack via a poisoned DB row.

---

## Concept 4: File staging — the journal

Now the parts of **archiving** that are *not* SQL.

Task-owned files live all over the data directory:

```
<dataDir>/tasks/42/...                ← the task's workspace
<dataDir>/transcripts/exp73-worker-1.jsonl  ← LLM transcripts
<dataDir>/transcripts/exp73-worker-2.jsonl
<dataDir>/transcripts/exp73-planner.jsonl
```

The archive must **move** these files **into the package**, then **remove them from the hot tree**. If it does this **without a plan**, and the power goes out halfway through — *some files are in the package, others are in the hot tree, and the manifest doesn't know the difference*. A **corrupted archive**.

So ARTEX uses a **journal**.

### The journal — the shopping list before you shop

The staging flow:

1. **Plan** — list every file/directory to move (task dir, all transcripts with the right `exp<id>-` prefix).
2. **Write a `journal.json`** to the staging directory — the *plan*, **before moving a single file**.
3. **Apply the moves** — rename each source into the staging payload, **one by one**.
4. **Fold the package** — build the tar.zst from the staging payload.
5. **Commit** — delete the staging directory (the package now holds everything).

```go
// server/task_archive_package.go — simplified
// 1. Plan
targets := planArchiveMoves(dataDir, taskID, explorationID, ...)
// 2. Journal
stage.journal = archiveStageJournal{ArchiveID: archiveID, TaskID: taskID, Moves: targets}
writeArchiveJournal(journalPath, stage.journal)
// 3. Apply
stage.applyMoves()
```

Three things to notice:

- **`planArchiveMoves`** is *pure* — it builds the list without touching the filesystem.
- **`writeArchiveJournal`** writes with **`O_SYNC`** (via `f.Sync()`) — a **durable** write. If the process crashes right after, the journal is on disk.
- **`applyMoves`** does `os.Rename` — same-filesystem renames are **atomic**. Each move either **fully happened** or **fully didn't**.

### The interlude — "what if we're interrupted?"

**Startup recovery** handles the crash case. On server boot, `recoverTaskArchiveStages` walks every staging directory. For each one:

```go
// server/task_archive_package.go — simplified
archive, _ := pg.GetTaskArchive(journal.ArchiveID)
if archive != nil && archive.State == pgdb.ArchiveReady {
    // Committed! Discard leftover staging directory.
    os.RemoveAll(root)
    continue
}
// Not committed — roll everything back
recovered := &taskArchiveFileStage{...}
recovered.rollback()
```

**Two cases:**

- **The archive committed** (`state = ready`) — the package is **already valid**. The staging directory is a **leftover** — safe to remove.
- **The archive didn't commit** — the moves are **half-done**. **Roll every move back**, in **reverse order**, so the hot tree is **exactly** as it was.

**`rollback`** walks the journal **backwards** and renames each staged file back to its original location. The `journal.json` **tells it exactly where** — no guessing, no scanning.

### The restore counterpart — "unpack in the same journaled way"

**Restoration** does the *mirror image*:

- **Extract** the package to a temporary directory `<archives/.restore/...>`.
- **Plan** the file moves (workspace → `<dataDir>/tasks/<id>`, transcripts → `<dataDir>/transcripts/...`).
- **Journal** the plan (`restore-journal.json`).
- **Apply** the moves.
- **Commit** — delete the extracted directory.

**`recoverTaskArchiveRestoreStages`** does the same recovery dance — check if the restore committed, either **finalize** or **rollback**.

> 🧠 **Analogy**: imagine a **moving crew**. They write down every box's destination *before* they carry anything. If the truck breaks down halfway, they know exactly where every box **should** be — and can put them all back where they started.

### Why journals instead of atomic renames?

A single `os.Rename` is atomic. But archiving moves **many** files across **two different roots** (task dirs, transcript dirs). If the process crashes between the **third** and **fourth** rename, the **first three** succeeded and the **last** didn't. Without a journal, you don't know **which is which**.

The journal **turns a multi-step move into a resumable or reversible one**:

- **Resume** in staging (from the *same* plan).
- **Rollback** in recovery (reverse the plan).

That's the difference between *"a crash corrupts the archive"* and *"a crash just means retry."*

---

## Concept 5: The database snapshot — "read once, write once, exact same answer"

Now for the **database** part of the archive. Alice's task #42 has:

- A **row in `tasks`** — the task itself.
- An **exploration** — its graph.
- **~200 exploration nodes, ~100 edges, ~80 anchors**.
- **Task scope, constraints, findings, evidence bindings, traffic bindings**.
- **Every audit record, every chat turn, every LLM usage record, every side question**.

All of that has to go into the package **consistently**. If the snapshot reads half before a commit and half after, some rows are **missing** or **duplicated**.

### The `REPEATABLE READ` transaction — "one frozen view"

The snapshot runs in a **single database transaction** with the **`RepeatableRead`** isolation level — **read-only**:

```go
// db/task_archives.go — simplified
tx, err := d.BeginTx(ctx, &sql.TxOptions{
    Isolation: sql.LevelRepeatableRead,
    ReadOnly:  true,
})
defer tx.Rollback()
```

**What `RepeatableRead` means** for a beginner: **every `SELECT` inside this transaction sees the same snapshot of the database** — the state *as of the moment the transaction started*.

- If another process writes a new fact **five seconds later** → the transaction **doesn't see it**.
- If another process deletes a row → the **stale row** is still visible to this transaction.
- If the *same* row is read twice with different filters → **the same result** both times.

That means the archive sees a **complete, consistent snapshot** — the graph, the assets, the findings — all **from the exact same instant**.

> 🧠 **Analogy**: the archivist sits down to read a book. They **close the book** (start the transaction) — while they're reading, no one can edit the book. They read every page in order — and they **know** every page is from the same edition. When they finish, they **open the book again** (commit the transaction) — and now writers can edit it. **No torn reads, no half-imports.**

### The list of tables — what goes in the box

The snapshot function has **one** big table — a **plain list**, in **dependency order**:

```go
// db/task_archives.go — simplified
queries := []struct {
    name    string
    query   string
    args    []any
}{
    {"tasks",         "SELECT * FROM tasks WHERE id=$1", ...},
    {"explorations",  "SELECT * FROM explorations WHERE id=$1", ...},
    {"exploration_nodes", ...},
    {"exploration_edges", ...},
    // ... ~22 tables in all ...
}
```

Walk through the list:

- **`tasks`, `explorations`** — the roots.
- **`exploration_nodes`, `exploration_edges`, `exploration_anchors`** — the graph.
- **`task_constraints`, `activity`, `task_scope`, `task_relations`** — the project metadata.
- **`findings`, `finding_traffic_bindings`, `traffic_evidence_snapshots`** — the vulnerability records.
- **`llm_records`** — the LLM request/response history *(but streamed — see below!)*
- **`llm_usage`, `skill_usage`, `tool_usage`** — accounting.
- **`intercept_pending`, `side_question_sessions`, `side_question_requests`** — human interactions.
- **`assets`** — the asset rows this task touched.

Each row is serialized to **JSON** — `row_to_json(row_data)::text`.

### The streamed `llm_records` — "too big for one array"

**One table gets special treatment**: `llm_records`. This table holds the **full request and response payloads** of *every LLM call* — often **megabytes** per task.

The problem: **JSONB arrays have a hard limit of 256 MB** in PostgreSQL — the *whole table* in one array would blow that on a big task. But even before that, building a multi-hundred-megabyte array in memory just to write it once is wasteful.

So **`llm_records` is streamed**:

```go
// db/task_archives.go — simplified
if query.name == "llm_records" && llmRecords != nil {
    count, err := streamArchiveRows(tx, llmRecords, query.query, query.args...)
    tables[query.name] = json.RawMessage("[]")  // placeholder in manifest
    streamedTables[query.name] = TaskArchiveLLMRecordsPath
    continue
}
```

- **`streamArchiveRows`** opens the result set, writes each row as **one JSON object + newline** directly to the file (a `ndjson` — *newline-delimited JSON*).
- **`tables["llm_records"]`** in the manifest is an **empty array** — just a placeholder.
- **`streamedTables`** records the **path** to the streamed file: `database/llm_records.ndjson`.

**Result**: the archive can hold **gigabytes** of LLM calls without blowing PostgreSQL's 256 MB JSON array limit OR the server's memory.

> 💡 **The manifest's `data_counts` records the row count** — so on restore the code **checks** — *"the file had N rows; the manifest says it should have N; good."* If the file is **truncated**, this check catches it.

### The manifest is the archive's memory

The full snapshot is saved as `manifest.json` **at the top of the payload directory**. This goes **inside** the tar.zst, so it's **compressed and checksummed** along with everything else.

On **restore**, the very first thing that happens is:

```go
// server/task_archives.go — simplified
manifestRaw, _ := os.ReadFile(filepath.Join(extracted, "manifest.json"))
var snapshot pgdb.TaskArchiveSnapshot
json.Unmarshal(manifestRaw, &snapshot)
```

The manifest tells the restore **everything** — *which tables*, *what counts*, *what format version*.

⚠️ **The format version check**:

```go
if snapshot.TaskID != job.TaskID || !pgdb.IsTaskArchiveFormatSupported(snapshot.FormatVersion) {
    return pgdb.ErrTaskArchiveFormatMismatch
}
```

Three things in one line:

- **`snapshot.TaskID == job.TaskID`** — the archive's identity matches what the DB says we're restoring. (A swapped package fails here.)
- **`IsTaskArchiveFormatSupported(snapshot.FormatVersion)`** — the archive is a version this ARTEX **knows how to read**. (Format **v1** was the legacy unstreamed layout; **v3** is the current.)

---

## Concept 6: Restoration — "unpack the box, put everything back"

Now the reverse trip. Alice clicks **"Restore"** on a **Ready** archive. Here's what happens.

### The five-step restore

```mermaid
flowchart TB
    A["1. Verify checksum<br/>+ extract package"] --> B["2. Verify manifest<br/>+ format version"]
    B --> C["3. Restore traffic<br/>+ evidence"]
    C --> D["4. Restore files<br/>(journaled moves)"]
    D --> E["5. Restore database<br/>(transaction)"]
    E --> F["6. Delete archive row<br/>+ archive package"]
```

Each step is a **gate**: if any fails, the restore **aborts** and the archive stays **Ready** for a retry.

### Step 1 — verify checksum + extract

```go
// server/task_archives.go — simplified
extracted, err := os.MkdirTemp(restoreParent, fmt.Sprintf("%d-", job.ID))
defer os.RemoveAll(extracted)
if err := extractTaskArchivePackage(job.ArchivePath, job.SHA256, extracted); err != nil {
    return err
}
```

- Creates a **temp directory** for extraction.
- **Verifies the checksum** (of the whole archive) as it reads.
- **Extracts** the tar.zst into the temp directory.
- **`defer os.RemoveAll`** — the temp dir is cleaned up even on failure.

The **traversal guard** inside `extractTaskArchivePackage` rejects any path that tries to escape the extraction directory (`../escape.txt`) — because a malicious archive could try to overwrite arbitrary files.

### Step 2 — verify the manifest

```go
// server/task_archives.go — simplified
if snapshot.TaskID != job.TaskID || !pgdb.IsTaskArchiveFormatSupported(snapshot.FormatVersion) {
    return pgdb.ErrTaskArchiveFormatMismatch
}
```

Confirm the archive's identity (task ID) and format version. If either disagrees, refuse to proceed.

### Step 3 — restore traffic + evidence

**Traffic** ([Chapter 9](09_traffic_recording_and_evidence_binding.md)) — the `traffic` package under `extracted/traffic/` is imported via `traffic.ImportArchive`. This **rebuilds** the SQLite exchanges, rebuilds the FTS index, and **verifies** every blob's hash against the export manifest. If a single blob doesn't match, the whole import **fails**.

**Evidence** — the archived evidence blobs (the **durable copies** from Chapter 9) get **installed** via `evidenceStore().WithInstalledSnapshots`. This **restores the files** into the **evidence blob store**, so the finding's `get_finding_traffic` works again immediately.

### Step 4 — restore files

```go
// server/task_archives.go — simplified
files, err := installTaskArchiveFiles(s.m.dir, extracted, taskID, job.ID)
defer func() { if !databaseRestored { files.rollback() } }()
```

The **journaled move** again — but **this time** from extracted → hot:

- **Workspace** (`extracted/files/tasks/42/...`) → `<dataDir>/tasks/42/...`.
- **Transcripts** (`extracted/files/transcripts/exp73-*.jsonl`) → `<dataDir>/transcripts/...`.

If any destination **already exists**, the code **refuses** — no silent overwriting. This prevents a corrupted restore from clobbering an existing (unrelated) task. The job fails and the user can investigate.

**`defer`** ensures that if the *database restore* fails *after* the files are in place, the files are **rolled back** to their pre-restore state.

### Step 5 — restore database

Now the big transaction — `RestoreTaskArchive`:

```go
// db/task_archives_restore.go — simplified
taskRow := taskRows[0]
restoreExplorationStub(tx, ...)
restoreTaskStub(tx, taskRow, taskID, remainingTimeoutSeconds)
// ... insert all the other tables in FK order ...
return warnings, tx.Commit()
```

**Everything happens inside one transaction.** It:

1. **Restores the task stub** — replaces the archived stub row with the real task row (name, description, goal, **status** — and **`deleted_at = NULL, archived_at = NULL`** — so it leaves the "archived" state).
2. **Restores the exploration stub** — the exploration row.
3. **Inserts every table** in **foreign-key order** — `exploration_nodes` before `exploration_edges` (edges reference nodes), `findings` before `finding_traffic_bindings` (bindings reference findings), and so on.
4. **Re-maps asset IDs** — see below.
5. **Re-runs `restoreFindingTrafficTx`** — reinserts the snapshot bindings.
6. **Restores the streamed `llm_records`** — reads them one at a time from the ndjson file and inserts each.
7. **Commits**.

**`remainingTimeoutSeconds`** — the task's **remaining timeout** (from when it was archived) — is **re-applied** to `deadline_at` **if the task was paused**. So if the task had 10 minutes left when archived, it gets **10 minutes** again when restored — not "30 minutes already spent."

### The asset re-mapping — "what if the asset is gone?"

The most fiddly part: **asset IDs** from [Chapter 1: Dual-Graph Knowledge Model](01_dual_graph_knowledge_model.md).

Assets are **global**. When the archive was taken, `shop.example.com` was asset #7. When the archive is **restored** a year later:

- **The asset might still exist** — another task found the same subdomain in the meantime. Then the restored task should point at **that** asset ID (which might be **different** from #7).
- **The asset might be gone** — someone deleted it. Then the restore re-creates it — maybe with a **new ID** — and **every reference** (anchors, findings, task links) must point at the **new ID**.

`restoreArchiveAssets` does this:

```go
// db/task_archives_restore.go — simplified
for _, row := range rows {
    oldID, _ := jsonInt64(row["id"])
    if existing, found, _ := findArchiveAssetNaturalID(tx, row); found {
        mapping[oldID] = existing  // reuse the existing asset
        continue
    }
    candidate := oldID
    if rowExists(tx, "assets", oldID) {
        tx.QueryRow(`SELECT nextval(pg_get_serial_sequence('assets','id'))`).Scan(&candidate)
        row["id"] = candidate
    }
    insertAsset(tx, row)
    mapping[oldID] = candidate
}
```

**Three cases:**

- **Same asset found by natural ID** (domain, URL, IP) → **map to the existing one**.
- **Old ID is taken** by an *unrelated* asset → **allocate a fresh ID** and **map** the archive's references to the new one.
- **No conflict** → **reinsert** with the original ID.

Then `remapArchiveAssetReferences` walks every `asset_ids` array (in node payloads, findings) and the anchor/link tables, and **rewrites every ID** to the new one from the `mapping`.

> 🧠 **Analogy**: you archived a report that mentioned *"Exhibit 7"*. A year later, you restore it. Maybe Exhibit 7 is still in the cabinet under the same label — great, point at it. Maybe it was thrown away — you make a **new copy** and put a sticky note saying *"this replaces Exhibit 7"* — and **every reference** is updated.

### Step 6 — delete the archive row + cleanup

Once the database is restored and committed:

- **`os.Remove(job.ArchivePath)`** — delete the `.tar.zst` package **file**. The data lives in the hot store again — the box is **empty** now.
- **`CompleteTaskArchiveRestore(job.ID)`** — delete the **`task_archives` row**. No more "cold" record for this task.
- **`s.loadRestoredTask(job.TaskID)`** — reload the task **into memory** — and if it was **paused**, pause it in the engine; if it wasn't **terminal**, start its **deadline coordinator** again ([Chapter 2](02_task_orchestration_engine.md)).

> 💡 **What if the *file* deletion fails after the *DB* deletion?** The restore has **succeeded** — the DB is hot, the task is live. The package file is **just leftover garbage**. Next startup's recovery iterates and cleans it up (`recover*` functions check `IsTaskArchiveRestored`). No data loss. The **task is already restored** — that's the important part.

### The non-fatal warnings

There's a subtle case: **some referenced rows may no longer exist** when restoring. For example:

- A **category** the task was in was deleted.
- The **LLM profile** the task used is gone.
- A **source task** it inherited from was deleted.
- A **company** that was in scope is gone.

The restore **doesn't fail** on these — it **degrades**:

```go
// db/task_archives_restore.go — simplified
if categoryID > 0 && !rowExists(tx, "task_categories", categoryID) {
    taskRow["category_id"] = nil
    warnings = append(warnings, "任务分类已被删除，已恢复为未分类")
}
```

**The restore succeeds.** But it **returns warnings** — and the server appends them as a **system activity** to the restored task:

```
[system] 任务还原完成，但部分关联已降级
- 任务分类 15 已删除，已恢复为未分类
- LLM 配置 3 已删除，已从任务配置中移除
```

Alice sees exactly **what changed**, and the task **works**. The alternative — *refuse to restore because a category was deleted last month* — would be much worse.

---

## Concept 7: Permanent deletion — "throw the box away, carefully"

Now the **last** operation. Alice decides she'll **never** need task #42 again. She clicks **"Delete"** on the archive.

### The two-phase delete

**Deletion of an archive** is short — but has **two safety rules**.

**Rule 1 — no other archive can still depend on it.**

```sql
-- Simplified: is any other archive still referencing me as a source?
SELECT task_id FROM task_archives
WHERE id<>$1 AND $2=ANY(source_task_ids)
  AND state NOT IN ('delete_queued','deleting') LIMIT 1
```

If **some other live archive** has this task as its `source_task_id`, this delete **blocks** with `ErrTaskArchiveDeleteBlocked`. Otherwise you'd break the source chain — the other archive would be un-restorable.

**The exclude list is important**: `AND state NOT IN ('delete_queued','deleting')`. A dependent that's **also queued for delete** doesn't block — because it's **going away too**. The *enqueuing* order ([Concept 8](#concept-8-batch-ordering--dependencies-matter)) ensures the dependent gets deleted first.

**Rule 2 — the actual delete is staged.**

The **file** deletion is staged (like archiving but *outbound*):

```go
// server/task_archives.go — simplified
staged, moved, err := stageTaskArchivePackageDelete(job.ArchivePath, job.ID)
```

**`stageTaskArchivePackageDelete`** renames the archive file to a **`.deleting-<archiveID>`** temp name — same idea as the file staging in Concept 4:

```
task-42-1.tar.zst  →  task-42-1.tar.zst.deleting-5
```

**Two benefits:**

- **Idempotent** — retrying a delete uses the **same** name, and the second attempt **sees** the file already staged.
- **Reversible** — if the database delete **fails** (a race with another dependent), the file can be **renamed back**.

Then the DB does **one more dependency check** (transactionally, `FOR UPDATE`) — inside `DeleteTaskArchiveStub`. If it **still** passes, both the **archive row** and the **task stub** are deleted — commit. Anything that fails **restores** the package (renames it back).

**The package file is removed only after the DB commit succeeds.**

> 🧠 **Analogy**: the storage box is **moved out to the loading dock** first (staged). If the paperwork is wrong, the box is **moved back inside**. If the paperwork is right, the box goes **on the truck** (deleted). You never rip the box open before confirming you're allowed to throw it away.

---

## Concept 8: Batch ordering — dependencies matter

Now: Alice has **five** tasks to archive in bulk. Or **five** archives to restore. Or **five** to delete.

**The order matters** because of `source_task_id`:

- **Restoring** — a **source** must be restored **before** its **dependent** (the dependent needs its source's data).
- **Archiving** — a **dependent** must be archived **before** its **source** (the source can't be archived while a live dependent exists).
- **Deleting** — a **dependent** must be deleted **before** its **source** (the source can't be deleted while a dependent archive references it).

So ARTEX sorts the batch **topologically**:

```go
// server/task_archives.go — simplified
func topoTaskIDs(ids []string, sources map[string][]string, restore bool) []string {
    adjacency := map[string][]string{}
    indegree := map[string]int{}
    for id := range set { indegree[id] = 0 }
    for dependent, sourceIDs := range sources {
        for _, source := range sourceIDs {
            from, to := dependent, source
            if restore {
                from, to = source, dependent  // flip direction for restore
            }
            adjacency[from] = append(adjacency[from], to)
            indegree[to]++
        }
    }
    // Kahn's algorithm — queue nodes with indegree 0
    ...
}
```

**Three lines of the algorithm:**

- **`adjacency[from] → to`** — the edge.
- **`indegree[to]++`** — *"how many things must happen before `to`"*.
- **When `indegree` hits zero → enqueue** — this node is now ready.

**The `restore` flag** flips the edge direction. For archive/delete, the **dependent goes before the source**. For restore, the **source goes before the dependent**. Same algorithm, **opposite direction**.

**A cycle recovery fallback**: if a damaged DB somehow has a cycle (impossible by design, but), the leftover nodes get **appended in original order**. The batch still completes — just possibly with a task failing its dependency check and needing a retry. **Better a slightly-wrong order than a stuck batch.**

### The batch APIs

The server exposes batch endpoints:

- **`POST /api/tasks/archive_batch`** — archive **tasks** (by task IDs).
- **`POST /api/archives/restore_batch`** — restore **archives** (by archive IDs).
- **`POST /api/archives/delete_batch`** — delete **archives** (by archive IDs).

Each one:

1. **Validates** the input (`task_ids`/`archive_ids`, dedupe, ≤100 items).
2. **Orders** with `topoTaskIDs` (source-first for restore, dependent-first otherwise).
3. **Queues** each item — collecting **per-item `OK` / `Error`** results.
4. **Returns** an array of results — one per input item.

So a **single bad task** in a batch of 50 doesn't abort the whole batch — its item gets an `Error`, the others continue. Alice sees exactly which ones went through and which didn't.

---

## Solving Alice's case, end to end

It's 6 AM. Alice has just finished a big assessment. She opens the **tasks** page, filters to **completed**, and selects **"Archive"** on task #42.

**Step 1 — she clicks Archive.**

`POST /api/tasks/42/archive`. Server validates, inserts a `task_archives` row with **`state = archive_queued`** — and **notifies** the background worker.

**Step 2 — the worker picks it up.**

The background **`runOneTaskArchiveJob`** polls every 2 seconds (or is nudged by `notifyTaskArchiveWorker`). It **claims** the queued row: `state = archiving`, `phase = starting`.

**Step 3 — the barrier installs.**

Inside `archiveTask`, `beginTaskDelete("42")` runs:

- **`deleting[42] = true`** — no new work can enter.
- **`paused[42] = true`** — workers are told to pause.
- **Cancel in-flight** — with cause `AbortTaskDeleted`.

**Step 4 — drain.**

`waitTaskQuiescent` loops until `chatBusy`, `inflightCount` are all zero. **Nobody is running** — it completes in microseconds (task was already paused when archived).

**Step 5 — file staging.**

`stageTaskArchiveFiles`:

- **Plans** — `<dataDir>/tasks/42/...`, `<dataDir>/transcripts/exp73-*.jsonl`.
- **Writes** `journal.json` (with `fsync`).
- **Moves** every file into `<archives/.staging/1/payload/files/...>`.

The **hot task directory** `<dataDir>/tasks/42/` now **doesn't exist**.

**Step 6 — database snapshot.**

`SnapshotTaskArchiveWithLLMRecords`:

- Opens a **REPEATABLE READ read-only transaction**.
- **Streams** `llm_records` to `database/llm_records.ndjson`.
- **Serializes** ~22 other tables to **JSON arrays**.
- **Collects** `hosts`, `exclusive_hosts`, `exclusive_asset_ids`, and **aggregate stats** (token counts, finding counts, etc.).
- **Returns** the `TaskArchiveSnapshot` — the manifest.

**Step 7 — traffic export.**

For task #42's hosts, `traffic.ExportHosts` dumps the SQLite exchanges for those hosts into `payload/traffic/`.

**Step 8 — evidence snapshots.**

`ArchiveEvidenceSnapshots` selects the evidence blobs referenced by finding bindings. `evidenceStore.CopySnapshots` copies the **blob files** into `payload/evidence/`.

**Step 9 — package the archive.**

`writeTaskArchivePackage`:

- **Writes `manifest.json`** at the payload root.
- **Creates `task-42-1.tar.zst.partial`**.
- **Walks** the payload, **tars** each file, **compresses** it.
- **Hashes** every compressed byte as it's written (the SHA-256).
- **Syncs** the file, **renames** `.partial` to `task-42-1.tar.zst`.

**Step 10 — stage traffic deletion.**

For the hosts that only task #42 used (`exclusive_hosts`), `StageDeleteHostsExactForArchive` **stages** their traffic deletion. On commit, those exchanges vanish from the hot traffic store — the archive is now the **only** copy.

**Step 11 — DB compaction (`CompleteTaskArchive`).**

Under a `FOR UPDATE` lock, the code:

- **Re-checks** the dependent condition.
- **Deletes** `intercept_pending`, `llm_records`, `llm_usage`, `skill_usage`, `tool_usage`, `side_question_sessions`, `findings`, `task_relations`, `task_asset_links`, `task_llm_profiles`, `task_scope`, `task_constraints`, `activity`, `exploration_nodes` for the task.
- **Removes** `task_id` from shared assets' `task_ids` arrays; **deletes** exclusive assets.
- **Empties** `explorations` row (`description=''`, `goal=''`, `status='open'`).
- **Marks** the **task row as a stub** — `name=''`, `paused=true`, `deleted_at=now()`, `archived_at=now()`.
- **Flips** the archive row to **`state = ready`, `phase = ready`, `progress = 100`** — with the checksum and size.

**Step 12 — commit or roll back.**

If **everything above committed**, `committed = true` — the `defer` won't abort the barrier. The task is now **cold**.

- `trafficStage.Commit()` — traffic deletions cleared.
- `fileStage.commit()` — staging directory removed.

If anything **failed earlier**, the `defer` **aborts** the barrier (restoring any pause the task had), and the transaction is **not committed** — so the task **stays hot** (hot DB, hot files — because file rollback would have happened too). **No data was lost.**

**Step 13 — cleanup.**

`StopTask` tears down any remaining runtime goroutines for the task. `s.m.forgetTask(taskID)` removes it from the in-memory task map.

**Step 14 — it's done.**

Six months later, Alice wants the task back. She clicks **"Restore"**:

- **`State = restore_queued` → `restoring`.**
- **Checksum verified** — the archive is byte-for-byte what was written.
- **Extract, verify manifest, restore traffic, restore evidence.**
- **Install files** — `<dataDir>/tasks/42/...` reappears.
- **Restore database** — every row comes back **with its original ID**.
- **Delete the archive row**, `os.Remove` the `.tar.zst` file (the box is empty now).

The task is **alive again** — the graph, the findings, the evidence, the LLM call history — **all exactly as it was**.

**Step 15 — one year later, she doesn't need it anymore.**

Alice clicks **"Delete"** on some old archives:

- **Dependency check** — no other archive references task #42.
- **Stage package delete** — rename to `.deleting-5`.
- **`DeleteTaskArchiveStub`** — one `FOR UPDATE` transaction deletes the archive row and the task stub.
- **Remove the staged file.**
- **Done.**

Task #42 is **gone** — no row, no package, no file, no trace.

---

## Under the hood

Let's trace **one archive operation** from click to cold.

```mermaid
sequenceDiagram
    participant A as Alice (UI)
    participant S as Server
    participant W as Archive Worker
    participant DB as DB
    participant FS as Filesystem

    A->>S: POST /api/tasks/42/archive
    S->>DB: INSERT task_archives (archive_queued)
    S-->>A: 202 Accepted
    S->>W: notify
    W->>DB: ClaimTaskArchiveJob
    DB-->>W: state=archiving
    W->>W: beginTaskDelete + wait quiescent
    W->>FS: stage files (journal)
    W->>DB: SnapshotTaskArchive (REPEATABLE READ)
    DB-->>W: manifest + streamed rows
    W->>FS: write task-42-1.tar.zst
    W->>DB: CompleteTaskArchive (compact)
    DB-->>W: state=ready
    W->>FS: commit (drop staging dir)
```

**Five participants.** The **barrier** phase is inside `W` (the archive worker goroutine) — it doesn't show as a separate participant, but the **effect** is that during `SnapshotTaskArchive` the **database is quiet** for this task.

### The states — one row, ten states

Every `task_archives` row moves through a **small state machine**:

```mermaid
stateDiagram-v2
    [*] --> archive_queued: user queues archive
    archive_queued --> archiving: worker claims
    archiving --> archive_failed: error
    archiving --> ready: success
    ready --> restore_queued: user queues restore
    ready --> delete_queued: user queues delete
    restore_queued --> restoring: worker claims
    restoring --> restore_failed: error
    delete_queued --> deleting: worker claims
    deleting --> delete_failed: error
    delete_failed --> delete_queued: user retries
```

The **failure states** (`archive_failed`, `restore_failed`, `delete_failed`) are **not terminal** — the **same `Queue*` endpoints accept them again**. So a failed archive is **retryable** — without re-uploading anything.

**`Ready`** is the only state where the task is **cold**. From there, either **restore** (bring back) or **delete** (throw away) is possible.

### Startup recovery — "what if the server crashed mid-archive?"

**`RecoverTaskArchiveJobs`** runs on startup:

```go
// db/task_archives.go — simplified
UPDATE task_archives SET
 state = CASE state
   WHEN 'archiving'  THEN 'archive_failed'
   WHEN 'restoring'  THEN 'restore_queued'
   WHEN 'deleting'   THEN 'delete_queued'
   ELSE state END,
 phase = 'interrupted',
 error = CASE WHEN state='archiving' THEN 'previous archive exited uncleanly' ELSE '' END
WHERE state IN ('archiving','restoring','deleting')
```

**Two different treatments:**

- **Interrupted archive** → **`archive_failed`** — needs **manual retry**. Reason: the archive job *might* have been the thing that crashed the server (resource limits, maybe). Auto-retrying could loop the crash.
- **Interrupted restore** → **`restore_queued`** — auto-retry. A restore crashing is **less dangerous** — it's reading, not resourcing; and the file install is journaled (can be rolled back on next attempt).
- **Interrupted delete** → **`delete_queued`** — auto-retry. Same reasoning — deletes are safer to replay (idempotent).

**Then the file-state recoveries** run *before* the worker starts:

- **`recoverTaskArchiveStages`** — from Concept 4. Handles interrupted file moves.
- **`recoverTaskArchiveRestoreStages`** — the restore counterpart.
- **`recoverTaskArchiveDeletePackages`** — handles interrupted `.deleting-*` renames.

**"If recovery failed, disable the worker."** — a **wise conservative rule**: if any of these couldn't resolve their state, the archive worker **does not start** — because guessing at the state could **corrupt** data. The user/operator remedies the issue and restarts.

### Code dive

Let me walk through a few **short excerpts** from the code.

**1. The barrier — the whole `beginTaskDelete` contract**

From the tests, `BeginDelete` and `beginTaskOperation` **interlock**:

```go
// server/engine.go — simplified
func (e *Engine) BeginDelete(taskID string) bool {
    e.deleteMu.Lock()
    if _, loaded := e.deleting.LoadOrStore(taskID, true); loaded { return false }
    e.paused.Store(taskID, true)
    e.deleteMu.Unlock()
    e.cancelExec(taskID, agent.AbortTaskDeleted)
    return true
}
```

**Three lines, three consequences:**

- **`LoadOrStore`** — atomic "install barrier if absent" — the second call sees it and returns false (no double-barrier).
- **`paused.Store`** — pause-first, delete-later.
- **`cancelExec`** — kill in-flight with the **named** cause.

**`beginTaskOperation`** is the *other half* — it checks the barrier under a **read lock**, then increments the inflight counter:

```go
// server/engine.go — simplified
func (e *Engine) beginTaskOperation(taskID string) bool {
    e.deleteMu.RLock()
    defer e.deleteMu.RUnlock()
    if e.IsDeleting(taskID) { return false }
    atomic.AddInt64(e.inflightCounter(taskID), 1)
    return true
}
```

**The read lock** prevents `BeginDelete` from sneaking in after the *check* but before the *increment*. So: **either you pass the check and get counted, or you're blocked.** Never a **gap** where the check passes but the delete has already begun.

**2. The journal — `stage.applyMoves`**

```go
// server/task_archive_package.go — simplified
for _, move := range s.journal.Moves {
    dest := filepath.Join(s.payload, move.Relative)
    if _, err := os.Lstat(dest); err == nil { continue }  // already moved — resume
    if _, err := os.Lstat(move.Source); err != nil {
        if os.IsNotExist(err) { continue }  // source vanished outside — skip
        return err
    }
    os.MkdirAll(filepath.Dir(dest), archiveDirMode)
    if err := os.Rename(move.Source, dest); err != nil { return err }
}
```

**Three safety nets:**

- **Already-moved check** — a crash partway through a run leaves the journal on disk. The restart **sees the destination exists** and **skips** — no double-move.
- **Gone source check** — if someone manually deleted a source file, **skip** it — don't fail the whole archive.
- **`os.Rename`** — atomic — either fully moved or fully not.

**3. The database compaction — `CompleteTaskArchive`'s delete list**

The list of tables to **empty**:

```go
// db/task_archives_restore.go — simplified
for _, stmt := range []struct { query string; args []any }{
    {`DELETE FROM task_relations WHERE task_id=$1 OR source_task_id=$1`, []any{taskID}},
    {`DELETE FROM task_asset_links WHERE task_id=$1`, []any{taskID}},
    {`DELETE FROM task_task_llm_profiles WHERE task_id=$1`, []any{taskID}},
    {`DELETE FROM task_scope WHERE task_id=$1`, []any{taskID}},
    {`DELETE FROM task_constraints WHERE exploration_id=$1`, []any{expID}},
    {`DELETE FROM activity WHERE exploration_id=$1`, []any{expID}},
    {`DELETE FROM exploration_nodes WHERE exploration_id=$1`, []any{expID}},
} {
    tx.Exec(stmt.query, stmt.args...)
}
```

**All inside one transaction.** The whole `CompleteTaskArchive` is **one transaction** — either every table is emptied and the archive row is marked **ready**, or **nothing happens**.

**And the exclusive-only rule for assets** — an asset shared with another live task **stays**; an exclusive asset (only this task would be lost without) **goes**:

```sql
-- Simplified: delete my assets ONLY if no live task still owns them
DELETE FROM assets asset
WHERE asset.id = ANY($2::bigint[]) AND asset.company_id IS NULL
  AND NOT EXISTS (SELECT 1 FROM tasks task
                  WHERE task.id <> $1 AND task.deleted_at IS NULL
                    AND task.id = ANY(asset.task_ids))
```

**Three conditions** — exclusive ID list, no company (company assets are **global records**), no other live task owns it. If **any** condition fails, the asset **stays**.

**4. The dependency check — before archiving**

```go
// db/task_archives.go — simplified
err = tx.QueryRow(`
SELECT child.id FROM task_relations relation
JOIN tasks child ON child.id = relation.task_id AND child.deleted_at IS NULL
LEFT JOIN task_archives pending ON pending.task_id = child.id
WHERE relation.source_task_id = $1
  AND (pending.id IS NULL OR pending.state NOT IN ('archive_queued','archiving'))
LIMIT 1`, taskID).Scan(&dependent)
if err == nil {
    return nil, fmt.Errorf("%w: task %d", ErrTaskArchiveDependent, dependent)
}
```

**The `LEFT JOIN` with `pending.state`** is the clever bit. If the dependent has a **`task_archives` row already queued for archive**, it **doesn't block** — because it's **going to be gone** soon (the FIFO worker will process it **first** — `topoTaskIDs` order).

**The exclusion**: `pending.state NOT IN ('archive_queued','archiving')`. A **`ready`** dependent **still blocks** — it's cold but recoverable — if *its* source (our task) is archived, the dependent archive can't be fully restored later (the source chain would be broken).

**5. The file install — restore's journaled move**

```go
// server/task_archive_package.go — simplified
for _, move := range sources {
    if _, err := os.Lstat(move.Destination); err == nil {
        return nil, fmt.Errorf("restore destination already exists: %s", move.Destination)
    }
    ...
}
```

**The "destination exists" check** is a **hard refusal**. If `<dataDir>/tasks/42/` already exists in the hot store, the restore **refuses** — because overwriting a **live** task directory with an archived one would be **data loss**. The user (or admin) must manually resolve the conflict.

---

### The state that makes it all work

| State | Where | What it tracks |
| --- | --- | --- |
| `task_archives` | DB | one row per archive — state, path, checksum, manifest info |
| `.state` | DB | one of the ten archive states |
| `.archive_path` | DB | absolute path to the `.tar.zst` file |
| `.sha256` | DB | the checksum (verified on restore/delete) |
| `.source_task_ids` | DB | what this archive inherits from (for dependency blocking) |
| `.data_counts`, `.aggregate_stats` | DB | compact summaries — keep the dashboard alive |
| `deleting[taskID]` | Memory | the delete barrier flag (per task) |
| `paused[taskID]` | Memory | the "don't run anything" flag (per task) |
| `<dataDir>/archives/tasks/` | FS | where packages live |
| `<dataDir>/archives/tasks/.staging/` | FS | where archiving stages (`journal.json` here) |
| `<dataDir>/archives/tasks/.restore/` | FS | where restoring extracts (`restore-journal.json` here) |
| `task_archives.state` transition | DB | the ten-state machine |

**Two big principles** sit on top of all this:

**1. The stub task row stays.** After archiving, the task ID is still in `tasks` — just stubbed. That's how a **restore** knows what ID to put back, and how a **delete** knows which task to finally erase. The stub carries the `archived_at` timestamp — so the "show archived" page can list it, and `task_archives.task_id` foreign-keys to it.

**2. The checksum is non-negotiable.** It's computed on **every** archive, **verified** on **every** restore, and stored in **one** place (`task_archives.sha256`). There's **no "skip verification" flag**. Because without it, a package could silently corrupt — and the restore would happily install garbage into your live database.

---

## Wrapping up

Let's recap what we've learned.

**Eligibility** — a task can be archived only when it's **paused or terminal**, has **no live dependent**, and **isn't already archived**.

**The delete barrier** — the safety net for the entire chapter. It **blocks new operations** (via `BeginDelete`), **cancels in-flight work** (with a **named cause**), and **drains** everyone out (chat turns + engine inflight + side questions) before touching any data. **`waitTaskQuiescent`** enforces the drain. If drain times out → archive **fails** with a clear message.

**The archive package** — a single `.tar.zst` file with:
- A **manifest** at the top (JSON — task ID, format version, tables, counts).
- A **streamed** `llm_records.ndjson` — big histories don't blow the JSONB 256 MB limit nor server memory.
- **Zstandard compression** — 3–5× smaller, fast to write.
- A **SHA-256 checksum** — the "seal". Verified **before** any restore.

**File staging** — moving files out of the hot tree uses a **journal**:
- **Plan** → **write journal (fsync)** → **apply moves** → **package** → **commit**.
- **`applyMoves`** is resumable (skips already-moved files).
- **`rollback`** walks the journal **backwards** — restoring the pre-archive state exactly.
- **Startup recovery** (`recoverTaskArchiveStages`, `recoverTaskArchiveRestoreStages`, `recoverTaskArchiveDeletePackages`) handles crash cases.

**The database snapshot** — a **`REPEATABLE READ` `ReadOnly`** transaction captures **every** task-owned table in **one frozen view**. The task is drained first, so the snapshot sees the final state. `llm_records` streams to ndjson; the rest is serialized as JSON arrays.

**Restoration** — the **reverse** of archiving:
- **Verify** checksum + manifest, **reject** on mismatch.
- **Re-extract**, verify format version.
- **Restore traffic** (hash-verified per blob) + **evidence** (blob copy).
- **Install files** — **refuse** if destination exists.
- **Restore DB** — transaction, FK order.
- **Re-map asset IDs** — reuse by natural ID, or allocate fresh and rewrite references.
- **Degraded non-fatal warnings** — deleted categories, LLM profiles, sources become warnings, not failures.
- **Delete the package + archive row.** Task is hot again.

**Permanent deletion** — short but two safety rules:
- **Dependency check** — no other live archive references me as source.
- **Two-phase file delete** — rename to `.deleting-<id>` first, so a failed DB commit can **rename back**.

**Batch ordering** — `topoTaskIDs` sorts:
- **Archive/delete**: **dependent before source**.
- **Restore**: **source before dependent**.
- **Same algorithm, direction flag.**

**The states** — a ten-state machine (`archive_queued` → `archiving` → `ready` → `restore_queued` / `delete_queued` → ...). **Failure states are retryable** — the same `Queue*` endpoints accept them again. **Startup recovery** picks up where it left off — interrupted **restore/delete auto-retry**; interrupted **archive needs manual retry** (crash-loop risk).

Every piece has a **job**:

- **The eligibility checks** — only pack boxes you're allowed to.
- **The delete barrier** — nobody writes while we pack.
- **The journal** — the plan that survives a power outage.
- **The transaction** — one frozen view of the data.
- **The checksum** — the seal that proves the box wasn't tampered with.
- **The state machine** — every intermediate step is **recorded**, **retryable**, **recoverable**.

Together they turn *"a finished task"* into *"a sealed, verified box in the storeroom"* — that can be **brought back whole**, or **thrown away cleanly** — without ever colliding with a live worker, without ever half-archiving a task, and without ever **losing a byte**.

In the next chapter, we'll look at the **last big piece** of ARTEX's agent machinery — how **custom agents, prompts, and triggers** let Alice shape *new* agents (and their behavior) without editing a single line of Go. That's covered in [Chapter 15: Custom Agents, Prompts, and Triggers](15_custom_agents_prompts_and_triggers.md).

➡️ **[Chapter 15: Custom Agents, Prompts, and Triggers](15_custom_agents_prompts_and_triggers.md)**

