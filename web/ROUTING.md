# Routes and layouts

Follow the [App Router conventions](https://nextjs.org/docs/app/getting-started/layouts-and-pages) under `web/src/app/`. Place shared navigation in the closest common layout. Give each page a stable URL and a loading state for slow reads. For localized URLs use the project's [locale-aware navigation](I18N.md).

## Parallel dashboard panels

Use [parallel routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes) when sections of a dashboard should stream independently. A simple page can render its components directly.

```text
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

Receive `overview`, `details` and `children` as props in the parent layout. Use async Server Components for the slot pages and shadcn/ui skeletons in each `loading.tsx`. Provide each named slot with a `default.tsx` for direct visits that lack a matching panel. An optional panel may return `null`. Include a fallback for `children` if it can also be unmatched.

**Verify** an in-app transition, a direct URL visit, a hard reload and Back. Delay one panel to check that the other remains usable.
