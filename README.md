# Project templates

Use these Markdown guides to plan and build websites, web apps and native apps with Bun and Turborepo. Choose the parts you need, then build in a separate project.

**[Start a project →](INSTALL.md)** · [Agent conventions](AGENTS.md) · [Testing](TESTING.md) · [Deployment and recovery](DEPLOYMENT.md)

Open this repository in your coding agent and give it the target folder and a brief. To see the choices before anything is built, try this prompt.

> Follow INSTALL.md to plan a German and English website in `../studio`. Customers can request a class. Staff sign in to confirm requests. Email a confirmation when staff approve a request. No payments at launch. Show the proposed setup before creating files.

## Choose a starting point

| What you're building | Target folders | Start here |
| --- | --- | --- |
| Public website or web app | `web/` | [Next.js](web/AGENTS.md) · [UI](web/UI.md) · [SEO](web/SEO.md) |
| Offline iOS or Android app | `app/` | [Expo](app/AGENTS.md) · [Navigation](app/NAVIGATION.md) · [Device and remote data](app/DATA-FETCHING.md) |
| Mobile app with an existing backend | `app/` | [Expo](app/EXPO.md) · [Existing API](backend/API.md) |
| Mobile app with a new backend | `app/` and an API in `web/` | [Expo](app/AGENTS.md) · [API host](backend/AGENTS.md) · [oRPC](backend/ORPC.md) |
| Web and mobile together | `web/`, `app/` and selected packages | [Web](web/AGENTS.md) · [Mobile](app/AGENTS.md) · [Shared packages](packages/AGENTS.md) |
| API only | `web/` with route handlers | [Next.js](web/NEXTJS.md) · [Backend](backend/AGENTS.md) |

The guide folders describe responsibilities. In a [generated project](infrastructure/MONOREPO.md#example-project), the server usually runs inside `web/` and only selected packages are created.

## Guide library

| Area | Guides |
| --- | --- |
| Web | [Next.js](web/NEXTJS.md) · [UI](web/UI.md) · [Forms](web/FORMS.md) · [Routing](web/ROUTING.md) · [Pagination](web/PAGINATION.md) · [SEO](web/SEO.md) · [next-intl](web/I18N.md) |
| Mobile | [Expo](app/EXPO.md) · [UI](app/UI.md) · [Navigation](app/NAVIGATION.md) · [Forms](app/FORMS.md) · [Data fetching](app/DATA-FETCHING.md) · [i18next](app/I18N.md) |
| Server | [API boundaries](backend/API.md) · [oRPC](backend/ORPC.md) · [Better Auth](backend/AUTH.md) · [Resend and React Email](backend/EMAIL.md) · [Railway Buckets](backend/STORAGE.md) · [Railway Redis](backend/RATE-LIMITING.md) · [Payment decisions](backend/PAYMENTS.md) |
| Packages | [Boundaries](packages/AGENTS.md) · [Database](packages/db/AGENTS.md) · [Prisma](packages/db/PRISMA.md) · [Migrations](packages/db/MIGRATIONS.md) · [Shared schemas](packages/schemas/AGENTS.md) · [Zod](packages/schemas/ZOD.md) |
| Infrastructure | [Bun and Turbo](infrastructure/MONOREPO.md) · [Docker](infrastructure/DOCKER.md) · [Environment variables](infrastructure/ENVIRONMENT.md) · [GitHub](infrastructure/GITHUB.md) · [Railway](infrastructure/RAILWAY.md) · [Recovery](infrastructure/BACKUPS.md) |
| Verification | [Test plan](testing/AGENTS.md) · [Unit](testing/UNIT.md) · [Browser](testing/E2E.md) · [Mobile](testing/MOBILE.md) · [API](testing/API.md) |
