# Chapter 4: Record Ingestion and Redaction

In [Chapter 3: Daemon, IPC Server and Services](03_daemon_ipc_server_and_services.md), we followed a key press through the daemon and saw how `Services` turns wire requests into domain calls. But we skipped one very important question: *where do the records that the operator reviews actually come from?*

This chapter answers that. We'll import a JSON Lines file, walk through every check the system does, watch the redactor mask secrets, and see how duplicates are filed only once. It's the first place in ARUSTEX where untrusted text enters the system — so it's the first place where safety *really* begins.

## The problem we're solving

Imagine the operator has a file called `support-tickets.jsonl`. Each line is a JSON object describing one record. Some ticket bodies contain email addresses, a password someone pasted by mistake, or a long account number. And one of the titles starts with an escape sequence — it was designed to wreck a terminal.

The operator wants to:

1. **Import the file** into a dataset called `support-tickets`.
2. **Filter out garbage** — lines that are too big, malformed, or have a content type the system doesn't understand.
3. **Scrub the sensitive bits** *before* anything gets stored or sent to a model.
4. **Not file duplicates twice** — importing the same file twice shouldn't create two copies.
5. **Recognize unchanged records** so a re-import doesn't look like a flood of "updates".
6. **Record where each record came from** — `support-tickets.jsonl`, line 17 — so the operator can trace a finding back to its source.

This chapter shows you how ARUSTEX does all six, and how they fit together.

## The mailroom analogy

Think of the ingestion pipeline as a **mailroom**:

- **Parcels arrive** one at a time, from a single file. Each is one line of JSONL.
- **A weighing scale** checks each parcel against the **size limits** — too heavy, too wide, wrong label (content type) → **sent back with a note** ("line 17: unsupported content type").
- **A labelling desk** stamps each parcel with the **dataset** it belongs to and its **line number**.
- **A censor** blacks out suspicious markings: emails, secrets, long numbers — anything that looks like it shouldn't be lying around.
- **A filing clerk** checks: *have we seen this exact parcel before?*
  - Never seen → file it. **(inserted)**
  - Seen exactly the same → shrug and skip. **(duplicate)**
  - Seen, but the contents changed → file the new version. **(updated)**
- **A clerk with a good memory for fingerprints** stamps each parcel with its **content hash** — a fingerprint so we can tell "same content" from "different content" later.
- **The remaining text is passed on as *data only***. Nobody treats it as an instruction. Ever.

That's the whole chapter in one image. Now we'll unpack each part.

## The key concepts, one by one

We'll go through each before looking at the code.

### 1. Datasets: containers for records

A **`Dataset`** is a named bucket of records. It has a name, a description, a source label ("fixture", "support-import"), a retention hint, and a record count. Records always belong to exactly one dataset.

A dataset is like a **filing cabinet drawer**. Records live in drawers, tasks point at drawers, and a drawer can be deleted only when no task still references it.

```rust
pub struct Dataset {
    pub id: DatasetId,
    pub name: String,
    pub source: String,
    pub record_count: u64,
    // ... a description, retention_days, and created_at
}
```

The `DatasetId` is a **typed ID** from [Chapter 1](01_domain_model_and_provenance.md) — it can't be confused with a `TaskId` or a `FindingId`.

### 2. `RecordInput`: the wire format

Each line of a JSONL file parses into a `RecordInput`. This struct has `#[serde(deny_unknown_fields)]`, so if someone slips an extra field in ("admin": true), parsing fails — same strictness you saw in the IPC protocol in [Chapter 3](03_daemon_ipc_server_and_services.md).

```rust
pub struct RecordInput {
    pub external_id: String,
    pub title: String,
    pub content_type: String,   // defaults to "text/plain"
    pub body: String,
    pub fields: serde_json::Value, // defaults to {}
}
```

The fields that don't have `#[serde(default)]` are required. Those that do get sensible defaults: `"text/plain"` and an empty JSON object.

