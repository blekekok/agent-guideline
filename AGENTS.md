# Agent guideline library

This repository is the master library of reusable instructions for maintaining clean, consistent projects. Frontend guidance is available now; add other areas as they are developed.

For frontend work, read `frontend/AGENTS.md` for the base design and architecture. Also read `frontend/nextjs/AGENTS.md` or `frontend/svelte/AGENTS.md` when the corresponding framework applies. Keep shared rules in the base guide and framework-specific details in the appropriate framework guide.

Agents generally discover instruction files along the directory ancestry of the files they edit, rather than recursively loading every guide. When applying this library to another repository, place the applicable instructions in its instruction hierarchy or explicitly direct the agent to read them. Inspect the target code and configuration, preserve established conventions where appropriate, and follow more specific applicable project instructions.

Keep guidance durable, actionable, and broadly useful. Update this library when a recurring convention changes; avoid temporary implementation details and assumptions about projects that do not use a given framework or infrastructure.
