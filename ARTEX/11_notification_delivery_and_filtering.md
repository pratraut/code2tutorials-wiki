# Chapter 11: Notification Delivery and Filtering

In [Chapter 10: Finding Workflow, Reporting, and Retesting](10_finding_workflow_reporting_and_retesting.md), we learned how a vulnerability becomes a **case file** — how the reporter writes the report, how the retester takes a fresh look, and how a completed "fixed" retest automatically flips the finding's status.

But there's a quiet gap in that story. When finding #12 becomes **`confirmed`** at 3:00 AM, or when Bob's retest two months later sets it to **`fixed`** — **who actually hears about it?**

If the answer is *"whoever happens to refresh the dashboard"*, then a critical bug can sit unnoticed for hours. And a *fixed* verdict nobody reads is not really a verdict at all.

This chapter closes that gap.

---

## The problem: the bug nobody heard about

Alice's Worker finds a **critical SQL injection** at 3 AM. It files the finding, writes the report, marks the finding **`confirmed`** — the whole machinery from Chapter 10 works perfectly.

But it's 3 AM. Alice is asleep.

At 8 AM, she finally opens ARTEX. She sees a **`confirmed` critical finding** sitting there. Fine, she reads it now — but she lost **five hours** of response time. If this had been a live breach instead of an assessment, that's a disaster.

And a subtler worry: **the retester's `fixed` verdict** from two months later. Alice filed that report. If the retester silently sets the status to `fixed` and nobody's looking, the client still thinks the bug is open — and Alice looks like she forgot to follow up.

What ARTEX needs is a **mailroom**:

> 📬 When the finding desk drops a *sealed notice* into the tray, a **mail clerk** picks it up, decides **which recipients should get it**, **how often**, and — if the postal service hiccups — **when to try again**.

That mailroom is what this chapter is about.

---

## The central use case

Let's pin down **exactly** what Alice wants. She has two DingTalk groups:

- 🚨 **"On-call" group** — wants **every critical or high** finding, the moment it lands.
- 📋 **"Weekly review" group** — wants a **summary email** of everything, **once every 30 minutes**.

She also wants to know one more thing:

> *"If the DingTalk bot fails — bad token, no internet — don't lose the message. **Try again.**"*

Here's the checklist every concept in this chapter is working toward:

1. ✅ The moment a finding is created, a **notice** is written — **in the same database transaction**, so it *cannot* be lost.
2. ✅ A **background notifier** wakes up every few seconds and **fans** the notice out to every enabled channel.
3. ✅ Each channel **filters**: the on-call group only gets `critical`/`high`, the weekly group ignores status changes.
4. ✅ The on-call group gets **one message per finding, right away** (realtime); the weekly group **batches** (digest).
5. ✅ If DingTalk fails, the message is **retried** with backoff — **3 chances** before giving up.
6. ✅ **No two workers** can send the same message twice.
7. ✅ The bot's **secret token** never leaks back to the browser — even in an error message.

Let's build it up one concept at a time.

---

## Concept 1: The sealed notice — "write the event, in the same transaction"

Here's the **deepest design decision** in the entire chapter — and it's the quiet foundation of everything else.

Consider the naive alternative:

> *"When a finding is saved, call DingTalk directly from the same function."*

This looks simple. It has **two catastrophic flaws**:

- **Slow.** The finding write now blocks on an HTTP call to DingTalk. If DingTalk is slow, the whole finding table gets a lock held for seconds — everything else in ARTEX waits.
- **Lossy.** If the DingTalk call fails (or the process crashes between the finding save and the HTTP call), **the finding is saved but the notification is gone forever**. No record that it should have been sent.

ARTEX solves both by **splitting the write into two phases**:

```mermaid
flowchart LR
    A["💾 Finding desk"] -- "same tx" --> B["📬 Event row<br/>notification_events"]
    B -. "background, every 3s" .-> C["🏣 Notifier"]
    C --> D["📤 DingTalk / Email / ..."]
```

**Phase A — the notice.** When a finding is created or its status changes, the code inserts **one cheap row** into `notification_events`:

```sql
INSERT INTO notification_events (kind, finding_id, snapshot)
VALUES ($1, $2, $3);
```

This insert is **cheap** (no network, no filters, no channel logic). And critically — it happens **inside the same transaction as the finding**:

```go
// Simplified — inside the same transaction that creates the finding.
tx.Exec(`INSERT INTO findings ...`)
notify.RecordNotificationEventTx(ctx, tx, EventFindingCreated, id, snapshot)
return tx.Commit() // both rows land together, or neither
```

The **snapshot** column is just a small JSON copy of the finding's key facts — name, severity, summary, asset IDs. The mailroom needs *something* to put in the notice without re-reading the finding every few seconds.

> 🧠 **Why "the same transaction"?** Because the two things must be **atomic**. Either the finding *and* its "notify me" flag both land, or neither does. If the finding saved but the event didn't, the message is **lost forever**. If the event saved but the finding didn't — nobody would know what it's about. Same transaction = same fate.

