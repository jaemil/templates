# Bun workspaces and Turborepo

Start in the target directory chosen in [setup](../INSTALL.md). Inspect an existing project's manifests, lockfile, workspace names and scripts before adding anything. For new projects, resolve compatible stable releases, including any React requirements shared by Next.js and Expo.

## Choose workspaces

| Directory | Include when |
| --- | --- |
| [`web/`](../web/AGENTS.md) | Next.js serves a website, web app or [HTTP API](../backend/API.md). An API-only host skips browser UI. |
| [`app/`](../app/AGENTS.md) | Expo targets iOS, Android or both. An offline app can use this workspace alone. |
| [`packages/db/`](../packages/db/AGENTS.md) | The project owns a server database. |
| [`packages/schemas/`](../packages/schemas/AGENTS.md) | Forms, clients or procedures share validation and types. |

Keep a private root manifest with the project's Bun version in `packageManager`. Declare only the selected workspace paths. Use `packages/*` when shared packages exist. Give each package a unique name and declare each dependency where it is consumed, using `workspace:*` for [internal packages](../packages/AGENTS.md).

Install Turbo at the root and commit one Bun lockfile. A clean checkout must install with `bun install --frozen-lockfile`. See [Bun workspaces](https://bun.sh/docs/pm/workspaces) and [reproducible installs](https://bun.sh/docs/pm/cli/install).

## Connect the tasks

- Define workspace scripts and delegate cross-workspace tasks to Turbo from the root. Run prerequisite builds through `dependsOn` and declare generated files and build outputs for cacheable tasks.
- Make development servers persistent and uncached. Disable caching for migrations, deployments and end-to-end tests that depend on live services or devices. Account for [environment inputs](ENVIRONMENT.md).
- Use actual manifest names in filters. For example, `bun turbo run dev --filter=web` runs the web workspace and `bun turbo run build --filter=web...` includes its workspace dependencies.

From a clean target checkout, run the applicable [checks](../testing/AGENTS.md). Confirm fresh generation and a cached rebuild both leave the files consumers need. Document the working commands in that project's agent guides.

[Turborepo task configuration](https://turborepo.dev/docs/crafting-your-repository/configuring-tasks) · [Task filters](https://turborepo.dev/docs/reference/run)

## Example project

A booking service with web and mobile clients can share validation and a single API host. The server authorizes file transfers before a client uploads directly to a private bucket.

```mermaid
flowchart LR
    browser[Browser] -->|Pages and actions| web["web/ · Next.js"]
    app["app/ · Expo"] -->|oRPC| web
    web -.->|Imports| schemas["packages/schemas"]
    app -.->|Imports| schemas
    web -.->|Imports| db["packages/db"]
    db --> postgres[(PostgreSQL)]
    web --> redis[(Redis)]
    web -->|Checks uploaded object| bucket[Railway Bucket]
    browser -->|Signed upload| bucket
    app -->|Signed upload| bucket
```

Dotted arrows show imports. Solid arrows show runtime calls. Omit storage when the product has no uploads, and leave the database package out of client bundles.
