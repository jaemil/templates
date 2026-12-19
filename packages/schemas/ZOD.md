# Shared Zod schemas

Use feature files in `packages/schemas`. Define common IDs, filters and pagination once, and compose them into action-specific schemas. For example, `thing.ts` could contain the following.

```ts
import { z } from "zod";

export const createThingSchema = z.object({
  name: z.string().min(1),
});

export type CreateThingInput = z.infer<typeof createThingSchema>;
```

Export the feature from the package entry point with `export * from "./thing";`. Use names such as `updateThingSchema`, `UpdateThingInput`, `listThingsSchema` and `ListThingsInput`. Keep domain terms in the feature file.

## Pagination

For [paged lists](../../web/PAGINATION.md), define the reusable part in its own file.

```ts
import { z } from "zod";

export const paginationSchema = z.object({
  page: z.number().int().min(1).default(1),
  pageSize: z.number().int().min(1).max(100).default(20),
});
```

Extend this schema with feature filters. Parse URL strings into numbers at the web boundary before validation. Defaults apply when a value is missing. Where defaults or transformations change types, distinguish `z.input` for unparsed values from `z.output` or `z.infer` for validated data.

Reuse the schema in the selected [web forms](../../web/FORMS.md), [native forms](../../app/FORMS.md) and [server procedures](../../backend/ORPC.md). Validate again on the server. Test a valid request, an invalid field, missing pagination values and limits such as zero or an oversized page.

[Zod basics](https://zod.dev/basics) · [Schema composition](https://zod.dev/api)
