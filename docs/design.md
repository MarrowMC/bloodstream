# Design

How Bloodstream splits responsibilities with Marrow on Minecraft 26.4.1 (SDK v3).

## In Marrow

- `packages/engine/gpu/shader_*.blood`: built-in grading presets, config codec, and shaderpack helpers.
- `packages/core/glsl`: GLSL compiler and pass-graph loader for external `.zip` shaderpacks.
- `packages/engine/rhi` and `host/src/mc264`: `Renderpearl` / `MRHI` v1 renderer (Vulkan on Windows/Linux, native Metal 3 on macOS).

## In this mod

- `marrow.blood`: declares `id: "bloodstream"`, `sdk: "^0.3.1"`, and `mc: ["26.4.1"]`.
- `lib.blood`: SDK v3 hooks (`on_init` through `on_config_reload`) managing shader config state and UI.
- `pack_fs.blood`: forwarders to shaderpack directory scanning helpers.
