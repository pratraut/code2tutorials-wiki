# Chapter 14: Model Provider Adapters and Router

In [Chapter 13: Operation Registry and Capability Policy](13_operation_registry_and_capability_policy.md), we watched the ARUSTEX worker get a locked toolbox with exactly nine tools and a strict role badge. But we skipped the very last link in the chain: **when the worker calls the model — actually asking a real large language model to decide which tool to use — how does that request reach Claude or GPT? And what stops a rogue workflow from picking a different endpoint or stealing a secret?**

This final chapter closes that loop. It's about the piece of ARUSTEX that lets the rest of the code stop worrying about *which* AI provider it's talking to.

## The problem we're solving

Return to our running example. The "Check refund totals" worker from [Chapter 12: Agent Session Loop](12_agent_session_loop.md) has just built a `ChatRequest`:

- the rendered **worker prompt** (system text),
- the **conversation so far** (the brief, past turns, tool results),
- the **7 tools** the operation registry offered,
- and `max_output_tokens = 4096`.

It hands this to `provider.complete(...)`. And now — a question that a beginner naturally asks:

> "Which service is actually answering this call? Anthropic? OpenAI? Something local? And how does the request get translated into their very different wire formats — while making sure nobody in a workflow can pick a different URL, steal an API key, or hammer the provider past its rate limit?"

ARUSTEX answers this with **two ideas working together**:

1. **A common interface** (`Provider`) that every model backend implements — so the session loop doesn't care *who* answers.
2. **A router** (`ProviderRouter`) that looks up a configured provider by name or default — because the *operator* picked the endpoints, not the workflow.

Let's see how it fits together.

## The analogy: interchangeable power adapters

Picture the wall socket in your kitchen. It has one shape — two flat pins. Behind that hole lives *actual* electricity, which comes from *some* utility company you don't think about.

Now picture the devices you plug in:

- A **laptop charger** designed for North American outlets.
- A **travel hairdryer** that expects European round pins.
- A **car inverter** you use on the road.

Each device's plug might look different, but the *outlet* on your wall is always the same. Between them sits an **adapter** — a little block that translates your one standard plug shape into whatever shape the device needs.

That's the whole idea:

- The **application** (session loop, workflow code) always sends the same request: *"here's a `ChatRequest`, please give me a `ChatResponse`."*
- The **`Provider` trait** is the wall socket. One standard shape.
- Each **adapter** is a plug translator. Anthropic's API has a *very* different wire format from OpenAI Chat, which is different again from OpenAI Responses. Each adapter speaks its provider's language, but they all expose the same Rust method.
- The **`ProviderRouter`** is the wall itself: it holds the configured adapters and, when a session asks, plugs in the right one.
- The **shared HTTP transport** behind every adapter is the electricity's safety rules: HTTPS-only (except loopback), rate limits, retries, timeouts, a "cancel" switch, and a hard cap on streamed event size.

The important guarantee: **no workflow ever chooses an endpoint or a credential.** The adapter, the URL, and the API key are all fixed by the *operator's* config file — the exact config file we met in [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md). The workflow just says "please make this model call" and the router does the rest.

## Key concepts, one by one

Let's take the ideas from the outside in.

### 1. `Provider` — the standard plug

The whole abstraction is a single Rust trait with one method and a few one-liners:

```rust
pub trait Provider: Send + Sync + std::fmt::Debug {
    fn name(&self) -> &str;
    fn model(&self) -> &str;
    fn context_window(&self) -> u32;
    async fn complete(
        &self, request: &ChatRequest, cancel: &CancellationToken,
        deltas: DeltaSink,
    ) -> LlmResult<ChatResponse>;
}
```

Four things, four jobs:

