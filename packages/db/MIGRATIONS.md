# Prisma migrations

Use the project's root Bun scripts. For a new [database workspace](PRISMA.md), define these scripts to run the installed Prisma CLI in `packages/db`. Check the target database before each operation.

| Root command | Workspace command | Use |
| --- | --- | --- |
| `bun run migration:create --name add_booking_status` | `prisma migrate dev --name add_booking_status` | Generate and apply a named change on a development database |
| `bun run db:generate` | `prisma generate` | Rebuild client code after schema changes and during builds |
| `bun run migration:deploy` | `prisma migrate deploy` | Apply committed migrations to test, staging or production |

## Local changes

Start [local PostgreSQL](../../infrastructure/DOCKER.md) and make sure Prisma can create a [shadow database](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/shadow-database) or use a separate disposable one. Never point it at the application database.

After changing a model, choose a descriptive migration name. For a data-sensitive change, pass `--create-only` with the name, inspect and adjust the SQL, then apply it locally using `prisma migrate dev` through the project script. Investigate unexpected reset prompts before proceeding. Reserve `bun run db:push` for workflows that explicitly allow schema pushes without migrations.

Regenerate the client, typecheck consumers and exercise the changed behavior. Replay the committed history plus the new migration on a fresh test database. Commit the schema and migration files together.

## Hosted releases

In the [Railway release](../../infrastructure/RAILWAY.md#release-the-web-app-or-api), assign `migration:deploy` to one pre-deploy service per database. Run it directly or disable Turbo caching for that task. Generate the client separately during build. See [Prisma development and production workflows](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production).

Roll out additions first. Move consumers and backfill data before retiring old fields. Check that the previous application revision still works with the deployed schema before rolling back code. Rehearse [recovery](../../infrastructure/BACKUPS.md) for disruptive changes.
