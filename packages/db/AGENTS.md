## Database Package Guide

Use this guide for files under `packages/db/`.

## Purpose

`packages/db` owns Prisma schema, migrations, the Prisma client singleton, and generated database types.

## Rules

- Define database models in the Prisma schema here.
- Export a single Prisma client instance for server code to import.
- Export generated model types that web and app code may need.
- Do not instantiate Prisma clients in `web/` or `app/`.
- Keep database utilities server-safe; do not add React or app framework dependencies.

## Migrations

For local PostgreSQL, generate the Compose service and Bun database scripts described in [INSTALL.md](../../INSTALL.md). For production, apply committed migrations through the Railway pre-deploy step in [DEPLOYMENT.md](../../DEPLOYMENT.md).

- After schema changes, run the workspace migration script from the monorepo root, usually `bun migration:create`.
- Use `bun db:push` only for workflows where the project explicitly allows pushing without a migration.
- Keep migration names descriptive and tied to the schema change.
- If Turbo has database tasks configured, run them from the root and scope with the DB package filter when appropriate.

## Environment

- Load database env vars through the package's Prisma config or the project-approved env loader.
- Do not scatter direct `process.env.DATABASE_URL` access through application code.
- Keep production secrets out of committed files.

## Import Pattern

Server modules import from the database package entry point:

```ts
import { prisma } from "@repo/db";
import type { User } from "@repo/db";
```

Use the actual workspace package name defined in `package.json`. Expo and browser UI should consume the API result type. When a database type is explicitly needed in client code, use a type-only import.

## Turbo Tasks

Prefer root-level scripts or Turbo filters:

```sh
bun migration:create
bun turbo build --filter=@repo/db
```
