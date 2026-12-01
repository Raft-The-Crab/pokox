# PokoX Working Agreements

Solo developer + AI workflow for **Project Poko (PokoX)**. `.agent-sync/` is removed and not used.

## Core rules

- Read the code before changing it; use the knowledge graph (`graphify query`) before grep.
- One logical change at a time; keep the diff explainable.
- No fake data, placeholder handlers or stub implementations in shipped code. Seed/fixture data only in seed scripts or test fixtures.
- Do not edit, skip or weaken tests to get green. If a test contradicts the spec, stop and report the conflict.
- Do not create documentation files unless asked; specs live in `docs/plan/`, status in `docs/eng-progress.md`, knowledge in this vault.
- Confirm consequential actions (push, publish, deploy, migration, deletes outside the project); routine reversible work needs no ask.
- Never commit secrets; never print `.env` values or tokens.
- Match the code around you: naming, structure, error style, test macro; no narration comments.

## Repo specifics

- C++20 (MSVC 19.44), CMake + Ninja; the Studio UI library is `poko_studio_ui_document`.
- Modules are header + source + test trios; a test target per module registered in `CMakeLists.txt`.
- Fail closed: typed error codes with node/field/line context; no partial results.
- Determinism is a product invariant: no wall clock, no floats in sim state, no hash-ordered containers.
- The four Windows temp-dir test failures are pre-existing — name them, don't fix them in unrelated work.

## Git

- `git commit -- <paths>` only. Never `git add -A` / `git commit -a` — the tree routinely contains user changes.
- Do not force-push, rewrite history or change `origin` (it is `https://github.com/Raft-The-Crab/pokox.git`).

## Related

- [[Rules/Testing & Verification Rules]]
- [[Rules/Graphify & Navigation Rules]]
- [[Workflows/Feature & Engine Development]]
