## Schemas Package Guide

Use this guide for files under `packages/schemas/`.

## Purpose

`packages/schemas` owns shared Zod validation schemas and inferred input types for web procedures, web forms, and app forms.

## Rules

- Define schemas once here and reuse them in `web/` and `app/`.
- Export schemas from feature files and from the package entry point.
- Export inferred input types beside the schema.
- Keep schemas framework-agnostic; do not import React, Next.js, Expo, Prisma clients, or app-specific helpers.
- Prefer composable schemas for shared fields, filters, pagination, and IDs.
- Run schema package build/typecheck tasks from the repo root through Turborepo.

## Feature Schema Pattern

```ts
import { z } from "zod";

export const createThingSchema = z.object({
  name: z.string().min(1),
});

export type CreateThingInput = z.infer<typeof createThingSchema>;
```

Then export it from the package entry point:

```ts
export * from "./thing";
```

## Pagination Schema

Use a shared pagination schema for list procedures:

```ts
export const paginationSchema = z.object({
  page: z.number().int().min(1).default(1),
  pageSize: z.number().int().min(1).max(100).default(20),
});
```

Merge it into feature list schemas instead of redefining `page` and `pageSize`.

## Naming

- Use `createThingSchema`, `updateThingSchema`, `listThingsSchema`, and similar action-oriented names.
- Use `CreateThingInput`, `UpdateThingInput`, and `ListThingsInput` for inferred types.
- Keep domain-specific wording in feature files, not in generic shared helpers.

## Turbo Tasks

Use the actual package name from `package.json`:

```sh
bun turbo build --filter=@repo/schemas
bun turbo typecheck --filter=@repo/schemas
```
