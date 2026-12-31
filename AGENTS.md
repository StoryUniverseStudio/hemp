# Hemp: notes for AI agents

Tan hemp fibre for Blender and Cycles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Hemp.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Hemp']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Hemp**. The names are the same in every file.
- **UVs:** it reads a UV map called `UVMap`, where 1 unit is 1 metre, with U along the fibres.
- **Object scale** should be 1.
- **Optional point attributes, 0 to 1:** `cavity`, `grime`, `wear`, `damp` and `soot`.

## Change it

- There's no build script. Edit the material in Blender.
- Test on [Cloth sheet](https://github.com/StoryUniverseStudio/cloth-sheet) or [Rope](https://github.com/StoryUniverseStudio/rope), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.
