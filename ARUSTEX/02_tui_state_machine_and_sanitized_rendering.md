# Chapter 2: TUI State Machine and Sanitized Rendering

In [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md) we learned the vocabulary ARUSTEX speaks: `Task`, `Finding`, `Origin`, state machines, and safe-by-construction rules. Now we're going to see that vocabulary on a screen.

## The problem we're solving

Imagine the operator opens ARUSTEX. A hostile CSV has been imported. One record's title contains escape sequences (`\u{1b}[2J`) and a bidirectional override (`\u{202E}`). Another approval is waiting for a decision: if approved, it is applied immediately.

The operator wants to:

1. Browse records without their terminal suddenly clearing or its title changing.
2. Cancel a task, but only after a careful "are you sure?"
3. Approve a change that takes effect the moment they say yes.

These are two different safety problems:

- **Screen safety.** Untrusted text must not be allowed to control the terminal.
- **Action safety.** Risky actions must be confirmed before they happen.

ARUSTEX solves both with one idea: a **state machine behind a glass filter**. Think of a control-room dashboard. Operators navigate views and confirm risky actions; every incoming label is made safe before it reaches the display.

## Three separate jobs

The terminal interface is split into three jobs that never mix:

| Job | Where it lives | What it does |
|-----|----------------|--------------|
| **State** | `app.rs` | What the operator sees and what they can do next. |
| **Socket I/O** | `lib.rs` (the runtime) | Talks to the daemon over a local socket. |
| **Drawing** | `ui.rs` | Renders the state to the terminal. |

Why split them? Because each one becomes very easy to reason about on its own:

- State has **no terminal and no socket**. It's just a big struct that changes when you call methods on it. That makes the entire interaction model unit-testable without ever opening a terminal.
- The runtime doesn't know what "a task" is. It just shuffles `Request` values to the daemon and `Response` values back to `App`.
- The drawing code never decides anything. It takes an `App` and paints characters.

That's the single most important idea in this chapter. Once you see how the split works, the rest is easy.

## 1. The App: one big memory board

`App` is the memory of the whole TUI. It holds:

- which **view** is open (one of nine tabs),
- each view's **list** of items (`List<Task>`, `List<Finding>`, …),
- any open **overlay** (a popup with help, details, a confirmation, or a prompt),
- the **connection status** and the last error message,
- which views are **dirty** (out of date and wanting a refresh).

Because everything is in one struct, you can snapshot it, inspect it in tests, and reason about "the whole screen" as one value.

## 2. Nine views

The main window is a tab bar with nine tabs, addressed by keys `1` through `9`:

```rust
pub enum View {
    Dashboard, Tasks, Sessions, Approvals, Assets,
    Records, Reviews, Reports, Settings,
}
```

`View::ALL` lists them in order. `View::index()` gives the tab position, and `Tab` / `Shift-Tab` move one step left or right. The operator presses `6` and lands on Records; the runtime sends a request for a datasets page and a records page.

The views are like nine pages in a binder. You can only look at one, but the binder remembers the cursor position and page number for each.

## 3. Requests: to-do slips

Here is the key design trick. When a key is pressed, `App::on_key` does **not** send anything. It updates state and returns a list of **requests** — little to-do slips that say "the runtime should ask the daemon for this".

```rust
pub fn on_key(&mut self, key: KeyEvent) -> Vec<Request>
```

The same is true for the other two entry points:

```rust
pub fn on_response(&mut self, response: Response)       -> Vec<Request>
pub fn on_event   (&mut self, envelope: EventEnvelope)  -> Vec<Request>
```

None of them touch the socket. They just decide what the *next* requests should be. The runtime then hands a batch of slips to the daemon.

### Why is this so powerful?

Because state transitions can be tested like this:

```rust
let reqs = app.on_key(key('2')); // press 2
assert_eq!(app.view, View::Tasks);
assert!(matches!(reqs[0], Request::ListTasks { .. }));
```

No terminal, no daemon, no sockets — just "press 2, expect a request to list tasks". That's why `crates/arustex-tui/src/tests.rs` can assert the exact request a key produces.

## 4. Dirty views: a marker on the whiteboard

The daemon pushes events: a task changed status, a finding was recorded, a new approval arrived. Some views on screen are now stale.

