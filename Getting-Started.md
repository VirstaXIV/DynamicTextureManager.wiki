# Getting Started

## Requirements

Dynamic Texture Manager is a companion plugin for [Penumbra](https://github.com/xivdev/Penumbra). Install and enable Penumbra first — the plugin does nothing without it.

## Install

1. In game, type `/xlsettings` and open **Experimental** → **Custom Plugin Repositories**.
2. Add `https://raw.githubusercontent.com/VirstaXIV/DynamicTextureManager/master/repo.json` and save.
3. Open the plugin installer (`/xlplugins`) and install **Dynamic Texture Manager**.

Want the rolling beta? Right-click the plugin in the installer and enable testing builds for it.

## Your first canvas group

A **canvas group** is one project: what to edit, its decals, and its settings. Each canvas group builds into exactly one Penumbra mod.

1. Open the main window. In the left-hand list, press the **+** button, type a name, and confirm.
2. Your new canvas group is selected and ready to edit.

## Add a source

The **Sources** section picks what you edit. A source is the origin — the piece and the files it is based on; adding it makes it a **canvas** of the group.

1. Press **Add Worn Gear...** — it lists the equipment you are currently wearing.
2. Click a piece. It is added as a canvas and becomes the active editing target.

You can also use **Add Skin...** for your bare body, or **Add Hair / Tail...** for hair pieces.

## Stamp a first decal

1. Press **Add Decal from Library...** and click a decal. No decals yet? Use **Import Decal...** to bring in a PNG, JPG, DDS, BMP or TGA image and attach it in one step.
2. The 3D preview on the right is now in placement mode. Left-click the model to stamp the decal where the cursor is. Drag to move it.
3. Use **Ctrl+Wheel** to resize and **Shift+Wheel** to rotate. **Right-drag** orbits the camera, **Wheel** zooms.
4. Press **Done** when it looks right.

Editing skin? **Add Fur / Scales / Pattern** generates a full-body coat instead of a stamp — see [[Fur, Scales and Skin Patterns|Fur-Scales-and-Skin-Patterns]].

## Build

Press the **hammer** button at the top of the panel. This builds a real Penumbra mod and enables it — your edits now show in game.

- Until the first build, edits show only in the preview.
- With **Auto Rebuild** on (the default), later edits rebuild the mod automatically.
- Use the **Enabled** checkbox to toggle the mod, and **Open in Penumbra** to jump to it.

Built mods are self-contained. They keep working even with the plugin unloaded.
