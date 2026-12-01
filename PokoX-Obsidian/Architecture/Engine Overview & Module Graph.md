# Engine Overview & Module Graph

PokoX is a game engine plus authoring stack. Everything below the Studio/Client shells is ours except DiligentCore (RHI) and SDL3 (platform window/input/audio), both kept behind interfaces.

## Layers (top depends on bottom, never the reverse)

| Layer | Components | Policy |
|---|---|---|
| App shells | `studio/`, `client/`, `server/` | Studio is the maker (Windows + Android), Client is the player shell |
| UI | `studio/shared/ui_document` retained-mode compositor | Ours; data-driven `.ui.json` → `PKUI` |
| Script | `mute/` VM + compiler | Defined in `04-mute.md` |
| Scene / game | `engine/scene`, `engine/physics`, `engine/animation`, `engine/resource` | Data-first, ECS |
| Renderer | `engine/render` frame graph | Ours |
| RHI | `engine/rhi` wrapping DiligentCore | Permanent, never replaced |
| Platform | `engine/platform` wrapping SDL3 | Replaceable |
| Foundation | `engine/foundation` (CVars, config, JSON, time, logging, math) | No dependencies |

The only module that calls DiligentCore is `engine/rhi`. Everything above it uses engine types (`Device`, `Buffer`, `Texture`, `Pipeline`, `CommandList`, …) and gets a `Result` back, never a Diligent pointer.

## Backend decision

- Windows: Vulkan is the working path; OpenGL is the fallback; **D3D12 is opt-in (`POKO_D3D12=ON`), OFF by default and not a working renderer** — it needs the Windows SDK toolchain and is rejected on MSYS2/MinGW.
- Android 11: Vulkan, then OpenGL ES 3.2.
- Linux: development/test host only, not a shipping target.
- Shaders: authored once in the PokoX shading language → SPIR-V → GLSL ES via SPIRV-Cross. HLSL path dormant.

## Determinism split

| System | Where | Precision | Writes |
|---|---|---|---|
| Sim physics | Client **and** authority, inside `.pkB` rules | Q16.16 fixed-point | Validated state only |
| Visual physics | Client only | f32 | Cosmetic state only |
| Gameplay logic | Mute VM on both sides | fixed-point/int | Validated state inside `.pkB` |
| Animation (validated) | Sim tick, reduced skeleton | fixed-point joint transforms | Validated transforms |
| Animation (cosmetic) | Render frame | f32 | Visual pose only |
| UI | Client | integers/f32 layout | Never validated state |

The field policy (`Validated` / `ServerOwned` / `Trusted`) decides which solver a `physics.*` hostcall reaches; the compiler enforces it, so a cosmetic effect cannot touch validated state. Any float literal in sim physics is a determinism-lint error.

## Graphics tiers

- **A (20 features, all platforms):** forward PBR, directional/point/spot lights, 4 CSMs, HDR RGBA16F, ACES, MSAA 4×, fog, skinning, instancing, frustum culling, 4-level LOD, bloom, SSAO, streaming, alpha, decals, GPU sprites, FXAA, color LUTs.
- **AA (12, feature-detected):** clustered lighting, TAA, SSR, PCSS, IBL probes, motion blur, DOF, volumetric fog, terrain splatting, wind vegetation, GPU occlusion, planar reflections.
- **AAA partial (curated 20):** RT shadows/AO, SSGI, virtual shadow maps, mesh shaders, virtual geometry, strand hair, FFT water, clouds, atmospheric sky, FSR-style upscale, GPU-driven draws, …
- **Out of scope:** path tracing, neural upscaling, full GI, Nanite-style geometry, VR.

Physics and UI tiers follow the same A/AA/AAA contract — see [[Architecture/Physics, Animation, Audio & Scene]] and [[Architecture/Studio UI Document System]].

## Performance budgets

Per-frame targets are set per tier and enforced by the profiler and `28-engine-diagnostics.md`; the engine treats a missed budget as a defect, not advice. Mobile is the constraint: 4 CSMs, 128 voices, 5,000 a11y nodes, ≤ 64-node-deep documents.

## Milestone status

The engine is being built in ENG-01…ENG-22 seed order with gates. `docs/eng-progress.md` is authoritative; notable open items:

- ENG-03 (Vulkan clear color acceptance) is still open — the clear seed exists but the acceptance criterion is not signed off.
- D3D12 flag branches build but are not a renderer.
- Determinism replay tests (`mute_g1_replay`, `mute_evaluator_reference`) pass and are the guard for the sim path.

## Related

- [[Architecture/Engine Core, RHI & Renderer]]
- [[Architecture/Physics, Animation, Audio & Scene]]
- [[Architecture/Mute Language & Compiler]]
- [[Architecture/Work Queue, Gates & Status]]
