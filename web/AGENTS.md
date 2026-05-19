## Web App Guide

Use this guide for files under `web/`.

## Tech Stack

- **Framework:** Next.js App Router with SSR priority
- **UI:** shadcn/ui + TailwindCSS
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** oRPC procedures, server actions, and HTTP routes
- **Auth:** better-auth with Google OAuth
- **Database:** Prisma via `packages/db`
- **Validation:** Zod schemas from `packages/schemas`
- **Tasks:** Turborepo from the workspace root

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

## Feature Flow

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

## Internationalization

Use `next-intl` when the project needs i18n.

- Keep locale config in `web/src/i18n/routing.ts`.
- Load messages through `web/src/i18n/request.ts`.
- Use locale-aware navigation helpers from `web/src/i18n/navigation.ts`.
- Add translation keys to every supported locale file under `web/src/messages/`.
- Use `getTranslations` in server components and `useTranslations` in client components.
- Use project-defined locale, tone, and fallback rules.

## Parallel Routes

Use parallel routes for dashboard sections that should stream independently.

```
dashboard/
├── @overview/
│   ├── page.tsx
│   └── loading.tsx
├── @details/
│   ├── page.tsx
│   └── loading.tsx
└── layout.tsx
```

- Every `@slot` should include `page.tsx` and `loading.tsx`.
- Add `default.tsx` at boundaries where a slot might not match.
- Keep slot `page.tsx` files as async server components.
- Use shadcn/ui `Skeleton` components in `loading.tsx`.
- Receive slots as props in the parent layout.

## Pagination

Use `nuqs` for URL-based SSR pagination.

- Define shared pagination validation in `packages/schemas`.
- Merge pagination input into list procedure schemas.
- Query with `skip: (page - 1) * pageSize` and `take: pageSize`.
- Run item and count queries in parallel with `Promise.all`.
- Use `createSearchParamsCache` and parsers from `nuqs/server` in server pages.
- Use `useQueryState` with `shallow: false` in client pagination controls.

## Rate Limiting

Apply rate limiting inside oRPC procedures for public actions, auth flows, mutations, and expensive external calls.

- Put limiter setup in `web/src/lib/rate-limit.ts`.
- Namespace keys as `actionName:identifier`.
- Use IP-based keys for public procedures.
- Use user ID based keys for authenticated procedures.
- Throw oRPC-compatible errors when blocked.
- Choose limits, Redis provider, and fail-open/fail-closed behavior per project.
