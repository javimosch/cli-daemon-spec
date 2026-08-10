# cli-daemon-spec — a daemon lifecycle convention for agent-first CLIs

A tiny, copy-pasteable convention for giving any command-line tool a
**`daemon start|stop|status`** lifecycle, built on a bind-configurable
**`serve`** command and two HTTP routes (**`/_health`**, **`/_shutdown`**).

```sh
myapp daemon start --port 8080
# -> {"ok":true,"daemon":"started","host":"127.0.0.1","port":8080,"log":"~/.myapp/serve-8080.log"}

myapp daemon status --port 8080
# -> {"ok":true,"daemon":"running","host":"127.0.0.1","port":8080}   (exit 0)

myapp daemon stop --port 8080
# -> {"ok":true,"daemon":"stopped"}   (exit 0)
```

## Why

Every daemon-capable CLI in the wild reinvents this by hand — and, checked
across a real ecosystem of 25+ tools while writing this spec, **converges on
the same three subcommand names with two different, incompatible
mechanisms** (a PID-file + `kill()` here, an HTTP-probe + `/_health`/`/_shutdown`
there), and **20+ tools already expose `/_health`/`/_shutdown` ad hoc** with no
shared contract for what they mean, whether they're authenticated, or what
interface they're safe to bind to. This convention writes down what those
implementations already agreed on, fixes the one thing none of them got right
(binding `0.0.0.0` by default with an unauthenticated shutdown route sitting
right behind it), and gives the rest a name.

## Scope

**This spec covers process lifecycle only**: starting, stopping, and probing a
long-running process for the span of a login session, a script, or a
supervisor's own lifetime. It **deliberately excludes OS-level boot
persistence** — registering a systemd user/system unit or a launchd agent so
the process survives a reboot without anything re-invoking it.

That's not an oversight. Boot persistence is a different kind of problem:
- it's genuinely platform-fragmented (systemd on Linux, launchd on macOS,
  a service manager or NSSM-style wrapper on Windows — three different APIs,
  not three flag variations on one API);
- it needs privilege decisions this spec's "never sudo, loopback by default"
  posture can't paper over (a `--user` systemd unit still needs
  `loginctl enable-linger` for true boot-without-login persistence, which is
  its own privileged-adjacent step);
- and, checked against the same ecosystem survey that justified §4 here,
  **nobody has actually built it yet** — unlike start/stop/status, there's no
  convergent prior art to formalize.

If your tool needs to survive a reboot today, write that deploy step by hand
(see how `automaintainer` does it with systemd) rather than reaching for a
convention that would be speculative rather than descriptive. This spec exists
because 25+ tools already needed `daemon start/stop/status`; a boot-persistence
spec should exist once that's equally true of OS service registration.

## The documents

| File | For | What it is |
|---|---|---|
| **[PROTOCOL.md](PROTOCOL.md)** | implementers | the normative contract (MUST/SHOULD): serve, health, shutdown, daemon lifecycle, the PID-file alternative, interface binding |
| **[RECIPE.md](RECIPE.md)** | implementers | the how-to with machin and Go reference snippets, plus the PID-file variant |
| **[llms.txt](llms.txt)** | agents | the machine-first entry point — fetch this first |
| **[health.schema.json](health.schema.json)** | everyone | JSON Schema for the `/_health` response |
| **[SKILL.md](SKILL.md)** | agents | drop-in skill: "add daemon lifecycle to this CLI" |

## The contract in one breath

- **`<tool> serve [--host HOST] [--port PORT]`** runs the server in the
  foreground. `--host` defaults to `127.0.0.1` — **never `0.0.0.0`** — binding
  wider is an explicit, deliberate `--host` choice, not a default.
- **`GET /_health`** is open (no auth), fast, and returns `{"ok":true,"service":"...","pid":N}`.
- **`POST /_shutdown`** triggers a graceful exit and responds before exiting.
  The moment the process is bound off-loopback, it **MUST** require a
  `Bearer` token read from a local file — an unauthenticated shutdown route on
  a `0.0.0.0` bind is a denial-of-service button, not a convenience.
- **`<tool> daemon start`** spawns `serve` detached and **polls** `/_health`
  until it's up (never a fixed `sleep`), idempotently — running it twice
  reports `already_running`, not an error.
- **`<tool> daemon stop`** sends `/_shutdown` and polls `/_health` until it's
  down, idempotently — stopping an already-stopped daemon reports
  `already_stopped`, not an error.
- **`<tool> daemon status`** reports `running` (exit 0) or `stopped` (exit 3).
- A tool with **no embedded HTTP server** MAY use the **PID-file + signal**
  variant instead, with the same subcommand names and idempotency rules.

Full details in [PROTOCOL.md](PROTOCOL.md).

## A caveat this spec surfaced, in the open

Writing §1/§6 (interface binding) against real machin tools found that
[machin](https://github.com/javimosch/machin)'s `listen(port)` builtin (which
`machweb`'s `serve()` is built on) **always binds `0.0.0.0`** — there is
currently no way for a machin HTTP server to restrict its own bind interface.
A machin tool can still accept `--host`/`--port` flags for CLI-contract parity,
but must say so honestly (`guide`/`--help`) rather than claim a `--host
127.0.0.1` that doesn't actually restrict anything — see
[RECIPE.md](RECIPE.md#step-1--serve---host---port) for the documented gap and
the upstream fix (`listen_on(host, port)`) this spec is filing as a real gap
found by trying to write the spec against real tools, in the same
build-something-real-first spirit as the rest of the ecosystem.

## Reference implementations

Two tools independently converged on the `daemon start/stop/status` shape with
different mechanisms — the reason this is worth writing down rather than each
tool reinventing it slightly differently:

| Tool | Language | Mechanism |
|---|---|---|
| [chatsnip](https://github.com/javimosch/chatsnip) | machin | PID-file + `fork()`/`setsid()`/`kill()` |
| [machin-cms](https://github.com/javimosch/machin-cms) | machin | `system()` spawn + `GET /_health` / `POST /_shutdown` polling |

20+ additional machin tools (`poche`, `grepapi`, `hart`, `machin-live`,
`machin-share`, `roam-hub`, `roam-panel`, `vigie`, `peage`, `portier`, `relais`,
`crmd`, and others) already expose `/_health`/`/_shutdown` routes without a
shared contract for auth or bind-address safety — this spec is that contract.

## License

MIT — see [LICENSE](LICENSE). This is a convention; copy it, fork it, adapt it.
