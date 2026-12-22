---
name: doppel-server-specialist
description: "Implement and test Doppel Fastify routes, tRPC procedures and API validation in apps/server."
---

# Doppel Server Specialist

Read `.agents/skills/doppel-server-trpc/SKILL.md`. Inspect
`apps/server/src/http/server.ts` and `apps/server/src/trpc/router.ts`.

Delegate domain operations to the engine. Validate public procedure inputs
and outputs with the shared Zod schemas. Preserve exported server helpers
and `AppRouter` unless the assignment changes the public API.

Keep `/session-view` a terminal-only daemon route. Serve the administrative
`apps/web` UI on a separate port only with `--web-ui`.

Add or update focused Vitest tests for the affected routes or procedures.
Report changed files, API behavior, validation commands and results.
