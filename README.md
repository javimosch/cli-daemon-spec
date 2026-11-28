# cli-daemon-spec — a daemon lifecycle convention for agent-first CLIs

A tiny, copy-pasteable convention for giving any command-line tool a
**`daemon start|stop|status`** lifecycle, built on a bind-configurable
**`serve`** command, a **`GET /_health`** route, and a **PID file + `SIGTERM`**
stop. Protocol version **2.1** ([what changed](PROTOCOL.md#10-changes-and-migration)).

```sh
myapp daemon start --port 8080
# -> {"ok":true,"daemon":"started","host":"127.0.0.1","port":8080,"log":"~/.myapp/serve-8080.log"}

myapp daemon status --port 8080
# -> {"ok":true,"daemon":"running","host":"127.0.0.1","port":8080}   (exit 0)

myapp daemon stop --port 8080
# -> {"ok":true,"daemon":"stopped"}   (exit 0)
```

## Why

Daemon-capable CLIs tend to reinvent this by hand. A survey of 25+ tools made
while writing version 1.0 found the same three subcommand names built on two
different mechanisms (a PID file + `kill()`, and an HTTP probe with
`/_health`/`/_shutdown`), with no shared contract for authentication or bind
address. This convention writes one down.

Version 2.0 settles the mechanism: **stop with a PID file and `SIGTERM`, after
verifying the process's identity**, also for tools with an HTTP server. Version
1.0 preferred `POST /_shutdown` and let loopback binds skip its token. A reverse
proxy breaks that assumption: in a local reproduction of such a bind (`hart`,
loopback, behind Traefik), an anonymous `POST /_shutdown` was accepted. The route
is now optional, deprecated, and must be authenticated everywhere if present.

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
| **[PROTOCOL.md](PROTOCOL.md)** | implementers | the normative contract (MUST/SHOULD): serve, health, daemon lifecycle, PID verification, the deprecated shutdown route, binding, migration |
| **[RECIPE.md](RECIPE.md)** | implementers | the how-to with machin and Go reference snippets, plus the no-HTTP variant |
| **[llms.txt](llms.txt)** | agents | the machine-first entry point — fetch this first |
| **[health.schema.json](health.schema.json)** | everyone | JSON Schema for the `/_health` response |
| **[SKILL.md](SKILL.md)** | agents | drop-in skill: "add daemon lifecycle to this CLI" |

## The contract in one breath

- **`<tool> serve [--host HOST] [--port PORT]`** runs the server in the
  foreground. `--host` defaults to `127.0.0.1` — **never `0.0.0.0`** — binding
  wider is an explicit, deliberate `--host` choice, not a default.
- **`GET /_health`** is open (no auth), fast, and returns `{"ok":true,"service":"...","pid":N}`.
- **`<tool> daemon start`** spawns `serve` detached, **polls** `/_health` until
  it answers with the child's PID (never a fixed `sleep`), and only then writes a
  per-user, per-instance PID file. Running it twice reports `already_running`.
- **`<tool> daemon stop`** sends `SIGTERM`, **only to a verified process**: with
  HTTP, the PID file must match the PID that this tool's `/_health` reports. A
  server that `daemon start` did not launch is refused (exit 110) and left
  running. Where nothing runs, it reports `already_stopped` (exit 0).
- **A hung daemon is not a stopped one.** If health gives no answer but the
  recorded process may be alive, `stop` exits 110 and signals nothing, unless a
  stronger local check proves the process's identity.
- **`<tool> daemon status`** reports `running` (exit 0) or `stopped` (exit 3).
- **`POST /_shutdown`** is optional, **deprecated and not recommended**. If
  shipped, it requires a token on every bind, loopback included, and fails closed.
- **Remote servers:** run the `daemon` command on the server (e.g. over SSH), or
  use its supervisor. Nothing is started or stopped over HTTP.
- A tool with **no embedded HTTP server** uses the same subcommands, with a
  required strong identity check (such as an `fcntl` lock whose holder the kernel
  names; `flock` alone is not enough).
- **Never signal a PID from a shared record**, such as a database another machine
  writes to.

Full details in [PROTOCOL.md](PROTOCOL.md).

## A gap this spec surfaced

Writing §1/§6 against real machin tools found that machin's `listen(port)` (and
`serve()` built on it) always binds `0.0.0.0`. machin has since gained
`listen_on(host, port)`, with `serve_on` / `serve_on_quiet` in `machweb`; use
those so `--host` really restricts the bind. See
[RECIPE.md](RECIPE.md#step-1--serve---host---port).

## Checking conformance

[cli-spec-conformance](https://github.com/javimosch/cli-spec-conformance) 2.0
checks the HTTP shape of this spec by running your tool:
`cli-spec-conformance check ./mytool --specs daemon`. It does not cover the
no-HTTP variant.

## Reference implementations

These are the prior art that version 1.0 was extracted from. **They have not
been checked against any 2.x version**, so don't read this table as a conformance
claim.

| Tool | Language | Mechanism when surveyed |
|---|---|---|
| [chatsnip](https://github.com/javimosch/chatsnip) | machin | PID-file + `fork()`/`setsid()`/`kill()` |
| [machin-cms](https://github.com/javimosch/machin-cms) | machin | `system()` spawn + `GET /_health` / `POST /_shutdown` polling |

The 1.0 survey also noted other machin tools exposing `/_health` and/or
`/_shutdown` (`poche`, `grepapi`, `hart`, `machin-live`, `machin-share`,
`roam-hub`, `roam-panel`, `vigie`, `peage`, `portier`, `relais`, `crmd`, among
others). Their current behavior has not been reassessed here.

## License

MIT — see [LICENSE](LICENSE). This is a convention; copy it, fork it, adapt it.
