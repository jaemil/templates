# URL pagination

Use [nuqs with the Next.js App Router adapter](https://nuqs.dev/docs/adapters) when a paginated list should survive reloads and support shareable URLs.

1. Define positive integer `page` and bounded `pageSize` fields in [shared Zod schemas](../packages/schemas/ZOD.md). Merge them into each list input alongside filters. Use the same defaults in the URL parsers.
2. On the server, create a parser with `createSearchParamsCache` from `nuqs/server`. Resolve the page prop with `await searchParams` and pass the result to the cache's `.parse()` method. Validate the parsed input before querying. [Server-side parsing](https://nuqs.dev/docs/server-side)
3. For [Prisma offset pagination](https://www.prisma.io/docs/orm/prisma-client/queries/pagination), use `skip: (page - 1) * pageSize` and `take: pageSize`. Apply a stable sort with a unique tie-breaker. Run item and count queries in parallel with `Promise.all` using identical filters and access scope.
4. In client controls use `useQueryState` with `shallow: false` to refresh the server results. Reset to page one when the filters or page size change. Use `history: "push"` if Back should revisit each page. [nuqs options](https://nuqs.dev/docs/options)

**Verify** a link to page two, malformed parameters, an empty list and a filter that reduces the result to one page. Check that the total matches the records the viewer may see.
