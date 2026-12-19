# Working with the handbook

For a project request, read [INSTALL.md](INSTALL.md). It selects what to build and where. Use the user's brief and the target's existing instructions. Ask about missing choices that change the work. For a planning request, return the selection and open decisions without making changes.

Keep this repository Markdown-only. Create workspaces, install dependencies, configure services and run application checks in the chosen target. If asked to edit this handbook, update the relevant guides and check their links, including links from the setup guide.

## Read the guides for the selected work

Start with the relevant scoped guide and follow its topic links. Read these explicitly when working from another repository.

- [Web](web/AGENTS.md) covers Next.js App Router, server-first rendering, shadcn/ui and Tailwind CSS.
- [Mobile](app/AGENTS.md) covers Expo Router, React Native and TanStack Query.
- [Backend](backend/AGENTS.md) covers server actions, shared oRPC APIs, authentication and optional services. A new API-only host lives in `web/` without a browser interface.
- [Packages](packages/AGENTS.md) defines dependency boundaries. Share Zod schemas and inferred types through [schemas](packages/schemas/AGENTS.md). Only server code imports the Prisma runtime from [db](packages/db/AGENTS.md).
- [Infrastructure](infrastructure/MONOREPO.md) covers Bun workspaces and Turbo. Use Bun as the only JavaScript package manager. Run project tasks from the root using the actual manifest scripts and Turbo filters.
- [Testing](testing/AGENTS.md) maps each implemented journey to a check. [GitHub](infrastructure/GITHUB.md) and [Railway](infrastructure/RAILWAY.md) cover release environments and hosting.

## Resolve versions when you work

1. **New projects.** Consult the relevant official setup guides and release notes. Check the latest stable releases and peer dependencies with [Bun package metadata](https://bun.sh/docs/pm/cli/info), for example `bun info next version`. Use the latest compatible stable set across the runtime, frameworks and plugins. If a dependency constrains that choice, record the reason. Check React against both Next.js and the Expo SDK when they share a workspace tree.
2. **Existing projects.** Read the manifests, lockfile and platform configuration first. Use the installed versions' documentation. Preserve working versions unless the task calls for an upgrade. If a guide's example has drifted, adapt it to the supported API and explain any change to the agreed architecture.
3. **Verify.** Record the choices in the target manifests and commit the Bun lockfile with the project. Check a frozen install, the relevant framework diagnostics, build and tests. Distinguish checks you ran from checks waiting on a device, provider or missing input.

## Leave instructions in the client project

Create or update a short root `AGENTS.md` and scoped guides for the selected workspaces. Merge with existing project and framework instructions. Include only decisions that apply to that project.

| Location in the target | What the next agent needs |
| --- | --- |
| Root | Product scope, workspace map, setup and test commands, version sources, release branches and open decisions |
| `web/` or `app/` | Supported platforms, route and data patterns, sign-in boundary, active locales and a representative user journey |
| Selected `packages/` | Public exports, consumers, validation ownership, migration and generation commands where applicable |

Link back to the applicable handbook guides using their repository URL and the revision used when available. Resolve links from the target checkout. Keep local machine paths, credentials and unrelated client details out of the handoff. Preserve project-specific exceptions and explain why they exist.
