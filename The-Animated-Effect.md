# The Animated Effect: hair/tail conversion to characterscroll

## Overview

Vanilla hair and tail materials use `hair.shpk`, which has no colorset: the shader colors the strands in-shader from the character's customize colors (main hair color and highlight color), lerped per-texel by the hair normal map's **blue channel** (the authored highlight distribution). There is no emissive path and nothing animates.

The animated-effect conversion (`ModGeneration/AnimatedHairBuilder.cs`) replaces the material wholesale with the game's **characterscroll.shpk** — the scrolling-effect shader used by e.g. the Neo Queen's Dress — so the highlight areas of the hair become an animated emissive glow driven by a scrolling black/white effect texture. The material structure replicates a community reference material (verified byte-identical reconstruction offline); the colorset rows and animation constants are parameterized from the user's `AnimatedHairEdit` (`DTextures/Data/AnimatedHairEdit.cs`).

The build path is `OverlayModManager.PrepareAnimatedHair` (stages the conversions and forces texture jobs for the hair normal/mask; `ModGeneration/OverlayModManager.AnimatedHair.cs`) and `OverlayModManager.BuildAndWriteAsync` (derives and writes the companion textures from the composited results; `OverlayModManager.BuildPipeline.cs`).

## Shader-verified behavior

These facts come from SM5 disassembly of the one characterscroll pixel shader that binds `g_SamplerCatchlight`, and are restated in the code comments of `AnimatedHairBuilder.BuildMaterial` and `UI/Panels/DecalViewport.cs` (`ViewportEffect`):

- **Effect UV**: `uv = texcoord × (tilingU, tilingV) + time_seconds × (scrollU, scrollV)`. The timebase is the instance time in seconds; there is no hidden scale factor.
- **Sample response**: the effect texture sample is **squared** (a gamma step) and then multiplied by the colorset row's emissive color. Since the emissive color is stored in the squared ("linear") colorset domain, the on-screen response is **linear in the sample** in the display domain.
- **Sampler**: the effect texture binds `g_SamplerCatchlight` (bilinear filtering, wrap addressing) — the pattern must therefore tile, or the scroll sweeps a visible seam through the hair.
- **Two parameter sets** for tiling/scroll exist in the cbuffer, selected **per texel** by the colorset row's effect-channel field. The rows this conversion writes select set B, but `BuildMaterial` writes the user's values into **both** sets so every routing behaves identically. (Historical note recorded in `AnimatedHairEdit.Load`: older saves stored `Speed`/`Stretch` values that landed only in the set the rows never select — those values had no in-game meaning and are reset on load.)

## Conversion recipe (`AnimatedHairBuilder.BuildMaterial`)

The source `MtrlFile` (vanilla or modded `hair.shpk`) is cloned; everything shader-related is replaced, so only the file header/version carries over. Exact values written:

- `ShaderPackage.Name = "characterscroll.shpk"`, `ShaderPackage.Flags = 0x0000001C`.
- **Shader keys**: `0xF52CCF05 → 0xA7D2FF60` and `0xF886E10E → 0x9A8A46F5`.
- **Textures/samplers** (four generated companions, paths from `AnimatedHairBuilder.PathsFor` — `chara/.../texture/dtmfx_<name>_{norm,mask,id,effect}.tex`):

| Index | Companion | Sampler id | Sampler flags |
|---|---|---|---|
| 0 | normal | `0x0C5EC1F1` (g_SamplerNormal) | `0x000F8355` |
| 1 | mask | `0x8A4E82B6` (g_SamplerMask) | `0x000F8355` |
| 2 | id map | `0x565F8FD8` (g_SamplerIndex) | `0x000F8015` |
| 3 | effect | `0xFEA0F3D2` (g_SamplerCatchlight) | `0x000F8355` |

- **Scalar constants** (cbuffer order of the reference; 4 bytes each, consecutive offsets): nine fixed values `0x29AC0223=0.5, 0xD925FF32=0.5, 0xB7FA33E2=1, 0xB5545FBB=1, 0xAD94E254=0, 0x39551220=0, 0xB61D7498=0, 0x5351646E=0, 0x6421DD30=0`, then set A tiling `0x43345395 = TilingU`, `0x4172EDCC = TilingV`, set A scroll `0x738A241C = ScrollU`, `0x71CC9A45 = ScrollV`, and set B `0xDA3D022F = TilingU`, `0xD87BBC76 = TilingV`, `0xEA8375A6 = ScrollU`, `0xE8C5CBFF = ScrollV` — the same user values in both sets.
- `AdditionalData = [0x3C, 0x05, 0x00, 0x00]`; UV set `map1`, color set `colorSet1`; an empty `ColorDyeTable`.

