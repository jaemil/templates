# Web forms and Server Actions

Use [React Hook Form with shadcn/ui](https://ui.shadcn.com/docs/forms/react-hook-form) and `zodResolver`. Import the form schema and inferred types from [shared schemas](../packages/schemas/AGENTS.md). Set initial values, label inputs and connect each field to its error. Validate and authorize the submitted data again on the server.

Keep the interactive form in a Client Component. For an [oRPC action](../backend/ORPC.md), define the server wrapper in `web/src/actions/`. Check the installed version's [Server Action integration](https://orpc.dev/docs/integrations/next) before using its tuple result. Map expected field errors back to the form and show a safe message for unexpected failures.

## Example

Inside the form component, pass `onSubmit` to `form.handleSubmit`. This example assumes a project action returning an oRPC result tuple. Use [a transition](https://react.dev/reference/react/useTransition) and pass `isPending` to the shared `LoadingButton` to prevent repeat submissions while saving.

```tsx
const [isPending, startTransition] = useTransition();

function onSubmit(values: CreateThingInput) {
  startTransition(async () => {
    const [error] = await createThingAction(values);
    if (error) {
      toast.error("Could not save. Check the form and try again.");
      return;
    }
    toast.success("Saved");
  });
}
```

Localize messages for [multilingual projects](I18N.md). Verify invalid input, server rejection, a double click during submission and the saved result after reload.
