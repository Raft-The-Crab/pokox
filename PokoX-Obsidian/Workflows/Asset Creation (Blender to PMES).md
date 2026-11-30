# Asset Creation (Blender to PMES)

1. **Analyze reference first** (`universal-3d-pipeline` / `gamedev-concept-lab`): dimensions, sub-parts, PBR materials, lighting, VFX/SFX.
2. **Build in Blender** (`blender-orchestrator`, `universal-map-builder`, `universal-stud-voxel`, `cad-skill-main`, `gamedev-*`) in layered passes.
3. **Visual QA:** Run `capture_viewport` / `look` after every pass.
4. **VFX:** Use `effekseer-vfx` + `vfx-review`.
5. **Pack for PokoX:** Export `.glb` with applied transforms, then convert to `.pmes` via `tools/assetpack/glb_to_pmes.cpp`.

## Related
- [[Home]]
- [[Rules/Asset & Blender Rules]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Skills/PokoX Skills Index]]
