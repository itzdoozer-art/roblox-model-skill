# roblox-model

A [Claude skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) that turns a reference picture of a creature into a 3D model in Blender, with an optional FBX export for Roblox.

You give Claude one picture and one sentence. The skill tells Claude how to read the picture, build the creature, compare its renders with the picture, and fix the differences.

## What it does

1. **Reads the image**: style, pose, proportions, parts, colors, glow, surface detail and outline.
2. **Blocks out the silhouette** from the same camera angle as the picture, and checks proportions before adding detail.
3. **Adds detail** in one of two styles, chosen from the picture:
   - **Rounded**: faceted low-poly shapes with flat shading.
   - **Voxel**: bevelled boxes with pixel textures.
4. **Sets materials**: one per color zone, matched to the picture.
5. **Renders, compares and fixes**, at least twice.

The picture is the source of truth. Features that are not in it are not added.

## What you need

- Claude with skills turned on (the Claude app or Claude Code).
- [Blender](https://www.blender.org/). If Claude can't control Blender directly, it writes one Python script for you to paste into Blender's Scripting tab and run.
- A reference picture. Several views (front, side, back) can be used together.

## Install

### Claude app

1. Download this repository and make a ZIP of the `roblox-model` folder (the folder itself, not the whole repository).
2. Go to [Customize > Skills](https://claude.ai/customize/skills), click **+**, then **Create skill**, then **Upload a skill**. If your sidebar shows **Plugins** instead, go to [Plugins](https://claude.ai/plugins), click **Add**, then **Upload plugin**.
3. Choose the ZIP.

Code execution must be on in [Settings > Capabilities](https://claude.ai/settings/capabilities).

### Claude Code

Copy the folder into your personal skills folder (macOS or Linux):

```sh
git clone https://github.com/itzdoozer-art/roblox-model-skill.git
mkdir -p ~/.claude/skills
cp -r roblox-model-skill/roblox-model ~/.claude/skills/
```

## Use

Attach a picture and write:

```
/roblox-model A black fire bull with glowing flame horn tips and a gold nose ring.
```

To get files for Roblox Studio, ask for them:

```
/roblox-model A black fire bull with glowing flame horn tips. Export it for Roblox.
```

You can also attach example images that show the finish you like.

## What you get

- Short notes on what Claude read from the picture.
- Final renders and a list of the remaining differences.
- A `.blend` file, or the Blender Python script.
- If you asked for the Roblox export: an FBX and its texture PNGs. The skill keeps each mesh under 20,000 triangles and bakes the colors into one 1024x1024 texture.

When importing, keep **Scale Unit = Studs** in Roblox Studio's 3D Importer.

## Files

- [`roblox-model/SKILL.md`](roblox-model/SKILL.md): the whole skill.

---

This is a personal project. It is not affiliated with Roblox, Blender or Anthropic.
