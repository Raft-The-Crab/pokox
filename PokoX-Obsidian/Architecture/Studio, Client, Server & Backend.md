# Studio, Client, Server & Backend

Four code trees plus shared tooling. Specs: `12-app-interface.md`, `14-client.md`, `03-architecture.md`.

## `studio/` — the maker

- `studio/shared/ui_document/` — C++ UI document library `poko_studio_ui_document` (the `.ui.json` → `PKUI` pipeline; see [[Architecture/Studio UI Document System]]).
- `studio/windows/` — Windows Studio shell.
- `studio/android/` — Android Studio shell (tablet-first authoring).
- The maker is a **visual authoring tool, not a runtime**: it emits data (`.ui.json`, materials, scenes), never code; the shipped runtime does not depend on Studio.
- Language boundaries per `12-app-interface.md`: Rust (egui) shell + Kotlin Android host around the C++ core. Every export wraps `catch_unwind`; no Rust panic crosses into C++; the engine never frees Rust memory; strings are UTF-8 with explicit length. Error codes: `0` success, `-1` null, `-2` shell error, `-3` panic caught, `-4` ABI mismatch, `-5` reentrant.

## `client/` — the player

- `client/windows/` — Windows shell (SDL3 window, input, audio behind `IPlatform`).
- `client/android/` — Android shell (Vulkan/GLES, lifecycle, APK sideload target Android 11).
- Loads `.pkx` chunks, runs Mute, presents UI through the retained-mode compositor.

## `server/`

- `server/authority/` — authoritative game host; runs the same Mute bytecode and sim physics inside `.pkB` rules.
- `server/host/` — HF slot host wrapper.
- `server/identity/` — accounts, sessions, tokens.
- `server/matchmaker/` — realms, slots, queues, donated servers.
- `server/net/` — wire protocol, replication, FEC, HMAC.

## `backend/`

`config/`, `infra/`, `jobs/`, `observability/`, `storage/`, `workers/`, `tests/`. Cloudflare Workers/Pages + R2 + D1/KV, Firebase Auth, Postgres, AWS-hosted game hosts (per `03-architecture.md`). Runtime code is TypeScript; the backend never holds engine state.

## `tools/` and `engine/`

- `tools/msvc/`, `tools/targets/`, `tools/testutils/`, `tools/version/`, `tools/android/`, `tools/assetpack/`, `tools/dependencies/`.
- `engine/` — see [[Architecture/Engine Overview & Module Graph]].
- `mute/` — language, compiler, VM, library tooling.

## Rules that cross the boundaries

- Only `engine/rhi` touches Diligent; only `mute/` executes game logic; UI documents never execute code.
- The authority and the client run identical validated logic; cosmetic systems (visual physics, particles, UI animation) are client-only.
- `.pkB` is bytecode + schema; `.pkx` is chunks; `.pkui`/`PKUI` is the compiled UI blob.
- Capability tokens never cross into network state or `.pkB`.

## Related

- [[Architecture/Platform Services & Deployment Topology]]
- [[Architecture/Client Shell & Android]]
- [[Architecture/Networking & Wire Protocol]]
