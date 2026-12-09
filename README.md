# Full-stack project instructions for agents

This repository contains Markdown guides for setting up projects with Bun and Turborepo. The user chooses which parts their project needs, from a standalone website or offline mobile app to a shared web and mobile service.

**Start with [INSTALL.md](INSTALL.md).** To use it, tell your agent “Follow INSTALL.md to set up my project” and give it the target directory and any requirements you already know. The agent will clarify the remaining choices and apply them in the target project.

## Guides

| Guide | When to use it |
| --- | --- |
| [Project conventions](AGENTS.md) | Workspace layout, Bun, and Turbo tasks |
| [Web](web/AGENTS.md) | Next.js App Router, web UI, or an API host |
| [Mobile](app/AGENTS.md) | Expo and React Native |
| [Shared packages](packages/AGENTS.md) | Package boundaries and imports |
| [Database](packages/db/AGENTS.md) | Server-side Prisma access and migrations |
| [Schemas](packages/schemas/AGENTS.md) | Reusable Zod validation and types |

Commands in these guides are examples for generated projects. Run the scripts defined in the target project's root manifest.