> 💡 **A safety valve — the savepoint.** What if the notification table is somehow broken (e.g. missing migration)? Should a **critical** finding fail to save because a *notification* table is unhappy? **No.** So `RecordNotificationEventTx` wraps the insert in a `SAVEPOINT`: if the notify insert fails, only that *one statement* is rolled back — the finding still saves. The trade-off is explicit: *"lose this one notification rather than lose the finding."*

---

## Concept 2: The mailroom — the background notifier

Now the second phase. Somebody has to pick up notices from the tray and deliver them. That's **`Notifier`** — a single background goroutine that runs every **3 seconds**:

```go
// Simplified — the engine's entire tick.
for t := range ticker.C {
    n.pg.FanOutPendingEvents(ctx, 200) // phase B1: fan out
    channels := n.pg.ListNotificationChannels(ctx)
    for _, ch := range channels {
        n.sendDue(ctx, ch)              // phase B2: deliver
    }
}
```

Two things on each tick, and both are **best effort**:

1. **Fan out** — take the newest up-to-200 `notification_events` rows and, for each enabled channel whose filter matches, create a `notification_deliveries` row. **One event becomes N delivery rows** — one per matching channel.
2. **Deliver** — for each enabled channel, claim up to a few `pending` deliveries and actually send them.

If either step errors, the tick logs it and moves on. **The mailman doesn't' refuse to deliver tomorrow's mail because today's bag was wet.**

### Phase B1: Fanning out

Let me show you how a **single event** becomes **many deliveries**:

```go
// Simplified: fan a batch of events out to all matching channels.
for _, ev := range newEvents {
    for _, ch := range enabledChannels {
        if !notify.Match(notify.ParseFilter(ch.Filter), ev.Snapshot) {
            continue // filter said no
        }
        insertDelivery(ev.ID, ch.ID) // one row per (event, channel)
    }
}
```

The interesting part is the **filter match** — that's [Concept 4](#concept-4-filtering--who-should-receive). For now, notice two facts:

- **The event is marked `fanned_out` even if no channel matched.** Otherwise it would sit in the tray forever, re-scanned every 3 seconds.
- **The whole fan-out is one transaction** with `FOR UPDATE SKIP LOCKED` on the event rows — so multiple ARTEX processes (if you run more than one) don't fan out the same event twice.

### Phase B2: Delivering

Now the deliveries. For each channel, we **claim** some rows and send them:

```mermaid
sequenceDiagram
    participant N as Notifier
    participant DB as DB
    participant CH as Channel

    N->>DB: claim up to 5 pending deliveries
    DB-->>N: rows (marked 'sending', lease 3min)
    N->>CH: send message
    CH-->>N: delivered N, error
    N->>DB: mark sent (or reschedule on failure)
```

