# Client Shell & Android

From `docs/plan/14-client.md`, `08-publishing-and-versions.md` and the repo layout. The client is a **native shell** around the C++ engine, Mute VM and UI compositor — there is no web runtime and no Expo/React Native layer.

## Shell layers

| Layer | Windows | Android |
|---|---|---|
| Window + input | SDL3 behind `IPlatform` | SDL3 / native activity |
| Graphics | Vulkan (primary), OpenGL fallback | Vulkan → GLES 3.2 |
| Content | `.pkx` chunk store (R2/CDN) | same |
| Shell | `client/windows/` | `client/android/` |

The platform layer is replaceable; the RHI and everything above it are not. Only `engine/rhi` calls Diligent.

## Android target

- **Android 11 (API 30), arm64**, sideloaded APK (VER-14); installs on Android 11, minimal manifest permissions, **no Play Services dependency for play**.
- Permissions: network only for online play; storage access only for sideload/import flows. No location, no ad tracking.
- Lifecycle: pause/resume saves single-player; surface loss recreates swapchain, never the document tree; audio focus pauses the mixer; thermal stress drops adaptive tick 20 → 10 Hz.
- Back gesture follows the platform (predictive back where available); UI targets are ≥ 44 px; text respects the system font scale (100–200 %, LOC-08 clamps).
- Accessibility: TalkBack path needs the LOC-10 `AccessibilityNodeInfo` adapter — **not implemented**; Narrator/LOC-09 likewise open.
- Offline: cached single-player and previously downloaded chunks keep working; updates apply on next manifest.

## Device testing on this machine

`adb` lives at `C:/Android/platform-tools/adb.exe`.

```
adb devices                      # currently lists aykbwsgikzheyp7x as unauthorized
adb install -r <app>.apk         # once authorized
adb logcat -s poko:*             # engine logs
```

`unauthorized` means the RSA prompt on the phone has not been accepted: unlock the phone, tap **Allow USB debugging**, then rerun `adb devices`. Until then no instrumentation, TalkBack or APK smoke can run and should be reported as not run — never as passing.

## Build and release channels

- Windows: installer from GitHub Release, R2 mirror on failure, signature verified, last-known-good fallback and rollback report.
- Android: sideload APK built from the same engine commit; version identity is the **word**, not semver.
- Content updates: D1 manifest pointer + immutable CID chunks; bytecode delta optional; no OTA framework.
- Store compliance: virtual currency has no cash value; age gates enforced server-side (see [[Architecture/Legal, Privacy & Compliance]]).

## Related

- [[Architecture/Publishing & Word Versions]]
- [[Architecture/Studio, Client, Server & Backend]]
- [[Systems/Publishing, Targets & Android]]
