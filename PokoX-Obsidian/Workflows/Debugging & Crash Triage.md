# Debugging & Crash Triage

## First questions

1. Which binary and build dir (`build-msvc` Debug, `build-msvc-asan`)? A “crash” in a golden/evidence test may be the Windows Python temp-dir issue (`pokox_cube_golden_encoder`, `pokox_desktop_evidence_tests`, `version_integration`, `golden_harness`).
2. Reproduce with the narrowest command: one ctest case, one module test, one Mute script.
3. Is it deterministic? Re-run twice; compare state hashes if the sim is involved.

## Engine crash

- Run the ASan build with the runtime on PATH: `PATH="/c/BuildTools/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64:$PATH" ctest --test-dir build-msvc-asan -R <test> --output-on-failure`.
- RHI problems: enable validation layers; check `vulkan_clear_faults.cpp` style fault tests to see how failures are forced.
- MSVC debug CRT aborts in `pokox_config_allocation_test` are harness artefacts, not product bugs.

## Mute faults

- Traps are typed (`0x01` budget … `0x10` arena); a trap name is the first clue.
- Replay logs: `mute_g1_replay` and `mute_evaluator_reference` compare byte output on x64; a mismatch means nondeterminism, not a test bug.
- Lint rejects float literals in sim physics and wall-clock reads before runtime.

## Android

```
adb devices                      # unauthorized => accept the RSA prompt on the phone
adb logcat -s poko:*             # engine logs
```

No device run is possible while `adb devices` reports `unauthorized`; report that instead of claiming a pass.

## UI document failures

- Errors are fail-closed with node/field/index context — read the code and the path, not the stack.
- Rejected hot-reload patches leave the previous revision intact; compare revisions and state hashes.
- Binary loader errors: truncation, out-of-range string index, trailing bytes are distinct codes.

## After the fix

- Add the regression test first (red), fix, then green; run the full suite and record counts.
- `graphify update .`, update `docs/eng-progress.md`.

## Related

- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Rules/Testing & Verification Rules]]
- [[Architecture/Studio UI Document System]]