The "**claim**" step does something subtle: it flips the delivery's state to `sending` and sets a **lease** — a "this row belongs to me for the next 3 minutes" marker. That's how we guarantee **no two processes send the same message twice**. (More on this in [Concept 6](#concept-6-retry-with-a-lease--when-the-mail-gets-lost).)

---

## Concept 3: Channels — "who solves the delivery"

ARTEX speaks to **six** kinds of message recipient — each in its own channel implementation:

| Kind | Where it sends |
| --- | --- |
| `dingtalk` | A DingTalk custom robot |
| `feishu` | A Feishu (Lark) custom robot |
| `wecom` | A WeCom (企业微信) group robot |
| `webhook` | A generic HTTP endpoint (custom headers, custom JSON) |
| `telegram` | A Telegram bot |
| `email` | An SMTP mail server |

All six are **just implementations of the same small interface**:

```go
type Channel interface {
    Kind() string                              // "dingtalk"
    Validate(cfg map[string]any) error         // is the config ok?
    Send(ctx context.Context, cfg, m) (int, error) // the actual delivery
    DefaultRatePerMin() int                    // the default rate limit
}
```

Each channel is **stateless** — the credentials live in `cfg`, not in the implementation. That means a single `dingtalk` implementation can serve **five different DingTalk bots at once** — each with its own `config` JSON, its own webhook URL.

> 🧠 **Analogy**: think of each channel as a \(different\) **post office**. The `dingtalk` post office knows how to fold a letter into a DingTalk card. The `email` post office knows how to stuff it into an SMTP envelope. But the *"here's a letter, deliver it"* handshake is the same for both.

### The channel config is just a JSON blob

Each channel is configured by a plain `config` map. The schema is **per-kind**, and the channel itself validates it:

```json
// DingTalk config — just two fields
{
  "webhook": "https://oapi.dingtalk.com/robot/send?access_token=abc123",
  "secret": "SECdef456"
}
```

`Validate` returns a helpful error if a field is missing — *"缺少 webhook 地址"* — because that error message goes **straight to the browser**, and the operator's next step is fixing that field.

---

## Concept 4: Filtering — "who *should* receive"

Not every channel wants every event. The on-call DingTalk group doesn't care about **status changes** — it only wants **new critical findings**. That's what the `filter` field on each channel is for:

```go
type Filter struct {
    MinSeverity      string   // low/medium/high/critical, or "" = no threshold
    TaskIDs          []int64  // empty = any task
    AssetIDs         []int64  // empty = any asset
    VulnClassInclude []string // empty = all vuln classes
    VulnClassExclude []string // substring match, always wins over include
    OnStatusChange   bool     // got status-changed events?
}
```

### The five questions Match asks

When a new event is fanned out, `notify.Match(filter, snapshot)` asks **five questions**, one after the other:

```go
// Simplified: any "no" ⇒ don't deliver.
if s.Kind == EventFindingStatusChanged && !f.OnStatusChange { return false }
if !AtLeast(s.Severity, f.MinSeverity)                       { return false }
if len(f.TaskIDs) > 0 && !in(s.TaskID, f.TaskIDs)            { return false }
if len(f.VulnClassExclude) > 0 && matchesAny(s, f.Exclude)   { return false }
if len(f.VulnClassInclude) > 0 && !matchesAny(s, f.Include)  { return false }
return true
```

Notice the **ordering**:

- **Status changes are opt-in by default.** Most users expect "notifications" to mean *"new bugs"* — not a running commentary of every status flip. So `OnStatusChange` defaults to `false`.
- **Exclusions win over inclusions.** If `VulnClassInclude = ["sql"]` and `VulnClassExclude = ["sqlite"]`, then `"SQLite injection"` gets *excluded* even though it matches the include. Safe choices first.

### The golden fail-safe rule

Here's the most important paragraph in the whole filtering code:

> **`ParseFilter` and `Match` NEVER return an error.** A malformed filter is treated as *"no filter"* — **every event matches**.

That looks backwards at first: a broken config should *reject*, not *accept*! But think about the **failure modes**:

- A filter that errors → the channel receives **nothing** → an operator's silent, empty channel.
- A filter that fails open → the channel receives **everything** → an operator notices, fixes it.

Between *"silently misses a critical bug"* and *"gets a bit too much noise"*, **noise wins every time**. That's a deliberate trade-off written into the contract.

> 🧠 **Analogy**: a broken mail sorting machine. If it jams and returns everything to sender, nobody gets mail — you'd only notice weeks later. If it just dumps everything in one bin, you *immediately* see the mess and fix it.

### The one place Validate is strict

There is **one** place where a bad filter *is* rejected: **saving**. On the write path, `Filter.Validate()` checks that `min_severity` is one of the valid words:

```go
if !ValidMinSeverity(f.MinSeverity) {
    return fmt.Errorf("最低级别 %q 无效，可选：low / medium / high / critical", f.MinSeverity)
}
```

Why the difference? Because a typo like `"hgih"` produces a **silent failure**: the filter would say *"no event ever met `hgih`"* and refuse to deliver anything — a channel the operator *thinks* is filtering but is actually just deleting. `Validate` catches this **at save time**, before it becomes a problem. **Reading** still fails open (as described above).

> 💡 **The rule of thumb**: **write-side strict, read-side tolerant.** Reject bad input when it enters the system, but never *break* on bad data that's already inside.

---

## Concept 5: Rate limiting — "how often"

Channels have a **rate limit**. DingTalk's robots, for example, throttle at **20 messages per minute**. Blast 100 findings at once and the bot will start dropping your messages.

ARTEX handles this with a **token bucket**, one per channel:

```go
// A token bucket that refills at ratePerMin/60 per second.
func (n *Notifier) takeTokens(channelID int64, ratePerMin, want int, now time.Time) int {
    // refill from elapsed time, cap at ratePerMin
    b.tokens = min(ratePerMin, b.tokens + elapsed * ratePerMin / 60)
    take := min(int(b.tokens), want)
    b.tokens -= take
    return take
}
```

### What a token bucket is (in one minute)

Picture a bucket attached to a hose:

- 💧 **A tiny hose drips in** water at a **constant rate** — `ratePerMin / 60` per second.
- 🥃 **The bucket holds** at most `ratePerMin` water (that's the "burst" — you can send a quick burst up to that size).
- 🚰 **Each message** drains **one drop** from the bucket.
- 🛑 **When the bucket's empty**, no more messages get sent this tick — they wait.

Why a token bucket instead of a "N per minute, then reset" counter?

Because the counter window **has bad edges**: you could send 20 messages at the *end* of minute 1 → the window resets → you send 20 more at the very *start* of minute 2 → and suddenly the platform sees **40 messages in one second**. The bucket refills **smoothly**, so bursts never stack on window boundaries.

### `rate_per_min = 0` means "unlimited"

A channel can be set to `0` — no rate limit. But there's still a hard safety valve: the notifier will only send at most **50** in a single tick. That prevents *"an unlimited channel + 5000 findings overnight"* from holding one goroutine busy for minutes.

> 🧠 **Analogy**: the token bucket is a **water meter** on the pipe. Not a "N units per hour" - a **flow rate**. Constantly flowing, never weird at the hour marks.

---

## Concept 6: Retry with a lease — "when the mail gets lost"

DingTalk is down. What now?

### The three-attempt backoff

A failing delivery is retried **at most 3 times**, with growing gaps:

| Attempt | Wait before trying again |
| --- | --- |
| 1 falls → wait | **1 second** |
| 2 falls → wait | **5 seconds** |
| 3 falls → give up | — |

That's `notifyBackoff = [1s, 5s, 30s]`, indexed by how many attempts have already happened. Short waits for the first two attempts (transient hiccups), longer for the third in case the service is briefly overloaded.

After 3 tries the delivery is marked `failed` — a **human** has to intervene in the delivery history page to try again.

### The lease — how you stop two senders sending the same message

Here's the subtle bit. There can be **more than one ARTEX server** running, sharing one PostgreSQL database. Both of them run the notifier. What stops them from **both sending the same delivery**?

The **claim** step:

```go
// Claim: flip to 'sending' AND set a lease.
rows, err := db.ClaimRealtimeDeliveries(ctx, channelID, limit, lease)
// lease = 3 minutes
```

The claim is a **single SQL statement** that atomically:

- picks the deliveries that are due (`next_attempt_at <= now()`),
- **flips them to `sending`**, and
- pushes `next_attempt_at` **3 minutes into the future** — *that* is the lease expiry.

Now, the second server's claim query sees `next_attempt_at > now()` — and **skips** those rows. It can't' claim what someone else already claimed. **One sender per message.**

> 🧠 **Analogy**: the mail carrier **picks a letter, puts their initials on it, and sets a "return to shelf at 3 PM" sticky note**. Another carrier won't touch a letter with initials on it. If the first carrier doesn't come back by 3 PM (crash, hang, network death), the sticky expires — and the letter returns to the shelf to be claimed by *whoever's on shift*.

### The lease length is not arbitrary

Look at the constants in `server/notifier.go`:

- **Lease**: 3 minutes
- **Per-tick send budget**: 5 per channel
- **Single-send timeout**: 30 seconds

**5 × 30s = 150s = 2.5 minutes**. The 3-minute lease leaves **30 seconds of headroom**.

If the budget were 6 (3 minutes' worth of timeouts, zero margin), one long transmit per delivery would **exceed the lease before the last message finished** — and another server would re-claim and **re-send** what we're already sending. The 5 slightly-below-the-line number is *deliberately* chosen so that doesn't happen. A test called `TestNotifyTickBudgetFitsWithinLease` enforces it.

> 💡 **This is a "boring-but-critical" constant.** It's not a magic number — it's *arithmetic*: (lease − margin) ÷ timeout = budget.

---

## Concept 7: Secret masking — "don't echo the credentials"

Here's a very beginner-friendly mistake that trips people up. A channel config contains **credentials** — an access token, an SMTP password. The browser must send these to the server to save them.

But the browser **must not receive them back**, or a tampered admin page could read your DingTalk token.

ALRTEX answers that with **masking**:

```go
// Masking the secret fields on the way OUT to the browser.
func MaskedValue(secret string) string {
    if len(secret) <= 6 { return "__masked__" }
    return "__masked__:…" + secret[len(secret)-6:]
}
```

The browser gets back `"__masked__:…ab12cd"` — enough to *recognize* the token by its last six chars, but **not enough to reproduce it**.

Then, when the browser **saves** the form back, it sends the masked value for any field it didn't touch. The server sees `"__masked__…"` and knows *"keep whatever's in the database"*:

```go
// Merge: masked value → keep what's stored. Empty string → delete the field.
if IsMasked(s) { continue /* preserve stored */ }
if strings.TrimSpace(s) == "" { delete(out, k); continue }
out[k] = s
```

That's why **masking is safe**: the browser can send back what it saw and the server *does the right thing*.

### The clever security trap — "destination changed"

Now here's the sneaky attack this design *almost* enables.

Alice opens the channel edit form. The webhook URL is `"https://oapi.dingtalk.com/robot/send?access_token=abc"`. The masked token is showing. Now suppose she changes the **URL** to `"https://attacker.example.com/hook"`, but leaves the **token** field blank (which she sees as `"__masked__:…abc"`).

If the server naively does *"keep the token, save the URL"* — then **the token gets sent to `attacker.example.com`**. Amalicious admin page just **stole your DingTalk credentials** by changing where the message goes.

`PrepareConfigUpdate` **forbids** this. Its rule:

> **If you change the destination URL, you must re-enter the credentials.**

If the URL changed **and** any secret field is still masked (i.e. unchanged), you get a **400 error**:

```
目标地址（webhook）已变更，请同时重新填写凭据字段（secret）：
填入新值，或显式留空表示不再需要凭据。
```

> 🧠 **Analogy**: the armored truck carries cash to a specific bank. Moving the truck's address without changing the *vault code* would mean the key that opens *one* bank vault is now being handed to a *different* bank. The rule *"new address → new key"* closes that door.

---

## Concept 8: The safety guard — "don't call the attacker's home"

One more safety detail worth a quick look.

Channel configs can contain **URLs** — a webhook, an SMTP host. What if a malicious admin points one of them at a **sensitive internal address** — say, the cloud's **metadata endpoint** (`169.254.169.254`), which can give out the server's own cloud credentials? Or `127.0.0.1` — some other service running on ARTEX's own machine?

The delivery engine **blocks** those:

```go
// Blocked dial targets: loopback, link-local (incl. 169.254.169.254), multicast.
func isBlockedDialIP(ip net.IP) bool {
    return ip.IsLoopback() || ip.IsLinkLocalUnicast() ||
           ip.IsLinkLocalMulticast() || ip.IsMulticast()
}
```

The check runs **at connection time** — not at config-save time. That closes the **DNS rebinding** attack: the config *looks* fine (`evil.example.com` resolves to a public IP at save), but when the notifier actually connects, DNS gives back `127.0.0.1`. The dial guard catches it **at the moment of the actual connection**.

> 💡 **The escape hatch**: some operators run their own **local SMTP relay** (`127.0.0.1:25`). They can set `ARTEX_NOTIFY_ALLOW_LOCAL=1` to allow — otherwise the guard blocks it. **Safe by default, opt-in for the exceptions.**

There's also a **redirect guard**: the client refuses to follow **cross-host** redirects. DingTalk's access token lives in the URL query — if a redirect sent it to `attacker.com`, that's a credential leak. **Same-host** redirects (like adding a trailing slash) are still fine.

---

## Concept 9: Realtime vs Digest

A channel has a **mode**. This is a **big** behavioral choice:

| Mode | Sends | Good for |
| --- | --- | --- |
| **`realtime`** | One message per event, as soon as possible | The "on-call" group — wants to know immediately |
| **`digest`** | A **batch** of new events, on a timer | The "weekly review" group — doesn't need noise |

Digest matters because it's the **only** way to get a *summary* rather than a firehose. And it has its own subtleties.

### Digest batches by **age**, not by the clock

A **digest batch is "due"** when the **oldest** delivery in it has aged past the configured window:

```sql
SELECT EXISTS (
  SELECT 1 FROM notification_deliveries
  WHERE channel_id = $1 AND state = 'pending'
  GROUP BY channel_id
  HAVING min(created_at) <= now() - interval '30 minutes'
)
```

That means a channel that just started up doesn't wait for a "round" clock alignment — **30 minutes after the first finding lands**, it sends. And a channel that's been idle for hours doesn't' fire immediately when it sees its very first pending item.

### The **500** batch cap

`MaxDigestBatchSize = 500`. If a batch ever has **more** than 500 pending items, the notifier **only claims 500 at a time**. The rest wait for the next tick — **not lost, not dropped**.

### The `delivered` count — the length-limit handshake

Look at the `Send` signature again. It returns **`(int, error)`** — the *number* of items that were actually delivered. Why?

Because message platforms have **length limits** (WeCom is ~4000 bytes). A digest of 100 findings might only **fit 30 paragraphs**. If the sender always marked all 100 as sent, **70 findings would silently disappear** from the notification history — no message, no record, gone.

The `Send` method returns the **count it actually fit**. Then the notifier splits:

```go
sent := deliveries[:delivered]   // mark these as sent
rest := deliveries[delivered:]   // hand these back to be sent next tick
```

And crucially, the **leftovers go back to `pending`** but **with their retry-count reset**:
- They weren't failures — nothing was wrong.
- They shouldn't **burn one of their 3 attempts** just because the batch was big.

That's what `DeferDeliveries` does — its comment calls it "**撤销领取时计的那一次尝试**" (*undo the attempt counted on claim*).

> 🧠 **Analogy**: the letter carrier delivers what fits in the bag. The remaining letters go **back to the shelf** — nobody writes *"attempted, failed"* on them. They'll just go out with the **next route**.

---

## Let's solve Alice's case, end to end

Alice's worker at **3:00 AM**, finding **#12** — critical SQL injection. Let's trace what happens.

**Step 1 — The finding lands (and so does the notice).**

The `RecordFindingTx` transaction runs:

- `INSERT INTO findings ...` → finding 12
- `RecordNotificationEventTx(..., EventFindingCreated, 12, snapshot)` → event row 1

Both commit **together**. From this point on — **the event is guaranteed to survive**.

**Step 2 — The notifier ticks (within 3 seconds).**

`FanOutPendingEvents` reads the event and the two enabled channels.

**Step 3 — Fan-out applies filters.**

**On-call channel** (`min_severity = "high"`, `on_status_change = false`):
- Event kind = `finding_status_changed`... wait, no — this is `finding_created`. Does it pass the *severity* filter? `critical ≥ high` → **✅ yes**.
- *One delivery created* for the on-call channel.

**Weekly review channel** (`mode = "digest"`, no severity filter):
- `finding_created` → **✅ matches**.
- *One delivery created* for the weekly review channel.

**Step 4 — Realtime delivery (on-call channel).**

The notifier's `stepRealtime` claims the on-call delivery, `takeTokens` says *yes* (bucket is full — this is the first message today).

`channel.Send` builds a DingTalk card and POSTs it to `https://oapi.dingtalk.com/robot/send?...`. **200 OK.** The notifier marks the delivery `sent`.

Alice's phone **buzzes at 3:00:02 AM**. 

**Step 5 — Digest waits (weekly review channel).**

The weekly review delivery is now `pending`. The notifier's `stepDigest` checks `DigestBatchDue` — **not yet** (only been waiting 2 seconds — the batch needs 30 minutes). So it stays `pending`.

**Step 6 — Later that morning, more findings arrive.**

Findings #13, #14, #15 — all `low` and `medium`. None of them pass the on-call channel's `min_severity = "high"`. They all *do* match the weekly channel — so they each create one delivery there too.

**Step 7 — The digest fires (30 minutes after #12 landed).**

`DigestBatchDue` is now true — the oldest delivery is 30 minutes old. `ClaimDigestBatch` grabs all **4** pending deliveries in one batch. `renderBatch` builds **one** message with 4 items.

Email sender sends. `Send` returns **`delivered = 4`**. All 4 deliveries marked `sent`.

One email: *"近期发现 4 个新漏洞: critical × 1, low × 2, medium × 1, ..."*

**Step 8 — Two months later, Bob's retest flips #12 to `fixed`.**

`SetFindingStatusTx` records a `finding_status_changed` event, in the same transaction as the status write.

**The on-call channel** — `on_status_change = false` → **does NOT receive it**. (It's a status change, not a new finding — not the on-call channel's job.)

**The weekly channel** — no `on_status_change` filter, so it would match... except the weekly channel has no such toggle set → **it also does not receive status changes** (that's the default: `OnStatusChange = false`).

Wait — Alice wants to *know* #12 got fixed. So she **enables `on_status_change = true`** on the weekly channel, and Bob's flip lands there — inside the next digest email.

**Step 9 — What if the DingTalk send failed?**

Suppose DingTalk returned 500 on the first try. Then:

- The delivery is `rescheduled` with a **1-second** delay.
- After 1 second, next tick claims it, tries again → another 500 → **5-second** delay.
- One more try → 500 → **30-second** delay.
- One more try → 500 → **3 attempts used up** → delivery marked **`failed`**.
- Alice can see it in **投递历史** and click **"重发"** — resets attempts to 0, tries once more.

Nothing was silently lost, and Alice can see the exact failure reason (e.g. *"对方服务异常 (HTTP 500)"*) in the history page.

---

## Under the hood

Let's watch one full delivery circle — a **failed** delivery retried to success.

```mermaid
sequenceDiagram
    participant U as User (Worker)
    participant DB as Database
    participant N as Notifier
    participant DT as DingTalk

    U->>DB: INSERT finding + event (same tx)
    DB-->>U: tx commit ✅
    N->>DB: fan out pending events → create deliveries
    N->>DB: claim deliveries (lease 3min)
    N->>DT: send
    DT-->>N: HTTP 500
    N->>DB: reschedule (1s backoff)
    Note over N: 3s tick
    N->>DB: claim again
    N->>DT: send (attempt 2)
    DT-->>N: HTTP 200 ✅
    N->>DB: mark sent
```

Five participants, one clear story. The user's **write** is fast and local. Everything else is background — `Notifier` owns the entire responsibility for messaging.

### Code dive

Let me walk through the four most important code paths.

#### 1. The finding-time write — the atomic handshake

`RecordNotificationEventTx` is the small, critical piece of the whole design:

```go
// A NOTIFICATION INSERT, in the caller's tx, wrapped in a SAVEPOINT.
if _, err := tx.ExecContext(ctx, `SAVEPOINT notify_event`); err != nil { return false }
if _, err := tx.ExecContext(ctx,
    `INSERT INTO notification_events(kind,finding_id,snapshot) VALUES($1,$2,$3)`,
    kind, findingID, string(raw)); err != nil {
    tx.ExecContext(ctx, `ROLLBACK TO SAVEPOINT notify_event`)
    return false // finding still commits ✅
}
tx.ExecContext(ctx, `RELEASE SAVEPOINT notify_event`)
return true
```

Three things to notice:

- **The savepoint isolates the bad insert.** Without it, a failing notification insert would **abort the entire transaction** (PostgreSQL's design — any statement error poisons the whole tx). The savepoint lets us say *"this one statement failed — throw it away and continue."*
- **`return false` not an error.** The caller (`RecordFindingTx`) doesn't treat this as a fatal failure — it just logs. **The finding is still saved.**
- **The `RELEASE SAVEPOINT` cleans up.** Without it, a long transaction with 1000s of savepoints would accumulate overhead.

#### 2. The fan-out — one event becomes many deliveries

`FanOutPendingEvents` is the piece that reads events and writes deliveries:

```go
// One transaction. Locks events FOR UPDATE SKIP LOCKED so processes don't collide.
rows := tx.Query(`SELECT id, kind, finding_id, snapshot FROM notification_events
                  WHERE NOT fanned_out ORDER BY id FOR UPDATE SKIP LOCKED LIMIT $1`, limit)
for _, ev := range events {
    for _, ch := range enabledChannels {
        if notify.Match(ch.Filter, ev.Snapshot) {
            toInsert = append(toInsert, delivery{ev.ID, ch.ID})
        }
    }
}
// Bulk INSERT all matched deliveries.
tx.Exec(`INSERT INTO notification_deliveries(event_id, channel_id) VALUES ...`)

// Mark the events as fanned out — EVEN IF no channel matched.
tx.Exec(`UPDATE notification_events SET fanned_out=true WHERE id IN (...)`)
```

Three things:

- **`FOR UPDATE SKIP LOCKED`** — this is a **PostgreSQL feature** that grabs the selected rows and locks them, *skipping* any that another process already locked. With two ARTEX servers, both run fan-out but **never fan out the same event**. Perfect for a "work queue" pattern.
- **The whole batch of channels is checked in Go, not SQL.** Filters are JSONB with up to six optional fields — building a SQL query for all combinations would be a nightmare. Loading channels into memory and comparing in Go is *fast* (few channels) and *obvious to read*.
- **The `fanned_out` flag.** Every event gets marked, matched or not. Otherwise it would sit in the "pending fan-out" pile forever — dozens of them per minute, re-scanned by every tick.

#### 3. The claim — the lease-based work queue

`ClaimRealtimeDeliveries` is the **anti-double-send** mechanism:

```sql
-- Claim and lease, in one shot.
UPDATE notification_deliveries
   SET state = 'sending',
       attempts = attempts + 1,
       next_attempt_at = now() + interval '3 minutes'  -- THE LEASE
 WHERE id IN (
   SELECT id FROM notification_deliveries
    WHERE channel_id = $1
      AND state IN ('pending','sending')               -- includes 'sending' — for crash recovery
      AND next_attempt_at <= now()                     -- lease expired or never set
    FOR UPDATE SKIP LOCKED
    LIMIT $2
 )
```

Three design gems packed into one UPDATE:

- **`state IN ('pending', 'sending')`** — *"sending" is included*, so a delivery that got **stuck** by a crashed process (state=`sending`, but the process is dead) **becomes claimable again** after its lease expires. That's the **crash-recovery** behavior — no manual cleanup needed.
- **`attempts = attempts + 1` on claim, not on send** — if the process crashes mid-send, the **attempt already counted**. So a broken network can't loop forever.
- **`next_attempt_at` is the lease** — a very clever reuse. *"Not ready to be claimed"* and *"claimed too recently"* are **the same condition**. No extra column, no extra query.

#### 4. The send-and-split — handing off the leftovers

The send path handles the **delivered count** we looked at:

```go
sent, rest := deliveries[:delivered], deliveries[delivered:]
// mark what actually went out
n.pg.MarkDeliveriesSent(ctx, ids(sent))
// hand the rest back WITHOUT burning attempts
if len(rest) > 0 {
    n.pg.DeferDeliveries(ctx, ids(rest), fmt.Sprintf("仅送达前 %d 条", delivered))
}
```

Two lines, two completely different meanings:

- **`MarkDeliveriesSent`** — *"these landed"*. `state = sent`, `sent_at = now`.
- **`DeferDeliveries`** — *"these need another trip"*. `state = pending`, **`attempts = GREATEST(attempts-1, 0)`** — undoes the +1 from claim, and `next_attempt_at = now()` so they get picked up on the very next tick.

That `GREATEST(attempts - 1, 0)` is what stops the "500 findings in a digest" scenario from marking all 500 failed after 3 batches. They're not errors — they just got **out of the size budget**.

---

## A peek at the channel implementation

Each channel implements that `Send(ctx, cfg, msg) (int, error)` signature. Look at the two lines near the top:

```go
// Every channel starts by encoding cfg — then calling doJSON.
raw, err := doJSON(ctx, http.MethodPost, cfg["webhook"].(string), nil, card)
```

And `doJSON` does the **error classification**:

```go
if status == 429 || status == 408 { return nil, fmt.Errorf("限流/超时: %d", status) }  // retry
if status >= 500 { return nil, fmt.Errorf("服务异常: %d", status) }                    // retry
return nil, notify.Permanent(fmt.Errorf("拒绝请求 (HTTP %d)", status))                  // don't retry
```

The `notify.Permanent` wrap is what tells the notifier **"don't' retry this"**. A 403 means the credentials are wrong in a way that won't fix itself — retrying 3 times just wastes 3 HTTP calls. The **retry** path only exists for **transient** errors: 429, 5xx, network timeouts.

### The response-body limit

Every HTTP response from a channel is **capped to 8 KB** (`respBodyLimit`). A misbehaving endpoint might send an accidentally huge HTML error page. The notifier only needs the first ~200 bytes to guess what went wrong — but the whole body has to be **read** into memory. The limit prevents a 50 MB error page from sitting in the process's memory.

### The redaction on error text

And there's a **send-approved redaction step**:

```go
// Never print the raw URL — the access_token lives in it.
return fmt.Errorf("请求失败: %s", redactTransportError(err))
```

When the HTTP client errors out (network down, DNS fail), Go's `*url.Error` **includes the full URL** in its message — and that URL contains the `access_token`! `redactTransportError` strips the URL down to `scheme://host/` and **keeps only the underlying reason** (*"connection refused"*, *"no such host"*).

The result: `last_error` in the delivery history — which the UI displays — **never contains a credential**, even on the failure path.

> 🧠 **Analogy**: the carrier brings back a *"couldn't reach that address"* report — but not the bank vault code that was written on the envelope.

---

## Concept wrap: what made this all work

The whole system rests on **three ideas**:

1. **The **event** is written inside the finding's transaction.** So *"this finding exists"* and *"this finding wants to be announced"* are **the same fact**. Never lost.
2. **The **delivery** is a separate row that flows through states**: `pending` → `sending` (leased) → `sent` | `failed` | `skipped`. Every state change is atomic and logged. Nothing falls between the cracks.
3. **The **filter** is checked *once*, at fan-out.** The event becomes *N* deliveries — one per matching channel. After that, each delivery is delivered independently — a failure in the DingTalk channel doesn't affect the Email channel.

The **secret-masking**, **SSRF guard**, and **rate limiter** are the *safety rings* around that core. The **digest mode** and **delivered-count handshake** are the *polish* that makes big volumes manageable.

---

## Wrapping up

Let's recap what we've learned:

- **Two-phase delivery.** The finding write **inserts a notification event in the same transaction** — atomic, so nothing is lost. A background **Notifier** — every 3 seconds — **fans out** events to channels, then **delivers** due messages. The mailroom never blocks the finding desk.
- **The `SAVEPOINT` in `RecordNotificationEventTx`** is what lets a broken notification table **fail silently without losing the finding**. The trade-off is explicit: *"lose the notification, keep the finding."*
- **Six channels** — DingTalk, Feishu, WeCom, Webhook, Telegram, Email. All implement one small `Channel` interface, and each is **stateless** — credentials come in via `config`.
- **Filters** have **five fields** (`min_severity`, `task_ids`, `asset_ids`, `vulnclass_include/exclude`, `on_status_change`). The **golden rule**: `Match` **never returns an error** — bad config = "let it through" — because *"too much noise"* beats *"silent, empty channel"*. The one exception is **`Validate` at save time**, which catches typos in `min_severity`.
- **Rate limiting** — a **token bucket per channel** — `rate_per_min = 0` means unlimited (with a 50-per-tick safety cap). The bucket refills **continuously** — no ugly window boundaries.
- **Retry with lease.** Claims flip state to `sending` and push `next_attempt_at` out as a **3-minute lease**. 3 attempts total, **`[1s, 5s, 30s]` backoff**. Two processes can't both claim the same delivery. **Leased deliveries whose process died recover automatically** — after the lease expires.
- **Secret masking.** On read, credentials become `"__masked__:…abc123"`. On save, a masked value means "keep what's stored". **If the destination changes**, all credentials must be re-entered — or you can move a token to a new URL without anyone noticing.
- **SSRF guard.** The HTTP client blocks **loopback, link-local, multicast** at **dial time** — not at save time. Closes DNS-rebinding. Escape hatch: `ARTEX_NOTIFY_ALLOW_LOCAL=1`.
- **Realtime vs digest.** Realtime = one message per event. Digest = a batch on a timer (default 30 minutes), **capped at 500**, by *age of the oldest item*. `Send` returns the **delivered count** — leftovers get **`DeferDeliveries`**, which **doesn't consume attempts**.
- **The history page** shows every delivery — state, attempts, last error (with **URLs redacted**), title, severity. Manual **"重发"** resets attempts to 0 and tries once more.

Every piece has a job:

- **Event write in the tx** — nothing gets lost.
- **Notifier engine** — nothing blocks the finding desk.
- **Filter** — nobody gets irrelevant noise.
- **Token bucket** — nobody hits the platform limit.
- **Lease-backed retry** — no duplicates, no orphaned rows.
- **Masking + SSRF guard** — no credential leaks.

Together they turn *"the finding was created"* into *"the right people heard about it, at the right time, without any tape, at the right pace"*.

In the next chapter, we'll look at what happens when a human wants to **talk to the agent** — not just receive notifications. That's [Chapter 12: Chat Conversations and Side Questions](12_chat_conversations_and_side_questions.md), where the MainAgent from [Chapter 4: Agent Roles and ToolSet](04_agent_roles_and_toolset.md) finally gets its full spotlight — how conversations get created, how they can branch off a task, and how a side question stays a side question.

➡️ **[Chapter 12: Chat Conversations and Side Questions](12_chat_conversations_and_side_questions.md)**

