# Testing & Verification Rules

## Before you change code

Run the baseline once: `ctest --test-dir build-msvc -j12 --output-on-failure`. Record the exact pass/fail count. On this machine the baseline is **195 tests, 4 failed**. A test failing at baseline is not yours to fix in unrelated work — name it in the summary.

## While changing

- Write the contract in the header comment first; the test asserts the contract, not the implementation.
- One error class per failure mode; errors carry location (node id, field/index, line).
- Fail closed: a rejected operation leaves state byte-identical.
- New module → header, source, test, and a CMake target (`pokox_<module>_test`), linked against `poko_studio_ui_document` for UI work.

## After changing

1. Build: `cmake --build build-msvc -j 12` (or direct `cl /std:c++20 /EHsc /W4 ...` when Ninja cannot spawn).
2. Run the covering tests, then the full suite; report the real exit status and counts.
3. `graphify update .` so the graph matches the code.
4. Update `docs/eng-progress.md` with a dated entry: what landed, command, result.
5. Sweep for stale comments/docstrings that describe the old behaviour.

## What counts as proof

- “Passing” only from a run in this task; name the command.
- UI work: render at phone and desktop widths and say what you checked; if no browser/renderer is available, say “not visually verified”.
- Device work: TalkBack/Narrator/APK claims need a real device run; an `unauthorized` adb device means “not run”.
- Never report a suite as green while any test fails; list the failures.

## Related

- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Build & Tooling/CMake, MSVC & NMake Builds]]
- [[Rules/PokoX Working Agreements]]
