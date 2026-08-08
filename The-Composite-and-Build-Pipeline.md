# The Composite and Build Pipeline

This page documents how texture edits are modeled as layers, how the compositor produces final RGBA buffers, and how the build turns those buffers into a Penumbra overlay mod — plus the preview cache that shows the same result live.

## The layer model

`DTextures/Data/TextureLayer.cs` defines the abstract base `TextureLayer`: an `Enabled` flag, a `LayerType` discriminator, and JSON (de)serialization. `TextureLayer.Load` skips unknown layer types with a warning so future kinds stay forward-compatible, and **drops** legacy hair decal layers (`HairHighlightMode`/`HairColorset` from older saves) — decals on hair were removed because card hair shares/mirrors texture regions between strands.

Two concrete layer kinds exist:

- **`DecalLayer`** (`DTextures/Data/TextureLayer.cs`) — a decal image stamped onto a target texture. Fields cover flat placement (`PosU/PosV` center in normalized UV, `ScaleX/ScaleY` relative to the target's dimensions, `RotationDeg`, `FlipX/FlipY`, `Opacity`), colorset mode (`IdRemap` with `PaletteColors`/`PaletteRows`, `AlphaThreshold`), diffuse tint mode (`TintEnabled`/`TintColors`, index-parallel to the palette), material effects (`NormalSmooth`, `Finish`/`FinishRoughness`/`FinishSpecScale`, `EffectScale`; `HasMaterialEffects` is true when `NormalSmooth > 0 || Finish != Keep`), surface projection (`Surface`, anchor/normal, `WorldWidth/WorldHeight` in meters, `SurfacePart`, `SurfaceLimitToPart`, `SurfaceAttributes`, `SurfaceShapes` — see [[Surface Projection and Decal Baking]]), and extraction state (`Extracted`, source footprint rectangle, fill pair/blend, `PreExtractionSource`). The image comes either from the decal library (`DecalId`) or a per-dTexture temp file (`LocalImageFile`).
- **`HairShineLayer`** (`DTextures/Data/HairLayers.cs`) — global surface controls for a hair material, applied to the hair mask texture's channels (R specular power, G roughness, B subsurface thickness, A ambient occlusion) as per-channel scales plus a roughness offset. Applied by `HairAdjust.ApplyShine` from the compositor.

Layers are organized as **per-texture stacks**: the dTexture's data maps each texture game path to a `List<TextureLayer>`, applied in list order.

## `TextureCompositor.CompositeFull`: one code path for preview and build

`ModGeneration/TextureCompositor.cs`. The full per-texture composite a build writes (minus BC7 compression) is:

1. `Composite` — the texture's **own layers**, in stack order: `DecalLayer` via `ApplyDecal`, `HairShineLayer` via `HairAdjust.ApplyShine`; disabled layers and unknown types are skipped. With no enabled layers the pristine buffer is returned as a clone.
2. `CompositeSiblingEffects` — decal layers *from the material's other textures* replay their footprints onto this texture (a normal or mask map), applying each layer's material effect instead of its colors. Placement is fully UV-normalized, so resolution differences between siblings do not matter.

`CompositeFull` is the **one sequence shared by the mod build** (`OverlayModManager.BuildAndWriteAsync`) **and the preview cache** (`CompositePreviewCache.StartBuild`), so previews stay pixel-identical to built files *by construction* — there is no second implementation to drift. The discovery of what to include is likewise shared through `ModGeneration/CompositePlanner.cs`:

- `FindTextureOwner` — which source material's shader exposes a given texture path.
- `SiblingEffectTargets` — for every texture stack containing enabled layers with material effects, the owning material's other Normal/Mask textures, with only the layers whose effect touches that slot (`NormalSmooth > 0` for Normal, `WantsMaskEffect` for Mask), aggregated per target.
- `OverlayCompanionTargets` — pairs of body-skin-family source materials (body plus added overlay parts such as nails) where one's enabled surface decal footprint touches the other's mesh (`SurfaceDecalBaker.FootprintTouches`); the *same* layer objects reproject onto the overlay's own mesh through the normal decal path, in full color, so a tattoo continues seamlessly across the seam with one source of truth — no duplicate layers to keep in sync. Materials sharing the same diffuse are already one canvas via `ModelUvReader.GetBodyMesh` and are skipped here.

### Flat decal application: `TextureCompositor.ApplyDecal`

For non-surface layers the order of operations is: load (cached decode — `LoadDecal` keys on file path + last-write ticks, holds up to 8 entries, and hands each caller a fresh mutable copy), **flips** in the decal's own space (`ApplyFlips`), **resize** to

```csharp
width  = Math.Max(1, (int)Math.Round(layer.ScaleX * scale * target.Width));
height = Math.Max(1, (int)Math.Round(layer.ScaleY * scale * target.Height));
```

(where `scale = max(0.01, EffectScale)` for effect replays, else 1), then **rotation**, then placement. Colorset decals resize with `KnownResamplers.NearestNeighbor` — bilinear resampling invents blend colors at edges, and every pixel must nearest-map to one of the extracted palette colors; other decals use ImageSharp's default resampler and get `ImageFilters.SharpenPremultiplied(…, 0.6f)` when the shrink exceeded 2× (`sourceWidth > 2 * decal.Width`). Rotation grows the canvas, so the (possibly rotated) decal is centered on the target UV position:

```csharp
var x = (int)Math.Round(layer.PosU * target.Width  - decal.Width  / 2f);
var y = (int)Math.Round(layer.PosV * target.Height - decal.Height / 2f);
```

Surface layers instead go through `SurfaceDecalBaker.Bake` after the flips, requiring the material's mesh; without mesh geometry the layer is skipped with a warning.

### `ApplyColorDecal`: RGB-only blending

Each decal pixel is tinted (`DecalQuantizer.ApplyTint`) and alpha-blended into the target with `alpha = sample.A/255 · opacity` — **RGB only**:

```csharp
pixel.R = LerpByte(pixel.R, sample.R, alpha);
pixel.G = LerpByte(pixel.G, sample.G, alpha);
pixel.B = LerpByte(pixel.B, sample.B, alpha);
```

The target's alpha channel is deliberately preserved because it can carry material data (skin textures) and must survive the stamp — which rules out ImageSharp's `DrawImage`, since it composites alpha too. Soft edges stay soft; the layer's alpha threshold gates only palette extraction (and id-remap stamping), not color blending.

`ApplyIdRemap` is the flat colorset counterpart: pixels at or above `AlphaThresholdByte` nearest-map to the palette (`DecalQuantizer.NearestIndex`) and stamp their claimed colorset row into the id-map texel (`IdMapTexel.StampRow`, or `StampGradient` for gradient pairs). `EraseExtractedFootprint` fills an extracted decal's original id-map footprint with the surrounding garment's dominant pair / median blend, using the extraction stamp's full alpha footprint (content plus erase halo) so no fringe speckle survives.

### Material effects on sibling textures: `TextureCompositor.ApplyEffectPixel`

The per-texel effect shared by flat replays (`ApplyFlatEffect`) and surface bakes. A sample below the layer's alpha threshold does nothing. Otherwise:

- **Normal slot** with `NormalSmooth > 0`: the normal map is blended toward flat —

  ```csharp
  pixel.R = LerpByte(pixel.R, 128, layer.NormalSmooth);
  pixel.G = LerpByte(pixel.G, 128, layer.NormalSmooth);
  ```

  RG 128/128 is the neutral tangent normal; a printed-on decal usually wants the cloth bump detail under it smoothed away.
- **Mask slot** with `WantsMaskEffect`: `FinishMapping.ApplyToMaskPixel` (`ModGeneration/FinishMapping.cs`) writes the finish roughness byte — `MaskRoughnessByte(EffectiveRoughness(layer))`, optionally inverted — into the configured mask channel (default G; channel index and inversion are runtime-tunable because the mask channel semantics are empirical), and optionally scales R by the spec multiplier. Presets: Matte = (roughness 0.85, spec ×0.4), Glossy = (0.12, ×1.2).

## The build: `OverlayModManager`

`OverlayModManager` orchestrates generated overlay mods. It is one class split by concern: `ModGeneration/OverlayModManager.cs` (state, services), `OverlayModManager.BuildPipeline.cs` (this section), `OverlayModManager.AnimatedHair.cs` (the conversion build — [[The Animated Effect]]), and `OverlayModManager.PenumbraSync.cs` (staying in sync with changes made inside Penumbra — [[Mod Lifecycle and Penumbra Sync]]).

### `Apply`: threading and plan

`Apply(dTexture)` gathers all source inputs on the calling (framework) thread in `PrepareBuild` — material edits, texture jobs (one per texture with enabled layers, or with an extraction-redirected source that must ship even when disabled), sibling-effect jobs, overlay companion jobs, animated-hair conversions — so the background phase needs no further IPC. Compositing and BC compression then run in a background task (`BuildAndWriteAsync`), and registration hops back to the framework thread. An empty plan for an *existing* mod is a deliberate cleanup commit (deletes stale files); an *accidentally* empty result — every job failed to decode — never commits, so it cannot wipe a previously good mod.

### Captured pristine sources

The compositor must always start from the **pristine** source texture captured when the layer was added — a build-time resolve would return the plugin's own previously generated file and compound the bake. `GetOrCaptureTextureSource` implements this:

- A stored capture is used if it is not poisoned; empty string means vanilla, null means unknown.
- A capture is **poisoned** and dropped for recapture when it points into any generated overlay (`IsGeneratedModFile`) or its file no longer exists (a removed/updated source mod — decoding would silently fall back to vanilla and downgrade a hi-res base).
- A fresh Penumbra resolve is accepted only if it is not a generated-mod file; when the plugin's own mod already owns the resolution, recovery searches the recorded source mods' own file trees (`ModFileLocator.Find`).
- Successful captures are persisted (`TextureSourcePaths`).

`IsGeneratedModFile` checks two ways: by directory identity against every dTexture's tracked `OutputModDirectory` (this catches a mod the user renamed away from the `DTM_` prefix — a real poisoning vector where the mod's own baked output was captured as "pristine" forever), and by the `DTM_` directory-name prefix under the Penumbra mod root as a fallback for mods not yet tracked.

