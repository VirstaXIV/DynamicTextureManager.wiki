# The Procedural Surface Baker

How the fur/scales/pattern layer generates a full-body coat. The implementation is one static class split into one file per stage:

- `ModGeneration/ProceduralSurfaceBaker.cs` — the entry point (`Bake`) and the generation cache
- `ModGeneration/ProceduralSurfaceBaker.Rasterizer.cs` — stage A: per-texel surface fields
- `ModGeneration/ProceduralSurfaceBaker.IslandFrames.cs` — the per-UV-island rigid frames cellular patterns use
- `ModGeneration/ProceduralSurfaceBaker.Generators.cs` — stage B: the fur/scales/pattern/markings kernels
- `ModGeneration/ProceduralSurfaceBaker.Compose.cs` — stage C: writing diffuse, normal and mask output
- `ModGeneration/SurfaceFlowField.cs` and `SurfaceFlowField.Charts.cs` — the geodesic machinery ([[The Flow Field]])
- `ModGeneration/ProceduralFields.cs` — deterministic noise primitives (2D and 3D)
- Layer data in `DTextures/Data/ProceduralSurfaceLayer.cs`; `MarkingPatternImage.cs` carries a resolved custom markings image (intensity = luminance × alpha; its file stamp keys the bake cache so edits on disk regenerate).

## Pipeline

The bake runs in three stages per texture:

1. **Field rasterization** (`RasterizeFields`) — every editable triangle of the bind-pose mesh is rasterized in texture space, writing per-texel planes (`SurfaceFields`): world position, normal, flow potential, paint weight, texels-per-meter density, and the parameterization coordinates described below. Where several triangles share a UV region the sample with the larger weight wins, tie-broken by triangle order — deterministic by construction, and the reason this stage is deliberately single-threaded. Results feed the generator; the whole generation is cached per mesh keyed on the layer's `ContentHash()`.
2. **Generator evaluation** (`Generate`) — a `Parallel.For` over rows evaluates the chosen generator per covered texel into height, albedo blend and coverage (`GeneratedFields`). Pure per-texel math, so parallel scheduling cannot change the output. The planes are kept deliberately compact — coverage quantized to a byte, height to 16 bits, color packed — because a 4K body texture is 16.7M texels and these live in the cache (two entries per mesh: the diffuse resolution plus one differently-sized sibling).
3. **Composition** (`ComposeDiffuse` / `ComposeNormal` / `ComposeMask`) — the diffuse blends RGB only (skin alpha carries material data) and darkens crevices by the cavity amount so relief reads before lighting; the normal derives from the height field by central differences and whiteout-blends over the existing normal; the mask writes roughness (plus optional cavity behind a config toggle). Relief amplitude is absolute (millimeters via **Depth**), deliberately decoupled from feature size.

A 4-ring gutter dilation (`Dilate`) extends every field past UV island borders so bilinear sampling and mip generation never bleed seams. It is gated on the rasterizer's own coverage plane, so legitimate zero-coverage texels *inside* the canvas (the skin between spots) are never inflated.

## Three parameterizations, one per pattern class

The hard-won core lesson: **cross-fading suits noise, never cells.**

- **Fur** — blended *surface charts* (`SurfaceFlowField.Charts.cs`): geodesic parallel-transport unfoldings from farthest-point seed vertices. The rasterizer ranks charts per triangle by summed vertex weight (chart quality over squared distance to the chart seed) and interpolates the top three charts' flat coordinates and cross-fades per texel, with per-vertex quality damping near high-stretch regions (the cut locus, where an unfolding tears). Fur is a noise field, so blending charts hides seams without artifacts.
- **Scales** — one rigid frame per UV island (`ComputeIslandFrames`): union-find over quantized UV corners groups triangles into islands, each carrying a single area-weighted flow-aligned frame (`IslandFrame`: along/across directions in texel space, meters-per-texel, a per-island pattern offset; mirrored islands flip with the parametrization). Cellular patterns can never blend or switch frames — blending ghosts the plates, switching stripes them — so every island is one rigid lattice everywhere, face included.
- **Skin patterns** — world-space 3D noise (`ProceduralFields`: seeded value noise, fBm, domain warp, Worley). Evaluated at surface positions it needs no parameterization at all and cannot show seams.

