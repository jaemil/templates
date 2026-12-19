# Browser UI

Start with server-rendered pages and layouts. Load data in Server Components and pass only the fields needed for display into interactive children. Put `"use client"` on the smallest useful component that needs local state, browser APIs, event handlers or client hooks. For example, a server-rendered product list can have a client-side favorite button per row. [Next.js component boundaries](https://nextjs.org/docs/app/getting-started/server-and-client-components)

Use the project's existing UI components and theme. For new UI, configure [Tailwind CSS](https://tailwindcss.com/docs/installation/framework-guides/nextjs) and [shadcn/ui](https://ui.shadcn.com/docs/installation/next) for the web workspace with Bun. Check the source alias, global stylesheet and component paths before adding primitives. Keep color, typography and spacing decisions in the theme.

Choose loading UI at the boundary that waits. Use [route loading states](ROUTING.md) for a page transition and a local pending state for an action. Show useful empty and error states. Preserve unsaved input when a request fails.

**Verify** the main task on a narrow phone and desktop. Navigate by keyboard, check focus after opening and closing dialogs, and test with slow, empty and failed responses.
