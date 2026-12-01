# Publishing, Targets & Android

Index note — details in [[Architecture/Publishing & Word Versions]], [[Architecture/Asset Pipeline (GLB to PMES)]] and [[Architecture/Client Shell & Android]].

- **Targets:** Windows (primary dev/play), Android 11 arm64 (APK sideload), Linux test host; Studio on Windows + Android tablet.
- **Version identity:** a **word** (`publish`, `SecretV1?`, `WobblyMango`), never semver; ordering from an append-only registry position; revision byte max 3.
- **Keys:** developer Ed25519 signs releases; registry Ed25519 signs reviewed releases; client trusts only the registry signature.
- **Delivery:** `.pkx` chunks in R2 by CID, D1 manifest pointer, immutable cache; first install fetches only the current scene.
- **WordKey:** HMAC-SHA256 over the glyph table, truncated to 128 bits — index/identifier only, never encryption.
- **Android:** minimal manifest, no Play Services dependency for play; VER-14 APK sideload installs on Android 11.
- **Device check:** `adb devices` must show `device`, not `unauthorized` (current phone is unauthorized).

## Related

- [[Architecture/Publishing & Word Versions]]
- [[Architecture/Client Shell & Android]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Workflows/Asset Creation (Blender to PMES)]]
