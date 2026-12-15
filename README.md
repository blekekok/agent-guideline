# Agent guidelines

A master library of instructions for agents building and maintaining clean, consistent repositories. The frontend guides establish shared design and architecture principles, with focused additions for individual frameworks.

- [Base frontend guidelines](frontend/AGENTS.md): design philosophy, component organization, services, hooks, types, and verification.
- [Next.js and React](frontend/nextjs/AGENTS.md): framework-specific conventions.
- [Svelte](frontend/svelte/AGENTS.md): framework-specific conventions.

`AGENTS.md` provides the library map; `CLAUDE.md` directs Claude to the same guidance. Agents generally discover nested instruction files based on the directory of the work, not by recursively scanning the repository. To use these guidelines in another project, place the applicable instructions in its directory hierarchy or explicitly direct the agent to read them. Backend guidance can be added later.
