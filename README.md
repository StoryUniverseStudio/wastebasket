# Wastebasket

One adjustable plastic wastebasket for Blender, round, square or between.

![A black square bin and a round grey one](images/preview.jpg)

- **Any shape:** from round to nearly square
- **Hollow,** with a rolled rim
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Wastebasket.blend`, or append the **Wastebasket** object to your scene. Select it and change the settings in its **Wastebasket** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Plastic** goes with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It stands on the floor, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Height | The height |
| Width | Across the top |
| Taper | The size of the bottom, compared with the top |
| Squareness | 0 is round |
| Depth | Front to back |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Plastic | The material |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Bin | 285 mm × 201 mm × 310 mm | With rounded corners |
| Round bin | 285 mm × 285 mm × 310 mm | Round |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

The sizes are estimates, from general knowledge of small office bins. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
