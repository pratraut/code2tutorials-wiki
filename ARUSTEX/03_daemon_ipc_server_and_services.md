# Chapter 3: Daemon, IPC Server and Services

In [Chapter 2: TUI State Machine and Sanitized Rendering](02_tui_state_machine_and_sanitized_rendering.md), the TUI's `App` produced little to-do slips called `Request`s and handed them to a runtime. The runtime "sent them somewhere" and waited for `Response`s to come back. Now we're going to follow those slips to the *other end of the wire* and meet the thing that answers them.

This chapter is about the **middleman**: the daemon that owns all the real work, the **IPC server** that opens a private door for clients, the **Services** type that turns requests into domain actions, and the **Client** library that lets any program talk to the daemon safely.

We'll use a very concrete example throughout: **the operator presses a key in the TUI, and a task gets created.** By the end, you'll be able to trace that key press all the way into PostgreSQL and back.

## Why we need a middleman

Picture the alternative: the TUI talks *directly* to the database and to the model providers. What goes wrong?

- Two TUIs open at once would fight over the database and the scheduler.
- The operator's terminal would need database credentials and model API keys — a lot to leak if you mistype `cat config.toml`.
- Long-running work (a model session) would be tied to a window. Close the terminal, kill the work.
- There's nowhere to enforce "only one scheduler is leasing work at a time".

So ARUSTEX puts one long-lived process in charge: the **daemon**. Everything that matters happens there. The TUI and CLI are **clients** — thin front-ends that ask the daemon questions and receive its answers and announcements.

### The intercom analogy

Think of a private building intercom system:

- **The client** is a handset in an apartment. It has a list of **numbered buttons** (the request kinds) and a small speaker for **announcements**.
- **The IPC server** is the switchboard in the lobby. It **verifies** that the caller is allowed in, takes the button press, and routes it to the right department.
- **Services** is the department that actually **does the thing** (creates the task, records a finding, generates a report).
- **Announcements** — "the fire alarm was tested", "task 42 finished" — flow on a **separate channel**, so they don't get tangled up with "I pressed button 7, where's my answer?".

That's the whole architecture in one image.

## One binary, many modes

ARUSTEX ships as a **single executable**. Depending on the arguments you give it, it plays a different role:

| Command | What it does | Touches the socket? | Touches the database? |
|---------|--------------|---------------------|-----------------------|
| `arustex` or `arustex tui` | Open the terminal interface | Yes (client) | No |
| `arustex daemon` | Run the daemon in the foreground | Yes (server) | Yes |
| `arustex config validate` / `show` | Inspect configuration | No | No |
| `arustex db migrate` / `status` / `backup` | Schema maintenance | No | Yes |
| `arustex import records --file ...` | Import records | No | Yes |
| `arustex doctor` | Check config, providers, database, daemon | Yes (a tiny client) | Yes |

It's one binary playing many roles, like a swiss-army knife. Here's the enum that describes the choice:

```rust
enum Command {
    Tui, Daemon, Doctor,
    Config(ConfigCmd), Db(DbCmd), Import(ImportCmd),
}
```

No command means `Tui`, so typing `arustex` opens the terminal interface. Typing `arustex daemon` starts the switchboard.

Notice that `import` and `db` talk to PostgreSQL **directly**, without a daemon. That's deliberate: operator maintenance commands should still work even if the daemon is down. They just need the database.

## The big picture

Before we zoom into each part, here's the cast of characters the daemon assembles:

```mermaid
flowchart LR
    Cfg[Config] --> D[Daemon]
    D --> Store[(PostgreSQL)]
    D --> Router[Provider Router]
    D --> Sched[Scheduler]
    D --> Srv[IPC Server]
    D --> Notif[Notifier]
    Srv --> Svc[Services]
    Svc --> Store
    Svc --> Sched
```

Every arrow here is something the daemon *holds a handle to*. The daemon itself doesn't do much — it just glues these parts together, starts them, and shuts them down cleanly when it's told to stop.

## 1. The daemon: the switchboard operator

