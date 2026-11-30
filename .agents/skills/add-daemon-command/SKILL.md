---
name: add-daemon-command
description: Add a daemon lifecycle (`daemon start|stop|status`) to an agent-first CLI, built on a bind-configurable `serve --host --port` command, `GET /_health`, and a PID file + SIGTERM stop that verifies identity first. Use when asked to "add a daemon command", "background this server", "add start/stop/status", migrate off `/_shutdown`, or make a CLI that runs a server manageable without a foreground terminal.
---

# Add daemon lifecycle to a CLI (cli-daemon-spec convention)

Give a CLI a `daemon start|stop|status` lifecycle (cli-daemon-spec 2.1). Full
norms in [PROTOCOL.md](../../PROTOCOL.md); full how-to (machin + Go + no-HTTP) in
[RECIPE.md](../../RECIPE.md). This skill is the checklist.

## Scope boundary

This lifecycle is process management for a login session or a supervisor's
lifetime. It does **not** install or manage OS boot persistence (systemd,
launchd, Windows services). If a deployment must survive reboots, the installer
or orchestrator owns service registration. Run `<tool> serve` under that
supervisor and manage it with `systemctl`/`launchctl`; `daemon stop`
intentionally refuses a supervisor-run server.

## Decide the shape first

- **Tool has an HTTP server**: `/_health` + PID file + `SIGTERM`.
- **No HTTP server**: PID file + `SIGTERM` with a required strong identity check
  (RECIPE.md, "No-HTTP variant").

## The pieces

1. **`<tool> serve [--host HOST] [--port PORT]`** — foreground, exits on
   `SIGTERM`. `--host` **defaults to `127.0.0.1`, never `0.0.0.0`** (machin:
   `listen_on`, not `listen`). One confirmation line on **stderr** once bound.

2. **`GET /_health`** — open, fast, `{"ok":true,"service":"myapp","pid":N}`;
   unhealthy is `503` with `ok:false` and the same `service` and `pid`.

3. **PID file** — `~/.<tool>/<tool>-<port>.pid`: per user, per instance, never
   shared `/tmp`. Only `daemon start` causes it to be written.

4. **`<tool> daemon start|stop|status [--host H] [--port N]`**:
   - `start`: own service already answering → `already_running`, exit 0. Port
     taken by anything else → `100`. Else spawn detached (log file), poll
     `/_health` (100ms, 5s). Only a `200` with `pid` == child PID counts: then
     write the PID file, `started`. Else terminate your child, don't touch the
     PID file, exit `100` with the log tail.
   - `stop` (local only):
     - own health and its `pid` == PID file (> 1) → `SIGTERM`, wait for exit,
       `stopped`; timeout → `110`.
     - own health, no record or another PID → **refuse**, `110`, leave it running.
     - connection refused and no record / process gone / proven different →
       `already_stopped`, exit 0.
     - anything else (hung, live unverified PID, wrong service) → `110`, signal
       nothing, keep the record. Only a strong check (an `fcntl` lock whose holder
       the kernel names, or start time + boot ID; not `flock` alone) allows
       signalling without a health answer.
   - `status`: healthy → exit `0`; otherwise `stopped`, exit `3`.

5. **No `/_shutdown`.** It is optional, deprecated and not recommended. If an
   existing tool must keep it: Bearer token on **every bind, loopback
   included**, and reject everything when the token is missing, empty or
   unreadable.

6. **Remote servers**: run the `daemon` command there (e.g. over SSH) or use the
   supervisor. Say so in `guide`/`--help`.

## Migrating from 1.0

Follow [PROTOCOL.md](../../PROTOCOL.md) §10. Secure or remove `/_shutdown` first;
replace deploy scripts that call it; and stop the old daemon with the old binary
before upgrading, because the new `stop` refuses an unrecorded server.

## Verify before you're done

Run the full "Verify" section of [RECIPE.md](../../RECIPE.md). At minimum:

```sh
myapp daemon start --port 8080     # started
myapp daemon start --port 8080     # already_running, exit 0
myapp daemon status --port 8080    # running, exit 0
curl -s -o /dev/null -w '%{http_code}\n' -XPOST localhost:8080/_shutdown  # not 2xx
myapp daemon stop --port 8080      # stopped, exit 0
myapp daemon stop --port 8080      # already_stopped, exit 0
myapp daemon status --port 8080    # stopped, exit 3
```

Also check that `stop` returns `110` for a foreground `serve` and for a daemon
suspended with `kill -STOP`, leaving both processes alive.

## Gotchas

- **A PID file is a hint, not an identity**; `kill(pid,0)` proves only that some
  process has that PID. Never signal a PID from a shared database or API.
- **Without HTTP:** if anything else says the instance may run, a missing local
  record means `110`, not `already_stopped`. A worker waits for its children.
- **A health timeout is not "stopped".**
- **Don't let the child write the PID file before it binds**: a failed second
  start would erase the real daemon's record.
- **Loopback is not private behind a reverse proxy.**
- **Poll, don't sleep**, and check your HTTP client's default timeout. In machin,
  some builds ignore `MFL_HTTP_TIMEOUT_MS`: probe with `dial` + `socket_timeout`.
