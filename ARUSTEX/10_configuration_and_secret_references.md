# Chapter 10: Configuration and Secret References

In [Chapter 9: Durable Events and Live Sync](09_durable_events_and_live_sync.md), we saw how the TUI stays in step with the daemon through a corkboard of numbered events. Now we're going to step back to the very first thing that happens when the daemon starts: **reading its configuration and unwrapping its secrets.**

This chapter is about the operator's *settings binder* — the file that says how everything is wired — and the *sealed envelopes* that hold the actual passwords and API keys, so they never appear on a page that might get photocopied.

## The problem we're solving

Picture the operator setting up ARUSTEX on a fresh laptop. They have three things to give the daemon:

- a **PostgreSQL connection URL** (which contains a password),
- an **Anthropic API key** for the model provider,
- a **Telegram bot token** (optional, only if they want notifications).

The natural first instinct is: *"I'll put them all in `config.toml`."*

That instinct is a trap. A config file gets:

- copied into backups,
- synced to a dotfiles repo,
- pasted into bug reports,
- printed to a terminal when you run `arustex config show`,
- and shown inside error messages when a field is malformed.

Any of those can **leak the secret** to a place it doesn't belong.

So the operator wants to solve this: *"Let me set up the daemon with a proper database URL and API key — without ever writing the secret value into a file, and without it ever showing up in any output."*

ARUSTEX solves this with **two ideas working together**:

1. **Layered configuration** — a binder you can edit, with defaults, a strict TOML file, environment variables, and command-line flags, each layer overriding the one before it.
2. **Secret references** — a named *envelope* (`SecretRef`) that says *where* a secret lives (an environment variable or a 0600 file), and a **`Secret`** type that holds the value in memory but refuses to print, format, or serialize it.

Let's walk through both.

## The analogy: a settings binder and a sealed envelope

Think of two objects on the operator's desk:

- **The settings binder** — a ring binder full of tabs: database, daemon, providers, scheduler, limits, telegram, logging. Each tab has a value written on it. If a page says `max_connections = 16`, that's exactly what the daemon uses. Reading the binder top-to-bottom gives you everything the system needs.
- **The sealed envelopes** — a small stack next to the binder. None of them contains the secret itself. Each one just says **"the password is in the safe at drawer 3"** or **"the API key is in the top-left drawer"**. The binder *names the envelope*, but the secret contents stay hidden until someone with a key opens it.

Now, how do you tell which line of the binder is the most important? **Layers.** A page in the binder can be overwritten by a sticky note (environment variable), and a sticky note can be overwritten by a shout from across the room (command-line flag). The rule is simple: **shout > sticky note > binder page > factory default**.

That's the whole chapter in one image. The rest is the detail.

## Key concepts, one by one

### 1. Four layers of configuration

ARUSTEX resolves configuration in a fixed order. Later layers override earlier ones:

| Layer | Example | Typical use |
|-------|---------|-------------|
| **Defaults** (built into the program) | `max_connections = 16` | "Works out of the box" |
| **TOML file** | `config.toml` | "My everyday setup" |
| **Environment variables** | `ARUSTEX_SOCKET=/run/user/1000/a.sock` | "Override just for this shell" |
| **Command-line flags** | `--socket /tmp/a.sock` | "Override just for this command" |

The order is: **CLI beats environment beats file beats defaults.** Every layer above can override a piece, without affecting the others.

Here's how the file is chosen, in order:

1. `--config FILE` (command line),
2. `$ARUSTEX_CONFIG`,
3. `$XDG_CONFIG_HOME/arustex/config.toml`,
4. `~/.config/arustex/config.toml`,
5. `/etc/arustex/config.toml`.

The first one that exists is used. If none exists, the daemon runs with **built-in defaults** — a friendly first-run experience.

### 2. Strict TOML: an unknown key is a bug, not a shrug

A typo in a setting (`max_conection = 16`) is very common. A *lenient* config system would silently ignore it — and the operator would spend an hour wondering why their setting had no effect.

ARUSTEX is strict. Every config struct uses serde's **`#[serde(deny_unknown_fields)]`**, so any key that isn't in the schema fails validation:

```rust
#[derive(Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct DatabaseConfig { /* ... */ }
```

This block is the entire rule: "a `DatabaseConfig` has only these fields." Any unknown key triggers a parse error at load time, with the offending key named. The operator knows immediately: *"I typed the name wrong"*.

