## App Guide

Use the sections that apply to the selected Expo features under `app/` in the target project.

## Tech Stack

- **Framework:** Expo / React Native
- **Routing:** expo-router
- **Data fetching:** TanStack Query
- **Forms:** react-hook-form + Zod + zodResolver
- **API:** typed oRPC client when using a project-owned oRPC API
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

## oRPC API calls

For a project-owned oRPC API, configure a typed client with the fetch-based `RPCLink` in `app/src/lib/`. Point it at the server’s mounted RPC prefix using the validated API URL. Share the public router or contract type through a type-only import. Keep server procedure implementations on the host.

- Call the typed procedure from the TanStack Query query or mutation function. The link encodes nested procedure paths, selects the transport method, and decodes results and errors. [oRPC link](https://orpc.dev/docs/rpc/link)
- For protected calls, have the link forward the session credentials expected by the server.
- For an existing external API, follow its client contract. A local-only app can use device storage directly.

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