- **`name()`** — the operator's label for this provider (`"primary"`, `"backup"`, `"mock"`).
- **`model()`** — the actual model id (`"claude-sonnet-4-5"`, `"gpt-4o"`, etc.).
- **`context_window()`** — how many tokens the model can accept in one call. [Chapter 12's `compact`](12_agent_session_loop.md) reads this to know when to start trimming history.
- **`complete(...)`** — the actual model call. It takes *the request*, a *cancellation token*, and an optional *delta sink*, and returns a *validated response*.

That's it. There's no second trait for streaming, no "advanced capabilities" trait — every provider is asked for the same thing, and every provider either succeeds (returning a `ChatResponse`) or fails (returning an `LlmError`).

### 2. `ChatRequest` and `ChatResponse` — the shared shapes

So that the loop and the adapters can talk, ARUSTEX defines two shared structs. The **request**:

```rust
pub struct ChatRequest {
    pub system: String,
    pub messages: Vec<Message>,
    pub tools: Vec<ToolDefinition>,
    pub max_output_tokens: u32,
}
```

Four fields, four things a model needs: *what role it's playing* (system), *what's been said so far* (messages), *what tools it can call*, and *how much room it has for its answer*.

The **response**:

```rust
pub struct ChatResponse {
    pub message: Message,
    pub stop_reason: StopReason,
    pub usage: Usage,
    pub model: String,
}
```

Same story, four answers: *what the model said* (message), *why it stopped* (stop reason), *how many tokens it used* (usage), and *which model produced it*.

Between them sits the **`Message`** type — a conversation entry made of **`ContentPart`**s. A `Message` can hold plain **text**, a **`ToolUse`** (the model asking to call a tool), or a **`ToolResult`** (the result of one of those calls). That's the *whole* vocabulary of what flows across the wire, regardless of which provider is on the other end.

The reason this shape matters: **the adapters translate *to and from* this shape**. The rest of ARUSTEX — the loop, the transcript, compaction, checkpoints — only ever sees these. Take away the adapters and the session loop would have to know about Anthropic's `tool_use` vs. OpenAI Chat's `function_call` vs. OpenAI Responses' `function_call_output`. That's thousands of lines of "which shape is it this week?" that ARUSTEX doesn't have to write.

### 3. Four adapters, one trait

Today, ARUSTEX ships **four** adapters. Each has the same `name`, `model`, `context_window`, and `complete` — but very different internals:

| Adapter | Endpoint | What's different |
|---------|----------|------------------|
| **Anthropic** | `https://api.anthropic.com/v1/messages` | Uses `x-api-key`. Sends `system` at the top level, and `messages` where tool results live inside `user` blocks. |
| **OpenAI Chat** | `https://api.openai.com/v1/chat/completions` | Uses `Authorization: Bearer`. Tool results are their own `tool` role. Uses `max_completion_tokens` for the official endpoint, `max_tokens` otherwise. |
| **OpenAI Responses** | `https://api.openai.com/v1/responses` | A *newer* API that uses `input` (not `messages`), `instructions` (not `system`), and `store: false` because ARUSTEX keeps its own history. |
| **Mock** | none | Deterministic, offline. Calls `summarize_scope` first, then `submit_result` — the *only* thing it ever does. Ideal for tests and demos. |

Look at the table one more time and you'll see why the abstraction matters. The three real providers *agree* on almost nothing: not the URL, not the auth header, not where `system` lives, not the name of the field that holds the messages, not the shape of a tool call or a tool result.

Yet every one of them implements the *same* `Provider` trait with the *same* `ChatRequest` and `ChatResponse`. That's the adapter pattern in its purest form: **one standard plug on the outside, wildly different pins on the inside**.

### 4. Streaming: one authoritative response, many optional deltas

A real model streams its answer token by token. The user sees *"The finding is..."* appear piece by piece — much nicer than waiting two seconds for the whole paragraph.

But "streaming" is a tricky interface to give the session loop, because different providers mark the end of a stream differently:

- **Anthropic** ends with a `message_stop` event.
- **OpenAI Chat** ends with a literal `[DONE]` line.
- **OpenAI Responses** ends with a `response.completed` event.

So ARUSTEX splits streaming in two, and only *one* half is required:

- **The authoritative response is `ChatResponse`.** Every provider *must* assemble one — by folding every streamed event together — and return it from `complete(...)`. This is what the session loop uses to make decisions.
- **The deltas are optional.** A `DeltaSink` — a tiny `mpsc::Sender<StreamDelta>` — lets the adapter *also* fire off little `Text("...")` or `ToolCall { name }` notifications as they arrive. The TUI's live transcript (from [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md)) uses these to show streaming output to the operator.

The sink is deliberately a **`try_send`**. If nobody's listening, or the channel is full, the delta is dropped — no error, no delay. Streaming is a *courtesy*, not a *requirement*. The real answer is the folded `ChatResponse`.

### 5. Tool calls: how "the model wants a tool" travels

A tool call is a `ContentPart::ToolUse` with three fields:

```rust
ContentPart::ToolUse {
    id: String,     // provider-assigned call id
    name: String,   // which tool (from the offered list)
    input: Value,   // JSON arguments
}
```

The `id` is important — when the operation result comes back, the **`ToolResult`** carries that same `id`. That's how the model knows *which* of its calls this answer belongs to.

Every adapter packs these three fields differently on the wire (Anthropic's `content_block_start`/`input_json_delta`, OpenAI Chat's `tool_calls` deltas, OpenAI Responses' `function_call` items) — and every adapter *unpacks* them back into the same `ToolUse` shape when folding the stream. So the session loop never sees a provider-specific format.

### 6. Token usage and stop reasons: the two health meters

Two fields on `ChatResponse` deserve a second look:

**`Usage`** has `input_tokens` and `output_tokens` (and a `total()` helper). The session loop feeds these into the token budget from [Chapter 12: Agent Session Loop](12_agent_session_loop.md) — so *"this session has used 1,842 of its 80,000 tokens"* is a real number, not a guess.

**`StopReason`** is one of four values:

| Value | What it means |
|---|---|
| `EndTurn` | The model finished its thought. |
| `ToolUse` | The model wants to call at least one tool. |
| `MaxTokens` | The output was cut off at `max_output_tokens`. |
| `Other` | Something else — a stop sequence, a provider quirk. |

The session loop reads `StopReason` to decide what to do next: `ToolUse` means "run the tools and call the model again"; `EndTurn` means "the model stopped talking"; `MaxTokens` means "nudge the model to continue" (the [nudge mechanism from Chapter 12](12_agent_session_loop.md)).

None of these are Anthropic's `end_turn` or OpenAI's `tool_calls` — they're the *normalized* labels that all adapters translate into.

### 7. The shared HTTP transport — safety rules every adapter honors

All three real adapters share *one* piece of machinery behind the scenes: the **`Transport`**. It's not part of the `Provider` trait; it's a small struct each adapter holds a reference to. It does six jobs, and every adapter inherits all six.

**① HTTPS-only (loopback excepted).** A config file could try `http://api.anthropic.com` (typo, or malicious). `Transport::new` refuses any URL that isn't HTTPS *unless it's loopback*:

```rust
if url.scheme() != "https"
   && !(url.scheme() == "http" && loopback) {
    return Err(LlmError::Config(
        "provider endpoints must use https (http only on loopback)".into(),
    ));
}
```

That's a two-line change and a big safety promise. It dovetails with the HTTPS rule from [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md) — the config file *already* rejected non-HTTPS URLs; the transport now enforces the same rule again, at the point where the request is actually sent.

**② No redirects.** The HTTP client is built with `redirect::Policy::none()`. A model endpoint can't *redirect you* to a different host — which might try to intercept your API key.

**③ Rate limiting.** A `RateLimiter` enforces *"at most N requests per minute"* — configured by the operator — by spacing requests evenly. Even if 50 sessions all want to call a model at once, the limiter spaces them out (`60 / requests_per_minute` seconds between calls) so the provider never sees a burst.

**④ Retries with backoff.** Transient failures *do* retry. Retryable means **rate-limits** (`429`), **timeouts** (`408`), **conflicts** (`409`), and **any 5xx**. Non-retryable means **4xx client errors** (`400`, `401`, `403`, `404`) and **cancellation**. When retrying, wait for an **exponential backoff** *with jitter* — 500 ms, then 1 s, then 2 s, up to a 20-second cap. And if the server sent a **`Retry-After`** header, honor it (capped at 60 s).

**⑤ Timeouts.** Two of them. `connect_timeout` bounds the handshake; `timeout` bounds the *whole* request including the streamed body. If the model streams for 121 seconds on a 120-second timeout, the transport cancels the stream mid-flight.

**⑥ Cancellation.** The `CancellationToken` the session loop passed in ([Chapter 12: Agent Session Loop](12_agent_session_loop.md)) is threaded into every wait. If the operator presses **cancel** in the TUI while the model is streaming, the in-flight request is *abandoned immediately* — no half-finished response, no dangling task, no wasted tokens.

Each of these six applies to *every* provider, because they all call `Transport`. That's a big reason the adapters stay small — they only worry about the *wire format*, not the *safety policy*.

### 8. `ProviderRouter` — the wall socket

Now the piece that puts it all together: the **`ProviderRouter`**. It's a very small struct — a `BTreeMap` of providers by name, plus an optional "default" name:

```rust
pub struct ProviderRouter {
    providers: BTreeMap<String, Arc<dyn Provider>>,
    default: Option<String>,
}
```

The router serves two methods:

- **`insert(provider, default)`** — add one provider. If `default` is true, or if this is the *first* provider, it becomes the default.
- **`get(name)`** — return a provider. If `name` is `None`, return the default.

The second method is the interesting one, and its shape is the whole safety story of "no workflow chooses an endpoint":

```rust
pub fn get(&self, name: Option<&str>) -> LlmResult<Arc<dyn Provider>> {
    let key = name.or(self.default.as_deref())
        .ok_or_else(|| LlmError::Config("no model provider configured".into()))?;
    self.providers.get(key).cloned()
        .ok_or_else(|| LlmError::Config(format!("unknown model provider {key:?}")))
}
```

Read it like a receptionist handling a call:

- If you know the name of a specific provider in the router's list → *transfer you*.
- If you don't know → *transfer you to the default line* (if one's configured).
- If you name something that doesn't exist, or there are no providers at all → **`Config` error, not a silent fallback**.

That's **fail-closed routing**: the workflow can't invent a provider name; it can only use a name the operator actually configured.

### 9. Where the `Arc<dyn Provider>` comes from

Notice the return type: **`Arc<dyn Provider>`** — a *shared, read-only pointer* to some provider. That's how the router hands out adapters without copying them. Every session that uses the same provider shares the same underlying `Transport` — and therefore the same rate limiter, so the per-provider `requests_per_minute` setting works across *all* sessions at once.

Who fills the router? **The operator's config** — via `build_provider` (the function in `router.rs` that constructs each provider from a `ProviderSettings` struct). We saw this in [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md): `Daemon::build` loops through the config's providers, builds each one, and calls `router.insert(...)`. The session loop only ever receives a `ProviderRouter` — or, more often, a single `Arc<dyn Provider>` already pulled out by *the scheduler*.

That's the full launch sequence for a session: **config → `build_provider` → `ProviderRouter` → `router.get(name)` → `Provider::complete(...)`**. Every hop is by the operator; the workflow just reads the result.

### 10. The `MockProvider` — the plug with no electricity

Last, but very important: **the mock provider**. It implements the same `Provider` trait, but it never touches the network:

- It returns `context_window() = 200_000`.
- On the first turn, it emits a `ToolUse` calling **`summarize_scope`** (if that tool was offered).
- After tool results come back, it emits a `ToolUse` calling **`submit_result`** with a value **synthesized from the schema's required fields**.

The "synthesize a value from a JSON schema" is the small `sample_for_schema` helper — it walks the schema and produces a minimal object that would pass validation. That's *why* the mock is deterministic and useful: its submitted value is guaranteed to satisfy `validate_result` in [Chapter 12: Agent Session Loop](12_agent_session_loop.md), so a smoke test *actually completes*.

There's also a **`ScriptedProvider`** — same trait, but instead of a fixed behavior, it *replays a queue of prepared responses in order*. Each call to `complete` returns the next item in the queue, and records the request it received. That's the perfect test double: *"given exactly these 3 responses, did the loop call the right tools and then submit?"*

Both test providers implement `Provider` side-by-side with the real ones — so the session loop can be tested end-to-end with no network access at all.

## How to use it: the refund-totals worker calls a model

Let's close the loop on the refund-totals use case with the provider layer in view. The scheduler (from [Chapter 11](11_scheduler_and_leased_work_queue.md)) has leased *work item #5* — 25 refund records. The session loop (from [Chapter 12](12_agent_session_loop.md)) has built a `SessionSpec` and is entering its first turn.

### What the loop has

- A **`provider: Arc<dyn Provider>`** — pulled from the `ProviderRouter` earlier, based on the config.
- A **`ChatRequest`** — worker prompt, conversation history so far, the 7 offered tools, `max_output_tokens = 4096`.
- A **`CancellationToken`** — from the scheduler's session lifecycle.
- A **`DeltaSink`** — connected to the TUI's live transcript.

### What the loop calls

One line — the same line, regardless of provider:

```rust
let response = provider.complete(&request, &cancel, deltas).await?;
```

That's it. Four arguments. No URL. No API key. No "which SDK". The session loop doesn't even know whether it's talking to Anthropic or a mock.

### What happens next (the invisible parts)

The loop doesn't see this, but *behind* that one line:

1. **`provider` knows its own URL** (from config) and **its own API key** (the `Secret` from [Chapter 10](10_configuration_and_secret_references.md), unwrapped via `.expose()` once at construction).
2. The adapter **builds the provider-specific JSON body** — Anthropic's `system` + `messages`, or OpenAI Chat's `messages` array, or OpenAI Responses' `input`.
3. **`Transport::post`** applies the shared safety rules: HTTPS check, rate-limit sleep, `Authorization`/`x-api-key` header marked sensitive, retry-on-503 with backoff.
4. The response is a **streamed SSE body**. The adapter **folds** the events as they arrive: text chunks are concatenated, tool-call fragments are stitched together, token counts are recorded, the stop reason is captured.
5. At the end, the fold returns a **`ChatResponse`** — the same four-field shape that the session loop expects.

### What the loop gets back

```rust
ChatResponse {
    message: Message { role: Assistant, content: [
        ContentPart::ToolUse { id: "toolu_01", name: "summarize_scope", input: {} }
    ]},
    stop_reason: StopReason::ToolUse,
    usage: Usage { input_tokens: 612, output_tokens: 18 },
    model: "claude-sonnet-4-5",
}
```

Four fields: the message, the stop reason (`ToolUse`), the token count, and the model that produced it. The loop:
- records the usage in the session store,
- runs `summarize_scope` through the operation registry ([Chapter 13](13_operation_registry_and_capability_policy.md)),
- feeds the tool result back in,
- calls `provider.complete(...)` again for turn 2.

Nothing changes on the loop side if the operator later swaps `primary` from Anthropic to OpenAI Chat. The next session just gets a different `Arc<dyn Provider>` from the router — and the loop can't tell the difference.

## Under the hood: what a single `complete()` call looks like

Here's the timeline for the first turn of the refund-totals worker, from the loop's point of view.

```mermaid
sequenceDiagram
    participant L as Session Loop
    participant A as Anthropic Adapter
    participant T as Transport
    participant AN as Anthropic API
    participant S as Session Store

    L->>A: complete(request, cancel, deltas)
    A->>A: build body (system + messages + tools)
    A->>T: run(async closure)
    T->>T: rate limit + HTTPS check
    T->>AN: POST /v1/messages (stream)
    AN-->>T: SSE: message_start, content deltas
    T-->>A: fold each event (text, tool_use, usage)
    AN-->>T: message_stop
    T-->>A: fold.finish() → ChatResponse
    A-->>L: Ok(ChatResponse)
    L->>S: record_usage(612, 18) + log message
```

Step by step:

1. **The loop calls `complete`.** Four arguments, one line of code, no provider-specific knowledge.
2. **The adapter builds the wire body.** Anthropic's format expects `system` at the top level and `messages` with explicit `role` and `content` arrays. The adapter also coalesces adjacent same-role messages (because Anthropic's API requires alternating roles — a quirk the shared `coalesce` helper normalizes).
3. **The transport applies its rules.** A rate-limit slot is acquired (may sleep). The URL is validated. Headers are built — with `x-api-key` set to the `Secret`'s value and marked sensitive so it never appears in error logs.
4. **The POST goes out.** On success, the transport hands back a `reqwest::Response` whose body is an SSE stream.
5. **The adapter folds the stream.** Each SSE event (`content_block_delta`, `message_delta`, `message_stop`) is parsed and folded into a running response builder. Text deltas are *also* forwarded into the `DeltaSink`, so the TUI can display them live.
6. **The fold returns a `ChatResponse`.** The shared shape, regardless of provider — with the assistant message, the stop reason, the token usage, and the model id.
7. **The loop stores the usage.** `record_usage` writes the token counts into the session row from [Chapter 12: Agent Session Loop](12_agent_session_loop.md). The transcript logs the assistant message.
8. **The loop reads `stop_reason`.** It's `ToolUse`, so it runs the tool via the operation registry ([Chapter 13: Operation Registry and Capability Policy](13_operation_registry_and_capability_policy.md)), then loops back to *step 1* for turn 2.

