# Decals

## The layer list

Each material's decals stack as numbered layers. The checkbox toggles a layer on or off. Header tags show its state at a glance: **[colorset]** (renders through colorset slots), **[3D]** (placed on the model), **[3D — not placed!]** (still invisible — place it), **[extracted]**, **[auto-disabled]** (see Troubleshooting).

Below each open layer: **Remove**, **Up** / **Down** to reorder, and **Save Settings to Library**.

Add layers with **Add Decal from Library...** (its saved settings apply automatically) or **Import Decal...** (import and stamp in one step).

## Placing in the 3D viewport

With **Place on Model (3D)** on (the default), the decal projects onto the mesh: it conforms to the surface, keeps a real-world size, and continues across seams. Press **Place in 3D View** to bind it to the preview (**Stop Placing** to release).

Mouse bindings in the viewport:

- **Left-click** — stamp the decal at the cursor; **left-drag** moves it.
- **Right-drag** — orbit. **Middle-drag** — pan. **Wheel** — zoom.
- **Ctrl+Wheel** — resize the decal. **Shift+Wheel** — rotate it.

Above the canvas: **Width (cm)**, **Height (cm)**, **Rotation**, **Flip H**, **Flip V**, **Highlight** (renders the decal as a bright orange footprint — easier to find on busy gear), and **Done**.

**Limit to Clicked Mesh Part** keeps the projection on the piece you stamped it on — otherwise linings and straps behind it catch the decal too. Turning **Place on Model (3D)** off gives flat placement instead: **Position U** / **Position V**, **Scale X** / **Scale Y**, **Rotation**, **Opacity**, **Flip H** / **Flip V**.

## Colors and recoloring

On most current gear, each layer shows a color list. The left swatch is the color extracted from the image; the right swatch is what that part actually renders in — recolor it without touching the image. Hover the **eye** button to highlight on your character exactly what a color affects.

- The decal picks how many colors it needs on its own. **Color Merge** tunes it: raise to merge similar colors harder (fewer slots used), lower to keep more apart. Two similar colors — shades of one hue, black and white, outline plus fill — can share a single slot and keep the decal's smooth shading.
- **Re-extract Colors** starts the colors over from the image (discards recolors).
- **Reset Rows** repairs a decal that renders black or washed out after updates (keeps your colors).
- **Shape Threshold** sets which image pixels count as part of the stamp.
- **Dyeable** makes the decal follow the gear's dye. **Dye Channel** picks which dye; **Dye Template** is detected from the gear — if it reads 0, copy the id from a similar dyeable item.

On skin and older gear, decals blend straight into the texture. **Recolor Decal** enables the same swatch-based recoloring there, and **Opacity** fades the whole decal.

## Surface finish

Under **Material Effects**:

- **Normal Smoothing** — flattens the fabric bump under the decal, like a print sitting on top.
- **Surface Finish** — Keep / Matte / Glossy / Custom. Matte suits cloth prints, Glossy suits stickers. Custom exposes **Roughness** (0 = mirror-glossy, 1 = fully matte) and **Specular Scale**.
- **Effect Scale** — grows or shrinks the affected area relative to the decal.

## Presets

Press **Save Settings to Library** on a placed layer to store its colors, finish, opacity and size on the library entry. The next time you attach that decal — on any gear — it starts from those settings. Clear it in the Resource Library with **Clear Preset**.

## Extracting a baked decal

Some gear ships with a decal already baked in. **Manage Colorset** → **Extract Baked Decal** lifts it out into a layer of its own:

1. Hover the **eye** on each listed row to see where it renders on your character.
2. Tick the row(s) the baked decal uses. **Largest Connected Region Only** drops stray patches — turn it off if the decal is small.
3. Press **Extract Selected Rows as Decal**.

The extracted decal can now be moved, recolored or disabled on its own; the spot it came from is filled with the surrounding garment. Removing the layer restores the original. The extracted image belongs to this layer only — press **Add to Library** on it to keep a copy for other gear.

## Manage Colorset

**Slot Availability** lists all 16 color slots: free, claimed by a decal, or used by the gear. Decals claim free slots automatically. A slot blocked over a few stray pixels can be handed over with its **Usable** checkbox — decals will overwrite it wherever it really renders. Leftover edits from removed decals can be cleared with **Clear These Rows** (Ctrl+Click).
