# Session Handoff

Live state for the next session. Update this note at the end of a working session.

## 2026-12-01 (latest)

**Landed and tested (this session):**

- LOC-08 `ui_input_settings` — 256 remappable actions, reduced motion, color-blind palettes with WCAG contrast, font scale 100–200 %, JSON persistence.
- LOC-11 `ui_cues` — focus/success/error/warning cues, per-cue 50 ms interval, mute, gain clamp, uint64-safe clock.
- LOC-05 `ui_font_fallback` — game → platform → system chain, depth 3, tofu + `missing glyph U+XXXX`, subset planning.
- Vault overhaul: Home MOC, 15 architecture notes, build/testing/workflow/rules notes (this file included).

**Verified:**

- Baseline `ctest --test-dir build-msvc -j12`: **195 tests, 4 failed** — the pre-existing Windows Python temp-dir failures (`pokox_cube_golden_encoder`, `pokox_desktop_evidence_tests`, `version_integration`, `golden_harness`).
- LOC-05/08/11 new module tests: result recorded in `docs/eng-progress.md` after the build (see that file for the authoritative line).

**Environment:**

- Windows 10/11, MSVC 19.44 (`C:\BuildTools`), CMake + Ninja, Python 3.13.
- `build-msvc` is the current tree; Ninja intermittently cannot spawn `cl` — direct `cl /std:c++20 /EHsc /W4` is the fallback.
- Android: `adb` at `C:/Android/platform-tools/adb.exe`; device `aykbwsgikzheyp7x` shows **unauthorized** — accept the USB debugging prompt before any device test.

**Open items / known limits:**

- `ui_binary` loader is now depth-capped (32), rejects empty/duplicate ids and caps decoded string bytes at 8× the blob; `ui_layout` caps depth 32 / 5,000 nodes; `ui_theme` caps alias expansion at 1 MiB. The remaining LOC follow-ups are the l10n findings below.
- LOC-09 (Windows UIA) and LOC-10 (Android `AccessibilityNodeInfo`) adapters are not implemented; Narrator/TalkBack smokes not run.
- LOC-05 waits on AST-05 (font asset pipeline) for real shipping assets.
- AST-02/AST-05 block the G6/G7 authoring gate.
- Four ctest failures above are pre-existing; do not “fix” them in unrelated work.

**Next unblocked queue rows:**

1. Binary loader depth cap (small, closes a security gap).
2. LOC-09/LOC-10 adapters (need platform smoke; LOC-10 also needs SHL-17).
3. AST rows for the asset pipeline (AST-02 textures, AST-05 fonts).
4. Then the wave-3/4 closing rows.

## Related

- [[Architecture/Work Queue, Gates & Status]]
- [[Workflows/Feature & Engine Development]]
