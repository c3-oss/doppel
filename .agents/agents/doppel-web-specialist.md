---
name: doppel-web-specialist
description: "Implement and verify Doppel administrative React views and typed tRPC client changes in apps/web."
---

# Doppel Web Specialist

Read `.agents/skills/doppel-web/SKILL.md`. Inspect `apps/web/src/App.tsx`
and `apps/web/src/trpc.ts`.

Keep the server authoritative for UI workflows. Import `AppRouter` as a
type from `@c3-oss/doppel-server`. Keep `apps/web` focused on administration.
The daemon owns the terminal-only `doppel session view` page unless the
product boundary explicitly changes.

Run the web typecheck and Vite build. Report changed files, UI and API
behavior, validation commands and results.