The same exclusion exists at the byte level in `SourceFileProvider.IsUsable` (`ModGeneration/SourceFileProvider.cs`): a path is usable as a source only when it is a rooted, existing file **outside any generated overlay mod** — not just the one explicitly excluded for the current build. The reason is recorded in the code: a vanilla-based source (e.g. a tail) records no actual file, so after a build the live resolve returns the plugin's own *converted* material; classifying from it flipped the whole UI into the wrong mode (observed 2026-08-02: the converted tail listed as colorset gear with id-map controls and a gray untextured viewport). `SourceFileProvider` also caches file bytes for 2 s to collapse the repeated resolves one preview rebuild performs.

Texture decoding itself is `TextureIO.Load` (`ModGeneration/TextureIO.cs`): a rooted on-disk `.tex` decodes via Lumina's `GetFileFromDisk<TexFile>`, plain image files via ImageSharp (mods occasionally ship PNGs), otherwise vanilla game data by game path; `TexFile` output is BGRA and is swizzled to RGBA.

### Compression and the generated mod

In `BuildAndWriteAsync`, each texture job decodes its source, runs `compositor.CompositeFull`, and compresses via **Penumbra IPC**: `penumbra.ConvertTextureData(rgba, width, outFile, TextureType.Bc7Tex)` — the plugin ships no compressor of its own. Animated-hair companion textures follow the same pattern, except the id map and generated effect patterns are written as `TextureType.RgbaTex` (uncompressed) because the id map carries exact colorset routing bytes.