Small companion canvases (the face) skip charts entirely and live in the shared **world frame** — a cylinder around the body's vertical axis, identical on every canvas. Near the body axis that frame *is* a good flow chart, and it makes the face match the body at the junction by construction. Every canvas also carries a `SeamBlend` plane (1 in the interior, falling to 0 at the mesh's top open boundary — the neck ring) over which directional patterns fade to the world frame, so separate canvases meet with the same pattern phase at their junction.

## The generator kernels

`ProceduralSurfaceBaker.Generators.cs`, one evaluator per pattern class:

- `EvaluateFur` — strand-level noise along the flow coordinates; coverage removal thins the coat by height so edges read as shorter, sparser fur.
- `EvaluateScales` — cellular plates in the island frame.
- `EvaluatePattern` — the skin-pattern styles over 3D world noise.
- `EvaluateMarkings` / `EvaluateCustomMarkings` — the marking mask: built-in shapes, or a custom pattern image sampled with wrap through `SampleWrapped` (bilinear, tiles over the unbounded frame) and cut at the **Amount** threshold with a smooth band.

## Body flow

Strand and stripe direction follows the natural flow field: geodesic descent from each connected piece's crown over the position-welded vertex graph — down the torso *and* down each limb regardless of bind pose. The mechanics (transport walks, body flow, boundary distance, chart construction) have their own page: [[The Flow Field]].

## Body and face as one canvas

The face travels inside the Body source ([[Sources]]) and bakes with the same layer. Cross-race faces (a face model from another race code worn on this body) are aligned by inverting the racial deformer's neck-bone (`j_kubi`) matrix from the game's `human.pbd` before rasterization, so world-space patterns land where the head actually renders (`ModelUvReader.FaceAssembly.cs`, [[Models, UVs and Race Paths]]).

## Color model

The base is the skin texture; the coat multiplies in the character's **hair color** (captured on the framework thread, Glamourer included), and the **highlight color** enters only through markings. Marking edges are strand-dithered — the boundary is pushed through the height field so single strands flip color, reading as grown fur rather than a painted edge. With highlights disabled in the character, a lightened main color stands in.

## Painting

Coverage erasing and painted markings are lists of world-space dabs (`CoverageDab`: position, radius, strength, restore flag) stored on the layer in stroke order. `ComputePaintMask` evaluates them per vertex in stroke order — paint dabs take the max value, restore dabs peel it back, each with a smooth falloff band — and `ComputeRegionWeights` folds the erase mask (and the face's coverage slider) into per-vertex weights. Because dabs are world-space, one painted stroke applies to every canvas the coat covers — body, face, and companions alike. Coverage removal thins the coat (strands drop out by height) before it fades, so edges look like shorter, sparser fur instead of translucent fur.

## Companions and the body mirror

`CompositePlanner` replays the procedural layer onto every body-family texture set: the face, split body canvases, and **body mirrors** — the vanilla-compat body material (e.g. a bibo-based body's `_a` set) that gear-embedded skin patches render with. Mirrors bake through the *unmodded* SmallClothes models (`ModelUvReader.GetBodyMesh` falls back to the vanilla set when the resolved body models don't reference the material), which is the UV layout every gear skin patch maps into — the same compatibility scheme body mods themselves use. Relief targets get the same treatment so the coat's normal and mask reach every set. Overlay parts (nail plates) are deliberately excluded: fur belongs on the skin around a fingernail, never on the plate.

## Determinism and caching

Everything is seeded integer-avalanche hashing (`ProceduralFields.Hash01`) — no library RNG anywhere. The bake is a pure function of `(layer.ContentHash(), mesh, size, character colors, marking pattern stamp)`, cached in a `ConditionalWeakTable` per mesh (`GetOrGenerate`) so diffuse, normal and mask replays share one generation and preview equals build by construction ([[The Composite and Build Pipeline]]).