The daemon is a struct that **composes** everything else. `Daemon::build` connects to the database, checks it's migrated, builds the provider router, builds the scheduler, creates the `Services` value and binds the IPC socket. That's a long function, but each line does one obvious thing. Here's the shape:

```rust
pub struct Daemon {
    pub store: Arc<Store>,         // shared database handle
    pub scheduler: Option<Arc<Scheduler>>,
    pub services: Arc<Services>,   // request handler
    pub server: Server,            // bound socket, ready to serve
    shutdown: CancellationToken,   // "please stop" button
    // ... plus the loaded config
}
```

`Arc` here means "shared, read-only handle". All the parts get the *same* store and the *same* shutdown button. That's how "Ctrl-C once" can stop everything at the same time.

### What `Daemon::run` actually does

`run` starts every component and then waits:

1. Record a `DaemonStarted` event in the store. (Remember provenance from [Chapter 1](01_domain_model_and_provenance.md)? This is the same idea — events carry history.)
2. Log where the socket is listening.
3. Spawn the **IPC server** on the socket.
4. Spawn the **notifier** (drains the notification outbox to Telegram).
5. Spawn a **retention loop** (purges expired records and orphan attachments every hour).
6. Spawn the **scheduler** if enabled (leases work and runs model sessions).
7. Wait for the `shutdown` token to fire.
8. When it fires, wait for each task to finish, then close the store.

That last pattern — a `CancellationToken` as a "please stop" button — is how ARUSTEX makes graceful shutdown easy. Any loop that might run for a while selects on `shutdown.cancelled()` and exits cleanly when it fires. Signals (SIGINT, SIGTERM) just cancel that one token, which is what `install_signal_handlers` does.

## 2. The socket: a private line with a doorman

The daemon listens on a **Unix domain socket** — a file on disk that behaves like a network connection, except only processes on the same machine can reach it. That's a big security win: no TCP port, no firewall rules, no eavesdropping from another host.

But "only the same machine" isn't enough. What if another user on the same machine tries to connect? So ARUSTEX hardens the socket at three levels:

1. **The directory is private.** `prepare_dir` creates the socket's parent directory with mode `0700` (only the owner can list it), and it *refuses* to use a directory that another user owns or that others can write to.
2. **The socket file is private.** After binding, the daemon sets its permission to `0600` (only the owner can connect).
3. **Every connection is checked.** After accepting a connection, the server reads the **peer credentials** — the actual OS user ID of the process on the other end — and rejects anything that isn't the daemon's own user.

Here's the third check in its simplest form:

```rust
let peer = stream.peer_cred()?.uid();
if peer != self.uid {
    tracing::warn!("rejected connection from another user");
    continue;
}
```

Two lines: read the caller's UID, compare. If it doesn't match, log and close.

The client side does the mirror image: before connecting, `check_socket_owner` looks at the socket file and refuses if it's owned by someone else. That prevents a client from accidentally talking to an *impostor* socket planted by another user.

### A stale socket, or a live one?

What if the daemon crashed last time and left the socket file behind? `Server::bind` handles that:

- Try to connect.
- If the connect succeeds → a daemon is *already running* → refuse to start (return `Conflict`).
- If the connect fails → the file is **stale** → delete it and bind fresh.

That's why "the daemon is already running" produces a clean error instead of a mysterious bind failure.

## 3. The protocol: numbered buttons and replies

Now the interesting part: what does a client *say* to the switchboard?

The wire format is **newline-delimited JSON**. That means:

- Each message is one **line of JSON**.
- A newline (`\n`) marks the end of a message.
- There's no binary framing to get wrong.
- You can inspect the traffic with any text tool.

Every client-to-server message is a `ClientFrame`:

```rust
pub struct ClientFrame {
    pub v: u16,        // protocol version, currently 1
    pub id: u64,       // this request's own number
    pub request: Request,  // which "button" was pressed
}
```

Three fields, three jobs:

