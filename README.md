# Bloodstream

The first-party shader mod for [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1 (`Renderpearl` on Vulkan and Metal 3).

Bloodstream is a thin SDK v3 mod. The shader engine, 14 original Signature Shaders, 30 classic presets, custom Look loader, and `.zip` shaderpack compiler live inside Marrow. This mod owns the unpaused in-game `B` drawer, live hotkeys, HUD overlays, and `bloodstream.*` config sync via `marrow.Save`. See [`docs/design.md`](docs/design.md) for the full split.

## In-game controls

All hotkeys below (except `Esc`) are registered in Minecraft's **Options -> Controls -> Key Binds** under **Bloodstream** and can be rebound. Defaults:

- `B`: toggle the right-docked unpaused shader drawer (`Packs`, `Tune`, `FX`, `Photo`, `Perf`).
- `Esc`: clear search focus first, then close the drawer and revert any hover preview.
- `V`: toggle the live vanilla split-screen wipe (drag the divider directly while the drawer is open).
- `\`: hold for instant vanilla peek (or click `Peek [\]` in the drawer for sticky peek).
- `[` / `]`: cycle the previous or next Signature Shader with an animated transition and a brief top-center toast.

When the drawer and overlays are off, `on_hud_2d` emits zero UI draws, zero config writes, and zero heap allocations.

## Build and test

You need a Marrow checkout next to this one and `marrow` on your path.

```sh
marrow test . --sdk ../marrow
marrow fuse --compile . --sdk ../marrow --mc 26.4.1 -o bloodstream.clot
```

`tests/e2e/shaders_showcase_record.json` records a clip with `marrow record --scenario`. It needs three shader packs that are not included.

## License

MIT. See [`LICENSE`](LICENSE). Classic presets are named after community shader packs and contain none of their code or assets; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
