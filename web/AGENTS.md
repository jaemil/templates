## Web App Guide

Use this guide for the selected features in the target project’s `web/` workspace. An API-only host uses the server sections.

## Tech Stack

- **Framework:** Next.js App Router with SSR priority
- **UI:** shadcn/ui + TailwindCSS
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** oRPC procedures, server actions, and HTTP routes
- **Auth:** Better Auth with the sign-in methods selected during setup
- **Database:** Prisma via `packages/db`
- **Validation:** Zod schemas from `packages/schemas`
- **Tasks:** Turborepo from the workspace root

For a new web workspace, resolve the current stable Next.js version at setup time. These conventions were checked against 16.5.1. Define the web lint task with the ESLint CLI and run lint separately from the production build through Turbo. [Next.js releases](https://registry.npmjs.org/next/latest) · [Next.js 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)

## Structure

Prefer this shape unless the project already defines a clearer one:

```
web/src/
├── actions/          # Server action wrappers, including oRPC actionable calls
├── app/              # App Router routes, layouts, pages, loading states, API routes
├── components/       # Reusable UI and feature components
├── i18n/             # next-intl routing, request, and navigation helpers
├── lib/              # Auth, env, oRPC builders, utilities, service clients
├── messages/         # Translation JSON files
├── procedures/       # oRPC procedure definitions
└── routers/          # Procedures exposed through HTTP
```

- Use the `@/` alias for imports from `web/src/`.
- Default to server components. Add `"use client"` only for browser APIs, local state, event handlers, or client hooks.
- Validate env vars with Zod at startup. Import from typed env modules instead of reading `process.env` directly.
- Run web tasks from the repo root with Turbo filters, such as `bun turbo dev --filter=web`, unless the root `package.json` defines a shorter script.

## Feature flow for a web feature using oRPC

1. Add or reuse a Zod schema in `packages/schemas`.
2. Add an oRPC procedure in `web/src/procedures/`.
3. Decide whether it is web-only or should be exposed through `web/src/routers/`.
4. Add an `.actionable()` wrapper in `web/src/actions/` when client components need to call it.
5. Build UI with server components first, shadcn/ui, and TailwindCSS.
6. Add `loading.tsx` or local pending UI for async work.

## oRPC

- Keep business logic in procedures. Avoid Next.js-only APIs like `redirect`, `cookies`, or `revalidatePath` inside procedures.
- Import schemas from `packages/schemas`; never define request validation inline in procedures.
- Import Prisma from `packages/db`; never create a Prisma client in `web/`.
- Use base procedure builders such as `publicProcedure`, `authedProcedure`, and project-specific role procedures.
- Only procedures exported from `web/src/routers/` are available to the React Native app over HTTP.
- Web-only procedures can stay internal and be called through `.callable()` or `.actionable()` wrappers.

Example procedure:

```ts
export const createThing = authedProcedure
  .input(createThingSchema)
  .handler(async ({ input, context }) => {
    return prisma.thing.create({
      data: { ...input, userId: context.user.id },
    });
  });
```

Client component action pattern:

```tsx
const [isPending, startTransition] = useTransition();

function onSubmit(values: CreateThingInput) {
  startTransition(async () => {
    const [error, data] = await createThingAction(values);
    if (error) {
      toast.error(error.message);
      return;
    }
    toast.success("Saved");
  });
}
```

## Forms

- Use `react-hook-form` with `zodResolver`.
- Import schemas and inferred input types from `packages/schemas`.
- Use `useTransition()` for server action pending state.
- Prefer a shared `LoadingButton` pattern for submit buttons.

## Auth And Permissions

- Authenticate before protected reads or writes.
- Put reusable user helpers in `web/src/lib/`.
- Use typed procedure builders for role-specific procedures instead of manually checking roles in each handler.
- Keep role names project-specific; do not hard-code reusable template logic to one domain.

## Transactional email

When React Email is selected, keep the templates in `web/src/emails/`. Render them on the server and send through the project's chosen email provider. For localized messages, pass the recipient's locale explicitly and translate both the subject and the body. Verify a selected flow with a test inbox, including the destination of its action link. [React Email documentation](https://react.email/docs/introduction)

## Internationalization

When the user selects web i18n, install `next-intl` in the web workspace and configure its App Router plugin. Verify that a representative page displays the expected text in each selected locale. [next-intl App Router setup](https://next-intl.dev/docs/getting-started/app-router)

- For locale-based URLs, keep locale config in `web/src/i18n/routing.ts`.
- Load messages through `web/src/i18n/request.ts`.
- When using locale-based URLs, use locale-aware navigation helpers from `web/src/i18n/navigation.ts`.
- Add translation keys to every supported locale file under `web/src/messages/`.
- Use `getTranslations` in server components and `useTranslations` in client components.
- Use project-defined locale, tone, and fallback rules.

## Parallel Routes

Use parallel routes for dashboard sections that should stream independently.

```
dashboard/
├── @overview/
│   ├── default.tsx
│   ├── page.tsx
│   └── loading.tsx
├── @details/
│   ├── default.tsx
│   ├── page.tsx
│   └── loading.tsx
├── page.tsx
└── layout.tsx
```

- Every `@slot` should include `page.tsx` and `loading.tsx`.
- Give every named slot an explicit `default.tsx`. Choose what users see when a direct visit or reload has no matching slot content. An optional panel can return `null`.
- Keep slot `page.tsx` files as async server components.
- Use shadcn/ui `Skeleton` components in `loading.tsx`.
- Receive slots as props in the parent layout.

## Pagination

Use `nuqs` for URL-based SSR pagination.

- Define shared pagination validation in `packages/schemas`.
- Merge pagination input into list procedure schemas.
- Query with `skip: (page - 1) * pageSize` and `take: pageSize`.
- Run item and count queries in parallel with `Promise.all`.
- In the server page, resolve the asynchronous page prop with `await searchParams` and pass the result to the parser created with `createSearchParamsCache` from `nuqs/server`.
- Use `useQueryState` with `shallow: false` in client pagination controls.

## Rate Limiting

Apply rate limiting inside oRPC procedures for public actions, auth flows, mutations, and expensive external calls.

- Put limiter setup in `web/src/lib/rate-limit.ts`.
- Namespace keys as `actionName:identifier`.
- Use IP-based keys for public procedures.
- Use user ID based keys for authenticated procedures.
- Throw oRPC-compatible errors when blocked.
- Choose limits, Redis provider, and fail-open/fail-closed behavior per project.
