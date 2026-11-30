# ASan, Fuzzing & Testing

- **AddressSanitizer (ASan):** Use `address-sanitizer` skill and `tools/msvc/msvcasan.bat` / `build-msvc-asan/` to catch memory corruption, UAF, and buffer overflows.
- **Fuzzing:** `fuzz/` directory for parser, Mute compiler, and wire-protocol fuzz targets.
- **Test Suites:** `tools/testutils/`, `tools/targets/run_dual_target_tests.py`, `ssa_test.cpp`, `config_file_test.cpp`, `GoldenHarnessTests`, `EvidenceTests`.
- **Gate:** Every task must run its acceptance test and observe exit `0` before marking complete.

## Related
- [[Home]]
- [[Build & Tooling/CMake, MSVC & NMake Builds]]
- [[Workflows/Debugging & Crash Triage]]
- [[Architecture/Mute Language & Compiler]]