The mod itself lives under the Penumbra mod root in a directory named `DTM_<incognito>` (`ModDirectoryName`; `GeneratedModPrefix = "DTM_"`), written through `ModWriter.StartBuild` / `WriteFile` / `PrepareFile` / `Commit` (`ModGeneration/ModWriter.cs`) — the build writes into a temporary sibling directory, and the commit either moves the whole directory into place (fresh mod) or swaps files into the existing mod one by one, retrying with backoff on files the game still holds open, the commit stamps the mod name (`DTM - <dTexture name>`) and plugin version into `meta.json`/`default_mod.json`, and files not written by this build are deleted. Registration (`RegisterOrReload`) adds or reloads the mod in Penumbra, sorts it under `DynamicTextureManager/…`, and re-ensures enabled state and priority (`config.OverlayPriority`) on **every** apply — a failed or reverted setting would otherwise leave the mod built but invisible forever. The final redraw is `RedrawAll`, not just the player: body skin textures are shared, and any other actor referencing the same file (retainers, synced players) keeps the old resource alive so it never reloads.

### Auto-rebuild and lifecycle sync

Debounced auto-rebuild after edits, reaction to mods deleted or renamed inside Penumbra, orphan handling, and the enable-state/priority plumbing all live in `OverlayModManager.PenumbraSync.cs` and have their own page: [[Mod Lifecycle and Penumbra Sync]].

## The preview cache: `CompositePreviewCache`

`Services/CompositePreviewCache.cs` holds, per (dTexture, texture path) — plus an optional *exclude-layer* variant — the decoded pristine source and the fully composited result: exactly what a build would write minus the BC7 compression.

- **Keying**: `Key(Guid Id, string Path, DecalLayer? Exclude)` — the path compares case-insensitively; the exclude layer compares **by reference** (a layer's identity, not its mutable values). The exclude variant is the placement base of a decal currently being dragged, composited without that layer so its previously baked copy cannot ghost under the live preview.
- **Debounced background composites**: entries are marked stale by `Invalidate` (on any dTexture change event, or targeted per path). `Get` — draw-thread only — starts a rebuild once an entry has been stale for 500 ms (`DebounceMs`); a brand-new entry skips the debounce. `StartBuild` gathers inputs on the framework thread (source capture is Penumbra IPC; mesh reads are cached; sibling-effect and overlay-companion discovery is skipped entirely unless some layer actually has material effects / more than one body-family source exists), then decodes and composites in `Task.Run` via the same `CompositeFull` as the build.
- **Pristine decode reuse**: the decoded source is kept and reused as long as `PristineDiskPath` and `PristineStampTicks` (the file's last-write ticks) are unchanged — during slider editing only the composite is redone, not the BC decode.
- **Entry versioning**: every buffer change bumps `Entry.Version`; `Get` compares it against `WrapVersion` and, on mismatch, disposes and recreates the Dalamud texture wraps (`PristineWrap`, `CompositedWrap`) from the raw buffers — the version counter is what drives GPU re-uploads, and consumers can use it to invalidate their own derived data.
- **Bounds**: at most 16 entries (`MaxEntries`; sized for body diffuse + id map, their exclude variants, and one overlay-part diffuse per added overlay source), LRU-evicted by `LastUsedMs`; a deleted dTexture drops all its entries and wraps.
