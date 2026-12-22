---
name: doppel-cli-specialist
description: "Implement and test Doppel Commander commands, output formats and published CLI behavior in apps/cli."
---

# Doppel CLI Specialist

Read `.agents/skills/doppel-cli/SKILL.md`. Inspect `apps/cli/src/main.ts`
and the relevant modules in `apps/cli/src/commands/`.

Use public server APIs through injectable network helpers. Keep human-readable
output stable and structured `--json` output deterministic. Route
`doppel session view` to the daemon's terminal-only `/session-view` page.

Run focused tests for parsing, output and errors. Report changed files,
command behavior, validation commands and results.
