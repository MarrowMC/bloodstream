# Design

How Bloodstream v2 splits responsibilities with Marrow on Minecraft 26.4.1 (SDK v3).

## In Marrow

- `packages/engine/gpu/shader_*.blood`: built-in catalog (`0` Off, `1..30` classic presets, `31..44` Signature Shaders), style presets, custom Look loader, and shaderpack helpers.
- `packages/core/glsl`: GLSL compiler and pass-graph loader for external `.zip` shaderpacks.
- `packages/runtime` and `host/src/mc264/java/com/marrow/mc264/bloodstream`: `bloodstream.*` config sync, `BSV2` state packet, and the `Renderpearl` / `MRHI` renderer (Vulkan on Windows/Linux, native Metal 3 on macOS).

## In this mod

- `marrow.blood`: declares `id: "bloodstream"`, `version: "0.0.2"`, `sdk: "^0.3.1"`, `mc: ["26.4.1"]`, `caps: [.Render, .WorldRead, .Input, .Hud, .Save]`, and the eight wired client/lifecycle hooks.
- `state.blood`: self-contained `BloodstreamModState`, catalog metadata, parsers (`looks_list`, `zips_list`, 17-field `gpu_stats`), deterministic formatters, and `marrow.Save` config sync.
- `widgets.blood`: integer-snapped, zero-radius neutral deepslate pixel-art primitives built directly on `marrow.Ui` (notched beveled panels, recessed wells, fused stone tabs, beveled buttons, `[ON]`/`[OFF]` toggles, notched sliders, pixel scrollbars, and Jade-style HUD plates).
- `drawer.blood`: right-docked `228 px` unpaused `B` drawer (`Packs`, `Tune`, `FX`, `Photo`, `Perf`), 120 ms hover-dwell live preview, split-screen labels and draggable divider, corner profiler HUD, and quick-cycle toast.
- `lib.blood`: stateful handlers and 0-argument SDK v3 entrypoints (`on_init`, `on_shutdown`, `on_resize`, `on_frame_begin`, `on_world_post`, `on_hud_2d`, `on_client_tick`, `on_config_reload`) anchored with `marrow.state_claim`.
- `pack_fs.blood`: thin filesystem forwarders to `gpu` shaderpack and Look scanning helpers (no OpenGL or `gl_api` dependency).

## Semantic UI IDs

Every interactive widget emits a stable ID for `GET /tree` and `POST /act`:

- Shell: `bloodstream.drawer`, `bs.close`, `bs.header.fps`, `bs.header.active`, `bs.profile.0..4`
- Tabs: `bs.tab.packs`, `bs.tab.tune`, `bs.tab.fx`, `bs.tab.photo`, `bs.tab.perf`
- Packs: `bs.search`, `bs.search.clear`, `bs.filter.{all,sig,classic,looks,zip}`, `bs.pack.<id>`, `bs.look.<slug>`, `bs.zip.<slug>`, `bs.split.toggle`, `bs.peek.toggle`, `bs.packs.swap`
- Tune: `bs.knob.<name>`, `bs.knob.<name>.reset`, `bs.tune.reset_all`
- FX: `bs.fx.profile.0..4`, `bs.fx.profile.summary`, `bs.fx.<name>`, `bs.trans.0..5`, `bs.trans.ms`, `bs.trans.ms.reset`
- Photo: `bs.photo.split`, `bs.split.pos`, `bs.photo.peek`, `bs.fx.dof`, `bs.knob.dof_focus`, `bs.knob.dof_aperture`, `bs.time.{live,dawn,noon,dusk,night,slider}`, `bs.weather.{live,clear,rain,storm,slider}`
- Perf: `bs.perf.{fps,frame_ms,gpu_total,swap,emitters,shadow}`, `bs.fx.profiler_hud`
- Overlays: `bs.split.divider`, `bs.split.label.{left,right}`, `bloodstream.profiler`, `bs.profiler.summary`, `bs.toast`
