# AGENTS.md — coding guidelines for the cli-daemon-spec repo

This repo is a **specification**, not a running application. It defines a convention for
CLI daemon lifecycle management that other tools adopt. The guidelines below are for
agents maintaining this spec.

## Structure

| File | Purpose |
|---|---|
| `README.md` | agent-first overview — the contract in one breath, scope, reference implementations |
| `PROTOCOL.md` | normative contract (MUST/SHOULD) — the authoritative spec |
| `RECIPE.md` | how-to with reference snippets (machin + Go), including the PID-file variant |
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
  the spec was extracted from — see README's "prior art" framing). Update the table when
  a new tool adopts it.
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
2. Verify it actually conforms: loopback default on `serve`, `/_health` open and fast,
   `/_shutdown` token-gated off-loopback, `daemon start/stop/status` idempotent.
3. If it introduces a new adoption shape (a new language, or the PID-file variant done
   differently), add a snippet to `RECIPE.md`.

## When the spec changes

1. Update `PROTOCOL.md` with the new normative text.
2. Update `RECIPE.md` if the how-to changes.
3. Update `llms.txt` with the minimal contract summary.
4. Update `SKILL.md` and the in-repo copy (keep them in sync per the sed recipe above).
5. Update `health.schema.json` if the response shape changes.
6. Bump the version in `PROTOCOL.md`'s header.

## Known open item

The machin-specific gap documented in RECIPE.md Step 1 (`listen()` always binds
`0.0.0.0`, no host parameter) is a real upstream limitation, not a spec ambiguity. If
`listen_on(host, port)` (or an overload) lands in machin, update RECIPE.md Step 1 and
README's caveat section to drop the "honest gap" framing and show the real binding
call instead.
