# Choose the API boundary

Decide who owns the data and which callers need each operation before adding an endpoint.

| Caller | Implementation |
| --- | --- |
| Server-rendered page | Read directly through server code or an internal procedure. Avoid an HTTP round trip back to the same app. |
| Web form | Submit to a [Server Action](../web/FORMS.md). Reuse business logic through an internal procedure when useful. |
| Expo or another client sharing a new typed API | Export selected [oRPC procedures](ORPC.md) through a Next.js Route Handler. Keep internal operations out of the router. |
| External webhook or a consumer with a prescribed protocol | Use a Route Handler matching the provider's contract. Validate the sender, payload, retry policy and allowed state changes. |
| Client of an existing service | Read its contract, authentication method, error shape and version policy. Reuse its SDK or client where appropriate. Add a server adapter only when needed, for example to hold a secret. |

For an API-only host, configure the [Next.js workspace](../web/NEXTJS.md) with the required route handlers. Skip browser pages, styling and client-side dependencies. See [Next.js backend patterns](https://nextjs.org/docs/app/guides/backend-for-frontend).

## Protect the operation

- Treat each callable Server Action and HTTP route as an entry point. Validate incoming data, enforce [rate limits](RATE-LIMITING.md) where applicable and verify the caller's [permission](AUTH.md) for that operation and resource. Scope reads and writes to the authorized records.
- Reuse [schemas](../packages/schemas/ZOD.md) for shared inputs. Keep Prisma and provider calls in server modules. Return the fields the caller needs and a stable error they can handle. Keep internal errors and secrets out of responses.
- For writes with retries, identify one logical operation and guard against duplicate effects. For example, two attempts to claim the last slot must leave exactly one confirmed booking. Enforce that rule at the database boundary.
- Keep shared API changes compatible with installed mobile releases. Check an existing client against the new API before retiring a field.

Test success, rejected input, wrong-account access and a retry through the [actual entry point](../testing/API.md). See the [Next.js data security guide](https://nextjs.org/docs/app/guides/data-security).