### Colorset table

Colorset **pair 16** (1-based; rows 30 and 31) is the effect pair:

- **Every row** first receives `BaseRowTemplate` (raw half bits recorded from the reference) with its diffuse (half indices 0–2) patched to the edit's `BaseColor` — so any stray id value still renders hair-colored; the generated id map only ever references pair 16.
- **Row 30 (16A, the effect row)** receives `EffectRowTemplate`, then:
  - diffuse (half index 0) := `HighlightColor` (or `BaseColor` under full coverage, see below),
  - emissive (half index 8) := `EffectColor × EffectIntensity`,
  - specular tint (half index 4) := `EffectColor × EffectIntensity × 0.27`.
- **Row 31 (16B, the base row)** keeps `BaseRowTemplate` with diffuse := `BaseColor`.

Color patching (`AnimatedHairBuilder.PatchColor`) clamps each channel at `max(0, rgb[c] × scale)` and stores it as a half.

## Companion textures

All four are derived at build time from the **composited** hair normal/mask (every layered edit — shine, decals — is baked in first; `OverlayModManager.BuildAndWriteAsync` collects the composited buffers into `animatedInputs`).

### Id map — `AnimatedHairBuilder.BuildIdRgba`

Routes the highlight distribution into colorset pair 16, one texel per normal texel:

```
R := 255                  // selects pair 16 (id-map convention R = pair × 17; 255 = pair 16)
G := compositedNormal.B   // highlight blend: 0 → base row 16B, 255 → effect row 16A
B := 255, A := 255
```

Ships **uncompressed** (`TextureType.RgbaTex`) — the id map carries exact routing bytes. Because G comes from the composited normal, authored highlights *and* every highlight edit decide where the effect appears.

### Replacement normal — `AnimatedHairBuilder.BuildNormalRgba`

```
R, G := source R, G       // strand detail kept
B    := source A          // card cutout alpha moved into B (the character-shader family reads opacity from normal B)
A    := 255
```

Ships as BC7 (`TextureType.Bc7Tex`).

### Character-family mask — `AnimatedHairBuilder.BuildCharMaskRgba`

Channel semantics differ between families (both established empirically, restated in the code comments):

- **Hair-family mask** (the input): R = specular power, G = roughness, B = SSS, A = ambient occlusion.
- **Character-family mask** (the output): **B multiplies the diffuse** (proven in game: B=0 rendered the hair pure black, B=255 flat bright), R dims the specular (cavity occlusion), G is roughness.

The transform, with `ao = hairMask.A` and `mean = max(1, Σao / pixelCount) / 255` (the image-wide mean of the AO channel, floored at 1/255 to avoid division by zero):

```
relative := min(1, (ao/255) / mean)
display  := relative^0.75
R := ao                                        // AO reused as spec occlusion
G := hairMask.G                                // roughness carried over
B := clamp(round(display² × 255), 0, 255)      // i.e. (min(1, ao/mean)^0.75)² × 255
A := 255
```

**Why normalize**: the character-family B channel multiplies diffuse, but hair AO averages well under 1 — using it absolutely tints the entire style grey, and the real hair shader demonstrably never multiplies diffuse by absolute AO (unconverted white hair stays white). Normalizing around the image's own mean keeps a *typical* strand at full diffuse brightness; only crevices darker than typical shade down. The `^0.75` softens the curve in the display domain; the final squaring converts to the shader's linear domain. Ships as BC7. When the material has no mask (or its texture job failed), `AnimatedHairBuilder.BuildMaskRgba` ships the reference's fallback instead: a 16×16 pure-white tile (`MaskSize = 16`), uncompressed.

## Full-piece coverage for tails

