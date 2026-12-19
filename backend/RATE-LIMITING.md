# Rate limiting with Railway Redis

Use [Redis on Railway](https://docs.railway.com/databases/redis) for shared limits on exposed server operations. A static site or local-only app has no server operations to limit. In hosted [environments](../infrastructure/ENVIRONMENT.md), reference the private `REDIS_URL`. Use a [disposable Redis instance](../infrastructure/DOCKER.md#local-redis) for local and CI checks.

## Define the policy per operation

| Operation | Suggested scope |
| --- | --- |
| Public write or expensive anonymous request | Action plus a client IP obtained through the trusted proxy configuration |
| Sign-in, code delivery or password reset | Endpoint and trusted client IP, plus a separate account or destination budget when needed |
| Authenticated mutation | Action and verified user ID, with a resource or organization budget where appropriate |
| Costly upstream call or job submission | Caller budget plus a service-wide cap matched to provider limits |

Record the request budget, time window, allowed burst and Redis outage behavior for each operation. For example, stop sending paid codes if the limiter is unavailable. Decide explicitly whether a low-risk request can continue during an outage.

## Apply it once per intended limit

- Put common helpers in `web/src/lib/rate-limit.ts`. Namespace keys by environment, action and identifier. Avoid raw emails, phone numbers and tokens in keys or logs. Trust forwarding headers only from configured proxies.
- Check limits before expensive work. Put shared rules in [oRPC](ORPC.md) procedures or middleware so an alternate caller cannot skip them. Apply equivalent checks to standalone handlers and actions. For [Better Auth](https://better-auth.com/docs/concepts/rate-limit), configure its endpoint rules and a shared Redis-backed storage option.
- Use an atomic operation for the counter and expiry. For a fixed window, update the counter and set the first expiry in the same Redis script. See the [Redis counter patterns](https://redis.io/docs/latest/commands/incr/). Keep unrelated cache keys separate.
- Return a typed limit error to application callers. Map HTTP rejections to [429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) and include `Retry-After` when known. Distinguish an unavailable limiter from an exhausted budget.

[Test](../testing/API.md) the boundary with concurrent requests across two instances, a different caller, expiry and a simulated Redis outage.
