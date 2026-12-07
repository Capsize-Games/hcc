# hcc roadmap

Living plan for the hcc terminal interface. headlesscode owns all
agent behavior; this repo owns presentation and interface config only.

## v0.1: REPL wrapper (done)

`hcc` opens headlesscode's terminal chat with hcc branding. Args pass
through; `--help` and `--version` are handled directly by `hcc`. Gated
by `just ci` and GitHub Actions ([.github/workflows/ci.yml](../.github/workflows/ci.yml)).

## Next: REPL hardening

- Force-quit fix: done in headlesscode (second Ctrl-C exits a hung turn
  with code 130, pinned by `test/keyboard.test.ts`), and `bin/hcc.mjs`
  forwards `SIGINT`/`SIGTERM` and fast-paths `--help`/`--version`
  without booting `tsx`.
- Keyboard audit: done (see [KEYBOARD.md](KEYBOARD.md), 13 states and 3
  cross-repo follow-ups H1-H3 filed there for headlesscode).
- `/help` parity review against headlesscode chat commands.

## Phase 2: Full TUI

Framework evaluation is complete in [TUI-EVAL.md](TUI-EVAL.md), which
recommends Ink. Build the full-screen Ink view layer (streaming panes,
diff view, approval prompts, session picker) while keeping the
headlesscode turn runner as the driver.

## Phase 3: Fleet attach

Optional mode that submits to and monitors fleet/RSI workers instead
of (or alongside) the local loop. Needs a queue/identity UX that does
not exist yet; do not start before Phase 2 lands.

## Distribution

Design decisions are documented in [DISTRIBUTION.md](DISTRIBUTION.md):
publish as `@capsizellc/hcc` (keeping the `hcc` binary), replace the
`file:../headlesscode` dependency with a published semver range, support
global npm install and `npx`, and version independently on `0.x`.
Remaining work is executing the publish checklist in
[DISTRIBUTION.md](DISTRIBUTION.md).

## Open decisions

- Single-binary packaging (pkg/caxa/deno) vs node+tsx runtime.
