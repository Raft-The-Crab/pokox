# Physics, Animation, Audio & Scene

Engine subsystems above the RHI, all data-first. Specs: `24-engine-physics.md`, `25-engine-audio.md`, `26-engine-animation.md`, `27-engine-scene.md`.

## Physics — two solvers, one contract

| Solver         | Precision          | Runs                                   | Writes               |
| -------------- | ------------------ | -------------------------------------- | -------------------- |
| Sim physics    | Q16.16 fixed-point | Client **and** authority inside `.pkB` | Validated state only |
| Visual physics | f32                | Client only                            | Cosmetic state only  |
|                |                    |                                        |                      |

- Q16.16: 32-bit signed int, 16 fractional bits; multiply via 64-bit intermediate with round-toward-zero; division checks zero; sqrt by integer Newton with fixed iterations; trig by fixed lookup table + linear interpolation. **No libm in the sim path.** Every fixed op has exact expected outputs shared across x64/arm64.
- Mute `physics.raycast` / `physics.body` route by the field policy — `Validated`/`ServerOwned` → sim solver, `Trusted` → visual solver. Developers cannot pick the wrong solver by accident.
- Shapes: sphere, AABB, OBB, capsule, convex hull ≤ 64 verts; triangle meshes static-only via an import-time BVH. Visual adds soft bodies/cloth.
- Broadphase: sweep-and-prune on X, incremental sort, deterministic command buffer, pairs sorted by body index. Parallel broadphase is allowed only if results are gathered in index order before the solver.
- Solver: sequential impulse with warm starting (AA), fixed timestep, contact ordering part of the determinism contract.
- Existing code: `SequentialImpulseSolver`, character controller (`pokox_character_controller_test` passes, ~273 s).

## Audio — pull-based mixer graph

- Graph: `voice → group bus (music/sfx/voice/ui) → master → output`, evaluated once per frame on the audio thread; bus settings per user.
- Voices: asset handle, gain, pitch, spatial mode, loop, start offset, fade; pooled. **Max 256 voices on Windows, 128 on Android**; exceeding the cap steals the quietest non-critical voice.
- Codec: **Opus in Ogg only**. > 10 s streams from 256 KB chunks with a two-block buffer; shorter assets decode fully at load. No MP3/WAV in the runtime.
- Spatial: position/velocity, min/max distance, rolloff, cone; equal-power stereo panning at A tier, HRTF at AA. Occlusion via authored portal volumes, not physics raycasts, so audio cannot touch sim state.
- Effects: gain/pan/low-pass/reverb send at A; EQ/compressor/per-voice high-pass at AA; convolution at AAA. Fixed typed nodes only — no arbitrary DSP.

## Animation

- Skeleton: joint hierarchy, bind pose local transforms, stable interned joint IDs, ≤ 4 normalized skin influences, stored in PokoMesh and shared.
- Clips (`PokoAnim`): quantized delta keyframes — position 16-bit, rotation octahedral, scale 12-bit; **times are fixed-point tick indices**, not seconds, so validated playback is deterministic. Named event markers reach Mute via `@on(AnimEvent)`.
- State machine: data (states, transitions, typed parameters bool/fixed/int), compiled to a flat table; no script inside the machine. Evaluated per sim tick when validated, per frame when cosmetic (declared in `.meta`).
- Blend trees: AA, data-only, same flat-table compile.
- Skinning: GPU skinning with a bone-matrix texture, buffer per skeleton instance per frame; software skinning only for debug and for the authority when animation feeds validated state (reduced skeleton, fixed-point joints).

## Scene

- Named entity graph with transforms, components and asset references; serialized to CBOR inside `.pkx`; runtime loads into the ECS, never interprets source at runtime.
- Transform hierarchy: parent-before-child, sorted by entity index (determinism requirement); cycles rejected at load; detach reparents to root and bumps the change generation.
- Prefabs: template entity + overrides, separate CBOR asset, `prefabCid`; updating a prefab does not silently rebase instances — the developer publishes and chooses rebases.
- Serialization: schema **word** (`WobblyMango`) is the version identity; unknown fields warn, missing required fields fail, older words need a registered migration, plus streaming for large scenes.
- Existing code: `SceneStartupSession`, scene graph and entity lifecycle; `OrbitCamera` for preview.

## Related

- [[Architecture/Engine Overview & Module Graph]]
- [[Architecture/Engine Core, RHI & Renderer]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Architecture/Mute Language & Compiler]]