- **`v`** — the protocol version. If a client speaks version 2 and the daemon speaks version 1, the client gets a clear error instead of garbled behavior.
- **`id`** — the request's own number. The response will echo it back.
- **`request`** — the actual request (`Ping`, `CreateTask`, `ListRecords`, …).

### Why request IDs?

Because an IPC connection can have **many requests in flight at once**. Suppose the TUI fires off `Dashboard` and `ListTasks` back-to-back. Their answers may come back in any order. How does the client know which is which? By the `id`:

- Client sends request `id=7`.
- Client sends request `id=8`.
- Daemon answers `id=8` first.
- Client's pending-reply table says "8 belongs to whoever asked; 7 is still waiting".

Without IDs, every request would have to wait for its own response before the next one could even start. That would make the UI feel sluggish.

### The response echo

The server-side frame can be one of three kinds:

```rust
pub enum ServerFrame {
    Response { v: u16, id: u64, result: Result<Response, WireError> },
    Event    { v: u16, event: EventEnvelope },
    Resync   { v: u16, latest_seq: i64 },
}
```

All three carry `v`, so both sides stay honest about versions.

- **`Response`** echoes `id` and carries either the answer or a `WireError`.
- **`Event`** is an announcement — something happened, no one asked. The client may receive these at any time after subscribing.
- **`Resync`** is a special announcement: "you fell behind, take a fresh snapshot and resubscribe". More on this in a moment.

### Errors cross the wire cleanly

`WireError` is a tiny struct — an `ErrorCode` and a `message`. That's the same `ErrorCode` you saw in [Chapter 1](01_domain_model_and_provenance.md). So a `Conflict` means "illegal state move", a `Denied` means "policy said no", and both survive the trip intact. Both sides can rebuild a `CoreError` from the pair.

That keeps one promise from Chapter 1 alive: **every layer speaks the same error language**.

### Limits and strictness

Two small rules keep the protocol from being a foothold for bugs:

- **Frame size limit.** A single frame is at most 1 MiB (`MAX_FRAME_BYTES = 1024 * 1024`). Oversized frames are rejected with `LimitExceeded`, and the offending connection is closed.
- **Unknown fields are rejected.** `ClientFrame` has `#[serde(deny_unknown_fields)]`, so `{"v":1,"id":1,"request":{"method":"ping"},"admin":true}` fails to parse. There's no way to smuggle extra privileges into a request.

There's an active test for both: unknown methods (`run_shell`), wrong versions (`v:9`), and extra fields are all answered with an error, and the connection stays usable for valid requests after that.

## 4. The server: doors, queues, and subscribers

Now that we know what's said on the wire, what does the *server* do with it?

The IPC server runs one main loop that accepts connections. Each accepted connection becomes its own little task, with a semaphore capping the total to `max_clients`. When the cap is hit, the server sends one `Unavailable("too many clients")` frame to the newcomer and closes it — a fast, honest rejection instead of a mysterious hang.

Each connection has **two halves**:

- **The reader** parses frames from the socket.
- **The writer** drains an **outbox** (a bounded queue of strings) into the socket.

