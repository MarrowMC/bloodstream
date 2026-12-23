# Bloodstream

The first-party shader mod for [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 1.7.10, 1.21.1 and 26.1.2.

It is a thin mod. The shader engine is part of Marrow: the 30 built-in presets, the compiler for OptiFine and Iris `.zip` packs, everything that draws, and the drawer that opens with `B`. Putting this mod into a pack switches that engine on. The mod's own code keeps the shader settings in step and shows a small status plate when Marrow's drawer is off. [`docs/design.md`](docs/design.md) says who does what.

The mod was developed inside Marrow. Its full history from there, 78 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/bloodstream/tree/marrow-history). The tests of the shader engine stayed in Marrow, next to the engine.

## Build and test

You need a Marrow checkout next to this one and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.1.2 -o bloodstream.clot
```

`tests/e2e/shaders_showcase_record.json` records a clip with `marrow record --scenario`. It needs three shader packs that are not included.

## License

MIT. See [`LICENSE`](LICENSE). The presets are named after community shader packs but contain none of their code or assets, see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
