# Railway hosting

Host the selected server workloads on Railway. A local-only mobile app needs no hosted service. If a client already supplies an API or storage, preserve that integration. List the selected resources, environment names, build and start commands, [variable names](ENVIRONMENT.md) and [recovery procedure](BACKUPS.md) in the target project's deployment notes.

| Requirement | Railway resource |
| --- | --- |
| Website, web app or API | Next.js service from `web/`. A shared API can run in the same service. |
| Background job | Worker service with its own start command when the job runs outside the web process |
| Server database | [PostgreSQL](https://docs.railway.com/databases/postgresql) with a private `DATABASE_URL` for [Prisma](../packages/db/PRISMA.md) |
| [Rate limiting](../backend/RATE-LIMITING.md) or an explicit cache | [Redis](https://docs.railway.com/databases/redis) with a private `REDIS_URL` |
| [Shared files](../backend/STORAGE.md) | Private [Railway Bucket](https://docs.railway.com/storage-buckets) with credentials scoped to its consumers |

Match the [GitHub release branches](GITHUB.md#staging-and-production) to separate Railway environments. Reference each environment's own database, Redis, bucket and secrets. [Resend](../backend/EMAIL.md) delivers transactional email from the server. Configure payment credentials only after [payment decisions](../backend/PAYMENTS.md) are settled.

## Manage Railway infrastructure as code

When one repository owns the whole environment, keep every resource together in `.railway/railway.ts`. Install the TypeScript SDK with `bun add railway` in the target root. Authenticate the Railway CLI and use `railway link` to select the project and environment.

- **New environment.** Run `railway config init`. Adapt the generated definitions to this project's services and Bun scripts.
- **Existing environment.** Inspect any existing configuration first. When importing, run `railway config pull` from a clean checkout. Preserve generated `preserve()` references for secret values. Confirm `railway config plan` shows no changes before editing the imported definition.
- **Review.** Run `railway config plan` after edits. Check the target, resource ownership and deletions. Omitting a resource in a whole-environment definition can delete it. For shared ownership across repositories, follow Railway's [partial configuration guidance](https://docs.railway.com/infrastructure-as-code).
- **Apply.** For an authorized infrastructure change, run `railway config apply` against the reviewed environment. Check the resulting plan again. A GitHub application deployment alone does not apply the TypeScript definitions.

## Release the web app or API

1. Build from the [shared monorepo root](https://docs.railway.com/deployments/monorepo) so Bun sees the lockfile and packages. Use the project's Turbo filter. Include changes to shared dependencies, root config and lockfile in any deploy watch paths.
2. With Prisma, generate the client at build time. Include the CLI, configuration, schema and committed migrations in the deploy image. Give one service per database the [pre-deploy command](https://docs.railway.com/deployments/pre-deploy-command) `bun run migration:deploy`. Follow the [migration guide](../packages/db/MIGRATIONS.md) so this command always runs. Stop rollout on failure.
3. Start the server on `0.0.0.0` and Railway's injected `PORT`. Set a [health check](https://docs.railway.com/deployments/healthchecks) that confirms readiness.
4. Verify a real journey on the staging URL. Exercise database access, a file retrieval or a Redis-backed limit when selected. For a worker, verify one test job completes exactly as intended. Check API compatibility with deployed native clients before [promotion](GITHUB.md#check-and-promote).
