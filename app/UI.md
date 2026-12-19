# Native UI

Start with the app's existing components and theme tokens for color, spacing and typography. Keep state local to a screen until another screen needs it. Put remote state in [TanStack Query](DATA-FETCHING.md). Extract a shared component or hook when a second use clarifies what belongs together.

Design for [safe areas](https://docs.expo.dev/develop/user-interface/safe-areas/), dynamic text size and the [on-screen keyboard](https://reactnative.dev/docs/keyboardavoidingview). Keep the focused input and primary action reachable. Use platform-specific files such as `.ios.tsx` or `.android.tsx` only for behaviors that actually differ.

Label controls with the action they perform. Give icon buttons a readable name, expose selected or disabled states and keep the reading order meaningful. [React Native accessibility](https://reactnative.dev/docs/accessibility)

**Verify** the main screen at a larger text size, with a screen reader and with the keyboard open. Try the smallest supported layout and a long translated label. Check that empty, pending and error screens offer a clear next step.
