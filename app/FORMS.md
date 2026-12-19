# Native forms

Use React Hook Form with `zodResolver`. Reuse [shared Zod schemas](../packages/schemas/ZOD.md) for inputs shared by a screen and an API. Keep UI formatting in the screen and validate again on the server for remote writes.

1. Supply `defaultValues` for every field. For an edit screen, populate them from the loaded record and preserve unsaved edits if background data refreshes.
2. Use [Controller](https://react-hook-form.com/docs/usecontroller/controller) for React Native inputs. Map the field's `value`, `onBlur` and `onChange` to `TextInput`'s `value`, `onBlur` and `onChangeText`. Skip separate `register` calls for controlled fields.
3. Display [localized errors](I18N.md) next to the relevant field. Pass the submit handler through `handleSubmit` before saving locally or starting a [mutation](DATA-FETCHING.md). Prevent duplicate submissions while the write is pending.

**Verify** that an invalid field blocks submission, a failed save preserves the draft and a successful edit appears after reopening the screen. Check keyboard navigation on each target platform.
