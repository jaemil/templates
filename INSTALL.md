# Set up a project from this template

When a user asks you to follow this file, start with their project brief. Reuse decisions they have already made. Ask the remaining questions in small groups, starting with the surface and whether the product needs accounts or shared data. Use the tables below to narrow the conversation. A user asking for an offline app can skip the provider and server questions entirely.

## 1. Choose the surface and destination

Ask: “Where should the project live, and who will use it on web, iOS, or Android?” Keep this repository as the instruction source. All scaffolding, dependency installation, configuration, and checks belong in the user's target project.

| User wants | Include in the target project |
| --- | --- |
| Website or web app | `web/` with Next.js App Router. Use server components by default. |
| Mobile app | `app/` with Expo Router. Record iOS, Android, or both. Local-only apps can stop here. |
| Website and mobile app | Both workspaces. Ask which features and data they share. |
| Backend only, or a mobile app needing a new server | Use Next.js route handlers in `web/` as an API host. Include browser UI only when requested. |
| Client for an existing service | Create the selected client workspaces. Use the service's API, identity system, and data store as applicable. |

When adapting an existing target, inspect its manifests, lockfile, routes, and services first. Preserve compatible choices and identify anything the request actually requires changing.

## 2. Choose data and API boundaries

| Ask when relevant | How the answer changes the install |
| --- | --- |
| Where does data live: nowhere, on the device, in an existing service, or in a new server database? | Device storage stays in Expo. For a project-owned server database, use Prisma in `packages/db/` and establish the database engine and connection before configuring migrations. |
| Who needs to call the backend? | A web-only feature can use server components and actions. For a new shared HTTP API, expose the selected procedures via oRPC. For an existing API, follow its published contract. |
| Do forms, API procedures, or clients share validation? | Put reusable Zod schemas and inferred types in `packages/schemas/`. Add react-hook-form and zodResolver to the surfaces that have forms. |
| Does mobile need server state, offline access, or sync? | Use TanStack Query for remote state. Clarify which data survives offline and how edits sync before adding local persistence. |
| Should the interface support multiple languages (i18n)? | If yes, ask which surfaces and languages to support, which locale to use by default, and how users choose a language. Use `next-intl` for the selected Next.js UI and i18next with expo-localization for a selected mobile UI. |
| For a Next.js project, would you like React Email templates for messages such as invitations or password resets? | If yes, identify the messages, sender, and delivery provider. Reuse any delivery choice made for authentication. Ask which languages the emails need. |

Offer React Email and UI translations independently. Install each selected integration in its target workspace and follow the [web guide](web/AGENTS.md) for Next.js setup.

### Local PostgreSQL with Docker Compose

When a project uses PostgreSQL, create a root `compose.yaml` and the following root Bun scripts **in the target project**. Reuse an existing Compose file if present. Developers should be able to start Postgres and open a SQL shell with Docker Compose and Bun installed.

| Generated script | What it runs |
| --- | --- |
| `bun run db:up` | `docker compose up -d --wait postgres` starts the database and waits for its health check. |
| `bun run db:psql` | `docker compose exec postgres sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'` opens an interactive shell using the container's configured user and database. |
| `bun run db:down` | `docker compose stop postgres` stops the local service and preserves its data. |

Name the service `postgres`, pin the official image to the project's PostgreSQL major version, and mount a named volume at the data path documented for that image. Add a `pg_isready` health check and bind the published port to `127.0.0.1`. Provide local example settings for the user, password, database, and host port. Make the Prisma `DATABASE_URL` use the same credentials and published port.

Verify setup in the generated project. Start Postgres, apply the committed Prisma migrations, open `bun run db:psql`, and run `SELECT current_database(), current_user();`. Quit with `\q`, stop and restart the service, and verify that the applied migrations are still present.

### File storage

Ask about files when the brief mentions attachments, photos, exports, or other media. Bundle fixed assets with the app and keep device-only files local. If files must survive reinstall or be available to other users or devices, check whether the existing backend already provides storage. For a new shared file store, offer Amazon S3 or a compatible provider.

