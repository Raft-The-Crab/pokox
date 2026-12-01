# Engine Core, RHI & Renderer

Three layers: `engine/foundation` (no deps), `engine/rhi` (only module that calls DiligentCore), `engine/render` (frame graph). Specs: `21-engine-core.md`, `22-engine-rhi.md`, `23-engine-renderer.md`.

## Foundation (`engine/foundation`)

- **CVars:** typed console variables with name, default, range and flags; registered centrally; read through `cvar` handles, never strings in hot paths.
- **Config files:** `config_file` parses `key = value` with comments and typed conversion; corrupt values are rejected with line numbers.
- **JSON:** `poko/foundation/json.hpp` — the shared read-side JSON used by the glTF importer and `.ui.json`. Fail-closed rules: no raw control bytes, no lone surrogates, no non-finite numbers, no trailing bytes, nesting ≤ 64. The glTF importer aliases `poko::json` rather than keeping its own parser.
- **Time, logging, math, hashing:** deterministic helpers; `Time` exposes frame/sim tick separately so fixed-step code never reads wall clock.

Key tests: `pokox_config_file_test`? (see `config_file_test.cpp`), `pokox_json_test`, `mute_math_unit`.

## RHI (`engine/rhi`)

Contract: the RHI is the **only** module that calls DiligentCore; everything above uses engine wrappers and `Result`.

| Engine type | Wraps |
|---|---|
| `Device` | Diligent engine, queues, caps |
| `Buffer` | vertex/index/uniform/storage/staging |
| `Texture` | 1D/2D/3D, arrays, cubemaps, mips |
| `Sampler` | filtering, address, comparison |
| `Shader` | SPIR-V module + reflection |
| `Pipeline` | vertex layout, blend, depth, raster, stages |
| `RenderPass` / `Framebuffer` | attachments + load/store |
| `CommandList` | draw, dispatch, copy, barrier |
| `DescriptorSet` | resource bindings (bindless where supported) |
| `Fence` | CPU–GPU sync |

Rules:
- Resource creation returns `Result`; creating on the wrong thread is a debug assertion; every resource carries a debug name that shows in the profiler.
- One graphics queue, optional compute queue, one transfer queue; present on graphics. OpenGL fallback has one queue and no overlap.
- Capabilities queried at init (max texture size, anisotropy, bindless, RT, timestamps, subgroups); AA/AAA features enable only when present, otherwise fall back to the A path.

Backends: Vulkan (working), OpenGL (fallback), D3D12 opt-in only (`POKO_D3D12=ON`, off by default). Android: Vulkan → GLES 3.2.

## Renderer (`engine/render`)

Frame flow: **shadow/depth → occlusion → geometry → lighting → reflections → post → UI**. The renderer never issues RHI calls directly; it builds a frame graph whose nodes declare inputs/outputs and the graph decides ordering and barriers.

Materials are data: a template (`pbr/opaque`, unlit, cutout, transparent, emissive, UI, particle, sky at A tier) plus typed properties packed into a uniform buffer with a fixed layout. A material whose properties do not match its template is rejected at compile time. No shader code from developers at A tier; the material graph is AA.

Existing pieces: `FrameGraph`, `OrbitCamera`, `RenderError`, `VulkanTrianglePass`, `VulkanImGuiPass`, `VulkanDiagnostics`, `OpenGLClearRenderer`, `vulkan_clear_faults.cpp`, `triangle/EngineFactoryVk.h`.

## Status and gotchas

- **ENG-03 acceptance is open:** the Vulkan clear seed builds and clears, but the “clear color appears” acceptance is not signed off; see `docs/eng-progress.md`.
- D3D12 branches are compile-time only; do not describe them as a working renderer.
- MSVC build is authoritative on this machine; MinGW/MSYS2 cannot build D3D12 and has a fragile Ninja (see [[Build & Tooling/CMake, MSVC & NMake Builds]]).
- Renderer passes are covered by fault tests (`pokox_vulkan_faults_linux`, `pokox_mesh_pass_faults`) and the golden encoder is a known-failing Windows temp-dir test, not a renderer defect.

## Related

- [[Architecture/Engine Overview & Module Graph]]
- [[Architecture/Physics, Animation, Audio & Scene]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Graphify/PokoX Knowledge Graph Summary]]
