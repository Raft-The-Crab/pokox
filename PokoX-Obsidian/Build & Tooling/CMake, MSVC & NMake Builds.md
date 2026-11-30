# CMake, MSVC & NMake Builds

- **Root build:** `CMakeLists.txt` (C++23, `C++23 Features (Usable Today)`).
- **Windows NMake build:** `cmake -S . -B .tmp-build/poko -G "NMake Makefiles"` (use NMake; Ninja blocks spawning children on this machine).
- **Helper scripts:** `cfg-any.bat`, `tools/msvc/msvcenv.bat`, `tools/msvc/msvcbuild.bat`, `tools/msvc/msvc-debug.bat`, `tools/msvc/msvcasan.bat`.
- **Existing build trees:** `build-msvc/`, `build-msvc-asan/`, `build-asan/`, `build-release/`, `build-win/`, `build-win-sdl/`.

## Related
- [[Home]]
- [[Rules/PokoX Working Agreements]]
- [[Build & Tooling/ASan, Fuzzing & Testing]]
- [[Build & Tooling/vcpkg & Dependencies]]
