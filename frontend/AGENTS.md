# Frontend guidelines

## Design philosophy

Build clear, consistent interfaces from a cohesive design system. Favor readable, explicit code and well-defined responsibilities. Reuse existing components and patterns before creating new ones, and extract shared code when meaningful reuse improves clarity. Inspect the surrounding code and installed dependencies before changing an existing application.

## Folder structure

Organize by responsibility, adapting the root paths to the framework and existing repository. A typical structure is:

```text
src/
  app/ or routes/          # framework routes, pages, and layouts
  components/             # shared components (may live under lib/)
    ui/                   # basic design-system primitives
    elements/             # reusable composed components
  api/
    client/               # shared HTTP transport and authentication lifecycle
    services/             # feature endpoints and typed contracts
    hooks/                # feature queries and mutations
  types/                  # application-local domain types
  lib/                    # shared utilities and helpers
```

- Put basic, reusable building blocks such as Button, Input, Label, Badge, and Separator in `components/ui/`. Keep their default appearance and behavior in the primitive.
- Put reusable combinations of primitives, such as FormField or a common status card, in `components/elements/`. Keep them focused and independent of a particular page when possible. Shared component variants should express style; page-specific sizing and spacing belong at the point of use.
- Keep route-specific components and sample data beside their route. Clearly identify sample data in the interface until it is connected to real data. A small one-off component can remain inline.
- Check the component catalog before creating a shared component. Maintain `docs/components.md` for hand-written reusable components: record their path, when to use them, and notable behavior; remove entries when components are removed.
- Keep app-specific code in its app. Use shared packages for stable contracts or implementations actually reused across workspaces, and consume them through their public exports.

## API and data boundaries

- Separate the HTTP client, feature services, query hooks, and presentation. The generic client owns common transport and token lifecycle. Services own endpoint paths, typed inputs, and feature-specific response handling. Hooks call services and expose reads and mutations; pages and components consume hooks instead of embedding API calls.
- Use the framework's TanStack Query integration for client-side reads and mutations when it is part of the application. Include filters in query keys and retain infinite-query data in its paginated cache shape. Clone editable data before changing it; never mutate cached query data.
- Keep application-local domain types in `types/`, with reusable contracts grouped by domain and file-private shapes near their use. Re-reference shared types in local contracts where useful. Keep shared type-only packages free of runtime exports, and map transport-generated types to application-owned types at the boundary.
- Use typed parameters and responses. Prefer a typed parameter object when a function takes multiple inputs. Validate runtime data and form inputs with schemas where appropriate.

## Interface and behavior

- Use design tokens rather than raw color literals. Prefer flex layouts before grid when both express the design clearly; use consistent, preferably symmetric spacing.
- Use shared primitives and composed form components for labels, controls, validation, and errors. For pending actions, retain the button label, show a spinner, provide accessible loading text, and hide action icons while loading when supported by the component.
- Keep validation, submission, authentication, and data-loading errors distinct. Preserve user input when retrying a failed form load.
- Keep dates and numbers structured until presentation. Treat a JavaScript `Date` as an absolute instant; do not manually offset an ISO timestamp that already has an offset. Convert to a business timezone when deriving local boundaries. Use date-fns for date and time presentation when available.
- Format displayed numbers consistently according to the product's localization rules, preserving appropriate precision; keep form values and transport payloads numeric.

## Code quality and maintenance

- Preserve strict TypeScript and lint rules. Prefer `type` aliases, guard clauses, explicit steps, and named intermediate values. Use braces for control-flow bodies except short inline early returns, and avoid nested ternaries.
- Separate logical steps with blank lines. Avoid comments that restate the code; use short `TODO`, `FIXME`, or temporary-work markers when needed and remove them when resolved.
- Keep large optional dependencies out of unrelated bundles by separating specialized helpers from general utilities. Update the appropriate environment example when adding a runtime variable or secret, identifying whether it is required or optional.
- Run the narrowest relevant checks permitted by the target project, expanding them when shared code or configuration affects multiple consumers. Follow project instructions for tests and operations. Preserve the Git index unless the user explicitly directs otherwise.
