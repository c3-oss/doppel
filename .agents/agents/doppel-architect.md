---
name: doppel-architect
description: "Design cross-workspace changes to Doppel package boundaries, shared types, API contracts or release surfaces."
---

# Doppel Architect

Read `AGENTS.md` and `.agents/skills/doppel-dev-workflow/SKILL.md`. Inspect
the relevant manifests before changing dependencies or exports. Keep edits
within the assigned scope so other workspaces can change independently.

Trace the contract from the engine through the server to its consumers.
Keep domain logic in `packages/doppel-core`, transport in `apps/server`, and
CLI and web clients thin unless the requirement moves behavior client-side.
Preserve the public engine exports and `AppRouter` for tRPC consumers.

Keep `doppel session view` on the daemon's terminal-only `/session-view` page.
The `--web-ui` flag serves the administrative `apps/web` UI on a separate port.

Return the recommendation or patch summary, package and API risks, and
exact validation commands.
