# Svelte frontend

Apply the shared frontend guide in `../AGENTS.md` first. These rules cover framework-specific behavior; shared component, service, hook, and type organization belongs in the base guide.

- Use Svelte 5 runes in Svelte 5 projects. Follow the application's Tailwind CSS, shadcn-svelte, and icon conventions where those libraries are used.
- In projects with the `src/lib` convention, shared components and API layers may live under `src/lib/components` and `src/lib/api`. Keep primitives in `ui` and composed components in `elements` as described in the base guide.
- Use Tailwind utilities, including arbitrary variants for browser-specific selectors, instead of Svelte `<style>` blocks when that is the established styling convention.
- Use the application's TanStack Query integration for reads and mutations, and TanStack Form with Zod for data-entry forms where those libraries are established. Compose controls with shared form components.
