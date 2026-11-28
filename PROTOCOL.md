# The daemon lifecycle convention — protocol

Version 2.1 (changes and migration: §10). The key words MUST, MUST NOT,
SHOULD, SHOULD NOT, and MAY are used as in RFC 2119.

This document defines a convention with three parts: a **bind-configurable serve
command**, an HTTP health endpoint (`GET /_health`), and a **daemon lifecycle
command** (`start`/`stop`/`status`) that stops its daemon with a **PID file +
`SIGTERM`**. A tool with an embedded HTTP server implements §1, §2, §4 and §5.
A tool without one implements §4 as modified by §5.5.

This spec is scoped to **process lifecycle only** — starting, stopping, and
probing a long-running process for the duration of a login session or a
supervisor's lifetime. It deliberately does NOT cover OS-level boot persistence
(systemd/launchd unit registration); see [README.md](README.md#scope) for why.

---

## 1. The serve command — `<tool> serve`

A conforming tool exposes:

```
<tool> serve [--host HOST] [--port PORT]
```

- Runs the tool's HTTP server in the **foreground** — it blocks until stopped
  (Ctrl-C or a signal). This is the primitive; §4's `daemon start`
  is what backgrounds it.
- MUST exit when sent `SIGTERM`. It SHOULD stop accepting new connections and
  MAY give in-flight requests a bounded grace period (reference: 2 seconds)
  before exiting unconditionally. A process running as PID 1 (a container
  entrypoint) gets no default `SIGTERM` action and needs an explicit handler.
- `--port` MUST have a documented, compiled-in default (surfaced via
  `help-json`, per [cli-output-spec](https://github.com/javimosch/cli-output-spec)).
- `--host` default MUST be `127.0.0.1` (loopback-only). A tool MUST NOT default
  to `0.0.0.0` (all interfaces) — see §6 for why this is the load-bearing rule
  in this spec. Binding to `0.0.0.0` or a specific LAN/public address MUST be an
  explicit, deliberate choice by the caller via `--host`.
- A tool MAY additionally accept `--bind HOST:PORT` as shorthand for both. If a
  tool supports both forms, `--host`/`--port` SHOULD take precedence when both
  are given.
- Env var overrides SHOULD be consulted when the flag is absent, flags winning
  when both are present: `<TOOL>_HOST` / `<TOOL>_PORT` (or a single
  `<TOOL>_LISTEN=host:port`).
- MUST print one confirmation line to **stderr** (never stdout — this is
  context, not data, per cli-output-spec §1) once bound and before entering the
  accept loop:
  ```
  [serve] listening on http://127.0.0.1:8080
  ```
  An agent scripting "launch, then poll health" needs this to exist and to be
  flushed immediately (many runtimes/agents pipe a daemon's stdio; fully
  buffered output means the line never arrives before a reader's timeout).

---

## 2. Health — `GET /_health`

- MUST be **open** (no auth) — the same rationale as
  [cli-update-spec](https://github.com/javimosch/cli-update-spec)'s `/version`:
  a liveness probe that requires auth can't be used to detect "auth itself is
  broken".
- MUST return `200` with `{"ok":true,"service":"<tool>","pid":<int>}` when
  healthy.
- `pid` MUST be the process that `daemon start` records and that `daemon stop`
  signals. For a multi-process server that is the supervising process, whose
  `SIGTERM` handling stops the rest.
- SHOULD return `503` with `{"ok":false,"service":"<tool>","pid":<int>}` if the
  tool considers itself unhealthy (e.g. it lost its database connection) rather
  than reporting `200` unconditionally. A `503` MUST also carry `pid`:
  otherwise `stop` cannot verify, and so cannot stop, an unhealthy daemon.
- SHOULD respond in well under a second — no heavy checks (a deep DB round
  trip, an outbound API call) on this path. A tool that needs a deeper check
  SHOULD expose it as a separate route (e.g. `/_ready`), not overload
  `/_health`.

---

## 3. Deprecated: `POST /_shutdown`

The route is **OPTIONAL, DEPRECATED and NOT RECOMMENDED**. A new tool SHOULD NOT
ship it, and an existing tool SHOULD remove it. A tool without it is fully
conforming; clients and conformance checks MUST NOT require it.

Why: the bind address does not say who can reach a route. A server bound to
`127.0.0.1` behind a reverse proxy is reachable by whoever can reach the proxy,
and the proxy's connection arrives from loopback. In a local reproduction of
that setup (a loopback-bound `hart` instance behind Traefik), an anonymous
`POST /_shutdown` was accepted. Version 1.0 allowed exactly that.

A tool that still ships the route:

- MUST require `Authorization: Bearer <token>` on **every bind, loopback
  included**. There is no exemption based on bind address, peer address or
  forwarding headers.
- MUST **fail closed**. If the expected token is missing, empty, unreadable, or
  could not be generated or stored, the server MUST reject every shutdown
  request (or not register the route). An empty expected token MUST NOT mean
  "no authentication".
- MUST answer a request without a valid token with a non-success status (`403`;
  `401` is also acceptable) and MUST keep running.
- MUST generate the token from a cryptographically secure source (at least 128
  bits) and store it in a file readable only by its owner (mode `0600`).
  Reference: `~/.<tool>/shutdown-<port>.token`, regenerated on every `serve`.
  It SHOULD create the file with that mode rather than tighten it afterwards,
  and SHOULD compare tokens in constant time.
- On a valid request, MUST respond `200 {"ok":true,"stopping":true}` before
  exiting, so the caller sees a response rather than a connection reset.
- MUST NOT present the route as a way to manage a remote server (§4,
  "Remote servers").

`daemon stop` SHOULD use §5. A 1.0 tool whose `stop` still calls the route
remains conforming if the route meets every rule above, provided that: the
client sends the token only to a daemon on the same machine; a client that
cannot read the token fails with exit `110`; and `stop` reports
`already_stopped` only when nothing accepts connections on `host:port`.

---

## 4. The daemon lifecycle command — `<tool> daemon <start|stop|status>`

```
<tool> daemon start  [--host HOST] [--port PORT]
<tool> daemon stop   [--host HOST] [--port PORT]
<tool> daemon status [--host HOST] [--port PORT]
```

The process-lifecycle wrapper around §1–§2. It does not touch OS service
managers — see [README.md](README.md#scope).

When `--host` is a wildcard (`0.0.0.0`, `::`), the CLI probes the matching
loopback address. "Nothing is accepting connections" below means a TCP connect to
`host:port` is refused. A connection that is accepted but gets no timely or
usable answer is **not** that: something is there.

Every probe MUST have a bounded timeout. Check your HTTP client's default; some
are minutes long or unlimited.

### `start`

- MUST be **idempotent**: if `/_health` answers (`200` or `503`) with this
  tool's `service`, `start` MUST NOT spawn a second instance. It reports
  `{"ok":true,"daemon":"already_running","host":"...","port":N}` and exits 0.
- If something else is accepting connections on `host:port` (another service, or
  no usable health answer), `start` MUST NOT report success. It exits `100`.
- Otherwise MUST launch `<tool> serve --host H --port P` (or the same server
  code in a forked child) **detached** from the invoking terminal: stdio
  redirected to a log file, surviving the parent CLI process. It MUST know the
  child's actual PID — not that of an intermediate shell.
- MUST poll `GET /_health` (reference: every 100ms, 5s total timeout) rather than
  assume success from a fixed `sleep()`.
- Success requires a `200` whose `service` is this tool **and whose `pid` equals
  the child's PID**. Only then does `start` write the PID file (§5.1) and report
  `{"ok":true,"daemon":"started","host":"...","port":N,"log":"<path>"}`, exit 0.
- Otherwise it MUST exit `100` (external/integration), MUST NOT create or
  overwrite the PID file, and MUST terminate the child it just spawned if that
  child is still running (an unrecorded daemon could not be stopped later). The
  error `message` SHOULD include the log tail.

### `stop`

`stop` acts on a process **on the machine it runs on**, in the same PID
namespace. A PID reported by another host or container means nothing locally:
`stop` MUST NOT signal when `--host` is not this machine.

It MUST probe `GET /_health`, then apply the first matching row. "Record" is the
PID in this instance's PID file; "verified" is defined in §5.2.

| What `stop` finds | Required behavior |
|---|---|
| This tool's health answer, `pid` equals the record, and §5.2 holds | `SIGTERM` that PID, confirm (below), report `stopped`, exit 0 |
| This tool's health answer, but no record or a different `pid` | **Refuse**: exit `110`, signal nothing, leave the server running and the PID file untouched |
| No usable health answer, and the record is verified by a strong check (§5.3) | MAY `SIGTERM` it and confirm; otherwise exit `110` as in the last row |
| Nothing accepting connections, and there is no record, its process is gone, or a strong check proves it is a different process | Remove any stale PID file; `{"ok":true,"daemon":"already_stopped"}`, exit 0 |
| Anything else: a recorded process is alive but unverified, or something accepts connections without a usable health answer from this tool | Exit `110`. MUST NOT signal, MUST NOT report success, MUST NOT delete the record of a live process |

- The refusal message SHOULD say the server was not started by `daemon start`
  for this user, and to stop it with whatever started it (its supervisor,
  Ctrl-C).
- **A hung daemon** is the last row. Health being unreachable does not prove the
  daemon stopped, and a live PID does not prove it is the daemon. Without a
  strong check (§5.3), `stop` cannot tell a hung daemon from an unrelated process
  that reused the PID. The message SHOULD name the PID and PID file so that an
  operator can inspect the process and decide. The same applies after a reboot
  if the recorded PID now belongs to another live process: `stop` keeps failing
  until a person removes the file, unless a strong check settles it.
- After signalling, `stop` MUST poll with a bounded timeout (reference: 100ms
  steps, 5s) and MUST NOT report `stopped` until the process has exited or, at
  minimum, connections to `host:port` are refused. A health timeout alone is not
  confirmation. It SHOULD confirm that the process itself exited.
- On confirmed stop: remove the PID file; `{"ok":true,"daemon":"stopped"}`, exit
  0. On timeout: exit `110` and keep the PID file. `stop` SHOULD NOT escalate to
  `SIGKILL` on its own.

Stopping twice, or where nothing was started, is a success (the same principle
as [cli-update-spec](https://github.com/javimosch/cli-update-spec)'s
`uninstall`).

### `status`

- MUST probe `GET /_health`. It signals nothing and changes nothing.
- This tool answers `200`: `{"ok":true,"daemon":"running","host":"...","port":N}`,
  exit `0`. This includes a server not started by `daemon start`.
- Otherwise: `{"ok":true,"daemon":"stopped"}`, exit `3`. This means "no healthy
  answer", not "no process exists": a hung or unhealthy daemon lands here.

### Remote servers

Start and stop are **local** operations. To manage a daemon on a server, run the
`daemon` command on that server (for example
`ssh user@host '<tool> daemon stop --port 8080'`, as the user who started it, so
that the same PID file is found) or use the supervisor that runs it
(`systemctl`, a container runtime). This convention defines no way to start or
stop a daemon over HTTP.

A supervisor-run `serve` has no PID file, so `daemon stop` refuses it with `110`.
That is intended: signalling it behind the supervisor's back is the wrong tool.

---

## 5. The PID file: verify identity before signalling

A PID file can be stale (crash, reboot), and the operating system reuses PIDs. A
number read from a file is **never by itself** permission to signal.

The PID to signal MUST come from this machine: the instance's PID file or the
kernel. A PID from a shared database, an API response or any other record that
another machine can write MUST NOT be signalled, even if the record also names a
host. (`/_health` in §5.2 only confirms the local record.)

### 5.1 The file

- MUST live in a per-user directory that other users cannot write to (reference:
  `~/.<tool>/`, mode `0700`). It MUST NOT use a shared path such as
  `/tmp/<tool>.pid`.
- MUST be distinct for each instance that can run at the same time. Reference:
  one per port, `~/.<tool>/<tool>-<port>.pid` (include the host too if one port
  can be served on several addresses).
- MUST be written only for a daemon launched by `daemon start`. A plain `serve`
  MUST NOT write it.
- MUST NOT be overwritten by a start attempt that has not succeeded (§4): a child
  that failed to bind must not erase the record of the process holding the port.

### 5.2 Verification with a health endpoint

Before signalling on the strength of a health answer, **all** of these MUST hold:

1. the answer's `service` is this tool;
2. the answer's `pid` equals the PID in this instance's PID file;
3. that PID is greater than 1 (`kill` treats `0` and negative values as process
   groups or "everything");
4. no strong check the tool records (§5.3) contradicts it.

`/_health` is not authenticated, so this is a guard against mistakes (stale file,
PID reuse, the wrong server on the port), not against a hostile local process.
Two machines or containers can also report the same small PID, hence the
local-only rule in §4. A short window between check and signal remains.

### 5.3 Strong checks (OPTIONAL with HTTP)

A strong check identifies the process using only local operating system facts, so
it works when the daemon cannot answer. Either of these is one:

**A POSIX record lock (RECOMMENDED).** The daemon takes an `fcntl` write lock
(`F_SETLK`) on its PID file and holds it for its whole life. A client asks with
`F_GETLK`, and the **kernel** names the holder. The PID to signal is the one the
kernel returns, never the file's content, and it MUST be greater than 1. Asking
takes no lock, so it cannot disturb a daemon that is starting, and forked
children do not inherit the lock.

- The daemon MUST NOT open its PID file again: closing **any** descriptor of a
  file releases all of the process's record locks on it. This includes a
  descriptor closed by `exec`. A process also cannot see its own lock.
- If another host or PID namespace could see the file (a shared home directory, a
  volume mounted into a container), the holder's PID may mean nothing here. After
  taking the lock, the daemon MUST write its boot ID and PID namespace to the
  file, and the client MUST compare them with its own before signalling.

**Process start time and boot ID**, recorded with the PID and compared before
signalling (Linux: field 22 of `/proc/<pid>/stat`, and
`/proc/sys/kernel/random/boot_id`; compare the PID namespace too if the file is
shared as above).

**`flock` alone is not a strong check.** It shows that *some* process holds the
file, not which one. Between a new daemon taking the lock and replacing the
content, the file still names the previous daemon, whose PID may have been
reused. A tool that uses `flock` MUST also verify the recorded PID by start time
and boot ID before signalling it. Probing also takes a lock: while a client holds
a shared probe lock, the daemon's non-blocking exclusive lock fails, so the daemon
MUST retry it for a bounded time. The `flock` descriptor MUST NOT be inherited by
child processes (close-on-exec, and closed in forked children), or a surviving
child keeps the lock. (Both `flock` behaviors, and `F_GETLK` naming the holder
while the file held another number, were reproduced on Linux 6.8. Other systems
were not tested.)

`kill(pid, 0)`, the process name, and "the PID file exists" are **not** strong
checks. `kill(pid, 0)` is useful only in the negative: if it fails, no process
that this user can signal has that PID, and the record is stale. (A daemon that
switches to another user needs its supervisor to stop it.)

### 5.4 Implementations that cannot verify

If neither §5.2 nor §5.3 succeeds, do not signal. Fail with `110` and say why.

### 5.5 Tools with no HTTP server

The same subcommand names, idempotency and exit codes apply. With no health
answer, a strong check (§5.3) is **REQUIRED**:

- `start`: if the record is verified, report `already_running`. Otherwise
  detach, and report `started` only once the child is verified and recorded;
  else exit `100`.
- `stop`: verified → `SIGTERM`, wait for exit (bounded), `stopped`; on timeout,
  `110`. No record (but see "A missing record" below), process gone, or proven
  to be a different process →
  `already_stopped`, exit 0. Cannot determine → `110`, signal nothing.
- `status`: verified → `running`, exit 0; proven not running → `stopped`, exit 3;
  cannot determine → `110`.

**A missing record is not always proof.** The PID file is per user and per
machine. If it is the only trace of an instance, "no record" means it is not
running. A tool that has other evidence the instance may be running (a database
record shared between machines, a job another user or host started) MUST NOT
report it as stopped on the strength of a missing local file: `stop` and `status`
exit `110`, say which path they looked at, and leave the shared record unchanged.

**Child processes.** The daemon's exit, or its released lock, says nothing about
processes it started. A daemon whose work runs in child processes MUST, on
`SIGTERM`, ask them to end, and SHOULD NOT exit before they have. If they do not
end, `stop` times out with `110`, which is the truthful answer. Forwarding the
signal and then exiting at once does not meet this: a child that ignores
`SIGTERM` keeps working while `stop` reports `stopped`. A tool MUST NOT claim
that more has stopped than it has checked. (Found while fixing exactly this in a
job supervisor: with a command that ignored `SIGTERM`, the supervisor exited and
the command ran on.)

---

## 6. Interface binding is the caller's decision, not the tool's default

The tools surveyed while writing version 1.0 bound all interfaces (built on a
`listen(port)`-shaped primitive with no host parameter) — convenient to write,
wrong default to ship. A convention whose entire premise is "an agent can spin
this daemon up without thinking about it" cannot default to exposing it to the
network.

A conforming tool's underlying listen call MUST accept a host parameter so
`--host 127.0.0.1` (the default) actually restricts the bind, not merely
labels it. See [RECIPE.md](RECIPE.md) for the machin builtin that does this
(`listen_on`, not `listen`). A loopback bind limits which sockets accept
connections; it is **not** access control once a reverse proxy, tunnel or port
forward sits in front of it (§3).

---

## 7. Exit codes

| Code | Meaning |
|---|---|
| 0 | success: started, stopped, already-running, already-stopped, or status = running |
| 3 | `status`: no healthy daemon (steady state, not an error) |
| 80 | invalid arguments |
| 100 | `start` failed — no healthy daemon with the child's PID |
| 110 | `stop` failed — refused (unmanaged or unverified), could not determine the state, or the daemon did not exit in time. Also `status` in §5.5 when state cannot be determined |

---

## 8. What NOT to do

- **Don't default to `0.0.0.0`.** Loopback by default; a LAN/public bind is an
  explicit `--host`.
- **Don't treat loopback as authentication.** A reverse proxy makes it reachable.
- **Don't ship `/_shutdown`.** If you must, never unauthenticated, on any bind,
  and fail closed.
- **Don't signal a PID you haven't verified**, including from a "helpful"
  fallback when health is unreachable.
- **Don't report `already_stopped` because health timed out.**
- **Don't put the PID file in a shared directory.**
- **Don't replace polling with a fixed `sleep()`.** Poll with a bounded total
  timeout instead.
- **Don't fail the idempotent cases.** `start` on an already-running daemon and
  `stop` where nothing runs are both successes.
- **Don't block indefinitely.** Bound every wait so a hung daemon can't hang the
  CLI that's trying to manage it.

---

## 9. Conformance summary

A tool with an embedded HTTP server conforms if it:

- exposes `<tool> serve --host --port` per §1, binding to `127.0.0.1` by
  default and exiting on `SIGTERM`;
- exposes `GET /_health` per §2, open, fast, with `service` and `pid`;
- either has **no** `/_shutdown` route (recommended) or one meeting all of §3;
- exposes `<tool> daemon start|stop|status` per §4, idempotent, stopping by PID
  file + `SIGTERM` only after verification per §5 (or, deprecated, by the §3
  route).

A tool with no embedded HTTP server conforms if it implements §4's subcommands
as specified in §5.5, with §5.1's file rules.

---

## 10. Changes and migration

### From 2.0 to 2.1

Stop, with or without HTTP, never takes its PID from a shared record. For strong
checks: an `fcntl` record lock is added and recommended; `flock` alone no longer
qualifies, because it does not identify the holder. For tools without HTTP, a
missing local record is not proof when other evidence exists, and a daemon waits
for its children. An HTTP tool with no strong check needs no change. To migrate
from `flock`, take an `fcntl` lock instead ([RECIPE.md](RECIPE.md#no-http-variant)),
or add the start time and boot ID check. A daemon already running holds the old
kind of lock, which `F_GETLK` does not report on Linux: stop it with the old
binary before upgrading, or the new `stop` would call it already stopped.

### From 1.0 to 2.0

| Topic | 1.0 | 2.0 |
|---|---|---|
| Stop mechanism | HTTP preferred; PID file for tools without HTTP | PID file + `SIGTERM` preferred for all tools |
| `/_shutdown` | required with HTTP | optional, deprecated, not recommended |
| Token | required off-loopback; loopback MAY skip | if the route exists: every bind, fail closed |
| PID file location | `~/.<tool>/` or `/tmp/` | per-user directory only, one per instance |
| Signalling | any live PID from the file | only a verified PID |
| `stop`, health unreachable | always `already_stopped` | only if nothing accepts connections and no live, possibly-ours process is recorded |
| `503` body | `ok`, `service` | `ok`, `service`, `pid` (schema now requires all three) |
| Without HTTP | `kill(pid, 0)` | strong check required |
| Remote management | not addressed | run the CLI on the server, or use its supervisor |

To migrate an existing implementation:

1. **First, if you ship `/_shutdown`**: remove it, or require the token on every
   bind and fail closed. Redeploy and restart: a running old process keeps the
   old behavior.
2. Add `pid` to every health answer, including `503`.
3. Move the PID file to a per-user, per-instance path. Write it only after
   health confirms the child's PID.
4. Replace `stop` with the table in §4. Without HTTP, add a strong check.
5. Replace remote `POST /_shutdown` calls (deploy scripts, CI, monitoring) with
   the CLI over SSH or the supervisor.
6. **Upgrade transition.** A daemon started by the old version may have no usable
   PID file, so the new `stop` refuses it. Stop it with the old binary before
   upgrading, or stop it once by hand after confirming the process identity.
   Then delete obsolete `/tmp/<tool>.pid` and `shutdown.token` files.