For shared uploads, establish who can upload, read, and delete each file, the allowed types and sizes, and how long files should be kept. Record the bucket, region or provider endpoint, and the server identity that can access it.

- Keep private files in a private bucket. After checking the caller’s permission, the server can issue a short-lived URL for one operation on a server-assigned object key. The browser or mobile app then transfers the bytes directly. For browser transfers, configure the bucket’s CORS rules for the application origins, methods, and headers. [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html)
- When the project tracks attachments in its database, store the object key, owner, and upload state there. Verify the uploaded object meets the file rules before marking it ready. Generate private download URLs on demand and define how abandoned uploads and deleted attachments are cleaned up.

## 3. Choose authentication

Ask: “Can people use this without an account? If they sign in, which methods should be available on each surface?” Allow multiple methods. Distinguish public access from a guest account that must retain data when the user signs up.

| Choice | What to establish before installation |
| --- | --- |
| Public access, no accounts | Skip the auth service, client packages, credentials, and account tables. |
| Existing identity service | Identify the provider, its client integration, and how the backend validates sessions. Reuse the existing accounts. |
| Email and password, optionally with a username | Decide who can register, whether email verification is required, and how password resets are delivered. |
| Passwordless email | Choose a magic link, a one-time code, or both. Select an email delivery service and return destination for links. |
| Phone number | Choose the SMS delivery provider and define verification and account recovery. |
| Social sign-in | Select individual providers such as Google, Apple, GitHub, Microsoft, Discord, or another supported provider. Identify client registrations and callback URLs for each selected platform. |
| Passkeys | Establish supported platforms, relying-party domain, enrollment, and recovery. |
| Enterprise single sign-on | Identify the customer identity provider, OIDC or SAML protocol, and whether organization-specific sign-in or provisioning is needed. |
| Guest sessions | Decide what guests can do and which data transfers when they create an account. |
| Other project-specific identity | Ask for the exact method, such as a custom OAuth provider or wallet sign-in. Verify support for each target platform. |

For a new auth service, use Better Auth with the selected methods. Resolve its server host, storage requirements, and delivery or provider dependencies before finalizing the workspaces. For Expo, include the native integration, secure session storage, and a redirect back into the app where the flow needs one. [Better Auth installation](https://better-auth.com/docs/installation) · [Authentication plugins](https://better-auth.com/docs/plugins) · [Expo integration](https://better-auth.com/docs/integrations/expo)

Ask about additional controls only when the account model needs them: invitations or open registration, account linking across sign-in methods, a second factor and recovery codes, roles, or organization membership. If another service calls the API, determine its machine credentials separately from user sign-in.

## 4. Settle remaining scope and install

Ask which other capabilities the first release needs. Examples include email or push notifications, payments, background jobs, analytics, and rate limits. Record the provider and consuming surface for each selected integration. Accept requirements outside this list.

Summarize the target directory, selected workspaces, server and storage, sign-in methods by platform, optional features, and outstanding provider setup. Resolve decisions that affect the install. For a planning request, deliver this summary. For a project creation request, continue in the chosen target:

1. Read the root agent guide and the scoped guides for the selected parts. Use Bun and the root Turbo pipeline. Create only workspaces and dependencies called for by the selections.
2. Resolve compatible stable releases at setup time and record them in the target's manifests and Bun lockfile. Check the Expo SDK's React requirements when web and mobile coexist.
3. Configure the selected services. Document required environment variable names, provider callbacks, and who supplies each value. Keep credentials on the server and use placeholders in example environment files.
4. Follow [TESTING.md](TESTING.md) to configure and run the target’s unit and E2E suites alongside lint, typecheck, and build. Exercise the implemented flows on each selected surface and report any verification still waiting on credentials or a device.
5. Use Railway for hosting the project's web app, API, and any project-owned PostgreSQL service. For native projects, this applies to their hosted backend. Follow [DEPLOYMENT.md](DEPLOYMENT.md) for release, backup, and recovery instructions.
