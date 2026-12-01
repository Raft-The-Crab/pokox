# ASan, Fuzzing & Testing

## Test taxonomy

- **Unit/contract tests** — one executable per module (`*_test`), plain `main` + `CHECK` in the UI modules, Catch2 elsewhere; registered with CTest.
- **Golden/replay** — deterministic hashes (`mute_g1_replay`, `mute_evaluator_reference`, cube encoder) that fail on any byte change.
- **Fault injection** — `*_faults` targets (Vulkan, mesh pass) that force RHI/device errors.
- **Evidence tests** — Windows desktop evidence, version integration.

Current suite: **195 cases**, 191 pass. The four known failures are the Windows Python temp-dir ones (`pokox_cube_golden_encoder`, `pokox_desktop_evidence_tests`, `version_integration`, `golden_harness`); they fail before and after any change.

## Commands

```
ctest --test-dir build-msvc -j12 --output-on-failure
ctest --test-dir build-msvc -j12 -R pokox_ui_focus --output-on-failure   # one module
```

ASan build (`build-msvc-asan`, `/fsanitize=address /fsanitize-address-use-after-scope`):

```
PATH="/c/BuildTools/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64:$PATH"
ctest --test-dir build-msvc-asan -j12 --output-on-failure
```

ASan quirks:
- Fault-injection tests count allocations; ASan changes the count, so they are excluded/tuned there.
- `pokox_config_allocation_test` aborts under the MSVC debug CRT (operator-new injection vs CRT heap) — harness issue, not a product defect.
- ASan needs its runtime DLL on PATH (above) or every test fails to start.

## Fuzzing

Targets in `fuzz/`: `fuzz_bytecode`, `fuzz_cbor`, `fuzz_lexer`, `fuzz_pokomesh`. They are libFuzzer harnesses; `/fsanitize=fuzzer` requires clang-cl, which is **not installed** on this machine, so the fuzzers cannot be built or run here. Build/run them on a clang host:

```
clang-cl /fsanitize=fuzzer,address fuzz_lexer.cpp ... -o fuzz_lexer
./fuzz_lexer -max_total_time=300 -artifact_prefix=crash-
```

Do not report a fuzz pass from this machine; say “not run (clang-cl unavailable)”.

## Related

- [[Build & Tooling/CMake, MSVC & NMake Builds]]
- [[Rules/Testing & Verification Rules]]
- [[Workflows/Debugging & Crash Triage]]