Tail normals carry a **flat-zero blue channel** — there are no authored highlight areas for the effect to follow (verified on the vanilla Miqo'te tail textures). Detection is `AnimatedHairBuilder.IsFlatHighlightChannel`: the mean of the B channel must be below 2 (`Σ B < 2.0 × pixelCount`); typical hairstyles average around 35. The decision is taken from the **source** normal in `OverlayModManager.PrepareAnimatedHair` (nothing edits B anymore, so the composited normal agrees by construction).

Under full coverage:

- `BuildIdRgba` writes `G := 255` everywhere — every texel routes to effect row 16A;
- `BuildMaterial` patches row 30's diffuse with the **base** color instead of the highlight color, so the piece does not change its resting look — only the scrolling pattern varies the glow.

## Live character colors at build time

Unless `AnimatedHairEdit.OverrideHairColors` is set, `PrepareAnimatedHair` resolves the character's live hair colors into the baked copy at build time (the stored values are the fallback when the character is unreadable; the effect color is always the stored one).

`Interop/HairColorReader.TryGetLocalPlayerHair` (and `Interop/SkinColorReader` for the preview's skin tone) reads, in preference order:

1. **The draw object's `CustomizeParameterCBuffer`** — the exact colors the shader consumes, which **includes Glamourer's advanced RGB dyes** (those never touch the customize bytes and are invisible to any palette lookup). Buffer values live in the squared domain; `HairColorReader.SqrtColor` takes `sqrt(clamp(v, 0, 1))` per channel back to the palette domain. An all-zero read is treated as "buffer unusable" (real colors are never exact zero) and falls through.
2. **The `human.cmp` palette** — customize indices resolved through byte offsets computed from the `CmpData` struct's own component sizes and read through a bounds-checked `byte[]` (never via `MemoryMarshal`/InlineArray indexing — that path caused uncatchable access violations).

The build then squares the palette-domain colors back into the colorset domain: `edit.BaseColor = live.Main²`, `edit.HighlightColor = live.Highlight²` (per channel), matching `ColorsetColorDomain.EffectiveAnimatedColors` in the UI (`ModGeneration/ColorsetColorDomain.cs`).

## Sibling materials (multi-material hairstyles)

Modded hairstyles split their strands across several materials; converting only one leaves whole meshes on the plain hair shader. `PrepareAnimatedHair` therefore enumerates the **model's** material list (`ModelUvReader.ModelMaterialNames`) and converts every hair-shader material of the style with the same edit. Sibling game paths come from `AnimatedHairBuilder.SiblingMaterialGamePath`: the game resolves all of a model's materials into the **model's own** material folder (verified against real mod layouts — e.g. `mt_c0201h0179_hir_a.mtrl` lives under `.../hair/h0164/material/v0001/` when the h0164 model references it), so the sibling shares the primary's directory and only the file name (matched by `AnimatedHairBuilder.IsHairMaterialName`, regex `^mt_c\d{4}h\d{4}`) differs — race/hair ids in the *name* are never used to derive a path. `ModGeneration/HairSources.AddCompanions` uses the same discovery to attach the siblings as hidden companion sources in the UI.

## Effect patterns

`OverlayModManager.LoadEffectImage` selects the shipped pattern; the material references the effect texture unconditionally, so something always ships (uncompressed `RgbaTex`):

1. **Library import** (`AnimatedHairEdit.EffectLibraryId`): a user-imported image from the Resource Library; arbitrary file paths are deliberately unsupported. Missing entries fall back to the built-in pattern.
2. **DressGlitter**: not generated at all — the game's own hand-authored sparkle texture (the Neo Queen's Dress catchlight, `chara/equipment/e6257/texture/v01_c0201e6257_top_catc.tex`, `AnimatedHairBuilder.DressGlitterTexPath`) is loaded **from the player's game files at build time** — zero redistribution.
3. **Built-ins** (`AnimatedHairBuilder.GeneratePattern`, deterministic, grayscale, 512×512 except Glint at 1024×1024 via `PatternDimension`): Shimmer, Flames, Streaks, Waves, Sparks are FBM-noise fields shaped by smoothstep windows; **Glint** (`GenerateGlint`) replicates the original reference's aesthetic — a black canvas with 14 tiny Gaussian specks placed by a fixed-seed RNG (`Random(20260802)`), with wrap-around distance (`dx = min(|Δu|, 1−|Δu|)`) so the scroll never shows a seam. (The reference mod ships 47 lit texels on 1024×512; Glint is our square deterministic equivalent.)

**Tileability**: every noise built-in is made tileable by cross-blending the four period-shifted copies with **per-axis** periods (`TileableFbm` inside `GeneratePattern`) — most patterns stretch U and V differently, so a single shared period would not wrap both axes:

```
value = S(0,0)(1−wx)(1−wy) + S(−Px,0)wx(1−wy) + S(0,−Py)(1−wx)wy + S(−Px,−Py)wx·wy
```