So `App::on_event` doesn't fetch anything. It just adds the affected views to `self.dirty`:

```rust
DomainEvent::TaskStatusChanged { .. } => {
    self.dirty.insert(View::Tasks);
    self.dirty.insert(View::Dashboard);
}
```

The runtime has a 400ms ticker. On every tick it calls `App::take_dirty`, which:

- refreshes only the **currently visible** view and the **Dashboard** header,
- leaves hidden views marked dirty until the operator switches to them.

So approvals that are far off-screen don't cause pointless network traffic. When you press `4` to switch to Approvals, `switch()` refreshes it and clears the flag.

Like a whiteboard marker: *this page needs a refresh*. The marker stays until you actually open the page.

## 5. Overlays: careful confirmations and prompts

Some actions are one keystroke away from being applied. Cancelling a task drops queued work. Approving a change applies it **immediately**. That's too important to bind to a single key.

So `App::overlay` can be one of four popups:

| Overlay | What it does |
|---------|--------------|
| `Help` | A reference page; any key closes it. |
| `Detail` | Scrollable read-only text: a task, a record, a report, a transcript. |
| `Confirm` | A yes/no prompt with a `Request` ready to send. |
| `Input` | A single-line text prompt with a purpose. |

When an action needs a confirmation, `App` builds a `Confirm` overlay that holds the request for later:

```rust
self.confirm(
    format!("Cancel task #{id} \"{name}\"? Queued work is dropped. [y/N]"),
    control(TaskAction::Cancel),
)
```

While the overlay is open, **only** the overlay handler runs. Pressing `y` releases the stored request; every other key cancels it safely:

```rust
KeyCode::Char('y') | KeyCode::Char('Y') => vec![*request],
_ => { self.info("cancelled"); Vec::new() }
```

A confirm overlay is like the "press Y to confirm, N to cancel" dialog in a command-line installer. You can't accidentally blow through it, even if the daemon is fast and your fingers are faster.

### Input prompts

The `Input` overlay collects one line of text, capped at 8 KiB, and rejects control characters as they arrive:

```rust
KeyCode::Char(c) if !c.is_control() && buffer.len() < 8 * 1024 => {
    buffer.push(c);
}
```

When the operator hits Enter, the overlay turns its `purpose` into the right kind of request: a search filter, an assistant message, or the next step of the "new task" wizard. The wizard is just three prompts chained together by `InputPurpose`:

```text
NewTaskName → NewTaskObjective → NewTaskDatasets → Request::CreateTask
```

Each step only happens after the previous one produced a non-empty value.

## 6. Sanitized rendering: the glass filter

Now the safety half. All display text in ARUSTEX comes from the daemon, and some of it is **imported or model-generated**, which means it is untrusted. If we paint it to the terminal as-is, a record title like `evil\u{1b}[2J…` would clear the screen, and a bidi override like `\u{202E}` would flip the visible text.

So every piece of incoming text passes through `text.rs` *before* it is drawn:

```rust
pub fn clean(text: &str) -> String {
    text.chars().map(|c| match c {
        '\t' => ' ',
        '\u{202A}'..='\u{202E}' | '\u{200E}' | '\u{200F}' | '\u{2066}'..='\u{2069}' => '\u{FFFD}',
        c if c.is_control() => '\u{FFFD}',
        c => c,
    }).collect()
}
```

The rule is simple: tabs become spaces, and everything that a terminal would interpret as movement, colour, or direction becomes the visible replacement character `U+FFFD` (the diamond-with-a-question-mark symbol). The operator still *sees* that something suspicious was there — it isn't hidden — but the terminal can't act on it.

The other three helpers build on `clean`:

- `lines(text)` splits on `\n` and cleans each line. Used for bodies, reports, transcripts, and markdown.
- `short(text, max)` collapses newlines to spaces, cleans, and truncates at a character boundary with `…`. Used for table cells and titles.
- `json_lines(value)` pretty-prints a `serde_json::Value` and passes it through `lines`. Used for fields, attributes, and request payloads in detail views.

### Where you see it in the UI code

Every value rendered in `ui.rs` is wrapped in one of these helpers. Look at a records row:

