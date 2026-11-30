# Debugging & Crash Triage

1. Reproduce with minimal test or `fuzz/` input (`systematic-debugging` skill).
2. Run under ASan (`tools/msvc/msvcasan.bat` + `address-sanitizer` skill) for memory/UB bugs.
3. For Vulkan/RHI issues: check `VulkanDiagnostics`, `vulkan_clear_faults.cpp`, and `RenderError` logs.
4. For Mute compiler issues: check `SemanticErrorCode` and `ssa_test.cpp`.
5. Fix root cause, re-run failing test, and verify exit `0`.

## Related
- [[Home]]
- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Architecture/Engine Core, RHI & Renderer]]
