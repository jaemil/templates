# Next.js workspace

For a new workspace, check [Next.js installation requirements](https://nextjs.org/docs/app/getting-started/installation) and choose the latest compatible stable Next.js, React and React DOM releases. Check [Expo constraints](../app/EXPO.md) first when sharing the repository with mobile. Use Bun and the root lockfile.

For existing projects, read the manifest, lockfile and local instructions. Prefer the installed version's bundled guides in `node_modules/next/dist/docs/` when available. Resolve the package from the web workspace, since a monorepo may install it elsewhere. Preserve any framework-managed instructions when adding project rules. [Next.js guidance for agents](https://nextjs.org/docs/app/guides/ai-agents)

## Layout

Review the generator options before scaffolding. Select TypeScript and the App Router. Skip example pages and styling dependencies for API-only hosts. Map `@/` to `web/src/`. Follow an existing project layout where present. Add directories as their features are selected.

| Under `web/src/` | Contents |
| --- | --- |
| `app/` | Pages, layouts, loading states and HTTP route handlers |
| `components/` | UI primitives and feature components |
| `actions/` | Server Action wrappers |
| `procedures/` and `routers/` | Business procedures and the subset exposed over HTTP |
| `lib/` | Auth helpers, typed environment, procedure builders and service clients |
| `i18n/` and `messages/` | Locale configuration and translation files |
| `emails/` | [React Email templates for Resend](../backend/EMAIL.md) |

Keep the Prisma client in [the database package](../packages/db/AGENTS.md). Validate [environment variables](../infrastructure/ENVIRONMENT.md) with Zod at startup and import the typed values from a central module. Keep server secrets outside browser imports.

## Verify

Run workspace tasks through [Turbo](../infrastructure/MONOREPO.md) from the target root. For example, use `bun turbo run dev --filter=web` when the package is named `web`. Define a separate lint task using the [ESLint CLI](https://nextjs.org/docs/app/api-reference/config/eslint). Run lint, type checking and the production build. Exercise the built page or endpoint with representative data.