The same strictness catches a worse mistake. If someone writes `api_key = "sk-1"` (a plaintext string) where the schema expects a `SecretRef` struct `{ env = "..." }`, the parse fails. There is **no way to accidentally write a secret into the file**.

### 3. HTTPS everywhere, loopback is the one exception

Model provider endpoints and the Telegram API base are URLs. Malicious or mistyped URLs could leak API keys over the network — so ARUSTEX requires them to be HTTPS:

- **HTTPS** — accepted.
- **Plain HTTP on a loopback host** (`127.0.0.1`, `localhost`, `::1`) — accepted, for a local compatible server.
- **Plain HTTP anywhere else** — refused with a clear error.

And URLs with embedded credentials (`https://user:pass@host`) are refused too.

A tiny helper makes the rule plain:

```rust
// was: an HTTPS URL or HTTP on loopback; anything else is refused.
pub fn check_endpoint(what: &str, url: &str) -> ConfigResult<()> {
    if url.starts_with("https://") { return Ok(()); }
    if is_loopback_http(url)      { return Ok(()); }
    Err(invalid(format!("{what}: endpoint must use https")))
}
```

One line for HTTPS, one for loopback, one for everything else. The whole rule fits on three lines.

### 4. `SecretRef`: the name of an envelope

A **`SecretRef`** is how a config file *points* at a secret. It has exactly two optional fields, and **exactly one** must be set:

```rust
#[serde(deny_unknown_fields)]
pub struct SecretRef {
    pub env: Option<String>,      // name of an environment variable
    pub file: Option<PathBuf>,    // path to a 0600 file
}
```

Read a config snippet out loud:

```toml
[database]
url_secret = { env = "ARUSTEX_DATABASE_URL" }
```

That says: *"the database URL isn't on this page — look in the environment variable called `ARUSTEX_DATABASE_URL`."* It's the binder's sticky note saying *"see envelope #3"*.

The `file` variant works the same way:

```toml
[[providers]]
name = "primary"
api_key = { file = "/home/you/.config/arustex/primary.key" }
```

That says: *"the API key is in that file over there."*

Setting **both** `env` and `file` fails with `set either env or file, not both`. Setting **neither** fails with `no env or file source configured`. There's no ambiguity.

### 5. The protected-file rule: only the owner may read it

If a secret is in a file, ARUSTEX **checks the file's mode** before reading it. It must be a regular file readable only by its owner:

- **0600** — owner can read and write. Accepted.
- **0644** or **0666** — group or world can read. Refused with *"run `chmod 600`"*.

Here's the heart of the check:

```rust
let mode = std::fs::metadata(path)?.permissions().mode();
if mode & 0o077 != 0 {
    return Err(format!("{} is accessible by group or others; run chmod 600", path.display()));
}
```

`0o077` is the group-and-others mask: if any of those bits is set, the file is too loose. It's a small check with a big safety promise: *the daemon will never quietly read a secret from a file other users can open*.

### 6. `Secret`: a value that refuses to be printed

Once a secret is resolved, it's stored in a **`Secret`** — a newtype around a `String` that overrides its own display:

```rust
pub struct Secret(String);

impl fmt::Debug for Secret {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("[redacted]")
    }
}
```

The same redaction happens for **`Display`** and for **`Serialize`**. That means:

- `{:?}` prints `[redacted]`.
- `{}` prints `[redacted]`.
- `serde_json::to_string(&secret)` prints `"[redacted]"`.

To **actually get at the value**, code must call a loudly-named method:

```rust
pub fn expose(&self) -> &str { &self.0 }
```

`expose()` is the only door. It appears at the *exact moment the value is handed to the database driver or HTTP client* — and nowhere else. Any other code that handles the `Secret` sees only `[redacted]`.

The test `never_formats_the_value` pins this promise:

```rust
let s = Secret::new("sk-very-secret");
assert_eq!(format!("{s:?} {s}"), "[redacted] [redacted]");
assert_eq!(serde_json::to_string(&s).unwrap(), "\"[redacted]\"");
assert_eq!(s.expose(), "sk-very-secret");
```

Even if a developer accidentally logs the whole `Config` or `Loaded` struct, the secret never spills.

### 7. `Loaded`: the binder with its envelopes already opened

After reading the config file and resolving every `SecretRef`, ARUSTEX produces a **`Loaded`** — a struct that carries the config *plus* the resolved secrets in memory:

