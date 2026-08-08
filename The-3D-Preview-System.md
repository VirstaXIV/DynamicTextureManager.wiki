# The 3D Preview and Composite Preview System

## The viewport rasterizer

`UI/Panels/DecalViewport.cs` is a **software rasterizer running on the ImGui draw thread**: no GPU pipeline, no game hooks. It renders the selected material's mesh in its bind pose — the exact space the decal bake works in — into a fixed 768×768 RGBA framebuffer (`RenderSize = 768`) with a float depth buffer, both preallocated once and reused (`_renderRgba`, `_renderDepth`) so drag-time re-renders don't churn the large-object heap. The result is published as a Dalamud texture wrap (`PresentFrame`).

**Shared framebuffer/depth**: `DecalViewport.Render` rasterizes the primary mesh and then every `ViewportOverlay` (overlay body parts, or the other materials of a multi-material hairstyle, each with its own composited texture) into the **same** framebuffer and depth buffer, so occlusion between all meshes is correct. Overlays are strictly additive — with none bound the render is byte-identical to the single-mesh path.

**Editable-first two-pass split**: the primary mesh renders in two passes — editable geometry first, then dimmed context geometry (other materials of the model set, shown gray for orientation only). Every pixel the editable pass touches is flagged in `_editableTouched`; the dimmed pass may never claim a flagged pixel, *even when its true depth is marginally closer*. This exists because editable and context geometry frequently sit almost exactly coincident (e.g. a piercing accessory nearly touching the skin beneath), and a plain depth test lets floating-point noise decide the winner per pixel — flickering a decal into fragments. Overlay meshes skip context triangles entirely (`skipContext: true`) and depth-test normally against what the primary drew. Dimmed pixels never sample textures at all (their UVs belong to a texture this pass never loaded) and render flat gray `190/255 × 0.4`.

**Hair cutout**: hair renders as alpha-tested cutout cards — a texel whose composited-normal alpha is `< 96` writes neither depth nor color, so the empty regions of a card cannot occlude the cards behind it. Only editable geometry is tested (context has no loaded texture). Soft edges render hard; true transparency sorting is out of scope — the same trade-off as the game's own cutout pass.

## Hair shading

For hair, `ViewportShading.Diffuse` carries the composited **normal** map (hair has no diffuse). Per pixel, `DecalViewport.SampleAlbedo`:

```
albedo = lerp(mainColor², highlightColor², normal.B / 255)   // customize colors are squared RGB in the game's cbuffer
albedo *= hairAoCurve[hairMask.A]                            // normalized-AO shading, see below
```

**AO curve = the build's curve**: the shipped companion mask multiplies the in-game diffuse by strand AO normalized around its own mean (`AnimatedHairBuilder.BuildCharMaskRgba`), so the preview must shade with the *same* curve — multiplying by absolute AO visibly muted the whole style versus the game. `DecalViewport.HairAoCurve` builds one 256-entry LUT per mask instance (cached in a `ConditionalWeakTable`):

```
mean     = max(1, Σ mask.A / pixelCount) / 255
table[a] = ( min(1, (a/255)/mean) ^ 0.75 )²
```

— identical math to the build transform's B channel.

Directional light is `light = 0.35 + 0.65 × |dot(N̂, eye)|`.

**Live specular**: a cheap view-based specular from the hair mask makes the Shine sliders (`ModGeneration/HairAdjust.ApplyShine`, which scales mask R/G/B/A) respond in the preview instead of only after an in-game build:

```
glossiness = 1 − mask.G/255
spec  = facing^(6 + glossiness × 58) × (mask.R/255) × 0.45
color += (230,230,230) × spec
```

## The animated glow in preview

`DecalsTab.UpdateViewportShading` constructs a `ViewportEffect` for converted hair: the cached pattern pixels (`EffectPatternCache.Get`, `ModGeneration/EffectPatternCache.cs` — same source selection as the build, resampled square for the sampler; the build ships the original data), the scroll/tiling values, and a **display-domain** color:

```
DisplayColor = sqrt(clamp(EffectColor × EffectIntensity, 0, 1))   // per channel
```

— the root of the stored squared colorset color, the same conversion the hair colors get. This is correct because the shader squares the pattern sample and multiplies by the linear emissive, which reduces to `DisplayColor × sample` in the display domain (shader-verified, restated at `ViewportEffect` and `PresentFrame`).

**No re-rasterization for animation**: during rasterization the renderer only *records*, per surviving pixel write, the highlight blend (`normal.B/255`, or `1` under full coverage) into `_effectBlend` and the UV into `_effectUv` — every pixel write updates them, so occlusion between meshes stays correct. `CollectEffectPixels` compacts the pixels with `blend > 0.01` into a list. Each animation frame (throttled to 1/30 s), `DecalViewport.PresentFrame` copies the cached base render and composites only the emissive on top, unlit like in-game emissive:

