# Test the implemented features

When asked to follow this guide, work in the target application. Discover its features, fill gaps in its automated suites, run the tests, and report the results. Reuse existing runners, fixtures, and CI jobs. In a new project, set up only the runners needed for its selected surfaces.

## 1. Inventory the behavior

Read the product requirements, routes, screens, forms, actions, API router, background jobs, and existing tests. For each implemented feature, identify the actor, entry point, action, and observable outcome. Map that journey to a named automated test on each surface that implements it. One journey can cover several features when it asserts each outcome.

For example, a saved-items feature might let a signed-in user save an item from search, reload, and find it on the saved-items page. That journey covers search, save, and persistence. Add separate cases for meaningful boundaries such as an empty search or signed-out access. Apply this process to the actual product, including features outside the initial brief.

For projects with shared files, use an isolated test bucket or storage emulator. Upload through the actual client, reload, and open the saved file. For private files, exercise the access rule with a second account. Test an over-limit upload and verify it never appears as a ready attachment. If deletion is supported, check that cleanup completes according to the project's retention rules.

## 2. Choose and configure the runners

| Target | Unit and component tests | End-to-end tests |
| --- | --- | --- |
| Next.js web UI | Vitest for logic and synchronous components. Add Testing Library and a DOM environment for components that need them. | Playwright Test against the running application, including routes with async Server Components. [Next.js testing guide](https://nextjs.org/docs/app/guides/testing/vitest) |
| Shared packages and server logic | Vitest for schemas, transformations, and business rules. Exercise database queries and migrations against a disposable test database when applicable. | Test public behavior through the surface that consumes it. |
| API-only service | Vitest for procedure logic and validation. | Use an HTTP test client against the running server. For oRPC, exercise the public contract and assert responses, authorization, and persisted effects. |
| Expo native app | Use Jest with the Expo SDK’s compatible `jest-expo` preset for native components. [Expo unit testing](https://docs.expo.dev/develop/unit-testing/) | Use Maestro or the project's existing native runner on the selected iOS simulator or Android emulator. Cover platform-specific flows such as a sign-in deep link on each supported platform. [Expo E2E guide](https://docs.expo.dev/eas/workflows/examples/e2e-tests/) |

Install missing JavaScript test tools as dev dependencies in the workspace that owns the suite, using Bun. For example, in the web workspace use `bun add -d vitest @playwright/test` when both are needed. Give the unit and E2E runners separate test directories or discovery patterns so each collects only its own tests.

Expose non-interactive workspace scripts and register the corresponding tasks in the target project's Turbo configuration. A typical `test:unit` script runs `vitest run`. For web, `test:e2e` runs `playwright test`. Use the native or HTTP runner for that task in the workspaces that own those suites. Disable Turbo caching for E2E tasks that exercise running services or devices. [Vitest CLI](https://vitest.dev/guide/cli) · [Playwright CLI](https://playwright.dev/docs/test-cli)

## 3. Run browser journeys

1. Prepare a local test instance with disposable accounts and isolated storage. Apply the project's migrations and seed the minimum data for each scenario. Use provider sandboxes or test inboxes for payments, OAuth, email, and SMS. Record any simulated external boundary.
2. In the web workspace, install the browser matching the project's Playwright version with `bunx playwright install chromium`. Install other engines when the project supports them. Configure Playwright's `webServer` to start the application and wait for its ready URL. Set `use.baseURL` to that same test origin. For release checks, build first and serve the production build. [Playwright web server](https://playwright.dev/docs/test-webserver)
3. Implement each mapped journey from its user-facing entry point. Navigate, interact using accessible roles and labels, and assert what the user sees. For writes, verify the result after a reload or in a second session when appropriate. Keep each test's accounts and records independent so retries and parallel workers can run safely.
4. **Open the browser and run the suite.** From the project root, a typical local command is `bun turbo run test:e2e --filter=web -- --headed`. Substitute the actual workspace name. Playwright launches and controls the browser. On a headless host or CI worker, omit `--headed` to run the same journeys. Configure traces and screenshots on failure so a failed step can be inspected afterward.

## 4. Run the full suite and close the gaps

- From the target root, run its lint, typecheck, unit, build, and E2E tasks. For example, run `bun turbo run lint typecheck test:unit build` followed by `bun turbo run test:e2e` once the required services and devices are ready. Include the project's integration task if it has one. Use the actual task names and check that each applicable workspace executed its suite.
- Wire the same non-interactive checks into the target project's CI for pull requests and pushes to its default branch. Install from the Bun lockfile, provision the test services, install the configured browser binaries and system dependencies, and retain failure artifacts. Run native flows on a worker with the required simulator or emulator.
- On failure, identify the first failing assertion, inspect the trace or runner output, fix the cause, and rerun the affected test and full applicable suite. Record intermittent failures even when a retry passes.
- Compare the run against the feature inventory. Report the commands executed, suite counts, and each feature's result with its surface and test name. Mark skipped, blocked, and uncovered journeys explicitly. If a browser, device, or provider credential is unavailable, finish the independent checks and identify exactly what still needs a run.