```rust
vec![
    r.id.to_string(),
    short(&r.external_id, 20),
    short(&r.title, 100),
    short(&r.content_type, 16),
    r.body_bytes.to_string(),
]
```

`short` cleans, flattens, and truncates. Even a title with embedded escape sequences becomes a visible replacement in the table cell.

And the detail overlay uses `lines` for bodies and `json_lines` for fields:

```rust
lines.push("Body (imported data, shown as text):".into());
lines.extend(text::lines(&r.body));
```

The whole point is that **`ui.rs` never trusts the data it's rendering**. It always passes it through the glass filter first. The test `hostile_record_text_is_neutralized_on_screen` renders a hostile record and checks that the terminal buffer contains no ESC, no BEL, and no bidi override.

## 7. The runtime loop: where everything is glued together

`run` in `lib.rs` is the only place that does I/O. It owns the terminal, the input stream, the daemon connection, and the ticker, and it `select!`s over all of them:

```rust
tokio::select! {
    maybe = input.next()    => { /* key    -> app.on_key    -> send requests */ }
    ev    = events.recv()   => { /* pushed -> app.on_event  */ }
    msg   = msg_rx.recv()   => { /* reply  -> app.on_response */ }
    _     = ticker.tick()   => { /* dirty  -> app.take_dirty */ }
    _     = term.recv()     => break,
    _     = hup.recv()      => break,
}
```

On every iteration it first draws the current `App`:

```rust
guard.terminal.draw(|f| ui::draw(f, &app, theme))?;
```

Then it waits for whichever event arrives next, dispatches it to the right `App` method, and sends the returned requests.

A few small helpers keep the loop readable. `send` spawns one task per request so a slow reply doesn't block input:

```rust
for r in reqs {
    let c = c.clone();
    tokio::spawn(async move {
        let _ = tx.send(Msg::Reply(c.request(r).await)).await;
    });
}
```

`spawn_connect` retries the daemon connection with exponential backoff — 500ms, 1s, 2s, up to 10s — and `App::on_connected` re-subscribes and reloads the visible view.

## Under the hood: a hostile record, start to finish

Let's walk through the exact use case from the top of the chapter. The operator presses `6` to open Records. A hostile record comes back from the daemon.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant App as App State
    participant Run as Runtime
    participant Daemon as Daemon
    participant Screen as Ratatui

    Op->>App: on_key('6')
    App->>Run: Vec<Request> for Records
    Run->>Daemon: ListDatasets + ListRecords
    Daemon-->>Run: Response::Records(page)
    Run->>App: on_response(...)
    App->>App: List::set(page)
    Run->>Screen: draw(app)
    Note over Screen: cells go through short<br/>&#x2192; clean &#x2192; no ESC on screen