```
offset = t_seconds × (ScrollU, ScrollV)                     // t = ImGui.GetTime(); approximates the in-game timebase
sample = bilinearWrap(pattern, uv × (TilingU, TilingV) + offset)   // DecalViewport.SampleEffect — bilinear like g_SamplerCatchlight
add    = DisplayColor × 255 × blend × sample                 // added, clamped to 255
```

The exact UV/scroll/tiling math of the shader; the mesh never re-rasterizes for animation.

**Full coverage parity**: `DecalsTab.EffectFullCoverage` runs `AnimatedHairBuilder.IsFlatHighlightChannel` on the same composited normal the build uses (cached per entry version), so the preview glows exactly where the built id map routes — whole piece for tails, highlight areas otherwise.

## Interactive degradation

Re-rasterizing 768² every frame during camera drags tanked game fps, and a fixed 30 fps cadence let a dense modded hairstyle eat the whole frame budget. `DecalViewport.DrawContent` therefore self-paces:

- A camera change (orbit/pan/zoom) marks `_lastCameraChange`; the viewport counts as interacting while `now − _lastCameraChange < 0.15 s`.
- Interactive renders run at **half resolution** (`RenderSize / 2` = 384) and are spaced by the previous interactive render's own measured cost: `interval = max(1/30 s, 3 × lastInteractiveCost)` — a heavy mesh gets fewer preview updates per second instead of a blockier image or a tanked game framerate.
- A final **full-resolution** render lands once interaction ends (`_fullResPending`). The effect buffers are always allocated at full capacity so a half-res render never shrinks what the following full-res render needs.

## Preview/build parity as a design rule

The same code paths produce the preview and the shipped files:

- **One compositor**: `Services/CompositePreviewCache.cs` holds, per texture, the decoded pristine source and the fully composited result via `TextureCompositor.CompositeFull` — "exactly what a build would write minus the BC7 compression". `OverlayModManager.BuildAndWriteAsync` calls the same `CompositeFull` on the same inputs. Rebuilds are debounced (500 ms) in the background; wraps are created lazily on the draw thread; an `excludeLayer` variant composites *without* the decal currently being dragged so its already-baked copy cannot ghost at the old position.
- **One projection**: the viewport's live decal rendering uses `SurfaceDecalBaker.ComputeSurfaceProjection` (curvature-following, walk-radius-gated) — the same computation the bake uses, so the live preview matches the built texture, including how the decal wraps on curved surfaces and continues onto companion meshes.
- **One set of companion transforms**: the "Generated" thumbnails row (`DecalsTab.EnsureGeneratedPreviews`) derives the four shipped animated-effect companions from the *same composited buffers* the cache holds, via the *same* `AnimatedHairBuilder.BuildNormalRgba` / `BuildIdRgba` / `BuildCharMaskRgba` transforms and the same pattern pixels — regenerated only when `(material, normal version, mask version, pattern selection, fullCoverage)` changes. What the thumbnails show is what ships.
- **Change detection**: `DecalsTab.UpdateViewportShading` folds every shading input (composited-buffer versions, row colors, hair colors, skin tone, mask version, overlay hash, effect record) into a `ShadingKey`; the viewport re-renders only when something actually changed. `ViewportEffect` compares its pattern array by reference, so pattern caching (`EffectPatternCache.Get`) must return the same instance for the same selection — and does.
- **Preview colors**: for converted hair, `DecalsTab.HairPreviewColorsPacked` previews the conversion's own colorset colors (via `ColorsetColorDomain.EffectiveAnimatedColors` — the character's live colors squared, unless overridden) rooted back to display domain by `PackSqrt`; for unconverted hair, disabling the character's highlights collapses the preview highlight color to the main color, matching the game's behavior.

## Paint mode and baked-normal shading

Two additions to the viewport (`DecalViewport`):

- **Paint mode** replaces the placement bindings with an editor-style tool column (brush, geodesic line tool, eraser/regrow inverse brushes, per-stroke undo/redo). Strokes are world-space dabs stored on the procedural layer — see [[The Procedural Surface Baker]] — and picking runs through `TryPickAny`, which tests the primary mesh *and* the overlay meshes, so brushes land on the head while the face renders as an overlay. The line tool paths along the mesh's welded-vertex graph (`SurfaceFlowField.GeodesicPath`) and bridges straight across mesh gaps such as the neck.
- **Baked-normal shading**: the rasterizer perturbs its lighting normal by sampling the composited normal map through each triangle's tangent frame, so relief (a coat's **Depth**, decal normal smoothing) is visible live without building.
