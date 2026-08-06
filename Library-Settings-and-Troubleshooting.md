# The Resource Library, Settings and Troubleshooting

## The Resource Library

Open it with the **Images** button on the main window's title bar. It is shared across all canvas groups and has three tabs.

**Decals** tab:

- **Import Decal...** brings in PNG, JPG, DDS, BMP or TGA images — everything is converted to PNG.
- Search by name, sort by **Newest First** / **Oldest First** / **Name A-Z** / **Name Z-A**, and filter by clicking tag chips (all selected tags must match; **Clear Filter** resets).
- Select a decal to **Rename** it, edit its tags, or see its preset. **Clear Preset** removes saved settings.
- **Delete** requires Ctrl+Click. Already-built mods keep working — they bake the pixels in — but layers referencing the deleted decal can no longer rebuild.

**Effect Patterns** tab: the Animated Effect patterns — built-in ones, one read from the game, and your imports. **Import Effect Pattern...** adds an image (brightness becomes the glow; it should tile cleanly). Rename and Ctrl+Click **Delete** work like decals; built mods keep their pattern, later builds fall back to a built-in.

**Marking Patterns** tab: tileable images for the coat's **Custom Image** markings ([[Fur, Scales and Skin Patterns|Fur-Scales-and-Skin-Patterns]]). **Import Pattern...** adds your own — bright areas take the highlight color — and **Add Examples** adds a few ready-made ones to start from. Rename and Ctrl+Click **Delete** work like decals; built mods keep the baked markings, later builds render unmarked until a new pattern is picked.

## Settings

Open with the **cog** button on the title bar:

- **Auto Rebuild** — rebuild the generated mod shortly after edits, once it has been built once.
- **Delete Mod With Canvas Group** — deleting a canvas group also deletes its generated mod.
- **Default Decal Colors** — how many colors new decals may use at most. Changeable per decal afterwards.
- **Decal Storage** — where imported images are kept. Type a path or **Browse...**, then **Apply**; images are moved over safely. **Reset to Default** returns to the plugin config directory.

The settings window also shows the Penumbra connection and any **Orphaned Generated Mods** — mods no canvas group references anymore, with **Open** and Ctrl+Click **Delete**.

## Troubleshooting

**A canvas group is grayed out in the list.** Its generated mod is disabled in Penumbra. Tick **Enabled** at the top of the panel, or enable the mod in Penumbra.

**Two canvas groups edit the same piece.** Both generated mods override the same files — the enabled group with the higher **Priority** (on the Generated Mod line) wins. The **[conflict]** marker in the Sources section shows the other groups and their priorities.

**A skin decal doesn't show in game.** Worn gear covers that part of the body. Skin decals show only where skin is visible — undress the slot or pick gear that exposes it.

**A layer shows [auto-disabled].** The gear ran out of free color slots. Raise **Color Merge** so the decal uses fewer slots, free a blocked slot in **Manage Colorset** with **Usable**, or remove another layer. Re-tick the layer's checkbox to retry.

**The preview doesn't match the game after a mod update.** The stored capture may predate the update. In **Manage Colorset**, press **Reload Source** to re-capture from the currently active mods, then build again. **Hold: Source** above the texture preview shows the untouched original for comparison.

**Where are my built mods?** In Penumbra, under the `DynamicTextureManager/` sort folder. **Open in Penumbra** on the panel jumps straight there.

**Do builds need the plugin?** No. Built mods are self-contained — they keep working with the plugin unloaded and survive game restarts.