An example line of JSONL might look like this:

```json
{"external_id":"tk-42","title":"Refund ticket","body":"contact jane@example.org password=hunter2","fields":{"region":"EU"}}
```

The `external_id` is the *source system's* ID. The operator knows this record as `tk-42`; that's how we'll deduplicate.

### 3. `IngestLimits`: the size rules

Before anything is accepted, it's checked against a small set of **limits**. These exist to stop a malformed file — or a malicious one — from consuming unbounded memory or storage.

```rust
pub struct IngestLimits {
    pub max_line_bytes: usize,   // 1 MiB
    pub max_body_bytes: usize,   // 512 KiB
    pub max_fields_bytes: usize, // 128 KiB
    pub max_records: u64,        // 1,000,000
}
```

The defaults are generous but finite. There's a limit for a whole line, a limit for the body inside it, a limit for the fields block, and a limit for a whole import. Each is measured in bytes (or records), and each produces a clear error when exceeded — `LimitExceeded` for sizes, `Invalid` for shapes like "external_id was empty."

### 4. Validation: rules at the door

`RecordInput::validate` is the door check. Along with the size limits, it enforces:

- **External ID:** non-empty, at most 256 bytes.
- **Content type:** one of `"text/plain"`, `"text/markdown"`, `"application/json"`, `"text/csv"`. Anything else is refused.
- **Fields:** must be a JSON *object*, not a string or array.

Here's the shape of two checks from `validate`:

```rust
if !matches!(self.content_type.as_str(),
    "text/plain" | "text/markdown" | "application/json" | "text/csv") {
    return Err(CoreError::invalid("unsupported content type"));
}
if self.body.len() > limits.max_body_bytes {
    return Err(CoreError::LimitExceeded("record body too long".into()));
}
```

The `?` operator bubbles errors up with the **line number** attached, so the operator sees *"line 17: unsupported content type"* — not just "invalid input". That's a huge quality-of-life feature when you're importing a big file.

### 5. Content hash: the fingerprint

Every record has a **`ContentHash`** — a lowercase SHA-256 hex string computed over a **canonical JSON view** of the identifying fields:

```rust
let canonical = serde_json::json!({
    "external_id": self.external_id,
    "title": self.title,
    "content_type": self.content_type,
    "body": self.body,
    "fields": self.fields,
});
ContentHash::of(canonical.to_string().as_bytes())
```

Same content → same hash. Different content → different hash. That's the "good memory for fingerprints" from our mailroom analogy. It's how the store tells **duplicate** from **updated**.

### 6. Provenance: the "where did this come from?" stamp

Every stored record is stamped with its origin — `Origin::Supplied`, meaning it was imported from outside. Alongside that it records the **source** (e.g., "fixture") and the **locator** (e.g., "line 17"). That's the same provenance stamp you learned about in [Chapter 1](01_domain_model_and_provenance.md). It means the operator can look at a finding and ask: *which file? which line?* — and get an answer.

For imported records, the provenance is constructed automatically by the store, not by the caller. The caller just says "here's the source" and "here's the line number" via `IngestOptions` and each line's index.

### 7. Redaction: the censor

Before storage or model use, the record's `title` and `body` are passed through `redact`. This function is deterministic and conservative — it doesn't try to be clever, just to catch the obvious shapes:

- **Secrets** (`password=`, `token:`, `api_key=`, etc.) → the value becomes `[REDACTED]`.
- **Emails** (`name@domain.tld`) → `[EMAIL]`.
- **Long digit runs** (12+ digits, possibly with separators) → `[NUMBER]`.

Examples:

```rust
let (safe, changed) = redact(
    "contact a.b@example.org password=hunter2 acct 1234-5678-9012-3456"
);
assert!(changed);
// safe == "contact [EMAIL] password=[REDACTED] acct [NUMBER]"
```

The returned `changed` flag is important: it's how we know whether to record the record as `redacted = true` in the database.

