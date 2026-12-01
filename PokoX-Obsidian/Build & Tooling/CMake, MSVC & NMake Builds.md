# CMake, MSVC & NMake Builds

Canonical build on this machine is **CMake + Ninja + MSVC 19.44** (there is no Visual Studio generator, no MSBuild, no vcvarsall).

## Toolchain

- MSVC: `C:\BuildTools\VC\Tools\MSVC\14.44.35207` (cl 19.44), Windows SDK `10.0.26100.0`.
- CMake/CTest/Ninja: standalone WinGet installs under `%LOCALAPPDATA%\Microsoft\WinGet\Links\`.
- Python 3.13 (`%LOCALAPPDATA%\Programs\Python\Python313`), Git for Windows.
- Configure with `-G Ninja` and **always pass `-DCMAKE_CXX_STANDARD=20`** — MSVC defaults to C++14 and some fault targets lack `cxx_std_20`.

## Commands

`tools/msvc/msvcenv.bat` sets `PATH/INCLUDE/LIB` and configures+builds:

```
tools/msvc/msvcenv.bat                 # configure build-msvc + build -j 12
cmake --build build-msvc -j 12         # incremental
ctest --test-dir build-msvc -j12 --output-on-failure
```

Build dirs: `build-msvc` (Debug, Ninja), `build-msvc-asan` (`/fsanitize=address /fsanitize-address-use-after-scope`), `build-msvc-debug` (full debug profile via `msvc-debug.bat`), plus historical `build-win*`, `build-release`, `build-check` — do not treat those as current.

## Environment gotchas

- **Ninja on this box intermittently cannot spawn `cl.exe`** (`CreateProcess failed`). The reliable fallback is compiling the translation unit directly with `cl` after running `msvcenv.bat`, e.g. `cl /std:c++20 /EHsc /W4 /I studio/shared/ui_document/include src.cpp test.cpp`; the coders used this for LOC-11 with `/W4 /WX`.
- One-off MSVC quirks: `mute_program_unit` needs `/STACK:8MB` (set in CMakeLists); `pokox_config_allocation_test` aborts under MSVC debug CRT (harness artefact, not a product bug); ASan fault tests are allocation-count sensitive.
- ASan runs need the runtime DLL on PATH: `/c/BuildTools/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64`.
- Use `-j 12` max on this 16-thread/16 GB machine; 16 jobs exhaust RAM on Debug+ASan.
- D3D12 (`POKO_D3D12=ON`) is unsupported here; MinGW/MSYS2 cannot build it.

## Test suite state

`ctest --test-dir build-msvc -j12` → **195 tests, 4 failed** (2026-12-01 baseline):

- `pokox_cube_golden_encoder`
- `pokox_desktop_evidence_tests`
- `version_integration`
- `golden_harness`

All four fail from Python `TemporaryDirectory` cleanup against locked/read-only files on Windows, before and after any change. Name them; do not claim “all tests pass”.

## Studio UI targets

`poko_studio_ui_document` (static lib, sources under `studio/shared/ui_document/src/`) and one executable per module: `pokox_ui_document_test`, `pokox_ui_layout_test`, `pokox_ui_canvas_test`, `pokox_ui_editor_test`, `pokox_ui_binding_test`, `pokox_ui_events_test`, `pokox_ui_preview_test`, `pokox_ui_hot_reload_test`, `pokox_ui_binary_test`, `pokox_ui_theme_test`, `pokox_ui_strings_test`, `pokox_ui_extract_test`, `pokox_ui_l10n_test`, `pokox_ui_rtl_test`, `pokox_ui_a11y_test`, `pokox_ui_focus_test`.

## Related

- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Build & Tooling/vcpkg & Dependencies]]
- [[Rules/Testing & Verification Rules]]
