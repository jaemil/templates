# Choose a project setup

Use the brief to fill in the decisions below. Ask only the remaining questions, in small groups. Start with the destination, the people using the product and one task they need to complete. Ask about the outcome the user needs. Apply the technical defaults below unless the brief or existing project specifies a different choice.

Read the [project conventions](AGENTS.md) before setup. All project files belong in the agreed target directory. For an existing target, inspect its guides, manifests, Bun lockfile, routes, data and services before proposing changes.

## 1. Choose the interface and the server separately

| Question | Selection |
| --- | --- |
| Who uses a browser? | Include [Next.js in `web/`](web/AGENTS.md) for a website, dashboard or other browser UI. A responsive site alone needs no native app. |
| Who needs an installed app? | Include [Expo in `app/`](app/AGENTS.md). Record iOS, Android or both. For web plus mobile, identify the journeys and data shared across them. |
| Where does the data live? | Choose bundled assets, [device storage](app/DATA-FETCHING.md), an [existing service](backend/API.md) or a new server. Reuse an existing service's identity and data contract. |
| Which features require a server we own? | For browser-only calls, use Next.js server components and actions. For mobile or external callers, use [route handlers](backend/API.md) in `web/`. Add [oRPC](backend/ORPC.md) for a new shared typed API. An API-only host needs no browser UI. |

An offline app can use only `app/`. If people expect changes to sync, clarify what survives offline, who owns the authoritative copy and how conflicts are handled. Use a trusted service for operations that require secrets, such as sending transactional email or signing uploads.

## 2. Choose capabilities

**Clarify payments for every project.** Reuse an explicit answer from the brief. If missing, ask whether the product takes payments and how they should work. Follow the [payment guide](backend/PAYMENTS.md) to clarify invoices, deposits, subscriptions, payment methods, currencies and provider choice. Leave payment integration out when declined. Keep an undecided provider open.

| Ask when relevant | Apply the selected guide |
| --- | --- |
| Can guests use it? Who signs in and how on each platform? | [Better Auth](backend/AUTH.md) for new accounts. Preserve an existing identity service. Resolve delivery, session storage and permissions for the chosen methods. |
| Which records need a new server database? | Use [PostgreSQL and Prisma](packages/db/AGENTS.md) in `packages/db/` with Railway PostgreSQL for hosted environments. |
| Are there forms or shared request types? | Use [web forms](web/FORMS.md) or [native forms](app/FORMS.md). Put reusable Zod validation and inferred types in [`packages/schemas/`](packages/schemas/AGENTS.md). |
| Who uploads or reads files? How long should they last? | Keep bundled and device-only assets local. Use [Railway Buckets](backend/STORAGE.md) for new shared file storage. |
| Which UI languages, default locale and language switcher does each platform need? | Use [next-intl](web/I18N.md) for web and [i18next with expo-localization](app/I18N.md) for mobile when selected. |
| Which events need email, in which languages, and from which sender? | Use [Resend and React Email](backend/EMAIL.md) for transactional messages, including sign-in email. Choose email languages independently of UI translations. |
| Which public actions, sign-ins, writes or expensive calls can be abused? | Apply [Railway Redis rate limits](backend/RATE-LIMITING.md) to the selected server operations. Add caching only for a defined need. |
| Does launch need background jobs, push, analytics or another integration? | Record the trigger, consumer, provider, failure behavior and setup owner. Host selected workers on [Railway](infrastructure/RAILWAY.md). |

### Local PostgreSQL with Docker Compose

For a new PostgreSQL database, use the [local service and root Bun scripts](infrastructure/DOCKER.md#local-postgresql-with-docker-compose). If the project uses Redis, also plan a [local Redis instance](infrastructure/DOCKER.md#local-redis). An existing service may supply its own test environment.

## 3. Check the selection

Summarize the target, workspaces, first user journey and acceptance check, data and identity owners, selected services, payments decision, exclusions and open questions. Record the person responsible for any missing provider setup. Separate blockers from work that can proceed independently.

| Example brief | Result |
| --- | --- |
| Public bilingual site, no forms or sales | `web/` with next-intl, SEO and browser tests. No account system, database or Redis. |
| Offline Android notebook, no purchases | `app/` with device storage and native tests. No API or hosted resources. |
| iOS client for an existing booking service, payments handled elsewhere | `app/` using the existing API and sign-in contract. Keep its remote data in TanStack Query. |
| Web dashboard and mobile booking, staff approval, email confirmations, no payments | `web/`, `app/`, `packages/db/` and `packages/schemas/`. Use an oRPC API, Better Auth, PostgreSQL, Redis and Resend. Test that competing approvals cannot confirm the same slot twice. |

For a plan, stop here. For a build, resolve decisions affecting the next step and continue in the target project.

## 4. Set up and verify

1. Read the selected guides. Create the [Bun workspaces and Turbo pipeline](infrastructure/MONOREPO.md) with only the required dependencies. Follow the [version policy](AGENTS.md#resolve-versions-when-you-work).
2. Configure [environment variables](infrastructure/ENVIRONMENT.md) and any [database migrations](packages/db/MIGRATIONS.md). Document variable names, callbacks and setup owners. Use placeholders in examples.
3. Implement and [test the selected journeys](testing/AGENTS.md). Run applicable lint, type, unit, build and end-to-end checks. Report anything skipped or blocked.
4. Set up [staging and production branches](infrastructure/GITHUB.md). For hosted services, match each branch to its [Railway environment](infrastructure/RAILWAY.md), plan [recovery](infrastructure/BACKUPS.md) and verify staging before promotion. Building an app and releasing it are separate operations.
5. [Write the target's agent instructions](AGENTS.md#leave-instructions-in-the-client-project) with its actual scripts, resolved choices and references. Hand back the entry points, verification results and remaining setup.
