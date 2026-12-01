# PokoX Obsidian Vault

Knowledge base for **Project Poko (PokoX)** — a C++20/C++23 game engine and authoring stack: Diligent RHI (Vulkan/OpenGL, D3D12 opt-in), custom frame graph, deterministic physics, the Mute scripting language, a Studio UI document pipeline, and the server/economy/identity services that back published games.

This vault is the on-ramp: read [[Workflows/Session Handoff]] for the live state, then the architecture note for the area you are touching. The canonical specs live in `docs/plan/`; the queue lives in `docs/plan/02-work-queue.md`; verified status lives in `docs/eng-progress.md`.

## Current status (2026-12-01)

- **Studio UI document system:** STU-01…STU-10 landed and tested (`pokox_ui_*_test`), LOC-01…LOC-04, LOC-06, LOC-07 landed. LOC-05, LOC-08, LOC-11 implemented this session (see [[Architecture/Studio UI Document System]]).
- **Baseline suite:** `ctest --test-dir build-msvc -j12` → **195 tests, 4 failed**, always the same four Windows temp-dir/Python tests: `pokox_cube_golden_encoder`, `pokox_desktop_evidence_tests`, `version_integration`, `golden_harness`. They fail before any change; do not “fix” them as part of unrelated work.
- **Android phone:** connected over adb as `aykbwsgikzheyp7x` but shown as `unauthorized` — the RSA prompt on the phone must be accepted before any device test can run.
- **Open gate items:** no Narrator/TalkBack smoke (LOC-09/LOC-10 not implemented), AST-05 (font asset pipeline) not started; binary loader depth cap and layout/theme expansion limits were added on 2026-12-01.

## Start here

- **How to build and test:** [[Build & Tooling/CMake, MSVC & NMake Builds]] and [[Build & Tooling/ASan, Fuzzing & Testing]]
- **Rules of the repo:** [[Rules/PokoX Working Agreements]] and [[Rules/Testing & Verification Rules]]
- **What to work on next:** [[Architecture/Work Queue, Gates & Status]]
- **What changed last session:** [[Workflows/Session Handoff]]

## Architecture

- [[Architecture/Engine Overview & Module Graph]] — layers, tiers, determinism split
- [[Architecture/Engine Core, RHI & Renderer]] — foundation, CVars, Diligent RHI, frame graph
- [[Architecture/Physics, Animation, Audio & Scene]] — sim vs visual physics, audio, animation, scene
- [[Architecture/Mute Language & Compiler]] — language, SSA IR, hostcalls, traps, determinism
- [[Architecture/Asset Pipeline (GLB to PMES)]] — Studio import, PokoMesh/KTX2/Opus, budgets
- [[Architecture/Studio UI Document System]] — `.ui.json` → PKUI runtime, layout, a11y, l10n
- [[Architecture/Spec Index (docs-plan)]] — map of the 32 canonical specs
- [[Architecture/Studio, Client, Server & Backend]] — module map of the four code trees
- [[Architecture/Platform Services & Deployment Topology]] — Cloudflare/Firebase/Postgres/AWS split
- [[Architecture/Networking & Wire Protocol]] — packets, replication, FEC, authority
- [[Architecture/Matchmaker, Slots & Donated Servers]] — slot states, wake/drain, donations
- [[Architecture/Economy, Ledger & Exchange]] — conservation invariant, Pokoins, Exchange
- [[Architecture/Identity, Trust & Moderation]] — accounts, HMAC mod keys, case flow
- [[Architecture/Publishing & Word Versions]] — `.pkx`, WordKeys, releases, updates
- [[Architecture/Client Shell & Android]] — shell layers, lifecycle, Android 11 target
- [[Architecture/Legal, Privacy & Compliance]] — ToS set, virtual-currency rules, GDPR/COPPA

## Systems

- [[Systems/Poko Mod & Scripting (Mute)]]
- [[Systems/Networking, Matchmaker & Wire Protocol]]
- [[Systems/Economy, Exchange & Identity]]
- [[Systems/Publishing, Targets & Android]]

## Build & Tooling

- [[Build & Tooling/CMake, MSVC & NMake Builds]]
- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Build & Tooling/vcpkg & Dependencies]]

## Workflows

- [[Workflows/Feature & Engine Development]]
- [[Workflows/UI Authoring & Localization]]
- [[Workflows/Debugging & Crash Triage]]
- [[Workflows/Asset Creation (Blender to PMES)]]
- [[Workflows/Session Handoff]]
- [[Workflows/Vault Maintenance]]

## Reference

- [[Rules/PokoX Working Agreements]]
- [[Rules/Graphify & Navigation Rules]]
- [[Rules/Asset & Blender Rules]]
- [[Rules/Testing & Verification Rules]]
- [[Skills/PokoX Skills Index]]
- [[Graphify/PokoX Knowledge Graph Summary]]