```rust
pub struct Loaded {
    pub config: Config,
    pub source: Option<PathBuf>,        // which TOML file we used
    pub database_url: Secret,
    pub socket: PathBuf,
    pub provider_keys: Vec<(String, Option<Secret>)>,
    pub telegram_token: Option<Secret>,
}
```

Notice the shape: `config` is **safe to display** (it only holds `SecretRef`s — names of envelopes, not contents). The `Secret` fields are held separately and never printed.

This separation is exactly why `arustex config show` can print the whole config without leaking anything — the secrets *aren't in `config` at all*. They're in `Loaded`, and `main.rs` only prints the *config's* redacted entries.

### 8. Provider keys and the `secret_ref` dance

A provider needs its `api_key` resolved into a `Secret` only when it's actually going to be used. In the load function:

```rust
for p in &config.providers {
    let key = if p.kind == ProviderKind::Mock || !resolve_providers {
        None
    } else {
        Some(p.api_key.resolve("providers.<name>.api_key", env)?)
    };
    provider_keys.push((p.name.clone(), key));
}
```

Three cases:

- **Mock provider** — never resolves a key. It doesn't take one.
- **`resolve_providers = false`** — used by `arustex config show` and `arustex tui`: you don't need the API key just to *look at your settings* or *open the terminal interface*.
- **Otherwise** — resolve the key from the env var or file and store it in `provider_keys`.

Only `arustex daemon` and `arustex doctor` pass `resolve_providers = true`. That's the "open the envelopes only when we actually need to send mail" behavior.

### 9. Errors never leak the secret

Two places where a naive implementation could leak, and where ARUSTEX is careful:

- **Resolve errors** say *"environment variable ARUSTEX_ANTHROPIC_API_KEY is not set"* — they name the *envelope*, never its contents.
- **Parse errors** say *"api_key: unknown field"* — never repeat the value that was in the wrong place.

The `ConfigError` type has separate variants for *read*, *parse*, *validation*, and *secret*, and none of them print a value. `secret` errors are wrapped in `ConfigErrorSecret { name, message }` — the *name* of the envelope, not the secret.

## How to use it: a fresh laptop, step by step

Back to our use case. The operator has just installed ARUSTEX on a laptop. Here's what they do.

### Step 1 — Write a config file with *no secrets*

```toml
[database]
url_secret = { env = "ARUSTEX_DATABASE_URL" }

[providers.primary]
name = "primary"
kind = "anthropic"
model = "your-model-id"
api_key = { env = "ARUSTEX_ANTHROPIC_API_KEY" }
```

(For a list of providers, the TOML uses `[[providers]]` table-array syntax — the exact shape is in `config.example.toml`.)

Notice what's **not** there: the database password. Notice what **is**: two `env = "..."` references. The binder points at envelopes; it doesn't contain the letters.

### Step 2 — Put the secrets in the environment

```sh
export ARUSTEX_DATABASE_URL="postgres://arustex:secret@/arustex?host=/run/postgresql"
export ARUSTEX_ANTHROPIC_API_KEY="sk-..."
```

Or, for the file variant, write the secret to a 0600 file:

```sh
install -m 0600 /dev/stdin ~/.config/arustex/primary.key <<< "sk-..."
```

Then point the `SecretRef` at it:

```toml
api_key = { file = "/home/you/.config/arustex/primary.key" }
```

### Step 3 — Validate before starting

```sh
arustex config validate
```

Output:

```
configuration OK (/home/you/.config/arustex/config.toml)
providers: 1
socket: /run/user/1000/arustex/arustex.sock
telegram: disabled
```

This parses the file, checks the structure, resolves every `SecretRef`, and prints a summary. If any secret was missing or a file was too loose, you see an error **now** — not ten seconds into starting the daemon.

### Step 4 — Show the config with secrets redacted

```sh
arustex config show
```

Output (excerpt):

```
database.url_secret.env = ARUSTEX_DATABASE_URL
providers[0].api_key.env = ARUSTEX_ANTHROPIC_API_KEY
logging.level = info
...
```

Every value you see is safe to paste into a bug report. Note that `providers[0].api_key.env` shows *the name of the environment variable*, not its value. That's exactly the "name the envelope" behavior.

### Step 5 — Run the daemon

```sh
arustex daemon
```

The daemon loads the config, resolves the secrets (unwrapping the envelopes at last), connects to PostgreSQL using `database_url.expose()`, and builds the provider router with `api_key.expose()`. From that point on, the secret values live only in memory — never in a log line, never in a printed config, never in an error message.

