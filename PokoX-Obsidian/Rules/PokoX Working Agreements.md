# PokoX Working Agreements

Solo developer + AI workflow for **Project Poko (PokoX)** (`.agent-sync/` is removed and not used).

## Core Rules
- **Graphify first:** When `graphify-out/graph.json` exists, run `graphify query "<question>"` before raw grep or file reads. Run `graphify update .` after code changes.
- **Use all PokoX skills:** Load the matching skill from `.mlai/skills/` for every task (`modern-cpp`, `msvc-toolchain`, `address-sanitizer`, `game-engine-dev`, `graphify`, `universal-map-builder`, `universal-stud-voxel`, `effekseer-vfx`, `vfx-review`, `ui-design`, `cad-skill-main`, `variant-analysis`, `gamedev-*`, `superpowers`, `universal-3d-pipeline`).
- **Build tree:** On Windows use `cmake -S . -B .tmp-build/poko -G "NMake Makefiles"` (or `build-msvc` / `build-asan`); ninja blocks spawning children here.
- **Evidence before done:** Never claim done without running the acceptance command/test and observing exit `0` (or screenshot proof for visuals).
- **Explicit git staging:** Use `git commit -- <path>` only. Never `git add -A`, `git commit -a`, `git stash`, `git checkout -- .`, `git reset`, or `git clean`.

## Related
- [[Home]]
- [[Rules/Graphify & Navigation Rules]]
- [[Rules/Asset & Blender Rules]]
- [[Skills/PokoX Skills Index]]
