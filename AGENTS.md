## Project Guide

This template uses the AGENTS.md convention: keep global guidance here and put scoped instructions in the nearest directory-specific `AGENTS.md`.

## Monorepo Shape

```
.
├── web/               # Next.js App Router app
├── app/               # Expo / React Native app
├── turbo.json         # Turborepo task pipeline
└── packages/
    ├── db/            # Prisma schema, client, and generated DB types
    └── schemas/       # Shared Zod schemas and inferred input types
```

## Fixed Stack

- **Package manager:** bun only
- **Monorepo runner:** Turborepo
- **Web:** Next.js App Router, SSR priority, shadcn/ui, TailwindCSS
- **App:** Expo / React Native
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** oRPC shared by web and app
- **Database:** Prisma in `packages/db`
- **Validation:** shared Zod schemas in `packages/schemas`
- **Auth:** better-auth with Google OAuth

## Where To Look

- `web/AGENTS.md` for Next.js, oRPC procedures, server/client component rules, forms, auth, i18n, pagination, rate limiting, and parallel routes.
- `app/AGENTS.md` for Expo / React Native, oRPC HTTP calls, TanStack Query, forms, env vars, and app i18n.
- `packages/AGENTS.md` for shared package rules.
- `packages/db/AGENTS.md` for Prisma schema, client exports, and migrations.
- `packages/schemas/AGENTS.md` for shared Zod schemas, inferred types, and pagination schemas.

## Global Rules

- Do not use npm, yarn, or pnpm commands.
- When the user asks to create a new project, ask what features and surfaces they need before scaffolding. Clarify whether they need `web`, `app`, database, auth, shared schemas, API, i18n, and other optional pieces so unused workspaces are not created by default.
- Run cross-workspace tasks through Turborepo from the repo root, usually `bun turbo <task>` or a root `bun <script>` that delegates to Turbo.
- Use Turbo filters for scoped work, for example `bun turbo build --filter=web` or `bun turbo lint --filter=@repo/schemas`.
- Put reusable validation in `packages/schemas`; do not duplicate schemas in app-specific code.
- Import Prisma client and DB types from `packages/db`; do not instantiate Prisma clients in apps.
- Expose only mobile-safe procedures through the web oRPC router; internal web-only procedures can stay action-only.
- After Prisma schema changes, run the migration script from the workspace root, usually `bun migration:create`.

## Common Commands

Use the exact scripts defined in `package.json`, but prefer this shape:

```sh
bun dev                      # Run the default Turbo dev pipeline
bun build                    # Build all workspaces through Turbo
bun lint                     # Lint all workspaces through Turbo
bun typecheck                # Typecheck all workspaces through Turbo
bun turbo dev --filter=web   # Run one workspace
```
