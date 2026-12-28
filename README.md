# Oak wood

Dark, handled oak and matching end grain, for Blender and Cycles.

![Oak and its end grain](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Oak wood.blend` | 8K, with 4K end grain, for close-ups |
| `Oak wood - 4K.blend` | 4K |
| `Oak wood - 1K.blend` | 1K, for backgrounds |

Each has the same two materials, **Oak** and **Oak end grain**. Keep the `maps` folder beside the files.

## How to use it

1. Link or append the materials. They're made to go with [wooden-board](https://github.com/StoryUniverseStudio/wooden-board).
2. On your own mesh, use a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre, with grain along U. The long grain repeats every 48 cm. That is finer than its published 80 cm, because it looks closer to real oak. The end grain repeats every 45 cm, chosen by eye.
3. Optional point attributes, from 0 to 1: `wear` for rubbed edges, `cavity` for cracks, and `grime`, `stain` and `rustrun` for the dirt made by [weathering](https://github.com/StoryUniverseStudio/weathering). Oak reacts strongly to iron, so its stains are dark.

The wood texture isn't labelled as oak by its maker. It's coloured to look like it here.

## Textures

The 8K wood and 4K end-grain images are unchanged apart from their file names. The smaller sizes were made from them. Colours are adjusted in the materials.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Boards | Wood 049 | [ambientCG](https://ambientcg.com/a/Wood049) | [CC0 Textures](https://cc0-textures.com/t/cc0t-wood-049) | [8K JPG](https://ambientcg.com/get?file=Wood049_8K-JPG.zip) |
| Board ends | Tree End 003 | [ambientCG](https://ambientcg.com/a/TreeEnd003) | [CC0 Textures](https://cc0-textures.com/t/cc0t-tree-end-003) | [4K JPG](https://ambientcg.com/get?file=TreeEnd003_4K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).
