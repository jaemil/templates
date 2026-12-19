# Mobile

Use this guide for the target project's `app/` workspace. Apply the [project rules](../AGENTS.md) and confirm iOS, Android or both. Start with [Expo setup](EXPO.md), [navigation](NAVIGATION.md) and [native UI](UI.md).

## Choose where the data lives

| Project | Follow |
| --- | --- |
| Offline app with device-only data | Choose local storage for the required persistence. Skip remote queries, server setup and hosted services. |
| App using an existing service | Read its contract, sign-in flow and [remote data guidance](DATA-FETCHING.md). Reuse its identity and storage services. |
| App needing a new backend | Use [Next.js](../web/NEXTJS.md) in `web/` as an [API host](../backend/API.md) with a [typed client](DATA-FETCHING.md). Add browser pages only when requested. |
| Web and mobile sharing data | Agree on the shared operations and [schemas](../packages/schemas/AGENTS.md). Keep server implementations out of the app bundle. |

For selected features read [forms](FORMS.md), [languages](I18N.md), [authentication](../backend/AUTH.md), [shared files](../backend/STORAGE.md) or [payments](../backend/PAYMENTS.md). Confirm payment requirements before choosing a provider.

Run the [native checks](../testing/MOBILE.md) on the selected platforms and note any untested device or flow.
