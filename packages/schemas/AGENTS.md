# Shared validation

Keep reusable validation and inferred types together in `packages/schemas`. Before defining a new field or filter, check whether a [Zod schema](ZOD.md) already exists. Export each feature through the package entry point.

Follow the [package boundaries](../AGENTS.md). Keep this package independent of React, Next.js, Expo, Prisma and application-specific helpers. Forms and server procedures should import the same shared rules.

Run the package build and typecheck from the root with Turbo, using its manifest name. Check [accepted and rejected inputs](../../testing/UNIT.md) and typecheck every affected workspace.
