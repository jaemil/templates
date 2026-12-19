# Unit and component tests

Use Vitest for shared packages, server logic and synchronous [Next.js components](../web/AGENTS.md). Use [Jest with the Expo preset](MOBILE.md) for native components.

## Set up the owning workspace

- Add only the tools the workspace needs. In a new web workspace using both Vitest and Playwright, run `bun add -d vitest @playwright/test`. For component interaction tests, include Testing Library and a DOM environment such as jsdom. Keep pure logic tests in the server runtime.
- Match the project's TypeScript aliases and React setup. Scope discovery to unit tests and use a single-run `test:unit` script such as `vitest run`. See [Vitest CLI](https://vitest.dev/guide/cli) and [Next.js with Vitest](https://nextjs.org/docs/app/guides/testing/vitest).

## Exercise a rule at its boundary

| Subject | Check |
| --- | --- |
| [Shared Zod schemas](../packages/schemas/AGENTS.md) | Test a valid input, missing defaults, invalid values and the exact boundary. If the page size limit is 100, accept 100 and reject 101. |
| Business logic and transformations | Cover normal and exceptional outcomes. For a booking conflict, assert which request can proceed and which reason the caller receives. |
| Components | Interact by label or role, then assert visible errors, pending state and success. For translated forms, check a selected locale and the agreed fallback. |

Keep network calls and clocks deterministic. Check real persistence, concurrent writes and migrations in [integration tests](API.md). Verify async Server Components through the [running application](E2E.md).

Run the owning suite and affected consumers using the [project test workflow](AGENTS.md).
