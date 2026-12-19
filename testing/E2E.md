# Browser journeys

Use Playwright Test for [web UI](../web/AGENTS.md), including routes rendered by async Server Components. For a backend without a browser UI, follow [API testing](API.md).

## Prepare the application

1. Create a local instance with disposable accounts and isolated storage. Apply migrations when needed, seed the minimum data for each scenario and isolate records between retries and parallel workers. Use [test services](API.md) for external effects.
2. In the web workspace, install the browser matching the project's Playwright version with `bunx playwright install chromium`. Add other engines the project supports. Use [Playwright's CI setup](https://playwright.dev/docs/ci) for system dependencies on the runner.
3. Set [`webServer`](https://playwright.dev/docs/test-webserver) to start the application and wait for its ready URL. Point `use.baseURL` at that test origin. For release checks, build first and serve the production build against the test services.

## Verify the journey

Start at the user's entry point, interact by role or label and assert what the user sees. For example, in **Save an item from search**, sign in, find an item, save it, reload and verify that the same item appears on the saved-items page. Check empty search and signed-out access separately. For private data, use a second browser context with a different account.

Where applicable, exercise uploads through the file picker and check [file access after reload](API.md). For a reported regression, reproduce the approved behavior at the reported route and viewport with test data. Keep client screenshots and private diagnostics out of committed fixtures.

## Run and inspect

Use a `test:e2e` workspace script that runs `playwright test`. From the target root, run `bun turbo run test:e2e --filter=web -- --headed` to see the browser. Substitute the actual workspace name. On a headless host or CI worker, omit `--headed`. See the [Playwright CLI](https://playwright.dev/docs/test-cli).

Capture traces and screenshots on failure. Use the [trace viewer](https://playwright.dev/docs/trace-viewer-intro) to locate the first failing step, then [rerun and report](AGENTS.md).
