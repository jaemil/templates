# Railway deployment and recovery

Use this guide for the services selected during setup. Record the service names, environment variables, build and start commands, and recovery procedure in the generated project's deployment notes.

## Release the web app or API

1. Configure the Railway service to build from the monorepo root so Bun can resolve the lockfile and shared packages. Use the actual Turbo workspace filter for the build. Start the production server on Railway's injected `PORT` and listen on `0.0.0.0`.
2. When PostgreSQL is selected, provision a Railway PostgreSQL service for the environment. Reference its private `DATABASE_URL` from the web or API service. Keep staging and production data, bucket settings, secrets, and auth callback URLs scoped to their respective environments. [Railway PostgreSQL](https://docs.railway.com/databases/postgresql)
3. Generate the Prisma client during the build. Include the Prisma CLI, config, schema, and committed migrations in the deploy image. Give one service per database a Railway pre-deploy command such as `bun run migration:deploy`. Define this root script to run `prisma migrate deploy` in the database workspace against the environment's database. Ensure the command executes on each release, including when Turbo is used. A failed pre-deploy command stops the rollout. [Railway pre-deploy commands](https://docs.railway.com/deployments/pre-deploy-command) · [Prisma migration workflows](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production)
4. Exercise the release in staging. Configure a Railway health check, then verify a representative flow through the deployed URL, including a database read or file retrieval when applicable. Where native clients consume the API, check compatibility with the versions already in use.

For schema changes, introduce additions first and retire old fields after existing consumers have migrated. Before rolling application code back, check that the previous release works with the schema already deployed.

## Back up and rehearse recovery

- Agree on how much data the project can afford to lose and how quickly service must return. Choose a database backup schedule and retention period that meet those targets. Verify the schedule, latest successful backup, and who can restore it. [Railway volume backups](https://docs.railway.com/volumes/backups)
- For attachments, retain recoverable copies of the objects across the same recovery window. Immutable object keys or recorded object version IDs let a restored database row identify the correct file even after a replacement or deletion. Record how to recover both the database and those object versions at a common recovery point.
- Rehearse in isolation. For example, restore a PostgreSQL archive into a fresh recovery database and retrieve the corresponding files into a test bucket. Railway's volume restore changes the volume attached to its service, so rehearse that operation on a dedicated service with its own backup. Point a compatible application build at the recovered resources.
- Run a read/write smoke test, open a known pre-backup attachment as its owner, and check its contents. Check the restored attachment references for missing objects or versions. Record the recovery point, elapsed time, and any gaps before relying on the procedure.
