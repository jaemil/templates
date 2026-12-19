# Environment variables

For each selected feature, document the variable names, supplying service or owner, consumers, and when they need the values. Commit placeholders in `.env.example`. Keep real local files ignored. Validate required names in a typed Zod module at startup and report missing names without printing values.

| Consumer | Examples | Scope |
| --- | --- | --- |
| Server and [Prisma](../packages/db/PRISMA.md) | `DATABASE_URL` | Private PostgreSQL connection for this environment |
| Server and workers | `REDIS_URL`, [bucket credentials](../backend/STORAGE.md), `RESEND_API_KEY` | Server-only, only for services using each integration |
| [Authentication](../backend/AUTH.md) | Session secret, provider credentials and callback origin | Separate credentials and callback destinations per environment |
| Browser | `NEXT_PUBLIC_` settings | Public values exposed to the client |
| Mobile | `EXPO_PUBLIC_API_URL` | Public API address reachable from the device |

## Wire each environment

1. Set [Railway variable references](https://docs.railway.com/variables) from each consuming service to resources in its own environment. Keep staging data stores, credentials and callback URLs separate from production. Use test recipients and payment sandboxes in nonproduction.
2. Keep secrets in server modules. Use explicit property access for values bundled into [Next.js](https://nextjs.org/docs/app/guides/environment-variables) or [Expo](https://docs.expo.dev/guides/environment-variables/). Rebuild affected clients when their public build settings change.
3. In [Turbo](https://turborepo.dev/docs/crafting-your-repository/using-environment-variables), declare inputs that affect cached output under `env`. Use `passThroughEnv` for required process values that do not affect outputs. If the task loads a file itself, include relevant environment files in its cache inputs.

Check that each deployed service reaches the intended database, bucket or Redis instance. Verify sign-in returns to the right origin and a staging client cannot accidentally submit a production transaction.
