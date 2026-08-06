# Fur, Scales and Skin Patterns

> Beta channel only for now.

A generated surface layer that covers the whole body and face as one continuous coat: fur combed along the body's natural flow, beveled scale plates, or skin patterns (spots, stripes, marbling). Color follows your hair, depth bakes into the normal map, and everything regenerates identically on every build.

## Adding one

1. Add your **Body** as a source ([[Sources]]) and select it.
2. Press **Add Fur / Scales / Pattern**. The layer appears in the list like a decal layer.
3. Pick the **Type** — Fur, Scales or Skin Pattern. Each type remembers its own **Size (cm)**: strand size for fur (small values read as fur), plate size for scales, feature size for patterns.

The coat covers body **and face** as one surface — patterns, markings and depth continue across the neck. Hands and feet are included; nails and other overlay parts stay untouched. Skin exposed by worn gear (false-nail gloves and similar pieces that render with the game's body material) matches automatically.

## Colors

With **Use Hair Colors** on (the default), the coat wears your character's hair color — Glamourer changes included — with your skin beneath it. Highlights don't tint the whole coat; they come in through **Markings**:

- **Stripes (Tabby)** — stripes that ring the body and limbs, following the flow.
- **Spots** / **Marbling** — highlight-colored patches or veins.
- **Painted** — your own design, drawn directly on the model (below).

**Marking Size** and **Marking Amount** tune the generated styles. Marking colors mix strand by strand along the coat's flow, so boundaries look grown, not pasted. Untick **Use Hair Colors** to pick **Color A** / **Color B** yourself.

## Painting on the model

Two buttons on the layer switch the 3D preview into paint mode:

- **Erase Areas** — paint where the coat should thin out and disappear: palms, face, anywhere. The edge tapers into bare skin rather than cutting off.
- **Paint Markings** — draw the highlight color directly (sets Markings to Painted).

The tool column beside the canvas:

- **Brush** — drag over the model to paint. **Brush (cm)** sets the size.
- **Line** — click points and the stroke follows the body between them, like a drawing guide. **Shift+click** ends the line so the next click starts a new one.
- **Eraser** — brush painted strokes away. **Regrow** — brush the pattern back in.
- **Undo** / **Redo** — per stroke or line point. **Ctrl+click** the trash icon clears the channel. **Done** leaves paint mode.

Painting works on the head too — the face renders in the body's preview.

## Fine-tuning

The **Fine-Tuning** section holds the rest: **Variation** (reshuffles the pattern without changing its look), **Irregularity**, per-type extras (**Elongation** and **Bevel** for scales; **Strand Fineness**, **Curl** and **Flecks** for fur), **Color Variation**, **Contrast**, **Shading** (darkens the crevices), **Depth** (relief strength in the normal map), **Roughness**, and **Face Coverage**.

**Depth** is worth checking in the preview — it shades with the baked normal map, so relief is visible without building.

## Good to know

- Lower fur sizes look more like fur; large values break down into blobs.
- Builds are deterministic: the same settings produce byte-identical textures, and the preview shows exactly what builds.
- The coat bakes the diffuse, normal and mask of every body-family texture — the face and gear-exposed skin included — so lighting and finish match everywhere.
