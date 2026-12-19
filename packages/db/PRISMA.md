# Prisma and PostgreSQL

Use `packages/db` for a project-owned server database. Keep models, generated client, migrations and runtime connection setup inside the package.

## Configure the database workspace

1. Check the installed Prisma version or select compatible stable versions for a new project. Keep the CLI and client aligned. Follow the [PostgreSQL connector guide](https://www.prisma.io/docs/orm/overview/databases/postgresql) for the applicable driver. For a direct PostgreSQL connection using a driver adapter, use `@prisma/adapter-pg`.
2. Keep the schema and migrations under `prisma/`. Set paths and load `DATABASE_URL` through Prisma config or the [project environment loader](../../infrastructure/ENVIRONMENT.md). Ensure CLI commands run from the database workspace and runtime code uses the intended environment.
3. Set the [generator output](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/generating-prisma-client) inside the package. Expose a root `bun run db:generate` script that runs `prisma generate` in the workspace. Regenerate after schema changes and before dependent builds.
4. Export one reusable client per server process and the needed generated types from the package entry point. Keep app-specific helpers and framework dependencies out. Do not construct additional clients per request or in `web/` or `app/`.

## Consume the package

A server module can use the following imports if the package is named `@repo/db` and defines a `User` model.

```ts
import { prisma } from "@repo/db";
import type { User } from "@repo/db";
```

Browser and native code consume API result types. If a database type is explicitly required, use a type-only import. Keep client creation, credentials and database access on the server.

Check generation from a clean checkout. Run [migrations](MIGRATIONS.md) on a disposable database, exercise a query through a server consumer and verify the client build excludes the database runtime.
