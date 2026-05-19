## App Guide

Use this guide for files under `app/`.

## Tech Stack

- **Framework:** Expo / React Native
- **Routing:** expo-router
- **Data fetching:** TanStack Query
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** oRPC HTTP calls to the web app
- **Validation:** Zod schemas from `packages/schemas`
- **Package manager:** bun
- **Tasks:** Turborepo from the workspace root

## Structure

Prefer this shape unless the project already defines a clearer one:

```
app/
├── src/
│   ├── app/          # expo-router routes and layouts
│   ├── components/   # Shared native components
│   ├── constants/    # Theme, spacing, and app constants
│   ├── hooks/        # App hooks
│   ├── i18n/         # i18n setup and locale files
│   ├── lib/          # Env, API client, query client
│   └── utils/        # Native utilities
├── assets/
├── app.json
└── package.json
```

- Use the `@/` alias for imports from `app/src/`.
- Keep server state in TanStack Query, not `useEffect` plus local state.
- Keep UI state local unless more than one screen needs it.
- Use platform-specific files such as `.web.tsx` only when behavior really differs.
- Run app tasks from the repo root with Turbo filters, such as `bun turbo dev --filter=app`, unless the root `package.json` defines a shorter script.

## oRPC API Calls

The app calls procedures exposed by the web app router over HTTP.

- Only procedures exported from `web/src/routers/` are callable from the app.
- Keep API base URL in a validated env module, commonly `EXPO_PUBLIC_API_URL`.
- Import request schemas and inferred input types from `packages/schemas`.
- Send the oRPC wire format expected by the web route.
- Treat web-only procedures as unavailable to the app unless they are intentionally added to the router.

Example mutation:

```ts
const mutation = useMutation({
  mutationFn: async (input: CreateThingInput) => {
    const response = await fetch(`${apiBaseUrl}/api/rpc/things.create`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ json: input }),
    });

    if (!response.ok) {
      throw new Error(`Request failed (${response.status})`);
    }

    const data = await response.json();
    return data.json;
  },
});
```

## Forms

- Use `Controller` with React Native inputs; do not use `register`.
- Always provide `defaultValues`.
- Use `handleSubmit` to validate before calling mutations.
- Use `zodResolver` with schemas from `packages/schemas`.
- Show validation errors next to the relevant field.

## Data Fetching

- Use `useQuery` for reads and `useMutation` for writes.
- Use stable query keys, usually namespaced by feature.
- Invalidate or update affected queries after successful mutations.
- Keep fetch wrappers in `app/src/lib/` if more than one screen uses them.

Example query:

```ts
export function useThings() {
  return useQuery({
    queryKey: ["things"],
    queryFn: async () => {
      const response = await fetch(`${apiBaseUrl}/api/rpc/things.list`);
      if (!response.ok) {
        throw new Error(`Request failed (${response.status})`);
      }
      const data = await response.json();
      return data.json;
    },
  });
}
```

## Environment Variables

- Validate env vars with Zod at startup.
- Import from `app/src/lib/env`; do not read `process.env` throughout the app.
- Expo client vars must use the `EXPO_PUBLIC_` prefix.
- When adding env vars, update the env schema and explicit env mapping.

## Internationalization

Use `i18next`, `react-i18next`, and `expo-localization` when the app needs i18n.

- Keep i18n initialization in `app/src/i18n/`.
- Store locale JSON files under the app i18n folder.
- Reuse key paths from the web app where concepts overlap.
- Never hardcode user-facing strings when i18n is enabled.
- Persist the user's selected language when the project supports manual language switching.

## UI Conventions

- Prefer existing components before creating new ones.
- Keep styling consistent with the project's theme tokens.
- Avoid hardcoded colors and magic spacing values when theme constants exist.
- Keep screen components thin by extracting reusable UI or hooks only when they are actually reused.
