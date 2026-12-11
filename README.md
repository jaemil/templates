# Full-stack project instructions for agents

This repository contains Markdown guides for setting up projects with Bun and Turborepo. The user chooses which parts their project needs, from a standalone website or offline mobile app to a shared web and mobile service.

**Start with [INSTALL.md](INSTALL.md).** To use it, tell your agent “Follow INSTALL.md to set up my project” and give it the target directory and any requirements you already know. The agent will clarify the remaining choices and apply them in the target project.

## How the guides fit together

```mermaid
flowchart TD
    install["INSTALL.md · Choose surfaces and services"] --> build["Implement the selected features"]
    guides["Root and scoped AGENTS.md · Workspace conventions"] --> build
    build --> test["TESTING.md · Map features to tests"]
    test --> unit["Unit tests · Vitest or Jest"]
    test --> e2e["E2E tests · Browser, API, or device"]
```

## How a generated project fits together

This example shows a website and a mobile app sharing a backend. Include the branches selected during setup. An offline Expo app, for example, can use device storage on its own.

```mermaid
flowchart TD
    browser["Web browser"] -->|Page requests and actions| server
    mobile["app/ · Expo mobile app"] -->|oRPC over HTTP| server
    server["web/ · Next.js server"] -->|Checks sessions| auth["Better Auth"]
    server -->|Reads and writes| prisma["packages/db · Prisma"]
    prisma --> db[("Database")]
    browser -->|Signed file transfer| files[("Optional S3 file storage")]
    mobile -->|Signed file transfer| files
    mobile -.->|Validates forms| schemas["packages/schemas · Zod"]
    server -.->|Validates input| schemas
```

Solid arrows show runtime calls. Dotted arrows show imports of shared validation code. Bun manages dependencies across the selected workspaces, and Turborepo runs their build and test tasks.

## Guides

| Guide | When to use it |
| --- | --- |
| [Project conventions](AGENTS.md) | Workspace layout, Bun, and Turbo tasks |
| [Testing](TESTING.md) | Ask an agent to run unit tests and automate each implemented feature on its web, API, or native surface |
| [Deployment and recovery](DEPLOYMENT.md) | Host web and API services on Railway, apply production migrations, and rehearse restoring data and files |
| [Web](web/AGENTS.md) | Next.js App Router, web UI, or an API host |
| [Mobile](app/AGENTS.md) | Expo and React Native |
| [Shared packages](packages/AGENTS.md) | Package boundaries and imports |
| [Database](packages/db/AGENTS.md) | Server-side Prisma access and migrations |
| [Schemas](packages/schemas/AGENTS.md) | Reusable Zod validation and types |

Commands in these guides are examples for generated projects. Run the scripts defined in the target project's root manifest.
