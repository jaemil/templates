# Shared packages

Use the smallest set of packages needed by the [selected workspaces](../infrastructure/MONOREPO.md). Each package owns its dependencies and exports a stable API through its entry point. Keep app-specific helpers in the consuming workspace.

| Package | Owns | Consumers |
| --- | --- | --- |
| [`packages/db`](db/AGENTS.md) | Prisma schema, client, migrations and generated types | Server code only at runtime |
| [`packages/schemas`](schemas/AGENTS.md) | Reusable Zod validation and inferred types | Web, mobile and server |

Keep both packages independent of `web/` and `app/`. Shared schemas must also stay independent of the database package. Browser and native clients use API results. If a database type is explicitly required, use `import type`.

Run tasks from the root with the package names in the target manifests. For example, `bun turbo run build --filter=@repo/db` builds the database package and `bun turbo run typecheck --filter=@repo/schemas` checks the schemas. Verify affected consumers after changing a public export.
