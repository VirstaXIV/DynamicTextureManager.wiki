# Colorset Decals and the ID Map

All paths are relative to the project directory `DynamicTextureManager/`.

## How colorset gear renders color

Dawntrail colorset materials do not store their colors in the diffuse texture. The material's `.mtrl` carries a **color table** of 32 rows (`ColorTable.NumRows`), each holding diffuse color, specular color, roughness, metalness, sheen, sphere-map settings and other BRDF scalars. The rows are organized as **16 pairs**: pair *p* consists of row `2p` (the **A** row) and row `2p + 1` (the **B** row).

Which row a surface texel renders is decided by the **ID texture** (id map), sampled with interpolation:

- The **R** channel selects the pair.
- The **G** channel blends between the pair's two rows: `G = 255` renders the A row, `G = 0` the B row, values in between interpolate. Garment authors bake cloth shading into G — A is typically the lit color, B its shaded version.

The decoded per-texel diffuse is (`ModGeneration/IdMapTexel.cs`, `BlendedRowColor`):

```csharp
color = Lerp(rows[pair * 2 + 1], rows[pair * 2], g / 255f)   // B → A as g goes 0 → 255
```

Because the game samples the id map with interpolation and G continuously mixes both halves of a pair, **a pair can never hold two unrelated colors**: every edge texel renders some blend of the pair's A and B rows, and a mix of two unrelated hues is a color the art does not contain (the verified fringe failure documented on `ModGeneration/ColorRowAllocator.cs`). Two colors may share a pair only when their in-between mixes are legitimately part of the decal's look (see gradient pairs below).

**Filler rows render black.** Unclaimed/unused rows in an authored colorset render black in game despite their white diffuse, so any newly claimed slot must be seeded from an authored row, never left as filler (`ModGeneration/ColorsetRowLedger.cs`, `SeedTemplateIndex`; details under "Row seeding" below).

## The ID texel encoding (`ModGeneration/IdMapTexel.cs`)

All byte formulas live in `IdMapTexel`:

| Member | Formula |
|---|---|
| `PairByte(pair)` | `R = clamp(pair * 17, 0, 255)` — pair index 0–15 maps to 0, 17, 34, … 255 |
| `Pair(r)` | `pair = clamp(round(r / 17f), 0, 15)` — inverse with rounding tolerance |
| `RowPairByte(row)` | `PairByte(row / 2)` for a 0-based row index 0–31 |
| `Row(r, g)` | `Pair(r) * 2 + (g >= 128 ? 0 : 1)` — the row a texel *dominantly* renders |
| `BlendedRowColor` | `Lerp(rows[pair*2+1], rows[pair*2], g / 255f)` |

**Invariant** (documented on the type): decal stamping writes **R only**; G keeps carrying the garment's baked cloth blend, so a solo decal color darkens exactly where the cloth shades. Three sanctioned exceptions, all funneled through this type:

