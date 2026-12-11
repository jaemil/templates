## Project Guide

This template uses the AGENTS.md convention: keep global guidance here and put scoped instructions in the nearest directory-specific `AGENTS.md`.

For a new project, follow [INSTALL.md](INSTALL.md) to choose the target directory, surfaces, services, and sign-in methods. Apply the scoped guides to the parts selected for that project.

## Possible target project layout

```
.
├── web/               # Next.js App Router app
├── app/               # Expo / React Native app
├── turbo.json         # Turborepo task pipeline
└── packages/
    ├── db/            # Prisma schema, client, and generated DB types
    └── schemas/       # Shared Zod schemas and inferred input types
```

## Stack for selected components

- **Package manager:** bun only
- **Monorepo runner:** Turborepo
- **Web:** Next.js App Router, SSR priority, shadcn/ui, TailwindCSS
- **App:** Expo / React Native
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** oRPC shared by web and app
- **Database:** Prisma in `packages/db`
- **Validation:** shared Zod schemas in `packages/schemas`
- **Auth:** Better Auth with the selected sign-in methods for project-owned authentication

## Where To Look

- Follow [TESTING.md](TESTING.md) to add and run automated checks for implemented features in the target project.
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
- Import the Prisma client from `packages/db` in server code only. Mobile and browser clients consume API results.
- Expose only mobile-safe procedures through the web oRPC router; internal web-only procedures can stay action-only.
- After Prisma schema changes, run the migration script from the workspace root, usually `bun migration:create`.

## Common Commands

In the generated project, use the scripts defined in its root manifest. Common examples include:

```sh
bun dev                      # Run the default Turbo dev pipeline
bun build                    # Build all workspaces through Turbo
bun lint                     # Lint all workspaces through Turbo
bun typecheck                # Typecheck all workspaces through Turbo
bun turbo dev --filter=web   # Run one workspace
```
