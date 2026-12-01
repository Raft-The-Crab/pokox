# Asset Pipeline (GLB to PMES)

Studio imports developer source and converts it **once at publish** to runtime formats; the runtime never parses PNG, WAV or FBX. Same source + same settings must always produce the same CID. Spec: `docs/plan/15-assets.md`; code: `tools/assetpack/`, `engine/resource/`.

## Source → runtime

| Source | Runtime | Notes |
|---|---|---|
| PNG/JPEG/TGA | KTX2 + Basis Universal | transcodes to ASTC/ETC2/BC7 on device |
| WAV/FLAC/MP3 | Opus in Ogg | stream music, decode SFX |
| OBJ/FBX/glTF | PokoMesh | quantized positions/normals |
| TTF/OTF | PokoFont SDF atlas + metrics | scalable text |
| glTF animations | PokoAnim | quantized delta tracks |
| JSON/CBOR | CBOR | config |

Basis Universal is the compatibility keystone: one texture bytes work on Vulkan, GL/ES and any future D3D12 build.

## Import settings (`.meta`)

Texture max size 512/1K/2K/4K (default 2K, mobile 1K), mipmaps on, streaming above 1K, audio 64/96/128 kbps (default 96), mesh quantization 8/12/16 bit (default 12), compression none/delta. Re-import unchanged source with identical settings → identical CID.

## Formats

- **Texture:** KTX2 + Basis, mips at import, base mip first for streaming, sRGB for albedo / linear for normal+roughness, UI sprites atlased. Memory 512 MB PC, 256 MB Android, LRU eviction.
- **Audio:** Opus/Ogg; > 10 s streams from 256 KB chunks, shorter decoded; 3D positioning from Mute `audio.*`; buses master/music/sfx/voice; 128 MB PC, 64 MB Android decoded.
- **Mesh (PokoMesh):** 12-bit quantized positions, octahedral normals, 16-bit UVs/colors, delta indices, skeleton+skin in a separate section, ≤ 4 LODs. **Collision uses separate simplified colliders** — the render mesh is never used for deterministic physics.
- **Fonts:** SDF atlas; glyph subsetting covers only UI strings and Mute literals; CJK ships only needed glyphs; missing glyph → game font → platform font → system font → visible tofu + warning (LOC-05 models this chain).
- **Animation (PokoAnim):** quantized delta keyframes, fixed-point tick times, event markers.

## Packing and delivery

```
pkx/
  manifest.cbor
  chunks/<cid>.chunk
  debug/            # not shipped
```

Chunk table: `cid, type, size, sceneTags, priority`. `sceneTags` fetch only the current scene; `priority` orders download. Global dedupe by CID in R2 (shared UI kit/font stored once). Cloudflare fronts R2; CID chunks are `Cache-Control: immutable, max-age=31536000`; game updates change only changed chunks; range requests for audio.

## Budgets

| Item | Target | Hard cap |
|---|---|---|
| Client app | 100–300 MB | — |
| `.pkx` per game | 5–50 MB | 500 MB |
| Chunk | 1–8 MB | 50 MB |
| First launch download | ≤ 50 MB | — |
| Texture memory | 512 MB PC / 256 MB phone | — |
| Audio memory | 128 MB PC / 64 MB phone | — |

Limits: 10,000 assets/game, 50 MB source file, 4,096 px texture, 4 LODs, 2,000 chunks, 65,536 glyphs, seven audited import formats.

## Current code

- `tools/assetpack/` — packer (PokoMesh/KTX2/Opus pipeline), CBOR manifests.
- `engine/resource/` — loading, CID chunk store, streaming.
- glTF importer `tools/assetpack/gltf_importer.cpp` uses `poko/foundation/json` (aliased `poko::json`), not a private JSON parser.
- AST rows (AST-01 texture import, AST-02 …, AST-05 fonts) are the queue items that close the G6/G7 gate; **AST-05 is not started**, which is why LOC-05 is model-only.

## Related

- [[Architecture/Studio UI Document System]]
- [[Architecture/Publishing & Word Versions]]
- [[Workflows/Asset Creation (Blender to PMES)]]
- [[Architecture/Engine Core, RHI & Renderer]]
