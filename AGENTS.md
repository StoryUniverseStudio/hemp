# Hemp: notes for AI agents

Tan hemp fibre for Blender and Cycles. There are no models here. `README.md` explains it to people. This file covers what you need to use or change it.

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

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
