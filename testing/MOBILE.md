# Mobile tests

Use the [Expo app guide](../app/AGENTS.md) to identify supported platforms, navigation, storage and sign-in paths. Exercise each selected platform independently.

## Components and hooks

Use Jest with a `jest-expo` preset compatible with the project's SDK. Follow the Bun instructions in [Expo unit testing](https://docs.expo.dev/develop/unit-testing/). In the app workspace, install the required dev dependencies with `bun expo install jest-expo jest @types/jest --dev` for a TypeScript project. Include React Native Testing Library for screen interactions.

Test a user-visible outcome. For example, submit an invalid form, verify the field error and confirm no mutation ran. Correct the input, submit again and assert the resulting screen state. Configure a non-interactive unit script, separate from device tests.

## Device journeys

1. Use Maestro or the project's existing native runner on the selected iOS simulator or Android emulator. Install a matching test build and use the platform's actual bundle identifier or package name. See [Expo's Maestro example](https://docs.expo.dev/eas/workflows/examples/e2e-tests/).
2. Start each flow from known app state. For an offline app, save an item without connectivity, relaunch and check it persists. For a remote app, use a test endpoint reachable from the device and [disposable accounts](API.md).
3. Cover platform-specific behavior. For email sign-in, open a test deep link on the device, verify the expected destination and check an expired link. If the app supports multiple languages, switch languages and verify the preference after relaunch.
4. Register the native runner under the app's E2E task and run it on a CI worker with the required simulator or emulator. Keep flows independent of real customer accounts and live notifications.

Report the build, platform and result of each journey in the [test report](AGENTS.md). Track any platform still waiting for a device separately.