### Step 6 — Doctor checks the whole thing

```sh
arustex doctor
```

This bundles every health check: config, providers, database, schema, and daemon reachability. It answers *"is my setup actually ready?"* in one command.

## Under the hood: what happens on load

Let's trace `arustex daemon` from pressing Enter to the daemon starting.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant CLI as arustex CLI
    participant Cfg as Config Loader
    participant Env as Environment
    participant D as Daemon

    Op->>CLI: arustex daemon
    CLI->>Cfg: load(overrides, env, resolve=true)
    Cfg->>Cfg: read TOML (or defaults), apply env+CLI overrides
    Cfg->>Cfg: validate() — no secrets touched here
    Cfg->>Env: resolve database.url_secret
    Env-->>Cfg: Secret(postgres://…)
    Cfg->>Env: resolve each provider api_key / telegram token
    Env-->>Cfg: Secret(sk-…)
    Cfg-->>CLI: Loaded { config, database_url, provider_keys, … }
    CLI->>D: Daemon::build(Loaded)
    D->>D: build_router(unwrap each key via expose())
    Note over D: secret values never logged
```

Step by step:

1. **Command line.** `main` parses `arustex daemon`. The global flags (`--config`, `--socket`, `--log-level`) become `CliOverrides`.
2. **`config::load`.** The loader finds the config file (or falls back to defaults), applies env overrides for a few specific keys, applies CLI overrides, then runs `validate()`.
3. **Validation is secret-free.** `validate()` checks structure, ranges, endpoint URLs, provider names, agent overrides — anything it *can* check by reading only `SecretRef`s, not the secret values.
4. **Resolve the database URL.** The `SecretRef.resolve` reads `$ARUSTEX_DATABASE_URL` (or the protected file) and wraps the result in a `Secret`.
5. **Resolve provider keys.** For each provider (except mock), `SecretRef.resolve` reads its env var or file. Each result becomes a `Secret`.
6. **Resolve the Telegram token, if enabled.** Same dance. If Telegram is disabled, no token is resolved — no error if one is missing.
7. **Return `Loaded`.** The CLI now holds a `Loaded` struct: the config is safe to display, the secrets are wrapped in `Secret` and cannot be printed.
8. **`Daemon::build` runs.** It calls `build_router`, which looks up each provider's key from `Loaded.provider_keys` and calls `.expose()` at the exact moment it constructs that provider. The `Secret`ed key goes into the provider's internal state; it never reappears in a log.

## Under the hood: the code

Now the files that make this work, one at a time.

### `crates/arustex-core/src/secret.rs` — the redacting string

This is the smallest file in the chapter — about forty lines — and it carries a lot of weight. The `Secret` type:

- wraps a `String` (private field),
- exposes a `pub const REDACTED: &str = "[redacted]"`,
- implements `Debug`, `Display`, and `Serialize` to always print `[redacted]`,
- offers one method, `expose()`, to actually get the value.

The three redaction impls are each three lines: write the redaction marker to the formatter or serializer. Because they all do the same thing, the promise is uniform: *no format, no log, no JSON dump gets the secret.*

`expose()` is where discipline is enforced culturally: **call sites must not log or persist the result**. The compiler can't check that, but a reviewer (or an audit of the codebase) can: *"grep for `.expose()` — every use should be one line that hands the value to a driver or HTTP client."*

### `crates/arustex-app/src/config.rs` — `SecretRef`, `Environment`, `read_protected_file`

This is the biggest file in the chapter. Let's poke at three small pieces.

**The `Environment` trait.** To make secret resolution testable without touching the real environment, `config.rs` defines a tiny trait:

```rust
pub trait Environment {
    fn var(&self, name: &str) -> Option<String>;
}
```

Two implementations live in the same file: `ProcessEnv` (the real thing, backed by `std::env::var`) and one for `BTreeMap<String, String>` (used by tests). That's why the precedence test can provide its own environment map — no need to mutate the process's real environment, no need for threads.

**`SecretRef::resolve`.** The heart of "unwrapping the envelope" is a small `match`:

```rust
match (&self.env, &self.file) {
    (Some(_), Some(_)) => Err(err("set either env or file, not both")),
    (Some(var), None)  => env.var(var).map(Secret::new)
                               .ok_or_else(|| err(format!("{var} is not set")))?,
    (None, Some(path)) => read_protected_file(path).map(Secret::new).map_err(err)?,
    (None, None)       => return Err(err("no env or file source configured")),
}
```

Four arms, four clear cases: both set (bad), env only (read it), file only (read it), neither set (bad). Every arm returns either a `Secret` or a precise error naming the envelope.

**`read_protected_file`.** The permission check we saw above, plus a trim and an emptiness check:

```rust
let value = std::fs::read_to_string(path)?.trim_end_matches(['\n', '\r']).to_owned();
if value.is_empty() {
    return Err(format!("{} is empty", path.display()));
}
Ok(value)
```

Trailing newlines are trimmed (common when you paste a key into a file with `echo`), and an empty file is an error — not a silent empty secret.

### `crates/arustex-app/src/config.rs` — `load()` itself

`load()` is the orchestrator. Its shape, simplified:

```rust
// 1. Find and read the TOML file (or fall back to defaults).
// 2. Apply CLI overrides (log level, socket).
// 3. Validate the config (no secrets touched here).
// 4. Resolve database.url_secret → Secret, else fall back to url if password-less.
// 5. Resolve each provider's api_key (unless mock / resolve=false).
// 6. Resolve telegram.bot_token (only if telegram is enabled).
// 7. Return Loaded.
```

Each of those seven steps is a few lines. The interesting detail is step 4: the database URL can come from `database.url_secret` *or* from a password-less `database.url` (peer authentication over a Unix socket). The code tries `url_secret` first; if it's missing (or the env var isn't set) and the file also has a `url`, it uses that.

But there's a companion rule in `validate()`: **the plain `database.url` must not contain a password.** `url_has_password` looks for a colon inside the userinfo part of the URL, or a `password=` query parameter, and refuses if either is present. This closes the loophole: *"I'll just paste my password into `database.url`."* No you won't — put it in `url_secret` where it belongs.

### `crates/arustex-app/src/daemon.rs` — `build_router` and the single `expose()`

Where does the secret finally get opened? Exactly one place in the daemon:

```rust
for p in &loaded.config.providers {
    let key = loaded.provider_keys.iter()
        .find(|(name, _)| name == &p.name)
        .and_then(|(_, k)| k.clone());
    let provider = build_provider(ProviderSettings {
        name: p.name.clone(), model: p.model.clone(),
        api_key: key,  // Secret handed to the provider constructor.
        // ... timeout, retries, base_url ...
    })?;
    router.insert(provider, p.default);
}
```

`build_provider` receives a `Secret`. Inside, the provider backend calls `expose()` at the one place where it needs to set an HTTP header — and nowhere else. No logs, no debug prints, no error messages containing `api_key: sk-...`.

Because the `Secret` type redacts its own formatting, a future code change that accidentally logs the whole `ProviderSettings` would print `[redacted]`. The type was deliberately named *Secret* so that the compiler and the reviewer are both on guard.

### `apps/arustex/src/main.rs` — `config validate` and `config show`

`config validate` and `config show` are two small arms in the dispatcher. The first runs with `resolve_providers = true` (it actually resolves the secrets, so you learn whether they're readable *before* starting the daemon):

```rust
Command::Config(ConfigCmd::Validate) => {
    let loaded = load(g, true)?;   // ← resolve secrets
    println!("configuration OK ({})", loaded.source.as_ref()
        .map(|p| p.display().to_string())
        .unwrap_or_else(|| "built-in defaults".into()));
    println!("providers: {}", loaded.config.providers.len());
    // ...
}
```

The second runs with `resolve_providers = false` (it doesn't need the secrets just to show you the settings):

```rust
Command::Config(ConfigCmd::Show) => {
    let loaded = load(g, false)?;  // ← do not resolve secrets
    for (k, v) in loaded.config.redacted_entries() {
        println!("{k} = {v}");
    }
    Ok(())
}
```

That difference is deliberate — and it's visible in the code. `show` only needs the *binder* (the `Config`); `validate` needs to know that the *envelopes* can actually be opened.

### The `redacted_entries` function and why it's doubly safe

`Config::redacted_entries` flattens the whole config to a list of `(key, value)` strings by serializing to JSON and walking it:

```rust
let value = serde_json::to_value(self)?;
flatten("", &value, &mut entries);
```

Notice the **two layers of safety**:

- **Layer 1:** the `Config` struct never holds secret *values* — only `SecretRef`s (env var names, file paths). So even without redaction, the output is safe.
- **Layer 2:** if a `Secret` value *were* ever to end up inside a config-like struct, its `Serialize` impl would print `[redacted]` — so JSON serialization is still safe.

Both layers are small, and they're independent. That means a future change to the config schema that adds a new secret field can't carelessly leak: type the field as `Secret` (or `SecretRef`), and the redaction handles the rest.

## Putting it all together: the refund-totals use case, from the binder

Remember "Check refund totals" from [Chapter 1: Domain Model and Provenance](01_domain_model_and_provenance.md)? The task is running; a worker might need to call a model provider. Let's trace *where the API key came from*.

1. **The operator wrote `config.toml`.** It contains `api_key = { env = "ARUSTEX_ANTHROPIC_API_KEY" }` — no secret value.
2. **The operator exported the env var.** `export ARUSTEX_ANTHROPIC_API_KEY=sk-...`. The value lives in the shell environment, not in a file.
3. **They started `arustex daemon`.** `config::load` read the file, validated it, resolved the `SecretRef` against the environment, and wrapped the resolved string in a `Secret`.
4. **`Daemon::build` built the provider router.** The `Secret` was handed to `build_provider`, which called `expose()` once when constructing the backend.
5. **Later, a worker session sends a prompt to the model.** The provider's HTTP client reads its own already-resolved key from its internal state; it doesn't need to call `expose()` again per request.
6. **A developer adds a debug log to check the router.** `tracing::debug!("{:?}", settings)` — the `Secret` inside prints `[redacted]`. No leak.
7. **A reviewer interrogates `arustex config show`.** The output names the env var, not its value — the operator can paste the output in a bug report safely.

Now compare that to the unhappy path where the operator *erased the env var*:

1. **They run `arustex daemon` after `unset ARUSTEX_ANTHROPIC_API_KEY`.**
2. **`load` reaches the resolve step for that provider.**
3. **`SecretRef.resolve` returns `ConfigError::Secret { name: "providers.primary.api_key", message: "environment variable ARUSTEX_ANTHROPIC_API_KEY is not set" }`.**
4. **The error message names the envelope, not its (missing) contents.** The operator knows exactly which env var to export.

The error tells them *what to fix* without revealing *what's missing*.

## Summary

In this chapter you learned about ARUSTEX's **settings binder and sealed envelopes**:

- **Layered configuration.** Defaults → TOML file → environment variables → command-line flags. Later layers override earlier ones. The file is found via `--config`, `$ARUSTEX_CONFIG`, XDG, `~/.config`, or `/etc/arustex` — whichever exists first. If none exists, built-in defaults apply.
- **Strict TOML.** Every config struct uses `#[serde(deny_unknown_fields)]`. A typo, or a plaintext secret written where a `SecretRef` belongs, fails parse — no silent misconfiguration.
- **HTTPS everywhere, loopback is the exception.** Model endpoints and `telegram.api_base` must use HTTPS or loopback HTTP. URLs with embedded credentials are refused.
- **`SecretRef`** names *where* a secret lives — `{ env = "VAR" }` or `{ file = "/path" }`, exactly one. **`read_protected_file`** refuses any file readable by group or others, nudging `chmod 600`.
- **`Secret`** holds the value in memory and redacts itself in `Debug`, `Display`, and `Serialize`. The only way to get the value is **`expose()`**, called at exactly one place: when a driver or HTTP client needs it.
- **`Loaded`** carries `config` (safe to display) plus the resolved `Secret`s. `arustex config show` prints only `config`'s redacted entries — the secrets never enter that view.
- **Resolve only when needed.** `arustex config show` and `arustex tui` load with `resolve_providers = false`; `arustex daemon` and `arustex doctor` load with `true`. Envelopes open only when the daemon is going to send mail.
- **Errors name the envelope, not the value.** Missing env var → *"environment variable `ARUSTEX_DATABASE_URL` is not set"*; bad file mode → *"run `chmod 600`"*.

You now know how ARUSTEX starts up cleanly and safely: a settings binder that says which envelope to open, and sealed envelopes whose contents stay hidden from every log, dump, and error message. In [Chapter 11: Scheduler and Leased Work Queue](11_scheduler_and_leased_work_queue.md), we'll follow the daemon from startup into its first real job: the scheduler leasing a queued work item and handing it to an agent session. That's where the "bound but not yet run" becomes "running right now."

