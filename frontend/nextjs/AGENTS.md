# Next.js and React frontend

Apply the shared frontend guide in `../AGENTS.md` first. These rules cover framework-specific behavior; shared component, service, hook, and type organization belongs in the base guide.

- Use the framework's route directory for pages and layouts. With the Next.js App Router, mark files with `'use client'` only when hooks or browser APIs require it, and prefer server-component `redirect()` where suitable.
- Export pages and layouts as default functions. Use `const` arrow functions for non-default exports when consistent with the application.
- Use the application's React Query hooks for client-side data and its shared form and schema-validation abstractions for forms.
- For heavy client-only editors that do not need server rendering, consider a shared `next/dynamic(..., { ssr: false })` wrapper where supported.