Redaction is **shape-based**, not semantic. It looks for text patterns, not for meaning. This is a deliberate trade-off: it's fast, deterministic, and impossible to game with clever prose. It's a **first line of defence**, not the only one.

### 8. Untrusted data: records are *never* instructions

This is the most important rule in the whole chapter, and it's worth restating:

> **Record bodies are data. They are never interpreted as instructions.**

Enforcement happens in several layers:

- **The parser** uses `#[serde(deny_unknown_fields)]` — no chance of feeding an "instruction" field into the system.
- **The renderer** (from [Chapter 2](02_tui_state_machine_and_sanitized_rendering.md)) replaces control characters and bidi overrides with `U+FFFD` before anything reaches the screen.
- **The model-facing code** never pastes a record body into a prompt in a way that could look like an instruction to the model. Records are quoted as data, never fed to a model as directives.

Think of it like a form letter: when you reply to a customer, you quote what they said in a *quote block*, clearly marked as *their* words. You don't rewrite it as *your* words. ARUSTEX treats every record the same way.

### 9. Deduplication: filing each parcel once

The store deduplicates on **(dataset, external_id)**. Importing the same file twice will:

- **Insert** new records once,
- **Skip unchanged records** the second time (their content hash matches → counted as `duplicates`),
- **Update** records whose contents *did* change (their hash differs → counted as `updated`).

Here's the decision tree:

```mermaid
flowchart TD
    A[New line] --> B{Validate}
    B -->|bad| X[Reject with line number]
    B -->|ok| C[Redact title & body]
    C --> D[Compute content hash]
    D --> E{Exists 'dataset+external_id'?}
    E -->|no| F[INSERT → inserted++]
    E -->|yes, same hash| G[Skip → duplicates++]
    E -->|yes, new hash| H[UPDATE → updated++]
```

This means **re-running the import is safe**. That's a hugely useful property: if a file import fails halfway through, just run it again. No duplicates, no data loss.

## How to use it: the JSONL import flow

At the command line, importing a file is one command:

```sh
arustex import records --file support-tickets.jsonl --new-dataset support-tickets
```

`--new-dataset` creates the dataset and imports into it. You can also import into an existing dataset by name. Behind the scenes this calls `import_jsonl_file`, which:

1. Checks that the path is a **regular file** (not a symlink, not a directory).
2. Opens the file and wraps it in a `BufReader` — reading line by line, never loading the whole file at once.
3. Batches up to 500 lines at a time and calls `Store::ingest_records` on each batch, **inside a transaction**.
4. Merges the per-batch reports into a single `IngestReport`.

At the end, the operator sees a summary:

```
inserted 2, updated 0, duplicates 0, redacted 1
```

Two records were new, none were updated, none were duplicates, and one of them had at least one secret masked.

## Under the hood: the whole import, start to finish

Let's trace a small file through the pipeline. Say we have three lines: a clean record, a record with a secret, and a record with an invalid content type.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Imp as Import
    participant Card as Redactor
    participant Store as Store
    participant DB as PostgreSQL

    Op->>Imp: import records --file tickets.jsonl
    Imp->>Imp: read line 1 → validate
    Imp->>Card: redact(title, body)
    Card-->>Imp: unchanged
    Imp->>Imp: read line 2 → validate
    Imp->>Card: redact(title, body)
    Card-->>Imp: [EMAIL], [REDACTED] → changed
    Imp->>Store: ingest_records(batch of 2)
    Store->>DB: upsert keyed by (dataset, external_id)
    DB-->>Store: inserted 2, duplicates 0, redacted 1
    Store-->>Imp: IngestReport
    Imp->>Imp: read line 3 → validate → LimitExceeded/Invalid
    Imp-->>Op: error with line 3 (previous batches stay committed)
