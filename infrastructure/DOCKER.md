# Local services with Docker Compose

Configure only the services needed by the selected features. A project can use Redis independently of PostgreSQL.

## Local PostgreSQL with Docker Compose

For a project-owned PostgreSQL database, create or extend `compose.yaml` at the target root. An application using only device storage or an existing external API can skip this setup.

- Name the service `postgres`. Match the deployed PostgreSQL major version and mount a named volume at the [official image’s documented data path](https://hub.docker.com/_/postgres) for that tag.
- Bind the published port to `127.0.0.1`. Provide local examples for the host port, user, password and database. Match the host-side Prisma `DATABASE_URL` to those settings.
- Give the service a [`pg_isready` health check](https://docs.docker.com/compose/how-tos/startup-order/). Use `$$` for variables that should expand inside the container.

### Root scripts

| Command | Underlying command |
| --- | --- |
| `bun run db:up` | `docker compose up -d --wait postgres` |
| `bun run db:psql` | `docker compose exec postgres sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'` |
| `bun run db:down` | `docker compose stop postgres` |

Preserve the single quotes around the shell command when defining the script and escape the inner quotes in JSON. [Compose up](https://docs.docker.com/reference/cli/docker/compose/up/) waits for the configured health check.

### Verify persistence

Run `bun run db:up`, apply the [committed migrations](../packages/db/MIGRATIONS.md) locally, then open `bun run db:psql`. Run `SELECT current_database(), current_user();` and inspect the applied migrations. Leave with `\q`. Run `bun run db:down` followed by `bun run db:up` and verify the same migration history remains. Use a disposable database for automated tests.

## Local Redis

When the project uses [rate limits](../backend/RATE-LIMITING.md) or a Redis cache, add a separate `redis` service using the [Redis image](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/docker/) for the selected major version. Use `redis-cli ping` for the health check. For a host process, bind a free host port on `127.0.0.1` to container port `6379`.

Start it with `docker compose up -d --wait redis`. For example, with host port `6379`, a local server can use `REDIS_URL=redis://127.0.0.1:6379`. A server on the [Compose network](https://docs.docker.com/compose/how-tos/networking/) uses `redis://redis:6379` instead. Set credentials in the local environment if configured.

Verify `docker compose exec redis redis-cli ping` returns `PONG` and exercise a limited request through the application. In CI use a disposable service with its own URL and isolate test keys per run. Stop the local instance with `docker compose stop redis`.
