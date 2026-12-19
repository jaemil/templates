# Test the implemented features

Work in the target application. Start with the requested scope, reuse existing tests, fixtures and CI jobs, and add only the runners needed for the [selected features](../INSTALL.md).

## Map behavior to tests

Read the brief alongside the routes, screens, forms, actions, API router, background jobs and existing tests. Include behavior added since the brief. For each feature, identify the actor, entry point, action and observable outcome. Map it to a named test on each platform that implements it. One journey can cover several features if it asserts each outcome.

| What the project includes | Guide | Example check |
| --- | --- | --- |
| Shared schemas, business rules or synchronous web components | [Unit and component tests](UNIT.md) | Invalid input produces an actionable error |
| Browser UI, including async Server Components | [Browser journeys](E2E.md) | A saved item survives a reload |
| HTTP endpoints, database access or integrations | [API and integration tests](API.md) | Only the owner can download a private file |
| iOS or Android | [Mobile tests](MOBILE.md) | An offline edit survives an app restart |

An API-only service can use HTTP tests without installing a browser. An offline Expo app can use device fixtures without starting a server.

## Run and report

1. Install missing JavaScript test tools with Bun in the workspace that owns each suite. Separate runner discovery patterns or directories so tests run once. Register non-interactive scripts in the [root Turbo pipeline](../infrastructure/MONOREPO.md). Set `cache` to `false` for tests that exercise running services or devices. See [Turbo task configuration](https://turborepo.dev/docs/reference/configuration).
2. From the target root, run its lint, typecheck, unit and build tasks, for example `bun turbo run lint typecheck test:unit build`. Run integration tests when defined, then `bun turbo run test:e2e` with the required services and devices ready. Substitute the actual task names and check that all applicable suites ran.
3. Run the same checks in [GitHub CI](../infrastructure/GITHUB.md) for pull requests and pushes to the default and release branches. Use [`bun install --frozen-lockfile`](https://bun.sh/docs/pm/cli/install). Provision disposable services, browser dependencies and native runners where needed. Retain failure artifacts privately.
4. On failure, inspect the first failing assertion and its trace or logs. Fix the cause, rerun the affected test, then run the full applicable suite. Flag intermittent failures even if a retry passes.
5. Report commands, suite counts and results by feature, platform and test name. Distinguish skipped, blocked and uncovered journeys. If a browser, device or credential is unavailable, finish independent checks and state what remains to run. Identify simulated integrations.
