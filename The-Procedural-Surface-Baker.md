# The Procedural Surface Baker

How the fur/scales/pattern layer generates a full-body coat. Implementation: `ModGeneration/ProceduralSurfaceBaker.cs`, `ModGeneration/SurfaceFlowField.cs`, `ModGeneration/ProceduralFields.cs`; layer data in `DTextures/Data/ProceduralSurfaceLayer.cs`.

## Pipeline

The bake runs in three stages per texture:

1. **Field rasterization** — every editable triangle of the bind-pose mesh is rasterized in texture space, writing per-texel planes: world position, normal, flow potential, paint weight, texels-per-meter density, and the parameterization coordinates described below. Single-threaded, deterministic; results are cached per mesh keyed on the layer's `ContentHash()`.
2. **Generator evaluation** — a `Parallel.For` over rows evaluates the chosen generator per covered texel into height, albedo blend and coverage. Pure per-texel math, so parallel scheduling cannot change the output.
3. **Composition** — the diffuse blends RGB only (skin alpha carries material data), the normal derives from the height field by central differences and whiteout-blends over the existing normal, and the mask writes roughness (plus optional cavity behind a config toggle). Relief amplitude is absolute (millimeters via **Depth**), deliberately decoupled from feature size.

A 4-ring gutter dilation extends every field past UV island borders so bilinear sampling and mip generation never bleed seams.

## Three parameterizations, one per pattern class

The hard-won core lesson: **cross-fading suits noise, never cells.**

- **Fur** — blended *surface charts*: geodesic parallel-transport unfoldings from farthest-point seed vertices, cross-faded top-3 per texel with per-vertex quality damping near high-stretch regions. Fur is a noise field, so blending charts hides seams without artifacts.
- **Scales** — one rigid frame per UV island (`ComputeIslandFrames`): union-find over quantized UV corners groups triangles into islands, each carrying a single area-weighted flow-aligned frame. Cellular patterns can never blend or switch frames — blending ghosts the plates, switching stripes them — so every island is one rigid lattice everywhere, face included.
- **Skin patterns** — world-space 3D noise (`ProceduralFields`: seeded value noise, fBm, domain warp). Evaluated at surface positions it needs no parameterization at all and cannot show seams.

## Body flow

Strand and stripe direction follows a *natural flow field* (`SurfaceFlowField.NaturalFlow`): a multi-source Dijkstra from each connected component's crown (top vertices) over the position-welded vertex graph yields a geodesic potential, normalized as `crownDistance − crownY` so it approximates world descent. Its gradient combs fur down the neck, torso and each limb. Near canvas junctions (the neck) the potential blends to plain `−Y` height so the body and face — separate meshes with separate crowns — agree on stripe phase.

The Dijkstra is tie-stable and adjacency lists are sorted: identical inputs walk identical paths, part of the byte-identical build guarantee.

## Body and face as one canvas

The face travels inside the Body source ([[Sources]]) and bakes with the same layer. Cross-race faces (a face model from another race code worn on this body) are aligned by inverting the racial deformer's neck-bone (`j_kubi`) matrix from the game's `human.pbd` before rasterization, so world-space patterns land where the head actually renders.

## Color model

The base is the skin texture; the coat multiplies in the character's **hair color** (captured on the framework thread, Glamourer included), and the **highlight color** enters only through markings. Marking edges are strand-dithered — the boundary is pushed through the height field so single strands flip color, reading as grown fur rather than a painted edge. With highlights disabled in the character, a lightened main color stands in.

## Painting

Coverage erasing and painted markings are lists of world-space dabs (`CoverageDab`: position, radius, strength, restore flag) stored on the layer in stroke order. They evaluate against world positions during rasterization, so one painted stroke applies to every canvas the coat covers — body, face, and companions alike. Coverage removal thins the coat (strands drop out by height) before it fades, so edges look like shorter, sparser fur instead of translucent fur.

## Companions and the body mirror

`CompositePlanner` replays the procedural layer onto every body-family texture set: the face, split body canvases, and **body mirrors** — the vanilla-compat body material (e.g. a bibo-based body's `_a` set) that gear-embedded skin patches render with. Mirrors bake through the *unmodded* SmallClothes models (`ModelUvReader.GetBodyMesh` falls back to the vanilla set when the resolved body models don't reference the material), which is the UV layout every gear skin patch maps into — the same compatibility scheme body mods themselves use. Relief targets get the same treatment so the coat's normal and mask reach every set. Overlay parts (nail plates) are deliberately excluded: fur belongs on the skin around a fingernail, never on the plate.

## Determinism and caching

Everything is seeded integer-avalanche hashing — no library RNG anywhere. The bake is a pure function of `(layer.ContentHash(), mesh, size, character colors)`, cached in a `ConditionalWeakTable` per mesh so diffuse, normal and mask replays share one generation and preview equals build by construction ([[The Composite and Build Pipeline]]).
