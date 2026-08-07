# Fur, Scales and Skin Patterns

A generated surface layer that covers the whole body and face as one continuous coat: fur combed along the body's natural flow, beveled scale plates, or skin patterns (spots, stripes, marbling). Color follows your hair, depth bakes into the normal map, and everything regenerates identically on every build.

## Adding one

1. Add your **Body** as a source ([[Sources]]) and select it.
2. Press **Add Fur / Scales / Pattern**. The layer appears in the list like a decal layer.
3. Pick the **Type** — Fur, Scales or Skin Pattern. Each type remembers its own **Size (cm)**: strand size for fur (small values read as fur), plate size for scales, feature size for patterns.

The coat covers body **and face** as one surface — patterns, markings and depth continue across the neck. Hands and feet are included; nails and other overlay parts stay untouched. Skin exposed by worn gear (false-nail gloves and similar pieces that render with the game's body material) matches automatically.

## Skin Pattern shape

When **Type** is set to **Skin Pattern**, two extra controls appear above Colors — these shape the base pattern itself, separate from the highlight-colored **Markings** below:

- **Style** — Spots, Stripes or Marbling.
- **Amount** — how much of the skin the pattern covers.

## Colors

With **Use Hair Colors** on (the default), the coat wears your character's hair color — Glamourer changes included — with your skin beneath it. Highlights don't tint the whole coat; they come in through **Markings**:

- **Stripes (Tabby)** — stripes that ring the body and limbs, following the flow.
- **Spots** / **Marbling** — highlight-colored patches or veins.
- **Custom Image** — a pattern image from the library (below).
- **Painted** — your own design, drawn directly on the model (below).

**Marking Size** and **Marking Amount** tune the generated styles. Marking colors mix strand by strand along the coat's flow, so boundaries look grown, not pasted. Untick **Use Hair Colors** to pick **Color A** / **Color B** yourself.

## Custom pattern images

Pick **Custom Image** as the markings style and choose a pattern from the dropdown. Patterns live in the Resource Library's **Marking Patterns** tab: **Import Pattern...** takes any image — bright areas take the highlight color, and it should tile cleanly in both directions — and **Add Examples** adds Rosettes, Paw Prints and Stars to start from. **Marking Size** sets the tile size; the pattern keeps its shape across the whole body and face.

## Painting on the model

Two buttons on the layer switch the 3D preview into paint mode:

- **Erase Areas** — paint where the coat should thin out and disappear: palms, face, anywhere. The edge tapers into bare skin rather than cutting off.
- **Paint Markings** — draw the highlight color directly (sets Markings to Painted).

The tool column beside the canvas:

- **Brush** — drag over the model to paint. **Brush (cm)** sets the size; **Strength** the hardness — max cuts off sharply at the brush edge, lower blends out. The cursor's inner ring marks where the full effect ends.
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