The outbox is what makes backpressure concrete. If a client is slow to read, its outbox fills up. When that happens, the server has a decision to make: wait forever (bad — the daemon would be stuck), or disconnect (better — the client clearly isn't listening). The code picks the latter with a **timeout** on the enqueue:

```rust
if tokio::time::timeout(self.timeout, self.tx.send(line))
    .await
    .map_or(true, |r| r.is_err())
{
    tracing::warn!("client did not drain responses; disconnecting");
    self.cancel.cancel();
}
```

If the queue doesn't accept the message within `request_timeout`, that connection is cancelled. Every other client keeps working normally.

### What happens on each incoming frame

For a normal request, the reader does a small, fixed sequence:

1. **Read one line**, up to the size limit.
2. **Decode** it with `ipc::decode_client`. If it's malformed, **answer once** with an error and **keep the connection open** — a typo isn't a crime.
3. **Dispatch** it: if it's `Subscribe`, start the event stream; otherwise call `services.handle(caller, request)`.
4. **Wrap the result** in a `Response` frame and enqueue it on the outbox.

Requests run with a **timeout** (`request_timeout`). If `Services` takes too long, the server converts that into a `Timeout` error and answers anyway — better a clear "timed out" than a silently stuck client.

### Subscribe: replay, then live

`Subscribe` is the special one. It doesn't run a domain action; it starts a **stream**. The server does four things, in this order:

1. **Open a live subscription first**, so nothing that happens next is missed.
2. **Read the latest stored event sequence number.**
3. **Reply `Subscribed { latest_seq }`** so the client knows how far it's caught up.
4. **Replay stored events after the client's `after_seq`**, then **forward live events** into the outbox.

Order matters: subscribing to the live stream *before* reading the tail means no event slips through the gap between "I've caught up" and "start listening".

If a subscriber falls too far behind — the outbox is full, or the broadcast channel says it lagged — the server doesn't try to catch them up. It sends a single **`Resync`** frame with the current sequence number and closes the stream. The client is expected to take a **fresh snapshot** of the data it cares about and resubscribe from `latest_seq`. That's the same idea as a "you missed 10,000 messages; reload from the top" hint.

Replay itself is **paged** — up to 1000 events per database query. If a client is more than `MAX_REPLAY` (50,000) events behind, the server skips replay entirely and sends `Resync` straight away. It's cheaper to send one fresh snapshot than 50,000 tiny deltas.

## 5. Services: the translator

Here's where the wire protocol finally meets the domain model. **`Services` is a plain Rust struct with one method**: `handle(&self, caller, request) -> CoreResult<Response>`.

"Plain" is the key word. `Services` doesn't know about sockets, framing, or outboxes. It receives a `Request` and a **caller** (the verified peer), calls into the store and scheduler, and returns a `Response`. That means you can call `Services::handle` directly from a test, without a socket, without a client, without a daemon — just a store.

That's exactly what `crates/arustex-app/tests/app_pg.rs` does. The `Services::new(...)` line in that test gives you a version with no scheduler and no real providers, and you can ask it whatever you like.

### Caller identity becomes provenance

The `caller` is tiny:

```rust
pub struct Caller { pub uid: u32 }
impl Caller {
    pub fn actor(&self) -> String { format!("operator:uid{}", self.uid) }
}
```

It carries the OS UID of the caller. `actor()` turns it into a stable, human-readable label like `"operator:uid1000"`. That string gets passed into every write — `create_task(..., &caller.actor())`, `set_finding_status(..., &caller.actor())` — so the **provenance** stored with each change says exactly *which Unix user* did it.

Remember from [Chapter 1](01_domain_model_and_provenance.md) that provenance is how the domain stops model output from being mistaken for verified data? This is the human side of that: we know *which human* did a thing because the socket told us.

### A tiny slice of handle()

Here's the very top of `handle`. Every arm is one small, obvious translation from "a wire request" to "a domain call":

```rust
Ok(match request {
    Request::Ping => Response::Pong,
    Request::CreateTask { task } => {
        let created = s.create_task(&task, &caller.actor()).await?;
        Response::Task(Box::new(s.task_detail(created.id).await?))
    }
    // ... the rest of the request kinds
})
```

Two things to notice:

- **`Ping`** is a liveness check. It's the simplest possible arm: return `Pong`. It lets `arustex doctor` say "the daemon is alive" without side effects.
- **`CreateTask`** does the domain work and *then* immediately **re-reads** a rich detail view. The client gets back the task plus its queue counts, coverage, and finding count — not just the bare row. That's why `task_detail(created.id)` is there. It's a deliberate convenience: fewer round trips for the TUI.

Here's the `ControlTask` arm, which does the state-machine dance from Chapter 1:

```rust
Request::ControlTask { id, action } => {
    let task = s.get_task(id).await?;
    let target = action.target(task.status)?;         // state machine check
    let task = s.transition_task(id, target, None).await?;
    if action == TaskAction::Cancel { s.cancel_task_items(id).await?; }
    Response::Task(Box::new(s.task_detail(id).await?))
}
```

`action.target(task.status)?` asks the domain "what should this action move me to?" If the action is **illegal from the current state**, that `?` bubbles up a `Conflict` error — exactly the same `Conflict` that Chapter 1 defined. The whole state machine still runs on the server side, where it can't be bypassed.

### The approval handler: careful by design

`DecideApproval` is more interesting than the others because approving something **applies it immediately** — potentially a real change to a finding's status. So the handler is structured in two phases:

1. Record the decision in the store. If the operator said **no**, stop here.
2. If **yes**, look at `approval.operation`. Currently the only supported operation is `PROPOSE_STATUS_UPDATE`. Parse the proposal, check the finding belongs to the right task, and apply the change.

The proposal is parsed with `#[serde(deny_unknown_fields)]` — same strictness as the protocol. A smuggled field in a stored proposal can't change what gets applied.

And if the apply step fails, `Services` calls `finish_approval(id, false, Some(&e.to_string()))` — the approval is marked *failed* with the reason, rather than silently draining into "applied". The operator can see exactly what went wrong.

### Assistant messages: fire and stream

One arm of `handle` behaves differently from the rest:

```rust
Request::AssistantMessage { task_id, text } => {
    self.assistant(task_id, text).await?;
    Response::Accepted
}
```

The reply is `Accepted`, not the final content. Why? Because an assistant session takes seconds to minutes, and the answer comes back as **`OutputDelta` events** on the event stream — the same stream that carries every other announcement. The client subscribes once and gets the assistant's streaming output for free.

`assistant()` enforces three things before spawning the session:

- **Input size.** The message must be 1..=8 KiB after trimming. Too large → `Invalid`.
- **Availability.** If the scheduler is disabled, return `Unavailable` (not a mysterious crash).
- **Concurrency.** A **semaphore capped at 2** limits how many assistant sessions can run at once. A third message gets `LimitExceeded("the assistant is busy")` instead of starving the regular scheduler.

The session itself runs in a **spawned task** and holds a permit for its whole life. The request handler returns as soon as the session is *started* — not finished.

### What Services does *not* do

Just as importantly: `Services` **does not** look at the socket, **does not** know about `id`s, **does not** encode JSON. All of that belongs to the server. That's the whole point of splitting them. If you wanted to test "does `DecideApproval` apply a finding update?" you don't need to spin up a socket at all — you just call `services.handle(...)` directly.

## 6. The Client: handshake, pending, events

Now the other side of the wire. The **`Client`** type is a small library used by the TUI, `arustex doctor`, and any future front-end. It hides three jobs from the caller:

1. **The handshake** — make sure both sides speak the same protocol.
2. **Pending replies** — send a request, wait for its answer by `id`.
3. **Pushed events** — deliver server announcements to an `mpsc::Receiver<ClientEvent>`.

### Connect and handshake

`Client::connect` does the following, in order:

1. **Check the socket's owner** with `check_socket_owner`. If another user owns the socket, refuse.
2. **Connect** with a timeout. If it fails, the error even nudges you: *"is `arustex daemon` running?"*.
3. **Split** the connection into read and write halves.
4. **Spawn a writer task** that drains an outbound queue to the socket.
5. **Spawn a reader task** that turns incoming lines into responses or events.
6. **Send `Hello { client: name }`** and check the response.

Step 6 is the handshake in miniature:

```rust
match client.request(Request::Hello { client: name.into() }).await? {
    Response::Hello { protocol, server, .. } if protocol == PROTOCOL_VERSION => {
        client.server = server;
    }
    other => return Err(CoreError::invalid(format!(
        "unexpected handshake reply: {other:?}"
    ))),
}
```

If both sides agree on `PROTOCOL_VERSION`, the client stores the server's `server` string (like `"arustex 0.1.0"`) and returns. If the version doesn't match, connect fails **before any real request is sent**. That's why the doctor command can show you a clear message like *"daemon speaks protocol 2, this client 1"* instead of a pile of mysterious errors later.

The `Hello` reply also carries `uid` — the *server's* view of who the client is. Useful for diagnostics; the socket already knows.

### Request: send, wait, or time out

`Client::request` is the heart of the library. It does four short things and then waits:

```rust
let id = self.next_id.fetch_add(1, Ordering::Relaxed);
let line = ipc::encode(&ClientFrame { v: PROTOCOL_VERSION, id, request })?;
let (tx, rx) = oneshot::channel();
self.pending.lock().unwrap().insert(id, tx);
self.tx.send(line).await?;
```

Line by line:

- **Allocate an `id`** from an atomic counter — every request gets a unique number.
- **Wrap it in a `ClientFrame`** and encode it as one line of JSON.
- **Create a one-shot channel** — a tiny async pipe that can be fired once.
- **Store the sender** in `pending`, keyed by `id`.
- **Enqueue the line** on the outbound queue.

The reader task on the other side does the mirror image: when a `ServerFrame::Response { id, result, .. }` arrives, it looks up `id` in `pending`, removes it, and **fires the one-shot**. If nothing is waiting for that `id`, it just logs a debug message.

The final step of `request` is a **timed wait**:

```rust
match tokio::time::timeout(self.timeout, rx).await {
    Ok(Ok(result)) => result.map_err(CoreError::from),
    Ok(Err(_))          => Err(CoreError::Unavailable("connection closed".into())),
    Err(_)              => Err(CoreError::Timeout("the daemon did not answer in time".into())),
}
```

The timeout protects the caller from a stuck daemon. On timeout, `request` removes the `id` from `pending` before returning, so no stale entries accumulate. This is small hygiene that adds up over a long-lived TUI.

### Events and the overflow trick

The reader task also handles `ServerFrame::Event`. Each event is delivered to a **bounded channel** of `ClientEvent`s, which the caller drained in the loop we saw in Chapter 2. The `ClientEvent` type is short:

```rust
pub enum ClientEvent {
    Event(EventEnvelope),   // a normal announcement
    Resync { latest_seq: i64 },   // you fell behind
    Disconnected,                 // socket closed
}
```

When the channel fills up, the client doesn't just drop events silently. It sets an `overflow` flag, and **once there's room again**, it delivers a single `Resync { latest_seq }` instead of the missed events. The caller responds by taking a fresh snapshot and resubscribing — the same recovery path the server uses when a subscriber lags.

That means a slow TUI can't burn unbounded memory, and it can't accidentally lie about "the latest state" either. It gets a clear, correctable signal: *"you missed some; refresh"*.

### Drop = disconnect

`Client` has a tiny `Drop` impl:

```rust
impl Drop for Client {
    fn drop(&mut self) { self.closed.cancel(); }
}
```

Dropping the client cancels its `closed` token, which shuts down both the writer and reader tasks. That's the same pattern the daemon uses — the token is a **local shutdown button** for this one connection. So forgetting a `Client` (or dropping it deliberately) cleans up both tasks.

## The use case, start to finish

Now let's trace our example. The operator presses a key in the TUI that creates a task. Watch the intercom in action:

```mermaid
sequenceDiagram
    participant T as TUI
    participant C as Client
    participant S as IPC Server
    participant V as Services
    participant Store
    T->>C: Request::CreateTask { task }
    C->>S: {"v":1,"id":7,"request":{...}}
    S->>V: handle(caller, request)
    V->>Store: create_task(&task, "operator:uid1000")
    Store-->>V: Task
    V->>Store: task_detail(id) (queue, coverage, findings)
    Store-->>V: TaskDetail
    V-->>S: Response::Task(detail)
    S-->>C: {"v":1,"id":7,"result":{"Ok":...}}
    C-->>T: Response::Task(detail)
    Note over S,Store: Same pair also carries the events
    Store-->>S: DomainEvent::TaskCreated (broadcast)
    S-->>C: ServerFrame::Event
    C-->>T: ClientEvent::Event
```

Step by step:

1. **TUI.** `App::on_key` produces `Request::CreateTask { task }`. The runtime calls `Client::request` on the shared client. No waiting in the UI thread — that happens in a spawned task.
2. **Client.** Allocates `id=7`, stores a one-shot under `7`, sends one line of JSON.
3. **Server.** Reads the line, decodes it, checks `v == 1`, gets the caller's UID, and calls `Services::handle`.
4. **Services.** Creates the task with `actor = "operator:uid1000"`, then reads a rich detail view so the client gets more than just the raw row.
5. **Store.** Writes the task row, and **broadcasts** a `TaskCreated` domain event to any live subscribers.
6. **Server.** Wraps the response in a `ServerFrame::Response` with `id=7` and enqueues it.
7. **Client.** The reader matches the response to the pending entry `7`, fires the one-shot, and `request()` returns.
8. **TUI.** `App::on_response` updates a list, maybe triggers a redraw. Meanwhile, the `TaskCreated` event also arrives via `ClientEvent::Event`, which `App::on_event` uses to mark the Tasks and Dashboard views **dirty** — exactly the machinery from Chapter 2.

Two independent paths, one for **replies** and one for **events**. Same rules as the intercom: pressing button 7 gets you an answer, and announcements come on their own channel. They never collide, because they use different frame kinds.

## Under the hood: where to look in the codebase

If you want to read the code that makes this work, here's the map.

### `apps/arustex/src/main.rs` — the entry point

The `Cli` struct defines global flags (`--config`, `--socket`, `--log-level`) and the `Command` enum we saw above. `main` builds a Tokio runtime, calls `dispatch`, and maps the result to a process exit code.

The **default** when no subcommand is given is `Tui`:

```rust
match cli.command.unwrap_or(Command::Tui) {
    Command::Tui    => tui(g).await,
    Command::Daemon => run_daemon(g).await,
    // ...
}
```

Each branch is a few lines: load config, maybe init logging, then call into the appropriate library. That's why `run_daemon` is so short — the interesting work is in `Daemon::build`, not here.

### `crates/arustex-core/src/ipc.rs` — the protocol

This file defines `PROTOCOL_VERSION`, `MAX_FRAME_BYTES`, `ClientFrame`, `ServerFrame`, `Request`, `Response`, `WireError`, and the encode/decode helpers. If you want to add a new request kind, this is the file you touch first — you add an arm to `Request` and an arm to `Response` (if needed), and then add the corresponding arm in `Services::handle`.

The encode/decode helpers are tiny wrappers around `serde_json` that also enforce the size limit. Three concrete tests in this file — `request_round_trip`, `rejects_wrong_version_and_unknown_fields`, and `errors_cross_the_wire` — pin down the shape of the protocol so it's hard to change by accident.

### `crates/arustex-app/src/server.rs` — the switchboard

`Server::bind` prepares the directory, checks for a stale socket, binds, and sets the `0600` permission. `Server::serve` accepts connections, checks peer credentials, and hands each one off to a `Connection` task.

`Connection::run` is the per-client loop: read a frame, decode it, dispatch it, respond. `subscribe` is the special handler for `Request::Subscribe`, and `lagged` is the recovery path for a slow subscriber. The `Outbox` struct is what wraps the bounded queue and the timeout that disconnects slow clients.

This is a longer file, but it's all one idea repeated: **read a line, decide, write a line**. Once you see the shape, it reads top-to-bottom.

### `crates/arustex-app/src/services.rs` — the domain translator

`Services` is where the wire protocol meets the domain. It owns the `Arc<Store>`, an optional `Arc<Scheduler>`, an `Arc<dyn TaskHooks>`, a `SettingsView`, and the assistant semaphore.

`Services::handle` is the big match over `Request`. Two small, self-contained helpers do the interesting non-trivial work:

- **`decide_approval`** — records the decision and, if yes, applies the operation.
- **`apply_status_update`** — parses the proposal with strict serde, checks the finding belongs to the task, and applies the status change.

The rest of the arms are one-liners into `Store` calls. That's a feature: it means "what does it mean to call `GenerateReport`?" is answered by one statement — a call to `reports::generate_report`, which will make its home in [Chapter 7](07_reports_and_telegram_notifications.md).

### `crates/arustex-app/src/daemon.rs` — the composition root

This file's main job is to *assemble* everything else. `Daemon::build` is the "wire up" function; `Daemon::run` is the "start and wait" function. If you want to change which components the daemon holds, this is the file you edit.

The `CancellationToken` pattern runs through the file: `install_signal_handlers` cancels on SIGINT/SIGTERM, `run_daemon` passes the token into `Daemon::build`, and every long-running loop selects on it. The retention loop is the cleanest example — three lines and one `tokio::select!`:

```rust
loop {
    tokio::select! {
        () = shutdown.cancelled() => return,
        _ = ticker.tick() => { /* purge expired, collect garbage */ }
    }
}
```

### `crates/arustex-app/src/client.rs` — the handset

`Client::connect` performs the socket-owner check, the timeout-guarded connect, the split-and-spawn, and the `Hello` handshake. `Client::request` allocates an `id`, registers a one-shot, sends a line, and waits with a timeout. The reader task turns incoming `ServerFrame`s into either pending-reply fulfilment or `ClientEvent`s.

The `pending` field is an `Arc<Mutex<HashMap<u64, oneshot::Sender<...>>>>` — shared between `request` (inserting) and the reader (removing). That shared table is what makes `id`-based response matching work across many concurrent requests.

If you remember one thing from this file, make it the **`push_event`** helper. When the events channel is full, it sets `overflow`, and later delivers a single `Resync { latest_seq }` when there's room. That one small function is what keeps a slow client from either dropping events silently (wrong) or growing without bound (worse).

## Putting it all together

Let's close with a quick tour of what we covered, tuned for a beginner's memory:

- **The daemon** is a single long-lived process that owns everything interesting: the store, providers, scheduler, IPC server, notifier. `Daemon::build` wires them up; `Daemon::run` starts them and waits for a **shutdown token**.
- **The socket** is a Unix domain socket, hardened three ways: private directory (`0700`), private socket (`0600`), and per-connection **peer credential** checks. Clients mirror this by checking the socket file's owner before connecting.
- **The protocol** is newline-delimited JSON. Each request is a `ClientFrame { v, id, request }`. Each reply is a `ServerFrame::Response { v, id, result }`. Events flow as `ServerFrame::Event`; a lagging subscriber gets `Resync` and is expected to refresh.
- **Request IDs** let many requests be in flight at once. The client keeps a **pending table** keyed by `id`, and each reply fires the right one-shot channel.
- **The protocol version (`v`)** is checked on both ends. A mismatch is refused before any real traffic happens.
- **The server** limits concurrent connections, applies a **bounded outbox** per client, times out slow drains, and enforces a **frame size limit**. Malformed frames get one error response and the connection stays alive; oversized frames close it.
- **`Services`** is the translator — one `handle(caller, request) -> CoreResult<Response>` that maps wire requests to domain calls. It knows nothing about sockets, so it's testable straight from a unit test.
- **`Caller`** carries the peer's OS UID into writes as an **actor string** (`"operator:uid1000"`), which becomes the **provenance** of every change.
- **`Client`** performs the handshake, tracks pending replies by `id`, and delivers server announcements on a separate `ClientEvent` channel — with an overflow-to-`Resync` safety valve and a `Disconnected` signal for the TUI to notice.
- **Graceful shutdown** is a single `CancellationToken`, propagated from signal handlers down to every loop.

You now know how the TUI's slips travel to the switchboard and come back with answers, and how announcements find their way back without colliding with the reply to your button press. The switchboard is the daemon's front door; the department that does the work is `Services`.

In the next chapter, we'll follow one particular kind of request — **importing a record** — as it travels from a JSONL file through validation and **redaction** and into the store. That's where untrusted text gets cleaned *before* it ever enters the system, and where the [Chapter 1](01_domain_model_and_provenance.md) vocabulary (`ContentHash`, `Provenance`, `IngestLimits`) gets its first real workout.

[Chapter 4: Record Ingestion and Redaction](04_record_ingestion_and_redaction.md)