```

Step by step:

1. **Key press.** `on_key('6')` calls `switch(View::Records)`, which sets `app.view` and returns `Request::ListDatasets` and `Request::ListRecords`.
2. **Runtime.** `send()` spawns a task per request. Each reply comes back as `Msg::Reply`.
3. **Response.** `on_response(Response::Records(page))` calls `app.records.set(page)`. The list now holds the hostile title.
4. **Draw.** Next iteration, `ui::draw` runs. `draw_records` renders each cell through `short(...)`, which calls `clean(...)`. Escape sequences become `U+FFFD`.
5. **Operator opens detail.** Pressing Enter requests `GetRecord`. `on_response(Response::Record(r))` builds a `Detail` overlay. The body uses `text::lines`, the fields use `text::json_lines`. Still no un-sanitized text.
6. **Operator cancels a task.** `on_key('c')` on Tasks returns an empty vec and sets an `Overlay::Confirm`. Only `y` produces `Request::ControlTask { action: Cancel }`.

That's the whole loop: **key → state change + requests → replies → more state changes → draw**. The state machine never touches the terminal; the drawing never decides anything; every byte that reaches the screen has been through the glass filter.

## The details view, step by step

Overlays are also part of the state machine. When the operator opens a record, `on_response` constructs an `Overlay::Detail`:

```rust
self.overlay = Overlay::Detail {
    title: format!("Record #{}: {}", r.id, text::short(&r.title, 60)),
    lines,           // body lines, already sanitized by text::lines
    scroll: 0,
    session: None,
};
```

`ui::draw_overlay` paints it centered over the screen. In Detail mode, the key handler only cares about scrolling:

```rust
KeyCode::Esc | KeyCode::Char('q') | KeyCode::Enter => {
    self.overlay = Overlay::None;
    self.live_output.clear();
}
KeyCode::Down | KeyCode::Char('j') => *scroll = (*scroll + 1).min(max),
```

Even the title of the overlay is passed through `clean` in `ui.rs` before drawing, so a hostile title can't hijack the border either.

## Live transcripts and streamed output

One more flavor of overlay: an open session shows a `Detail` overlay with `session: Some(id)`. As the daemon pushes `OutputDelta` events, the handler appends the text to a `live_output` buffer and keeps a trailing preview of `▸ …` lines:

```rust
for l in text::lines(&self.live_output) {
    lines.push(format!("▸ {l}"));
}
```

Again — `text::lines` runs the glass filter on every streamed chunk. A model streaming `\u{1b}[2J` mid-sentence can't clear the screen; it turns into visible replacement characters like any other hostile text.

When the persisted transcript entries arrive (`Response::Transcript` or `TranscriptAppended`), the streamed preview is cleared and the real entries take its place, with the same sanitization applied to `content`.

## Putting it together: the refund-totals use case, again

Remember the [Chapter 1](01_domain_model_and_provenance.md) use case? "Check refund totals" runs, a model produces a finding, an operator must review it. Let's finish it through the TUI:

1. **Operator opens Tasks** (press `2`). `on_key` returns `Request::ListTasks`.
2. **Selects the task.** Down-arrow triggers `Request::GetTask { id }`.
3. **Presses `g`** to generate a report. `on_key` returns `Request::GenerateReport { task_id }`.
4. **Daemon pushes `FindingRecorded`.** `on_event` marks Reviews and Dashboard dirty. The runtime refreshes the visible view; hidden views wait.
5. **Operator switches to Reviews** (press `7`). `switch` refreshes and clears the dirty flag.
6. **Presses `Enter`** on the finding to see its details. The `Detail` overlay shows severity, status, origin (`model_generated`), and the summary — all through the sanitizing helpers.
7. **Presses `y`** to confirm a finding that is still `Pending`. The daemon enforces the domain rules from Chapter 1; the TUI just reports the new state in the status bar.
8. **Presses `4`** to check approvals. Approving requires a `Confirm` overlay because the change takes effect immediately.

Every step is the same pattern: **key → state update + requests → response → state update**. And every rendered string has been through the glass filter.

## Summary

In this chapter you learned that the ARUSTEX TUI is a **state machine behind a glass filter**:

- **Three separate jobs.** State lives in `App` (`app.rs`), I/O lives in the runtime (`lib.rs`), and painting lives in `ui.rs`. Only the runtime touches the terminal and the socket.
- **The App is a memory board.** It holds the current view, one list per view, the open overlay, connection status, and a `dirty` set.
- **Nine views.** Dashboard, Tasks, Sessions, Approvals, Assets, Records, Reviews, Reports, Settings — addressed by keys `1`–`9` and `Tab`/`Shift-Tab`.
- **Requests, not I/O.** `on_key`, `on_response`, and `on_event` all return `Vec<Request>` and never send anything. The runtime is the one that turns slips into socket calls.
- **Dirty views, refreshed lazily.** Events mark views stale; only the visible view and Dashboard are refetched on the next tick. Hidden views wait until you switch to them.
- **Confirm overlays for risky actions.** Cancel and approve require pressing `y`. Any other key cancels. Input prompts reject control characters and cap their size.
- **Sanitized rendering.** `text::clean`, `lines`, `short`, and `json_lines` replace control characters and bidi overrides with `U+FFFD` before anything reaches the terminal. The UI code never trusts the daemon to have cleaned its data; it always filters on the way in.
- **The runtime loop.** A `select!` over input, pushed events, replies, a 400ms ticker, and signals. On every iteration it draws the current `App`, dispatches the next input, and sends whatever requests come back.

You now know how the operator's window stays both safe and testable. In the next chapter, we'll follow the socket back to its other end and see what actually answers those requests.

[Chapter 3: Daemon, IPC Server and Services](03_daemon_ipc_server_and_services.md)