There's no "error protocol" for the loop to invent — if the transport gave up after retries, the adapter returns `LlmError`, and the `From<LlmError> for CoreError` conversion turns it into the appropriate `CoreError` class (a `Timeout` stays `Timeout`, a `Cancelled` stays `Cancelled`, everything else becomes `Provider`). The session loop already knows how to handle those — from [Chapter 12](12_agent_session_loop.md).

## Deep dive into the code

Now the files that make it work. Seven small files, each with one job.

### `crates/arustex-llm/src/lib.rs` — the shared shapes and the trait

This is the chapter's "contract file". It defines the `Provider` trait, `ChatRequest`, `ChatResponse`, `Message`, `ContentPart`, `Usage`, `StopReason`, and `LlmError`.

Two helpers here are worth noticing.

**`Message::text()`** concatenates the `Text` parts of a message:

```rust
pub fn text(&self) -> String {
    self.content.iter()
        .filter_map(|p| match p { ContentPart::Text { text } => Some(text.as_str()), _ => None })
        .collect::<Vec<_>>().join("")
}
```

Small thing, but enormously useful — the adapters use it to flatten an assistant's text for the wire, and the tests use it to check what the mock said.

**`coalesce(messages, tool_as_user)`** — the role-merging helper:

```rust
for m in messages {
    let role = if tool_as_user && m.role == Role::Tool { Role::User } else { m.role };
    match out.last_mut() {
        Some(last) if last.role == role => last.content.extend(m.content.iter().cloned()),
        _ => out.push(Message { role, content: m.content.clone() }),
    }
}
```

