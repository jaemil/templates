# oRPC procedures and clients

Use oRPC for a project-owned typed API shared by web and mobile. A [web-only operation](API.md) can stay internal. Keep the server and client packages compatible and check the installed version's extension APIs.

## Define the operation

1. Put shared input validation and its inferred type in [`packages/schemas`](../packages/schemas/ZOD.md). Import that schema in `web/src/procedures/`.
2. Build procedures on `publicProcedure`, `authedProcedure` or a project-specific role builder. Establish trusted request context, [permissions](AUTH.md) and [rate limits](RATE-LIMITING.md) before the operation.
3. Keep business logic in the procedure. Handle Next.js cookies, redirects and revalidation at the framework boundary. Import the shared [Prisma client](../packages/db/PRISMA.md) for database operations.

For example, given an authenticated builder, a shared schema with a `name` field and a project-owned `Thing` model, derive ownership from the session.

```ts
export const createThing = authedProcedure
  .input(createThingSchema)
  .handler(async ({ input, context }) => {
    return prisma.thing.create({
      data: { name: input.name, userId: context.user.id },
      select: { id: true, name: true },
    });
  });
```

## Expose only the selected callers

- **Server code** — Call the procedure via the [server-side client](https://orpc.dev/docs/client/server-side). When using `.callable()`, load `@orpc/server/extensions/callable` during builder initialization for versions that require it.
- **Web form** — Put the [Next.js action](https://orpc.dev/docs/integrations/next) in `web/src/actions/`. For `.actionable()`, load `@orpc/next/extensions/actionable` in the base builder module when required. Supply request context for each call and handle the result in the [form](../web/FORMS.md).
- **Mobile or HTTP client** — Export the approved procedures from `web/src/routers/` and mount the [Next.js adapter](https://orpc.dev/docs/adapters/next) at a documented prefix. Keep the [Expo client](../app/DATA-FETCHING.md) on the same prefix using [RPCLink](https://orpc.dev/docs/rpc/link). Share only the contract or router type via a type-only import.

Verify the exported operation through HTTP, including a denied call. Confirm a web-only procedure is absent from the exposed router. Check the [procedure](https://orpc.dev/docs/procedure) and [error handling](https://orpc.dev/docs/error-handling) references when wiring the client.