```

Step by step:

1. **Read line 1.** Parse into `RecordInput`, run `validate`. It's clean.
2. **Redact.** `redact(title)` and `redact(body)` both return `unchanged`, so `was_redacted` stays false.
3. **Read line 2.** Same. Its body has `jane@example.org token=abc123secret`.
4. **Redact.** Both become `[EMAIL]` and `[REDACTED]`. `was_redacted = true`. The report's `redacted` counter is bumped.
5. **Read line 3.** Its content type is `"text/html"`. `validate` returns `Invalid`.
6. **Abort.** The import fails with `line 3: unsupported content type`. **Batches 1 and 2 have already been committed** — because redaction and validation happen before the store call, and the store commits per batch. Re-running the import after fixing line 3 is safe: batches 1 and 2 become `duplicates`.
7. **Report.** For lines 1 and 2, `inserted 2, duplicates 0, redacted 1` is the final summary.

Two things to notice:

- **Errors are line-specific.** The operator can jump straight to line 3 and fix it.
- **Re-import is idempotent.** The redaction has already happened, so re-running doesn't double-redact anything.

## Under the hood: the code

Now let's peek into the three files that make this work.

### `crates/arustex-core/src/domain/record.rs` — the domain

This file defines `Dataset`, `ImportedRecord`, `RecordInput`, `IngestLimits`, and `redact`. It has no database code, no file I/O — it's pure business rules. That's the point: it can be **unit tested in isolation**.

`RecordInput::validate` is a straight run of checks:

```rust
if self.external_id.trim().is_empty() || self.external_id.len() > 256 {
    return Err(CoreError::invalid("external_id must be 1..=256 bytes"));
}
if self.title.len() > 1024 {
    return Err(CoreError::LimitExceeded("record title too long".into()));
}
// ... plus size and content-type checks
```

Each check returns either `Invalid` ("the shape is wrong") or `LimitExceeded` ("the size is wrong"). That distinction is preserved all the way through IPC so the operator sees exactly *why* a line was rejected. It's the same `ErrorCode` family we met in [Chapter 1](01_domain_model_and_provenance.md).

`redact` works on **tokens**, not whole sentences. The function splits the input on whitespace, then **rewrites each token independently**. That makes it fast (linear in the input length) and hard to fool — a regex-based approach would work too, but this one has predictable performance.

The redactor handles three shapes, in order:

1. **key=value splats**: if the left side matches a known secret key (`password`, `token`, `api_key`, `authorization`, `bearer`, etc.), the value becomes `[REDACTED]`.
2. **emails**: a token with an `@`, a non-empty local part, and a domain containing a dot becomes `[EMAIL]`.
3. **long numbers**: a token containing 12+ digits (and otherwise only digits, dashes and spaces) becomes `[NUMBER]`.

For a beginner, the important detail is: **`redact` returns two things** — the cleaned text *and* a boolean `changed`.

```rust
let (safe, changed) = redact(title);
if changed { /* mark the record as redacted */ }
```

That boolean is what fills the `redacted` column in the database and bumps the `redacted` counter in the report. Without it, the operator would have no way to know *whether* a record's body was touched by the redactor.

### `crates/arustex-app/src/ingest.rs` — the file reader

This file is the bridge between a file on disk and the store's transactional ingest. Its two public functions are `import_jsonl_file` (does file metadata checks, then opens the file) and `import_jsonl` (does the actual line-by-line reading, works on any `AsyncRead`).

The line reader is carefully bounded:

```rust
let n = (&mut reader)
    .take(limits.max_line_bytes as u64 + 1)
    .read_until(b'\n', &mut buf)
    .await?;