1. `StampRow(ref pixel, row, sampleAlpha, writeBlendFromAlpha)` — writes `pixel.R = RowPairByte(row)`, and additionally `pixel.G = sampleAlpha` when `writeBlendFromAlpha` is set (used by relocated *extracted* decals, whose content lived on specific A/B halves of shared pairs and must be steered onto the new pair's A row).
2. The extraction erase-fill writes both channels to restore garment values (see "Erasing the footprint").
3. `StampGradient(ref pixel, row, blend)` — writes `pixel.R = RowPairByte(row)` and `pixel.G = blend` for gradient pairs, where G carries the decal's own per-texel gradient by design.

## Stamping a decal into the id map

A colorset decal (`DecalLayer.IdRemap == true`) is an ordinary PNG whose pixels are remapped onto claimed colorset slots. The pipeline is: quantize → group → allocate → stamp.

### Palette extraction (`ModGeneration/DecalQuantizer.cs`)

`ExtractPaletteAuto(pngPath, alphaThreshold, mergeDistance)` extracts the smallest palette that still renders the image faithfully. It runs **only on explicit UI triggers**; the result is stored on the layer, and builds never re-quantize — they only nearest-map against the stored palette, keeping rebuilds deterministic.

- `LoadOpaquePixels` keeps only pixels with `A >= clamp(round(alphaThreshold * 255), 1, 255)` — transparent regions never pollute the palette.
- A strided subsample caps work at `SampleBudget = 120_000` pixels (`stride = max(1, count / 120000)`), deterministic.
- `QuantizeDown` packs the opaque pixels into a compact image and runs ImageSharp's **Wu quantizer** (`WuQuantizer`, no dithering) at a candidate color count.
- The candidate count grows from 1 upward; the hard ceiling is `MaxAutoColors = 12` (the slot budget of a colorset material). A candidate is accepted when its **blended rendering error** — each pixel's distance to the nearest gradient-pair *segment* or solo color, i.e. the same model the composite renders with (`RenderErrorP95`) — has a 95th percentile at or below `mergeDistance` (the "Color Merge" slider, range 4–64 in `DrawIdRemapSettings`). Percentile, not max, so stray specks don't force extra colors.
- `RefineGradientEndpoints` fixes a systematic Wu problem: Wu returns cluster **centroids**, but gradient rendering needs **endpoints** (a black-to-white ramp quantized to two colors yields two grays whose segment can never reach the extremes). Each gradient pair's colors are stretched to the robust 1st/99th percentile of member-pixel projections along the pair axis. Solo colors stay centroids.
- `SortPalette` orders by descending Rec.709 luminance (`0.2126 R + 0.7152 G + 0.0722 B`), so index order is stable and the lighter member of any pair has the lower index.

### Pair grouping and allocation (`ModGeneration/ColorRowAllocator.cs`)

`GroupGradientPairs(palette)` groups the palette so the decal claims the minimum number of slots. Two colors are `BlendCompatible` when the in-game A/B interpolation between them stays inside the decal's own look:

- either color is **achromatic** (`max(R,G,B) − min(R,G,B) <= AchromaticSpread = 28`) — grayscale/outline neutrals blend with anything (their mix is the other color darkened or lightened, exactly what anti-aliased boundary pixels contain); or
- both are chromatic and their hue distance is `<= CompatibleHueDegrees = 35°` (shades of one hue).

Candidate pairs are matched greedily by **largest luminance gap first** (a wide gradient covers the most in-between detail); unmatched colors go solo. Each group is a `PairGroup(Light, Dark)` with `Dark = -1` for solo colors; the lighter color always takes the **A** half so `G = 255` leans toward the light end.

`Allocate(groupCount, gearUsedPairs, claimedRows)` picks one whole free pair per group and returns the A rows (`(pair − 1) * 2`; note `Allocate` iterates pairs 1-based). A pair is blocked if:

- the gear's id map references it (**the whole pair** — its texels carry intermediate G blends between both halves, so claiming either half would recolor the garment), or
- any half of it is claimed by another decal.

Too few free pairs yields an `AllocationResult` error and the layer is disabled (`DecalsTab.ReallocateDecal`). `ColorsetRowLedger.EffectiveGearUsedPairs` subtracts the user's per-slot "Usable" overrides from the scanner result, because the scanner blocks a slot over a single referencing texel.

### Row seeding and claiming (`ModGeneration/ColorsetRowLedger.cs`, orchestrated by `DecalsTab.ReallocateDecal`)

The ledger owns the id-map usage statistics (`EnsureIdStats`: which pairs the map references, how many texels render each row) and every claiming rule below; the decals tab only draws the controls.

For each group, the claimed pair's rows get diffuse edits:

- A row = the group's light color, B row = the group's dark color, **or** for a solo color, B = the color darkened by `ShadeFactor = 0.6` — the benign blend target, so the garment's baked G shading darkens the decal instead of fringing.
- Rows are created via `GetOrSeedRow`, which copies **all** non-color values from an authored template row (`SeedTemplateIndex`): the slot's own row if authored, a filler B row's own A partner, else the authored row the id map renders the most. This exists because filler rows render black in game — a claimed slot must never keep filler values. Seeded rows default to `DyeMode = Disable` so an applied stain cannot silently override the picked color (`ModGeneration/MaterialEditApplier.cs`, `Apply`).

### Stamping (`ModGeneration/TextureCompositor.cs`, `ApplyIdRemap`)

The decal is resized with **nearest-neighbor** when `IdRemap` is set (bilinear resampling invents blend colors at edges; every pixel must nearest-map to a palette color). Then per pixel:

```csharp
if (source.A < layer.AlphaThresholdByte) continue;        // threshold gates the stamp shape
index = DecalQuantizer.NearestIndex(source, layer.PaletteColors);  // min squared-RGB distance
row   = layer.PaletteRows[index];
if (partners[index] >= 0)                                 // gradient pair
    IdMapTexel.StampGradient(ref pixel, row,
        DecalQuantizer.GradientG(source, paletteColors[aIndex], paletteColors[bIndex]));
else                                                      // solo slot
    IdMapTexel.StampRow(ref pixel, row, source.A, layer.WriteBlendFromAlpha);
```

`AlphaThresholdByte` is `clamp(round(AlphaThreshold * 255), 1, 255)` (`DTextures/Data/TextureLayer.cs`). `DecalQuantizer.GradientPartners` precomputes, per palette index, the index rendering the other half of the same pair (`rows[j] == rows[i] ^ 1`), or −1.

### Gradient G (`DecalQuantizer.GradientG`)

For a sample stamped into a gradient pair, G encodes where the pixel sits between the pair's B color (G = 0) and A color (G = 255) — the projection of the sample onto the B→A axis:

```csharp
t = dot(sample − b, a − b) / |a − b|²        // in RGB space
G = clamp(round(255 * t), 0, 255)            // |a − b|² == 0 → G = 255
```

The game's A/B interpolation then reproduces the decal's own gradient and anti-aliasing per texel. This is sanctioned exception 3: the decal owns its footprint's shading there, and the garment's cloth blend is overwritten by design.

### The NearestBlend tint model (diffuse decals, `DecalQuantizer.NearestBlend` / `ApplyTint`)

Decals stamped onto a *diffuse* texture (no id remap) can be recolored via a tint palette. `NearestBlend(pixel, palette)` finds the two nearest palette slots by squared RGB distance and the pixel's position between them:

```csharp
near, far = two smallest squared-distance palette indices
t = clamp(dot(pixel − c_near, c_far − c_near) / |c_far − c_near|², 0, 1)
```

`ApplyTint` then renders `lerp(tint[near], tint[far], t)` with the sample's alpha kept, so layer opacity still fades the whole decal after tinting.

Why blend instead of snapping to the single nearest slot: anti-aliased edges and interior gradients consist of pixels *between* palette colors; snapping posterizes them into flat regions at low color counts, while the projection reproduces them as the same blend of the replacement colors. The projection is symmetric around the segment midpoint, so neighboring pixels crossing the "which color is nearest" boundary blend continuously instead of seaming. Exact palette hits return `t = 0`; a palette with fewer than two colors never blends.

## Color domains: the squared colorset domain (`ModGeneration/ColorsetColorDomain.cs`)

Colorset diffuse values live in the game's **squared** domain: the shader's display response is approximately the square root of the stored value (same convention as the customize colors / PackSqrt pattern). Every picker and palette boundary converts:

```csharp
DisplayToRowRgb(r, g, b) => [r*r, g*g, b*b]          // picker → stored row value
RowToDisplayRgb(rgb)     => (sqrt(rgb[0]), sqrt(rgb[1]), sqrt(rgb[2]))  // stored → picker
```

Row edits store the squared value so authored-row round-trips stay byte-exact (extraction depends on this), and the color the user picks equals the color the game renders. Without the conversion, decal colors written as display values render washed out in game (sqrt-brightened) while the preview shows them as picked. The solo-slot shade partner is derived in **display** space (`color * ShadeFactor` with `ShadeFactor = 0.6`, then squared through `DisplayToRowRgb`).

## Surface finish (`ModGeneration/FinishMapping.cs`)

On Dawntrail colorset gear, perceived shine is dominated by the row's Roughness/Specular; the mask map modulates on top (suspected: final roughness ≈ row roughness × mask roughness channel — still empirical). Id-remap decals therefore drive **both** the claimed rows and the mask sibling; plain diffuse decals can only write the mask, so authored row values bound what they can achieve.

- **Mask channel semantics** (empirical, per community docs): R ≈ cavity/spec occlusion, G = roughness, B ≈ metalness/material influence. The channel index (`MaskRoughnessChannel`, default 1 = G) and an inversion flag (`MaskInvertRoughness`, for the case the channel stores gloss = 1 − roughness) are runtime-tunable through the config window's debug section (`Sync`).
- **Presets** (`PresetValues`): Matte = roughness 0.85, spec scale 0.4; Glossy = roughness 0.12, spec scale 1.2; default 0.5 / 1.0. `Custom` uses the layer's own values (`EffectiveRoughness` / `EffectiveSpecScale`).
- **Mask write** (`ApplyToMaskPixel`, replayed over the decal footprint via `TextureCompositor.ApplyEffectPixel`, gated by `sample.A >= AlphaThresholdByte`): `MaskRoughnessByte(rough) = clamp(round((invert ? 1 − rough : rough) * 255), 0, 255)` into the configured channel; optionally (`MaskWriteSpec`, off by default) the R channel is scaled by the spec multiplier.
- **Row write** (`ApplyToRow`): absolute, hence idempotent. `Roughness = EffectiveRoughness`; `Specular = spec,spec,spec` with `spec = clamp(EffectiveSpecScale * NeutralSpecular, 0, 1)` and `NeutralSpecular = 0.25` (absolute baseline rather than template-relative: cloth templates often author specular 0, which would make Glossy a no-op; metal templates author 1.0, which reads as chrome). A decal with an explicit finish is treated as a dielectric print: `Metalness`, `SphereMapMask`, `SphereMapIndex`, `Anisotropy`, `SheenRate` are all cleared — a built-mtrl dump showed rows seeded from an authored metal row otherwise stay metallic (Metalness 1, sheen ≈ 1.4, sphere-map catchlight) regardless of roughness. Callers must additionally rebase metal-template-seeded rows onto a dielectric template, because metal rows carry BRDF scalars (empirically s7=1/s11=0/tileAlpha=1) that disable the diffuse path.

The related normal-map effect (`ApplyEffectPixel`, `TextureSlot.Normal`) lerps RG toward 128/128 (the neutral tangent normal) by `NormalSmooth`.

## Extracting baked decals (`ModGeneration/ColorsetDecalExtractor.cs`)

Extraction lifts a decal that is already baked into an id map (e.g. by a source mod) out into a movable, recolorable decal layer.

### Row selection and the footprint (`Extract`)

Selection is per **row** (0-based half-rows 0–31), chosen by the user from id-map usage statistics — a baked decal often shares a pair with the garment (decal on 3B while 3A colors the cloth), so A and B halves are selectable separately. Per texel:

```csharp
texRow = IdMapTexel.Row(R, G)                 // dominance: A at G >= 128, else B
weight = G >= 128 ? G : 255 − G               // how much of that half it renders: always 128–255
mask[i] = selectedRows.Contains(texRow)
```

With **Largest Connected Region Only** enabled, `LargestComponent` keeps only the biggest 4-connected component of the mask (BFS labeling) — useful when a selected B half also catches the garment's deepest baked shading elsewhere.

### The stamp and its alpha semantics

The stamp is an RGBA PNG covering the bounding box of the footprint **including the erase halo**. Stamp alpha encodes three states:

- **0** — empty: not decal, not halo; untouched by both erase and restamp.
- **1** — **erase-only halo**: cleared by the erase, never restamped (content alpha is always ≥ 128, so 1 is unambiguous).
- **128–255** — content: the texel's blend weight of its selected half (the `weight` formula above).

Content pixels get one **unique** stamp color per source row, seeded from the row's diffuse (`round(diffuse * 255)` per channel) so the stamp is recognizable; uniqueness is forced by perturbing duplicates (`R += 3, B += 7 mod 256`) because rows with identical authored colors would otherwise collapse into one under nearest-mapping. The returned `Extraction` carries `Rows` (source rows present, in stamp-palette order) and `RowColors` (index-matched packed colors).

### The erase halo

Around the footprint, the erase must also clear texels that are *not* decal content: partial-blend texels dominance-classified onto the garment's half, and stray in-between pair values from anti-aliasing/BC compression that land on filler rows (rendering black as speckle residue). A non-mask texel is marked erase-only (`alpha = 1`) when it is:

- **within 2 texels** (Chebyshev, the 5×5 neighborhood) of a mask texel **and** its own pair is one of the selected rows' pairs (`selectedPairs.Contains(texRows[i] / 2)`) — partial blends of the decal's own pairs and pruned dither; **or**
- **directly adjacent** (the 3×3 neighborhood) to a mask texel **and** its pair differs from `fillPair` — in-between AA/compression values hugging the footprint, whatever pair byte they landed on.

### Fill values (`FillValues`)

What the erased footprint gets filled with — the closest stand-in for what the garment would have rendered there:

- **FillPair** = the dominant (most frequent) pair among the **ring** texels: all non-mask texels within 2 texels of the mask. When the decal shares its pair with the garment, the ring is dominated by the garment's own texels of that pair, so the fill blends straight back into the surrounding cloth.
- **FillBlend** = the **median** G of the ring texels belonging to `FillPair`.
- Degenerate case (footprint touches everything, empty ring): the map's most common pair, blend 255.

### Erasing the footprint (`ModGeneration/TextureCompositor.cs`, `EraseExtractedFootprint`)

Used when regenerating the **cleaned source copy** (`ColorsetExtractionWorkflow.RegenerateCleanedSource`, `ModGeneration/ColorsetExtractionWorkflow.cs`): the true pre-extraction base is loaded and every extracted layer's footprint erased. The stamp is loaded, nearest-neighbor-resized to the layer's recorded source rect (`SourceU/V/UW/UH` × map size), and for every stamp texel with **alpha ≠ 0** (content *and* the alpha-1 halo — the layer's threshold shapes only the restamp; erasing less than the whole footprint leaves the original decal's fringe speckled across the map):

```csharp
pixel.R = IdMapTexel.PairByte(layer.FillPair);
if (layer.FillBlend >= 0)
    pixel.G = clamp(layer.FillBlend, 0, 255);   // sanctioned exception 2: both channels written
```

The cleaned copy is written to the config's `extracted/` directory (`Services/FilenameService.cs`, `ExtractedSourceFile`) and set as the texture's captured source, so builds and previews start from a map that no longer contains the decal.

### Restamping, and why the halo never draws

The extracted layer restamps through the normal `ApplyIdRemap` path with `WriteBlendFromAlpha = true`: R gets the freshly claimed pair, and G gets the stamp alpha — content weights are 128–255, so restamped texels lean toward the new pair's A row with edge blends tapering into the B (shade) half. The claimed slots are seeded from the **source** rows (`ColorsetExtractionWorkflow.Extract` via `ColorsetRowLedger.GetOrSeedRow(edit, table, newRow, srcRow)`), copying the authored look wholesale — specular, roughness, tile, everything — with the B half set to the A diffuse × `ShadeFactor`. Extracted layers are never re-quantized or reallocated (`ReallocateDecal` returns early on `Extracted`).

Halo texels (alpha 1) are skipped by the restamp's `source.A < AlphaThresholdByte` gate: both threshold sliders ("Shape Threshold", "Extraction Threshold" in `DecalsTab`) have a floor of 0.05, giving an effective minimum `AlphaThresholdByte` of `round(0.05 × 255) = 13`, and any threshold ≥ 2 already excludes alpha-1 texels. The guarantee is a UI floor rather than a hard clamp — only a hand-edited save with `AlphaThreshold` ≈ 0 could make halo texels pass, and no code path writes such a value.

### Temp-state lifecycle

The extracted stamp is a **temp file owned by the dTexture**, not a library entry: `ColorsetExtractionWorkflow.Extract` writes it as `{dTextureId:N}_stamp_{guid:N}.png` in the config's `extracted/` directory and records it in `layer.LocalImageFile` — re-running an extraction must never pile up duplicates in the library. **Add to Library** on the layer (`DrawIdRemapSettings` → `ColorsetExtractionWorkflow.AddExtractedToLibrary`) is the explicit opt-in that copies the stamp into the decal library (`DecalLibrary.ImportGenerated`) and remembers the copy in `layer.LibraryCopyId`; afterwards the UI shows the library name instead of the button. The layer also records `PreExtractionSource` (the source before any extraction; a second extraction on the same texture shares the first one's true base), so removing an extracted layer either regenerates the cleaned copy from the remaining extractions or, when it was the last, restores the original capture and deletes the copy (`RestoreOrRegenerateSource`). Deleting the layer also deletes its temp stamp file.

## Verification tooling

`ModGeneration/RowHighlighter.cs` previews which part of the model a colorset row drives: it clones the material, sets the row's diffuse **and** emissive to magenta (`HalfColor(1, 0, 1)`), ships it as a temporary Penumbra mod (priority 9999, tag `DTM_RowHighlight`) and redraws — used by the row-picker "eye" buttons during extraction and recoloring. `MaterialEditApplier.ResolveRowDiffuse` supplies the 32 row diffuse colors (with a dTexture's edits applied) that the id-map colorize and slot-availability views render with.
