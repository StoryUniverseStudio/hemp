# Hemp

Tan hemp fibre for Blender and Cycles. Use it for rope, cord, string and nets.

This repository has materials only, with no models.

![Hemp rope close up](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Hemp.blend` | None. Everything is made in the material |

## How to use it

1. Link or append **Hemp** from `Hemp.blend`.
2. Give your model a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre, with U running along the fibres.

[Rope](https://github.com/StoryUniverseStudio/rope) is an adjustable rope that already has everything set up.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them. Without them, it looks clean.

| Attribute | Shows |
|---|---|
| `cavity` | Dark gaps between yarns |
| `grime` | Dirt |
| `wear` | Paler, rubbed fibres |
| `damp` | Dark, wet rope |
| `soot` | Smoke black |

It's only the surface. The twist of a rope has to be modelled.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. The material uses no images, so it stays sharp however close you get.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