It merges consecutive messages of the same role into one. Why? Because **Anthropic's API rejects two `user` messages in a row**. If the loop sends back-to-back tool results, they need to be *merged* into a single `user` message with two `tool_result` parts. This is a provider-specific quirk — and the shared helper lets every adapter that needs it (only Anthropic, today) reuse the same code.

**`estimate_tokens(chars)`** is a small heuristic — `chars / 4` (rounded up) — used to budget before a request. It's rough but fast; the *actual* token count comes back in `Usage` after the call.

### `crates/arustex-llm/src/http.rs` — the shared transport

The `Transport` struct, the `RateLimiter`, and the retry/backoff logic all live here.

**RateLimiter** — the class we saw in action. Its `acquire(cancel)` method:

```rust
let wait = { /* reserve a slot and compute wait */ };
if wait.is_zero() { return Ok(()); }
tokio::select! {
    () = cancel.cancelled() => Err(LlmError::Cancelled),
    () = tokio::time::sleep(wait) => Ok(()),
}
```

Two things: **reserve the next slot before sleeping** (so concurrent callers stay spaced), and **always select on the cancel token** (so a cancelled session doesn't keep sleeping).

**post** — the retry loop. Simplified:

```rust
loop {
    self.limiter.acquire(cancel).await?;
    let result = match self.client.post(&url).headers(...).json(body).send().await {
        Ok(r) if r.status().is_success() => return Ok(r),
        Ok(r) => error_from_response(r).await,       // 4xx/5xx → LlmError
        Err(e) if e.is_timeout() => LlmError::Timeout(...),
        Err(e) => LlmError::Transport(without_url(&e)),
    };
    if !result.is_retryable() || attempt >= self.max_retries { return Err(result); }
    attempt += 1;
    tokio::time::sleep(backoff(attempt, &result)).await;
}
```

The pattern: **try → classify → either return or retry with backoff**. Note the `without_url` helper — error messages *never expose the endpoint URL* (which might contain a path segment or query string that hints at the API key).

**backoff** — the delay calculation:

```rust
if let LlmError::Http { retry_after: Some(d), .. } = err {
    return (*d).min(Duration::from_secs(60));   // honor Retry-After
}
let base = Duration::from_millis(500) * 2u32.saturating_pow(attempt.min(6));
let jitter = /* up to 250 ms */;
(base + jitter).min(Duration::from_secs(20))
```

Two branches: if the server said *when* to retry (`Retry-After`), use that; otherwise exponential backoff with jitter. Jitter is important — without it, ten sessions that all hit a 503 at the same instant would all retry at the same instant too, and hammer the server again.

**for_each_event** — the SSE-reading helper:

```rust
loop {
    let chunk = resp.chunk().await?;
    let Some(chunk) = chunk else { break };
    for event in parser.feed(&chunk)? {
        if !f(event)? { return Ok(()); }
    }
}
```

Read the stream chunk by chunk, feed each chunk into the `SseParser` (see below), and pass each *complete* event to the callback. Returning `false` from the callback stops early — which is how the adapter signals "I saw `message_stop`, I'm done".

### `crates/arustex-llm/src/sse.rs` — the SSE parser

The `SseParser` is a **streaming** parser — meaning it can be fed arbitrary chunks of bytes (half a line, a line plus a bit, a whole line, three lines) and it will buffer until it has a complete `SseEvent`. It follows the Server-Sent Events spec:

- Lines are separated by `\n` (or `\r\n`).
- Blank lines separate events.
- `event: foo` sets the event name.
- `data: bar` adds a data line (multiple `data:` lines are joined with `\n`).
- `:comment` lines are ignored (they're only used for keepalive pings).
- A running byte count enforces `max_event_bytes` — a hostile stream can't buffer forever.

The parser is deliberately simple — about 80 lines — so there's no chance of subtle spec-compliance behavior surprising a beginner.

### `crates/arustex-llm/src/router.rs` — the router and `build_provider`

We've already seen `ProviderRouter`. One more function here deserves a look — **`build_provider`** — the entry point that turns a `ProviderSettings` into an `Arc<dyn Provider>`:

```rust
if s.kind != ProviderKind::Mock && s.api_key.as_ref().is_none_or(Secret::is_empty) {
    let local = s.base_url.as_deref().is_some_and(|u| u.starts_with("http://127.0.0.1") || u.starts_with("http://localhost"));
    if !local {
        return Err(LlmError::Config(format!("provider {} has no API key", s.name)));
    }
}
```

Read it in plain English: **a non-mock provider with no API key is refused — unless it's talking to a local endpoint** (like a self-hosted compatible server on `127.0.0.1`). This is the last line of defence against a config bug that leaves someone hitting the real OpenAI endpoint with no credentials: it fails loudly *at build time* instead of sending a mystery 401 mid-session.

After that check, a small match on `s.kind` calls the right constructor:

```rust
ProviderKind::Anthropic => Arc::new(AnthropicProvider::new(
    &s.name, &s.model, s.api_key.clone(),
    http("https://api.anthropic.com"), s.context_window,
)?)
```

Everything about who *this* provider is (name, model, key, URL) is decided *here*, not in any workflow. Once the `Arc<dyn Provider>` exists, it's a fixed thing — the router can't reassign it to a different endpoint later.

### `crates/arustex-llm/src/anthropic.rs` — one adapter under the microscope

The most instructive adapter to walk through is Anthropic's, because its wire format is *noticeably* different from the standard shape.

**Building the request body** (`body(&self, req)`): the `system` field is lifted *out* of `messages` and placed at the top level of the JSON body (Anthropic doesn't accept a `system` message inside `messages`). Then `messages` is built from *coalesced* messages — because Anthropic rejects consecutive same-role entries. The `coalesce(&req.messages, true)` call handles that. Tools are remapped:

```rust
body["tools"] = req.tools.iter()
    .map(|t| json!({"name": t.name, "description": t.description, "input_schema": t.input_schema}))
    .collect();
```

**Folding the response** (`Fold::apply(event, sink)`): Anthropic's stream is a series of typed events. The fold opens *blocks* (text, tool_use) by index, appends deltas to them, and closes them when `message_stop` arrives:

```rust
match kind {
    "content_block_start" => { /* create Text or Tool block */ }
    "content_block_delta" => { /* append text OR partial_json */ }
    "message_delta" => { /* capture stop_reason + output_tokens */ }
    "message_stop" => { self.done = true; return Ok(false); }
    "error" => { /* ... */ }
}
```

That match is the adapter's real work: **turning Anthropic's event stream into a `ChatResponse`**. When `message_stop` arrives, `fold.finish()` maps the block list into `ContentPart`s and normalizes the stop_reason from Anthropic's names (`end_turn`, `tool_use`, `max_tokens`) into ARUSTEX's shared `StopReason` enum.

No surprises. That's the whole adapter.

### `crates/arustex-llm/src/openai_chat.rs` — the "diff" adapter

OpenAI Chat's job is a bit different because the wire format *does* have a `system` role, *does* have a `tool` role, and *does* use a "flat" tool call (no content blocks — just a top-level array on the assistant message). The adapter:

- Puts `system` as the first `messages` entry.
- Packs each `ToolUse` as `"tool_calls"` on the assistant message.
- Sends each `ToolResult` as a `role: "tool"` message with `tool_call_id`.
- Chooses `max_completion_tokens` for the official endpoint and `max_tokens` for compatible others (a small real-world quirk).

Folding OpenAI's stream uses a *`BTreeMap<u64, (id, name, args)>`* — because OpenAI sends tool call deltas *interleaved by index*, and the fold needs to reassemble each call's argument fragments. Same output shape on the other end: a `ChatResponse`.

### `crates/arustex-llm/src/openai_responses.rs` — the "new API" adapter

The OpenAI Responses API is a different surface (2025+) with a different shape:

- `input` instead of `messages` (a flat array of typed items).
- `instructions` instead of `system`.
- `store: false` (ARUSTEX keeps its history; the API doesn't).
- Different event names: `response.output_text.delta`, `response.output_item.added`, `response.completed`.

The adapter maps the *shared* `Message`/`ContentPart` shape into these flat typed items:

```rust
(Role::User, ContentPart::Text { text }) => json!({
    "type": "message", "role": "user",
    "content": [{"type": "input_text", "text": text}],
})
```

Note the `input_text` vs `output_text` distinction for user vs assistant messages — a small quirk the adapter hides. Folding is similar in spirit to OpenAI Chat's, but the fold waits for **`response.completed`** to read the full `output` array from the final event — because that's where the Responses API puts its finalized items.

That's a *lot* of provider-specific detail, and it lives entirely inside one file — so no other part of ARUSTEX ever needs to know.

### `crates/arustex-llm/src/mock.rs` — the "no electricity" provider

We saw `MockProvider` above. Two things to remember:

- It calls **`summarize_scope`** on the first turn, then **`submit_result`** (with a synthesized value from the schema) once a tool result has come back.
- Its `sample_for_schema` helper produces a value that satisfies `required` and matches `enum`/`const` — so a smoke test *always* passes validation.

And `ScriptedProvider` — the perfect test double. Its `complete` is three lines:

```rust
self.requests.lock()?.push(request.clone());
self.responses.lock()?.pop_front()
    .unwrap_or_else(|| Err(LlmError::Provider("script exhausted".into())))
```

Read the test's `requests()` after a run and you can assert *exactly* which calls the loop made — how many turns, which tools, in what order. That's how [Chapter 12's `AgentRunner`](12_agent_session_loop.md) gets tested without ever hitting the network.

## Putting it all together: the refund-totals worker, one last time

Let's walk through the *entire* provider layer for the refund-totals use case, from config file to `ChatResponse`.

1. **The operator's config** (from [Chapter 10: Configuration and Secret References](10_configuration_and_secret_references.md)) says the default provider is named `primary`, kind `anthropic`, model `claude-sonnet-4-5`, key from `{ env = "ARUSTEX_ANTHROPIC_API_KEY" }`.
2. **`arustex daemon` starts.** `config::load` resolves the `SecretRef` → a `Secret("sk-…")`. `Daemon::build` calls `build_provider(ProviderSettings { … })`, which:
   - validates the key exists,
   - calls `AnthropicProvider::new(name, model, key, http("https://api.anthropic.com"), context_window)`,
   - checks `Transport::new` for HTTPS-only,
   - attaches a `RateLimiter::per_minute(60)`,
   - wraps the provider in `Arc`.
3. **`router.insert(provider, default = true)`** puts it in the router under the name `primary`.
4. **The scheduler** (from [Chapter 11](11_scheduler_and_leased_work_queue.md)) pulls `router.get(None)` — because the worker wants the default provider — and hands the `Arc<dyn Provider>` to `AgentRunner::run` (from [Chapter 12](12_agent_session_loop.md)).
5. **Turn 1.** The loop calls `provider.complete(&request, &cancel, deltas)`. The adapter builds a body, the transport posts to `https://api.anthropic.com/v1/messages`, the SSE stream is folded into `ChatResponse { message: [ToolUse(summarize_scope)], stop_reason: ToolUse, usage: {612, 18}, model: "claude-sonnet-4-5" }`.
6. **The loop runs the tools via the registry** (from [Chapter 13](13_operation_registry_and_capability_policy.md)) — the same 7 tools the registry offered — and continues to turn 2.
7. **Later, the operator edits config** to switch `primary` to an OpenAI Chat provider. Next session's `build_provider` produces an `OpenAiChatProvider` and the router swaps it in. The `AgentRunner` *doesn't change a single line*. It calls `complete` the same way, gets a `ChatResponse` the same way, submits the same way.
8. **A rogue record tries a prompt injection.** The requested tool name is checked against the *operation registry*'s 9-tool list — before the model call *or after*, the answer is the same: **no shell, no HTTP, no filesystem**. The provider layer never even sees the malicious request as valid; it was filtered out of the tool list at turn 0.

Nine steps, one clean handoff from config → adapter → model → response → back to the loop. The workflow code never wrote a URL. It never read a secret. It never picked an adapter. It just said *"please complete this request"* — and the adapters did the rest, under the same safety rules every provider inherits.

## Summary

In this final chapter you learned about the **model provider adapters and router** — the piece that lets ARUSTEX talk to Claude, GPT, or a mock through one standard plug:

- **`Provider`** is a small trait — `name`, `model`, `context_window`, and one method, `complete`. Every backend implements it, and the rest of ARUSTEX depends *only* on the trait.
- **`ChatRequest` and `ChatResponse`** are the shared shapes. Four fields in, four fields out — message, stop reason, usage, model. Every provider's wire format is squeezed through them by an adapter.
- **Four adapters** today: **Anthropic**, **OpenAI Chat**, **OpenAI Responses**, and **Mock**. Same trait, wildly different wire formats. Each lives in its own file and translates *to and from* the shared types.
- **`Message` and `ContentPart`** are the conversation vocabulary. **`ToolUse`** (with `id`, `name`, `input`) and **`ToolResult`** (with the matching `tool_use_id`) travel as data — never as instructions to the model.
- **Streaming is split in two.** The folded `ChatResponse` is authoritative; the `DeltaSink` (`Text` / `ToolCall`) is optional, `try_send`-only, for the TUI's live transcript. Every provider still has to assemble a complete response — deltas are a courtesy, not a contract.
- **Token `Usage` and normalized `StopReason`** let the loop budget and branch without knowing which provider answered.
- **The shared `Transport`** is what every real adapter inherits — HTTPS-only (except loopback) is checked at construction, redirects are disabled, a per-provider `RateLimiter` spaces requests evenly, retries use exponential backoff with jitter (honoring `Retry-After`), two timeouts bound the whole call, and the `CancellationToken` is checked at every wait.
- **`ProviderRouter`** holds the operator's configured providers by name plus a default. `get(None)` returns the default; `get(Some("unknown"))` returns a `Config` error. **Workflows never choose an endpoint** — the router and the operator's config do.
- **`build_provider`** refuses non-mock providers with no key (except loopback) at build time, so a config typo fails before any session runs.
- **`MockProvider` and `ScriptedProvider`** implement the same trait with no network, making the whole session loop testable end-to-end. The mock always calls `summarize_scope` then submits a valid `submit_result` — guaranteed to pass `validate_result`.
- **The `Secret` (from [Chapter 10](10_configuration_and_secret_references.md)) is unwrapped once**, in the adapter constructor, at the exact point where the header value is built — and nowhere else. `Debug`, `Display`, and `Serialize` on a `Secret` still print `[redacted]`.

And with that, we've closed the loop on the refund-totals task from [Chapter 1](01_domain_model_and_provenance.md) all the way through:

- **Records** come in through a redacting mailroom ([Chapter 4](04_record_ingestion_and_redaction.md)).
- **Tasks and findings** carry provenance stamps ([Chapter 1](01_domain_model_and_provenance.md)).
- **Generated findings stay pending** until an operator confirms them ([Chapter 5](05_findings_approvals_and_operator_review.md)).
- **Coverage** is a count of closed anchors on the exploration graph ([Chapter 6](06_graphs_and_review_coverage.md)).
- **Reports and notifications** carry references, never record bodies ([Chapter 7](07_reports_and_telegram_notifications.md)).
- **Everything lives in one PostgreSQL store** with transactions that commit changes and events together ([Chapter 8](08_postgresql_store_and_repositories.md)).
- **The TUI stays in step** via a corkboard of numbered events ([Chapter 9](09_durable_events_and_live_sync.md)).
- **The daemon** starts from a strict config file that never holds a secret in plaintext ([Chapter 10](10_configuration_and_secret_references.md)).
- **The scheduler** plans, leases, and recovers work without double-filing anything ([Chapter 11](11_scheduler_and_leased_work_queue.md)).
- **The agent session loop** runs one bounded conversation with explicit outcomes and a fixed completion form ([Chapter 12](12_agent_session_loop.md)).
- **The operation registry** offers exactly nine strict tools, gated by role badges ([Chapter 13](13_operation_registry_and_capability_policy.md)).
- **The providers** translate the conversation into each model's language under one shared set of safety rules ([Chapter 14](14_model_provider_adapters_and_router.md) — this chapter).

You've now got the whole picture: how the operator stays in control, how untrusted text gets scrubbed, how changes are audited, and how the model — powerful, unpredictable, potentially misled — stays on a short leash the whole way through.

Thank you for following along. Welcome to ARUSTEX.

