# PokoX Skills Index

Skills are discovered from two scopes; **Project overrides User overrides Extra overrides Built-in**. The authoritative live list is the skill listing shown at session start — this note is a map, not a registry.

## Project scope (`.agents/skills/`)

| Pack | Contents | Use for |
|---|---|---|
| `game-engine-dev/SKILL.md` | Poko engine working agreements, Mute, RHI, verification | **Read first for any engine work** |
| `msvc-toolchain/SKILL.md` | MSVC/Ninja/ASan commands for this machine | Builds, tests, sanitizers |
| `ui-design/SKILL.md` | Dear ImGui UI for Poko, HUDs, menus, editor panels | Studio/client UI |
| `modern-cpp/SKILL.md` | C++20/23 idioms | Refactors, new modules |
| `graphify/SKILL.md` | Query/path/explain/update workflow | Code navigation |
| `variant-analysis/SKILL.md` | Find sibling instances of a bug | Post-fix sweeps |
| `superpowers-main/` | brainstorming, writing-plans, executing-plans, TDD, verification-before-completion, worktrees, code review | Process |
| `ForgeSkills-main/` | gamedev-* (verification, debugging, VFX, lighting, performance, Godot/Blender pipelines, …) | Asset/game work |
| `skills-main/` | Android/Google packs (Compose, CameraX, Media3, Play, XR, …) | Future Android/Studio work |
| `Map Pack/map-builder`, `Voxel Pack/stud` | Blender map/voxel authoring | Asset creation |
| `effekseer-vfx-skill-main/` | Effekseer VFX + review | Game VFX |
| `cad-skill-main/` | Parametric 3D printing | Physical props |

## User scope (ML AI Code library)

Engine/user skills such as `game-dev`, `blender-3d-production`, `universal-3d-pipeline`, `frontend-design`, `docs-technical-writing`, `bug-diagnosis-loop`, `tdd-vertical-slices`, `harsh-review`, `handoff-notes`.

## How to use them here

1. Start any creative task with `brainstorming`; any multi-step task with `writing-plans`.
2. Engine work: `game-engine-dev` + `msvc-toolchain`; verify with `verification-before-completion`.
3. Asset work: `gamedev-verification` and the relevant Forge skill; check the vault [[Workflows/Asset Creation (Blender to PMES)]].
4. Never let a skill override the repo rules in [[Rules/PokoX Working Agreements]]; project rules win.

## Related

- [[Rules/PokoX Working Agreements]]
- [[Rules/Graphify & Navigation Rules]]
- [[Workflows/Feature & Engine Development]]
