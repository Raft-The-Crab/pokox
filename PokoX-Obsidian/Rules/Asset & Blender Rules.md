# Asset & Blender Rules (Universal / PokoX)

PokoX uses universal **GLB / FBX** meshes converted to **`.pmes`** via `tools/assetpack/glb_to_pmes.cpp` — not Roblox-specific exports.

## Tooling
- **Blender:** Use `blender-orchestrator` (`mcp_server`) for spatial layout, Poly Haven PBR/HDRI, collision checks, and `capture_viewport` QA.
- **Map & Voxel Packs:** `Map Pack/map-builder` and `Voxel Pack/stud` are generalized for universal GLB/FBX output.
- **VFX:** `effekseer-vfx-skill-main` for particle/VFX authoring.
- **UI:** `ui-design` skill.

## Quality & Export Rules
- Apply all transforms (`Scale = 1, 1, 1`) and verify normals before exporting `.glb`.
- Visually inspect every layer with `capture_viewport` / `look`.
- Keep triangle counts and texture sizes within mobile/desktop budgets.
- Convert `.glb` assets to `.pmes` using `tools/assetpack/glb_to_pmes.cpp` for PokoX runtime loading.

## Related
- [[Home]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Architecture/Engine Core, RHI & Renderer]]
