# Vault Maintenance

Keep this vault the fastest way to understand PokoX.

## When to update

- After landing a queue row: update [[Architecture/Work Queue, Gates & Status]] and the owning architecture note; add the verified result to `docs/eng-progress.md`.
- After a design decision: record it here only if `docs/plan/00-decision-log.md` does not already own it; link the spec.
- After a session: refresh [[Workflows/Session Handoff]] (state, verified commands, open items, next rows).
- After a new module: add it to the module table in the owning note, with header, purpose and test name.

## Rules

- Facts only, dated. If something is planned rather than built, say “spec” or “not implemented”.
- Never copy secrets, tokens or local paths that matter only to one machine (except the documented adb/MSVC paths).
- Link with wikilinks (`[[Note Name]]`) and keep note names stable so links survive.
- Prefer one canonical note per topic; index notes link out instead of duplicating.
- When the code and note disagree, fix the note and mention the change; when the spec and code disagree, report it.

## Structure

- `Architecture/` — how systems work and their contracts.
- `Systems/` — short hubs for cross-cutting systems.
- `Build & Tooling/` — verified commands and environment facts.
- `Workflows/` — how to do recurring tasks.
- `Rules/` — non-negotiable working agreements.
- `Graphify/` — the AST graph map.
- `Skills/` — skill scopes and when to use them.

## Related

- [[Home]]
- [[Rules/PokoX Working Agreements]]
