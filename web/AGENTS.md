# Web

Use [Next.js](NEXTJS.md) for a website, a web app or an API hosted in the target project's `web/` workspace. Apply the [project rules](../AGENTS.md) and read only the guides for the selected features.

| Task | Read |
| --- | --- |
| Build a browser page | [Routes and layouts](ROUTING.md) · [Server Components and UI](UI.md) |
| Collect input or display a list | [Forms and actions](FORMS.md) · [URL pagination](PAGINATION.md) |
| Publish or translate pages | [Search and sharing](SEO.md) · [Web languages](I18N.md) |
| Serve a native app or another HTTP client | [API boundaries](../backend/API.md) · [oRPC](../backend/ORPC.md) |
| Add server features | [Backend guide](../backend/AGENTS.md) |
| Check a release | [Browser journeys](../testing/E2E.md) · [API tests](../testing/API.md) |

For an API-only host, use Next.js Route Handlers and the backend guides. Skip browser components, styling and SEO. A public site with static content can skip the API and database.

## Choose a caller

- **Server-rendered page** — Read through server code. Keep protected data behind [authorization checks](../backend/AUTH.md).
- **Web-only interaction** — Use a Server Action. For oRPC, keep the procedure internal and wrap it with `.callable()` for server callers or `.actionable()` for a client form as supported by the installed version.
- **Shared operation** — Reuse a [Zod schema](../packages/schemas/AGENTS.md), implement the procedure in `web/src/procedures/` and expose only the approved operations in `web/src/routers/`. The [mobile client](../app/DATA-FETCHING.md) calls the public contract over HTTP. Check permissions and [rate limits](../backend/RATE-LIMITING.md) at the server entry point.
