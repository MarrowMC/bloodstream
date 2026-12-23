# Design

Who does what, as of the move out of Marrow. File names without a link are in the Marrow repository.

## In Marrow

- `packages/engine/gpu/shader_*.blood` is the shader engine: presets, config codec, loader for `.zip` packs, passes, post-world rendering. `packages/core/glsl` compiles the GLSL.
- `packages/runtime` owns the one shader state that draws. It reads the `bloodstream.*` config keys, draws the full drawer on `B` (`shader_drawer.blood`) and tells mods about it with `bloodstream.host_drawer = "1"`.

## In this mod

- `marrow.blood` gives the pack a mod with the id `bloodstream`. The runtime looks for that id: with it mounted and enabled the engine is on and gets its render hooks.
- `lib.blood`, SDK v2 part (`on_init` to `on_config_reload`): keeps its own shader state from the same config keys and draws a small status plate. The plate stays hidden while the runtime owns the drawer. This state draws no shaders and changes nothing in the runtime's state.
- `lib.blood`, `marrow.Host` part (`sh_on_tick`, `on_hud`, `sh_on_hud_ui` and their helpers): the drawer from before the engine moved into Marrow. No hook in `marrow.blood` calls it, only the tests do. The runtime's drawer started as a copy of it.
- `pack_fs.blood`: forwarders to the engine's file functions. The mod uses one of them, `bs_autoscan_shaderpacks_dir`.

## What a player gets

| Pack | `B` | Presets |
|---|---|---|
| With this mod | Full drawer, drawn by the runtime | Render |
| Other mods, not this one | Nothing until a preset is set through the config or the agent | One set while playing does not render |
| Other mods, `bloodstream.enabled=1` in the config | Full drawer | Render |
| With this mod, `bloodstream.enabled=0` | The status plate | Do not render |

Checked live on Minecraft 26.1.2.