```

The `.take(max_line_bytes + 1)` means we'll read **at most one byte more than allowed**. If the read returns *more* than `max_line_bytes` bytes and the last byte isn't a newline, that line is definitely oversized — we reject it with `line N exceeds M bytes`. We never accidentally load a gigantic line into memory.

After each line, three things happen in order:

```rust
let text = std::str::from_utf8(&buf)?;
let input: RecordInput = serde_json::from_str(text)?;
input.validate(&limits)?;
```

Read **UTF-8**, then **parse as JSON**, then **validate**. Each error is wrapped with the line number so the operator can find it. A blank line is skipped (helpful when files end with an empty trailing line).

Then the batch accrues:

```rust
batch.push((line_no, input));
if batch.len() >= BATCH {
    report.merge(store.ingest_records(dataset, std::mem::take(&mut batch), options).await?);
}
```

`BATCH` is 500. Why batch at all? Two reasons: **one transaction per batch** is much faster than one per line, and **each batch is atomic** — either all 500 lines land or none do. If a later line fails, all earlier batches are still committed. That's the same "mailroom parcels already filed" idea — you don't lose the morning's work if one parcel turns out to be damaged.

The `records` counter tracks how many records have been read and enforces `max_records`. Once that's hit, the import stops with `LimitExceeded`.

### `crates/arustex-store/src/repository/records.rs` — the store

This file is where the domain rules meet PostgreSQL. `Store::ingest_records` is the heart of it.

Two things happen before any SQL runs:

```rust
let retention_days = self.get_dataset(dataset).await?.retention_days;
let mut tx = self.begin().await?;
```

We look up the dataset to learn its retention policy (used to fill `retention_until` in the `INSERT`), and we open a **transaction**, because all records in one batch should go in together.

Then comes the clever bit — a single SQL statement per line that does **validate → redact → hash → upsert** in one round trip:

```sql
INSERT INTO records (...) VALUES (...)
ON CONFLICT (dataset_id, external_id) DO UPDATE
    SET title = EXCLUDED.title, content_type = EXCLUDED.content_type,
        body = EXCLUDED.body, fields = EXCLUDED.fields,
        content_hash = EXCLUDED.content_hash, redacted = EXCLUDED.redacted,
        source = EXCLUDED.source, locator = EXCLUDED.locator,
        imported_at = now()
    WHERE records.content_hash <> EXCLUDED.content_hash
