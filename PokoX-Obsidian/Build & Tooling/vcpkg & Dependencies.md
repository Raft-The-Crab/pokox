# vcpkg & Dependencies

## Manifest (`vcpkg.json`)

- `name: pokox`, `version-string: 0.0.0` (“build foundation, not a release version”).
- `builtin-baseline: 4b089e9116ef2715919c32dd6ca3ab98bc341eb8` — the pin that makes dependency versions reproducible.
- Dependencies: **sdl3** (feature `vulkan`), **imgui**, **spdlog**, **catch2**.
- Installed trees: `vcpkg_installed/x64-mingw-dynamic/` (MinGW era) and `vcpkg_installed/vcpkg/` (metadata). `build-msvc` is the current tree; do not resurrect MinGW paths.

## DiligentCore is NOT from vcpkg

vcpkg has no DiligentCore port, so CMake fetches it with `FetchContent` pinned to **v2.5.6** (`GIT_TAG b036337d68be2353c9950a85929acf796b9a6d50`, submodules recursive) around `CMakeLists.txt:1088`. Two project patches are applied at configure time:

- WGL backend cap raised from 4.4 to the project's 4.6 target (with a hard `FATAL_ERROR` if the pinned block changes).
- sRGB WGL pixel-format selection.
- glslang `SpvBuilder.h` gets a missing `<cstdint>` include.

`POKO_WITH_VULKAN_DEMO` (default OFF) gates the experimental Diligent/Vulkan clear seed.

## Rules of thumb

- Adding a dependency means editing `vcpkg.json` and updating the baseline deliberately, not casually bumping versions.
- Never vendor a second copy of a library already in vcpkg; check `engine/rhi` first.
- Network is allowlisted to GitHub/npm/PyPI/Hugging Face/Exa/model APIs; FetchContent needs GitHub and is cached under the build dir once fetched.

## Related

- [[Build & Tooling/CMake, MSVC & NMake Builds]]
- [[Architecture/Engine Core, RHI & Renderer]]
