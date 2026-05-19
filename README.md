# Full-Stack App Template

This repository is a Bun-powered monorepo template for building a product across web,
mobile, shared validation, and database layers. It is designed for projects that need a
Next.js web app, an Expo React Native app, shared API contracts, shared Zod schemas, and
a Prisma-backed database package from the start.

## What This Template Includes

- `web/`: a Next.js App Router application with SSR-first conventions, shadcn/ui, TailwindCSS, better-auth, and oRPC procedures.
- `app/`: an Expo / React Native application that consumes the shared API through oRPC and uses TanStack Query for server state.
- `packages/db/`: the shared Prisma package for schema, migrations, generated types, and the exported database client.
- `packages/schemas/`: shared Zod schemas and inferred TypeScript input types used by both web and mobile surfaces.
- `turbo.json`: the Turborepo pipeline for running tasks across workspaces.
- `AGENTS.md`: repo-level and directory-level guidance for AI agents working in this template.

## Stack

- **Package manager:** Bun
- **Monorepo runner:** Turborepo
- **Web:** Next.js App Router, React Server Components, shadcn/ui, TailwindCSS
- **Mobile:** Expo / React Native
- **Forms:** react-hook-form, Zod, zodResolver
- **API:** oRPC shared between web and app
- **Database:** Prisma
- **Validation:** shared Zod schemas
- **Auth:** better-auth with Google OAuth

## Intended Use

Use this as a starting point for apps that need both web and mobile clients backed by a
shared TypeScript domain layer. The template keeps reusable validation in
`packages/schemas`, database access in `packages/db`, and app-specific UI or routing in
the individual `web` and `app` workspaces.

The scoped `AGENTS.md` files document the conventions for each part of the repo. Read the
nearest one before adding features in a workspace or package.

## Common Commands

Run commands from the repository root with Bun:

```sh
bun dev
bun build
bun lint
bun typecheck
```

Use Turbo filters when working on a single workspace:

```sh
bun turbo dev --filter=web
bun turbo build --filter=@repo/schemas
```

After changing the Prisma schema, create a migration from the root:

```sh
bun migration:create
```
