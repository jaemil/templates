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
| Does the UI need translations? | Ask for supported locales and the fallback. Use next-intl for web and i18next with expo-localization for mobile on the selected surfaces. |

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

Ask which other capabilities the first release needs. Examples include file uploads, email or push notifications, payments, background jobs, analytics, and rate limits. Record the provider and consuming surface for each selected integration. Accept requirements outside this list.

Summarize the target directory, selected workspaces, server and storage, sign-in methods by platform, optional features, and outstanding provider setup. Resolve decisions that affect the install. For a planning request, deliver this summary. For a project creation request, continue in the chosen target:

1. Read the root agent guide and the scoped guides for the selected parts. Use Bun and the root Turbo pipeline. Create only workspaces and dependencies called for by the selections.
2. Resolve compatible stable releases at setup time and record them in the target's manifests and Bun lockfile. Check the Expo SDK's React requirements when web and mobile coexist.
3. Configure the selected services. Document required environment variable names, provider callbacks, and who supplies each value. Keep credentials on the server and use placeholders in example environment files.
4. Run the target's actual lint, typecheck, and applicable build tasks through Turbo. Exercise the selected flows, including a mobile API call or sign-in return on the selected platforms when applicable. Report what passed and any verification still waiting on credentials or a device.
