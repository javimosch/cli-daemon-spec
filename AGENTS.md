# AGENTS.md — coding guidelines for the cli-daemon-spec repo

This repo is a **specification**, not a running application. It defines a convention for
CLI daemon lifecycle management that other tools adopt. The guidelines below are for
agents maintaining this spec.

## Structure

| File | Purpose |
|---|---|
| `README.md` | agent-first overview — the contract in one breath, scope, reference implementations |
| `PROTOCOL.md` | normative contract (MUST/SHOULD) — the authoritative spec |
| `RECIPE.md` | how-to with reference snippets (machin + Go), including the no-HTTP variant |
| `llms.txt` | machine-first entry point — agents fetch this first |
| `health.schema.json` | JSON Schema for the `/_health` response |
| `SKILL.md` | drop-in skill at the repo root |
| `.agents/skills/add-daemon-command/SKILL.md` | in-repo skill for Devin CLI (same content as SKILL.md, relative links adjusted) |
| `LICENSE` | MIT |

## Editing rules

- **PROTOCOL.md is authoritative.** If a behavior change is needed, update PROTOCOL.md
  first, then propagate to RECIPE.md, llms.txt, SKILL.md, and the in-repo skill.
- **Use RFC 2119 keywords** (MUST, SHOULD, MAY) in PROTOCOL.md. Don't use them in other
  files — those are explanatory.
- **Keep snippets runnable.** Code in RECIPE.md should be copy-pasteable into a real tool.
  Use `myapp` as the placeholder tool name.
- **Reference implementations are real.** Only list tools that actually conform (or that
  the spec was extracted from — see README's "prior art" framing, and say which version
  they were checked against). Update the table when a new tool adopts it.
- **Security claims need evidence.** Don't say a named tool is vulnerable or conforming
  unless it was verified; say what was reproduced and how.
- **Invariants (since 2.0).** Never signal an unverified PID, or one taken from a
  shared record; never allow an unauthenticated `/_shutdown` on any bind; never
  require that route.
- **Keep the scope boundary explicit.** This spec is process lifecycle only. If someone
  proposes adding OS boot-persistence (systemd/launchd unit registration), that's a
  different, harder problem with no convergent prior art yet — don't fold it in here;
  it would need its own spec once real tools actually need it (see README §Scope).
- **No dependencies.** This is a spec repo — no package.json, no go.mod, no build step.
  Markdown + JSON only.

## File size

Keep every file under 500 LOC.

## Syncing the in-repo skill

`SKILL.md` (repo root) and `.agents/skills/add-daemon-command/SKILL.md` MUST have
identical content **except** the relative links to `PROTOCOL.md`/`RECIPE.md`, which are
`(PROTOCOL.md)`/`(RECIPE.md)` at the root and `(../../PROTOCOL.md)`/`(../../RECIPE.md)`
in the nested copy. When editing one, edit both:

```sh
sed -e 's#\[PROTOCOL.md\](PROTOCOL.md)#[PROTOCOL.md](../../PROTOCOL.md)#' \
    -e 's#\[RECIPE.md\](RECIPE.md)#[RECIPE.md](../../RECIPE.md)#' \
    SKILL.md > .agents/skills/add-daemon-command/SKILL.md
```

## When a new tool adopts the convention

1. Add it to the reference implementations table in `README.md`.
2. Verify it actually conforms (PROTOCOL.md §9): loopback default on `serve`, `/_health`
   open with `service` and `pid`, no `/_shutdown` (or one authenticated on every bind and
   failing closed), `daemon start/stop/status` idempotent, `stop` refusing unmanaged and
   unverified processes.
3. If it introduces a new adoption shape (a new language, or the no-HTTP variant done
   differently), add a snippet to `RECIPE.md`.

## When the spec changes

1. Update `PROTOCOL.md` with the new normative text.
2. Update `RECIPE.md` if the how-to changes.
3. Update `llms.txt` with the minimal contract summary.
4. Update `SKILL.md` and the in-repo copy (keep them in sync per the sed recipe above).
5. Update `health.schema.json` if the response shape changes.
6. Bump the version in `PROTOCOL.md`'s header; for a breaking change, record what
   changed and how to migrate (§10), and update the version in `llms.txt`, `README.md`,
   `RECIPE.md` and the skill.
7. Update `README.md`.
8. Run the `RECIPE.md` snippets against its "Verify" section.

## machin note

The 1.0 gap (`listen()` binds `0.0.0.0` with no host parameter) is closed upstream:
`listen_on(host, port)`, plus `serve_on`/`serve_on_quiet` in `machweb`. Snippets use
those.
