# Expo workspace

For a new app, choose the latest compatible stable Expo SDK and its supported React Native and React versions. Check [Expo setup](https://docs.expo.dev/get-started/create-a-project/) and [Bun support](https://docs.expo.dev/guides/using-bun/). For existing apps, match the installed SDK and respect the project's configuration.

For a new workspace, have a compatible Node.js LTS runtime available and run the Expo generator with Bun from the chosen target root. Select TypeScript and Expo Router. Register `app/` in the [Bun workspace](../infrastructure/MONOREPO.md) with a single root lockfile. If a Next.js workspace shares the repository, check the React requirements together and resolve duplicate React Native dependencies. [Expo monorepos](https://docs.expo.dev/guides/monorepos/)

## Layout

Use `@/` for `app/src/`. Start with the generated app configuration, package manifest and assets in the workspace root. Add directories as needed.

| Under `app/src/` | Contents |
| --- | --- |
| `app/` | Expo Router screens and layouts |
| `components/` and `constants/` | Reused native UI, theme and spacing |
| `hooks/` and `utils/` | Shared hooks and helpers |
| `i18n/` | Translation setup and messages |
| `lib/` | Typed environment, API and query clients |

## Configuration and checks

- Map public variables explicitly in `app/src/lib/env.ts`, for example `process.env.EXPO_PUBLIC_API_URL`. Validate with Zod at startup and import the typed values throughout the app. Update the mapping and schema together. Include the API URL only for a connected app. Expo embeds these values in the client bundle. Keep secrets on the server. [Expo environment variables](https://docs.expo.dev/guides/environment-variables/)
- In the app workspace, use `bun expo install <package> --bun` for SDK-aware dependencies. Check compatibility with `bun expo install --check` and review any proposed changes. [Expo CLI](https://docs.expo.dev/more/expo-cli/)
- Run the app from the target root using the actual Turbo workspace name, for example `bun turbo run dev --filter=app`. Verify a cold launch on each supported platform and confirm connected builds use the intended environment.