RETURNING (xmax = 0) AS inserted
```

Let's walk through it:

- **`INSERT`** tries to add the row. If `(dataset_id, external_id)` doesn't exist, it succeeds — a fresh **insert**. `(xmax = 0)` on the returned row is `true`, signalling "this was a real insert".
- **`ON CONFLICT`** fires when the same external_id is already there. The `DO UPDATE` branch **only runs** if the content hash changed (`WHERE records.content_hash <> EXCLUDED.content_hash`). Same hash → **no row is returned** → counted as a **duplicate**.
- **`RETURNING (xmax = 0)`** is a PostgreSQL trick: it tells us whether the row was inserted (xmax = 0) or updated (xmax ≠ 0). This is how we know whether to bump `inserted` or `updated`.

The `redacted` flag rides along: if either title or body changed, `was_redacted` is true, and the `redacted` column is set to `true` in the stored row. That's the record's **permanent badge** — anything that later displays this record can see at a glance that some of its text was masked.

At the end of the batch, an event is recorded:

```rust
DomainEvent::RecordsImported {
    dataset_id: dataset,
    inserted: report.inserted + report.updated,
    duplicates: report.duplicates,
}
```

That event is broadcast to subscribers — the TUI marks the Records view **dirty** (Chapter 2), the scheduler sees at least one "records imported" trigger (Chapter 11 in your reading list), and any listener knows a batch landed. One small event keeps every other subsystem in sync.

When `ingest_records` returns, the caller gets a report:

```rust
pub struct IngestReport {
    pub inserted: u64,   // new records
    pub updated: u64,    // existing records whose hash changed
    pub duplicates: u64, // existing records unchanged
    pub redacted: u64,   // records with at least one masked field
}
```

That struct is what fills the "inserted 2, duplicates 0, redacted 1" summary the operator sees.

### Bonus: the legacy import path

The README mentions `arustex import legacy [--dry-run]`. That's a separate path for importing from an old SQL database — it's **allowlist-based** (only the tables and columns the code explicitly names are read; anything not on the list is excluded), and it goes through the same redaction, hash, and provenance machinery.

You can see it exercised in the `legacy_import_is_allowlisted` test in `crates/arustex-store/tests/store_pg.rs`. The test spins up a small synthetic legacy schema, imports it, and then takes a **backup dump of the whole database** and asserts that **no sensitive marker string appears anywhere in it**. That test is a beautiful example of a "we promise this never happens" assertion — if a future change accidentally lets a secret through, the test fails.

## Putting it together: the refund-totals use case

Remember the running example from Chapter 1? "Check refund totals." Let's finish the record side of it.

1. **The operator prepares `refunds.jsonl`.** Each line is a `RecordInput`: external ID, title, content type, body, fields. Some bodies contain customer emails and a password.
2. **The operator runs** `arustex import records --file refunds.jsonl --new-dataset refunds`.
3. **Line-by-line read.** The parser reads one line, parses it as JSON, and validates it against `IngestLimits`. A line with `content_type: "text/html"` fails with `line N: unsupported content type`; the operator fixes it and re-runs.
4. **Redaction.** Every title and body is scanned. `jane@example.org` becomes `[EMAIL]`, `password=hunter2` becomes `password=[REDACTED]`. The `redacted` flag on each affected record is set to `true`.
5. **Hash and upsert.** Each record gets a `ContentHash` over its (possibly redacted) fields. New records are inserted; identical ones are skipped as duplicates; changed ones are updated.
6. **The batch commits.** A `RecordsImported` event is broadcast. The TUI's Records view will be refreshed the next time it's shown.
7. **The operator confirms.** `list_records` shows the records; the ones that were redacted carry `redacted: true`. The **TUI already sanitizes them again** on display (Chapter 2) — so even a hostile title from the file turns into `U+FFFD`, not an escape sequence.
8. **Later, a model session** (Chapter 12 in your reading list) will run on these records. It only ever sees the stored, already-redacted bodies, and only ever treats them as data.

Every step is guarded: validated at the door, redacted before storage, hashed for deduplication, stamped with provenance, and only ever *read back as data*.

## Summary

In this chapter you learned that **record ingestion is a small mailroom with a big safety promise**:

- **Datasets** are named buckets that hold records. They have a source label, a retention policy, and a record count.
- **`RecordInput`** is the wire format — one JSON object per line, with `#[serde(deny_unknown_fields)]` for strictness.
- **`IngestLimits`** caps line size, body size, fields size, and total record count. Oversized input returns `LimitExceeded`; wrong-shaped input returns `Invalid`.
- **`validate`** enforces the shape: non-empty external_id, allowed content types, object-typed fields.
- **`ContentHash`** is a canonical SHA-256 over the identifying fields. Same content → same hash → counted as a duplicate.
- **`redact`** masks secrets (`password=`, `token:`, etc.), emails, and long numeric IDs. It returns `(String, bool)` — the cleaned text and whether anything changed.
- **Deduplication** happens on `(dataset, external_id)`. Re-imports are idempotent; unchanged records are skipped, changed records are updated.
- **Provenance** — `origin = supplied`, plus `source` and `locator` — is stamped on every record at ingest time.
- **Records are untrusted data, never instructions.** The parse layer, the render layer, and the model-facing layer all treat bodies as quoted text.
- **Batches commit per 500 lines**, so a bad line at the end of a big file doesn't throw away the morning's work — and re-running the import just picks up where it left off.
- **Errors carry line numbers**, so the operator can jump straight to the problem.

You've now seen the first half of the safety story: how *untrusted text gets in and gets scrubbed*. In the next chapter, we'll see the second half. When a model reviews those records and produces a finding, ARUSTEX needs to keep track of *what the model said*, *who has approved it*, and *what the operator has confirmed* — and make sure a model's suggestion never slips into the "confirmed" column without a human's say-so.

[Chapter 5: Findings, Approvals and Operator Review](05_findings_approvals_and_operator_review.md)

