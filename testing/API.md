# API and integration tests

Use [the backend guide](../backend/AGENTS.md) to identify the public contract and the services a request touches. Test internal-only actions through their consuming interface. Keep procedure logic and validation covered by [unit tests](UNIT.md).

## Exercise the running service

1. Start a test instance using [isolated configuration](../infrastructure/ENVIRONMENT.md). When the project owns its database, apply [committed migrations](../packages/db/MIGRATIONS.md) to disposable PostgreSQL and seed the smallest useful fixtures. Reuse the [local Docker setup](../infrastructure/DOCKER.md) with a dedicated test database.
2. Use the project's HTTP test client against [published endpoints](../backend/API.md). For [oRPC](../backend/ORPC.md), call the exported contract over HTTP. [Playwright's request client](https://playwright.dev/docs/api-testing) is one option in a project already using Playwright.
3. Assert the response, authorization and persisted effect. For example, submit two confirmations for the last available slot at the same time. Expect one success, one conflict, one confirmed record and one notification if enabled. Verify the record with a fresh read.

## Check only the selected integrations

| Capability | Test |
| --- | --- |
| [Authentication](../backend/AUTH.md) | Check signed-out, authorized and wrong-account requests. Verify rejected writes leave data unchanged. Use test identities for OAuth and a sandbox for SMS. |
| [File storage](../backend/STORAGE.md) | Use an isolated [Railway Bucket](https://docs.railway.com/storage-buckets) or compatible emulator. Upload through the actual client, reload and open the saved file. A second account must be denied a new private download link. An oversized upload must never become ready. Check deletion and eventual cleanup under the retention policy. |
| [Rate limiting](../backend/RATE-LIMITING.md) | Use [test Redis](../infrastructure/DOCKER.md#local-redis), isolated keys and a small test limit. Check the last allowed request, the next rejection, an independent caller and recovery when the window expires. |
| [Email](../backend/EMAIL.md) | Capture the React Email output in a test inbox and verify recipient, language, subject and action link. Use [Resend test addresses](https://resend.com/docs/dashboard/emails/send-test-emails) for delivery and bounce events. |
| [Payments](../backend/PAYMENTS.md) | Follow the agreed payment flow. For an integrated provider, use its sandbox and test success and cancellation. If it sends events, replay a test event and verify a single business effect. |

For an existing service, use its test environment or a contract fixture and record which calls were simulated. Run the applicable integration or HTTP suite through [Turbo](AGENTS.md), then remove the run's disposable data.
