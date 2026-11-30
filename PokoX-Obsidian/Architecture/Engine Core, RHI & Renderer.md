# Engine Core, RHI & Renderer

- **Directories:** `engine/`, `vcpkg_installed/`, `build-*`
- **Key Graphify Hubs:**
  - Engine Core (`21 — Engine core`), `cvar.cpp`, `config_file_test.cpp`
  - Engine RHI (`22 — Engine RHI`), `IDeviceContext`, `BufferDesc`
  - Vulkan Backend: `VulkanTrianglePass::Impl`, `VulkanImGuiPass::Impl`, `VulkanDiagnostics`, `vulkan_clear_faults.cpp`, `triangle/EngineFactoryVk.h`
  - OpenGL Backend: `OpenGLClearRenderer::Impl`
  - Renderer & FrameGraph (`23 — Engine renderer`), `FrameGraph`, `OrbitCamera`, `RenderError`
  - Sanitizer & Toolchain: `address-sanitizer`, `modern-cpp`, `msvc-toolchain`

## Related
- [[Home]]
- [[Architecture/Physics, Animation, Audio & Scene]]
- [[Architecture/Asset Pipeline (GLB to PMES)]]
- [[Graphify/PokoX Knowledge Graph Summary]]
