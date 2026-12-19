# Database package

Use `packages/db` when the project owns a server database. Keep the Prisma schema, generated client, migrations and public exports here. Follow the [shared package boundaries](../AGENTS.md).

| Task | Guide |
| --- | --- |
| Define models, generate types or consume the server client | [Prisma and PostgreSQL](PRISMA.md) |
| Start PostgreSQL and open a SQL shell | [Local Docker Compose setup](../../infrastructure/DOCKER.md) |
| Create, test or deploy a schema change | [Migration workflow](MIGRATIONS.md) |
| Configure the hosted database and pre-deploy step | [Railway](../../infrastructure/RAILWAY.md) |

Use the root Bun scripts and scoped Turbo tasks from the target repository. After a schema change, include the migration and verify client generation against the updated schema.
