## Shared Packages Guide

Use this guide for files under `packages/`.

## Purpose

Shared packages are the source of truth for code used by both `web/` and `app/`.

```
packages/
├── db/        # Prisma schema, client, migrations, and generated DB types
└── schemas/   # Zod schemas and inferred TypeScript input types
```

## Rules

- Keep shared validation in `packages/schemas`; do not duplicate schemas in `web/` or `app/`.
- Keep Prisma schema and client setup in `packages/db`; only server code imports the Prisma client.
- Avoid importing app-specific code into shared packages.
- Keep shared packages framework-agnostic unless their purpose is explicitly framework-specific.
- Export stable public APIs from package entry points so apps do not rely on deep internal paths.
- Run package tasks through Turborepo from the repo root, using filters for scoped work.

## Dependency Direction

- Web server code may import from `packages/db` and `packages/schemas`. Browser components can consume schemas and API results.
- `app/` may import from `packages/schemas` and consume inferred API result types. Any import of a database type must use `import type`.
- `packages/schemas` should not import from `web/`, `app/`, or `packages/db`.
- `packages/db` should not import from `web/` or `app/`.

## Turbo Filters

Use the actual package names from each package's `package.json`:

```sh
bun turbo build --filter=@repo/db
bun turbo typecheck --filter=@repo/schemas
```
