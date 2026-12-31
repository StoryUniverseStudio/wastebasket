# Wastebasket: notes for AI agents

One adjustable plastic wastebasket for Blender, round, square or between. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Wastebasket.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Wastebasket.blend", link=False) as (src, dst):
    dst.objects = ["Wastebasket"]
wastebasket = dst.objects[0]
bpy.context.scene.collection.objects.link(wastebasket)

modifier = wastebasket.modifiers["Wastebasket"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Squareness"]).value = 1.0
wastebasket.update_tag()
```

## What to rely on

- **Origin:** under the middle, on the floor.
- **Material slots:** `Plastic`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It's empty,** and has no bag.

## Change it

The script is `wastebasket/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render the rim and the inside, at all three detail levels.
