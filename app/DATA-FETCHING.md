# Remote data and offline behavior

For device-only records use local storage directly. For a remote service, use [TanStack Query for React Native](https://tanstack.com/query/latest/docs/framework/react/react-native) to manage server state. Keep shared fetch wrappers and the query client in `app/src/lib/`.

## Connect the service

- **Existing API** — Use its documented client, session mechanism and error format.
- **Project-owned oRPC API** — Import only the public router or contract type with `import type`. Configure the fetch-based [RPCLink](https://orpc.dev/docs/rpc/link) using the [validated API origin](EXPO.md) and the [server's mounted RPC prefix](../backend/ORPC.md). Let the link handle nested procedure paths, transport and decoding. Forward the current [session credentials](../backend/AUTH.md) for protected calls.

Call the typed procedure or API client in the query or mutation function. Use `useQuery` for reads and `useMutation` for writes. Include the feature, account scope, record ID and relevant filters in stable query keys. On success, [update or invalidate affected queries](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations), including derived lists. Clear private cached data on sign-out.

## Decide what works offline

Clarify what survives a restart, which edits can queue, how to retry safely and who resolves conflicting changes. Label a pending local change until the service confirms it. For example, an offline request to reserve a lesson can remain a draft until the server rechecks availability.

## Verify the selected behavior

- **Device only** — Save an edit offline, restart the app and confirm the edit persists.
- **Remote service** — Check a read, an edit, the refreshed list and a lost connection. For signed-in accounts, switch users and check that private data stays separate.
- **Sync** — Reconnect twice and confirm one write reached the server.
