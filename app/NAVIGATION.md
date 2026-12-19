# Expo Router navigation

Map each entry point to a screen under `app/src/app/`. Use the root `_layout.tsx` for navigation and shared providers. Put nested stacks or tabs in the layout for the screens that use them. Keep ordinary components, hooks and utilities outside the route directory. [Expo Router conventions](https://docs.expo.dev/router/basics/core-concepts/)

For example, `lessons/index.tsx` lists lessons and `lessons/[id].tsx` opens one lesson. Pass the ID as a route parameter, validate it and load the record through the selected data source. Handle a missing record after a direct link as well as after navigating from the list.

If a link opens a signed-in screen, wait for session restoration, check access and resume the intended internal route after sign-in. Enforce access again on the server. Match the callback scheme or domain to the selected [authentication method](../backend/AUTH.md) and build environment. [Protected routes](https://docs.expo.dev/router/advanced/authentication/) · [Opening links in the app](https://docs.expo.dev/linking/into-your-app/)

**Verify** a cold launch, a direct link while the app is running and Back from the detail screen. For protected routes, repeat signed out and with a user who lacks access.
