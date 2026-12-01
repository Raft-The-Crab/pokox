# Publishing & Word Versions

From `docs/plan/08-publishing-and-versions.md`. Versions are **words**, never hashes, numbers or semver.

## Three keys

| Key | Signs |
|---|---|
| Developer key (Ed25519) | releases and BYO registrations |
| Registry key (Ed25519) | reviewed releases |
| Chunk CIDs | identify bytes |

**The client trusts only the registry signature.** Developer key rotation lives in Postgres with a 24 h overlap.

## Release

Manifest fields: `word, position, wordKey, pkxCid, pkbHash, sourceCid, previousWord, developerSig, registrySig, status`. `.pkx` and `.pkB` live in R2 under `r2://poko-games/<cid>`; chunks dedupe by CID; every release is immutable; the D1 manifest is the authoritative version pointer.

`POST /publish` with a zip: word validation → reservation lookup → uniqueness → HMAC derivation → developer signature → `pkb` hash match → previous word equals live word → migration exists if the schema word changed → atomic position assignment → manifest publish + pointer move in one D1 transaction → cache invalidation.

## Word rules

- 3–24 chars, Unicode letters, digits and `! ? - _`; unique per game; globally reserved: `publish` (first release only).
- Examples: `publish`, `SecretV1?`, `Update!`, `WobblyMango`. **No parsing of words for meaning** — `SecretV1?` contains V1 only as letters.
- Ordering comes from an append-only registry position. Latest = highest position in Published status. Rollback moves the live pointer without deletion.
- Patch/minor/major are abolished; schema changes are declared in the manifest. A hotfix uses a `revision` byte, max 3 per word (FIX F7).

## WordKey

`WordKey = HMAC-SHA256(gameSalt, canonical)[0..16]` — a public 128-bit identifier over the glyph table (`0x01 || token(S1) || 0x1F || token(S2) …`). Used for the D1 index, `.pkB` header, lockfile pin, slot filter and chunk binding — **never for encryption or access control**. The glyph table is public, signed CBOR on Cloudflare Pages and bundled in clients; changing glyphs needs a new table version.

## Delivery and updates

First install: manifest → only the current scene's chunks. Update: new manifest, diff chunk CIDs, optional bytecode binary diff old→new WordKey. Cloudflare caches immutable chunks; previously downloaded chunks stay for offline single-player. Installer: direct GitHub Release URL, R2 mirror on failure, verify signature, fall back to last known-good binary, report, roll back.

## Android

APK sideload flow (VER-14): builds install on Android 11, manifest permissions minimal, no Play Services dependency for play. Client target: Android 11 (API 30), arm64.

## Related

- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Architecture/Platform Services & Deployment Topology]]
- [[Systems/Publishing, Targets & Android]]
