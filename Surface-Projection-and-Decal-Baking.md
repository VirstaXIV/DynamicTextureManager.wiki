# Surface Projection and Decal Baking

This page documents how DynamicTextureManager projects a flat decal image onto curved game geometry and bakes the result into texture space. All code lives under `DynamicTextureManager/ModGeneration/`; the entry point is `SurfaceDecalBaker.Bake` (`ModGeneration/SurfaceDecalBaker.cs`).

## The problem: flat projection stretches on curved surfaces

A surface decal is defined by an anchor point on the bind-pose mesh, a surface normal at that anchor, a rotation, and a physical size in meters (`DecalLayer.AnchorX/Y/Z`, `NormalX/Y/Z`, `RotationDeg`, `WorldWidth`, `WorldHeight` in `DTextures/Data/TextureLayer.cs`).

The naive approach — project every vertex onto the flat tangent plane at the anchor — is only exact infinitesimally close to the anchor. On curved body parts (limbs, torso) the flat-plane distance between two surface points is shorter than the distance along the surface, so the decal increasingly stretches the farther a point lies from the anchor. This is what made tattoos look warped or broken on surfaces that look flat but are actually curved (2026-07 investigation, recorded in the `ComputeSurfaceProjection` remarks). The fix is to measure displacement *along the surface* instead.

## Curvature-following projection: `SurfaceDecalBaker.ComputeSurfaceProjection`

The projection assigns each mesh vertex a 2D coordinate `Local[i]` in the decal's plane (world units along the decal's tangent/bitangent axes) plus a `Reached[i]` flag, by walking outward from the anchor over the mesh surface.

### The vertex graph

The walk runs over the position-welded vertex adjacency graph built by `MaterialMesh.GetOrBuildAdjacency` (`ModGeneration/MaterialMesh.cs`):

- Vertices are welded by position at 0.1 mm resolution — the weld key is `(round(x·10000), round(y·10000), round(z·10000))` — so UV-seam vertex duplicates collapse into one canonical vertex and the walk crosses seams as one continuous surface.
- Canonical vertices are connected along every triangle edge, **including non-editable context triangles** (geometry from other materials of the model set), so the walk sees the true connectivity of the underlying body even though only editable triangles are ever painted.
- The adjacency is built lazily once per mesh and reused for every decal placed on it.

### Seed

`NearestVertex` finds the raw vertex closest to the anchor by straight-line (squared Euclidean) distance, which is then canonicalized. The seed's initial values:

```
toSeed     = Positions[seedCanonical] − anchor
seedDist   = |toSeed|                       // if > maxWalkDistance: empty projection
planarSeed = toSeed − normal · dot(toSeed, normal)
Local[seed]     = ( dot(planarSeed, tangent), dot(planarSeed, bitangent) )
Tangent[seed]   = tangent
Bitangent[seed] = bitangent
```

i.e. the seed starts at the anchor's plane offset (removing the out-of-plane component), with the anchor's own frame.

### The Dijkstra walk

A standard `PriorityQueue<int, float>` Dijkstra, with the **distance metric being accumulated edge length along mesh edges** (not straight-line distance). Stale queue entries are skipped with `if (du > bestDistance[u]) continue;`. For each neighbor `v` of the dequeued vertex `u`:

```
edge    = Positions[v] − Positions[u]
newDist = du + |edge|
// pruned when newDist > maxWalkDistance or newDist >= bestDistance[v]

planar   = edge − uNormal · dot(edge, uNormal)              // in-surface component of the step
Local[v] = Local[u] + ( dot(planar, uTangent), dot(planar, uBitangent) )
```

So each step accumulates the edge's in-plane displacement, expressed in the *current* local frame — the 2D coordinate is a running sum of tangent/bitangent displacements in world units.

The frame itself is **parallel-transported**: after each step the tangent and bitangent are rotated by the minimal rotation carrying the previous vertex normal onto the next vertex normal:

```
rotation     = MinimalRotation(uNormal, vNormal)
Tangent[v]   = normalize(Transform(uTangent, rotation))
Bitangent[v] = normalize(Transform(uBitangent, rotation))
```

`SurfaceDecalBaker.MinimalRotation` is the shortest-arc quaternion: for `dot(from, to) > 0.9999` it returns identity; for `dot < −0.9999` a π rotation about any axis perpendicular to `from`; otherwise `normalize(quat(cross(from, to), 1 + dot))`. Vertex normals are normalized on use; a degenerate vertex normal (`LengthSquared < 1e-8`) falls back to the previous frame's normal (the anchor normal at the seed).

Vertices whose shortest edge-path distance exceeds `maxWalkDistance` remain unreached; callers treat them as outside the decal's footprint. This replaces both the old flat depth clamp and the projector-facing cull (comment in `Bake`): backfacing or distant geometry simply is never reached along the surface. After the walk, canonical results are copied back to every raw vertex sharing that welded position.

### Caching

`ComputeSurfaceProjection` memoizes one projection per mesh in a
`ConditionalWeakTable<MaterialMesh, StrongBox<CachedProjection?>>` (`SurfaceDecalBaker.ProjectionCache`). The cached record stores the exact inputs — `Anchor`, `Normal`, `Tangent`, `Bitangent`, `WalkDistance` — and is returned only on an exact match of all five. Rationale (from the code comment): the walk is O(vertices) in allocations and work, and the 3D viewport re-renders every camera-drag tick with unchanged placement, so one remembered projection per mesh turns those renders into pure lookups. The record swap is atomic, so the render thread and a background build can share the table safely; a mesh's entry dies with the mesh (weak table). The same computation feeds both `Bake` and the live viewport preview, so they always agree.

## The walk radius: `SurfaceDecalBaker.WalkRadius`

```csharp
public static float WalkRadius(float worldWidth, float worldHeight)
    => 0.5f * MathF.Sqrt(worldWidth * worldWidth + worldHeight * worldHeight) * 2.5f + 0.03f;
```

That is: *half the decal's diagonal* (the farthest a corner can be from the anchor at any rotation) × **2.5 margin** + **0.03 m flat pad**.

The margin is deliberately generous. The walk measures distance along mesh **edges**, and on an irregular or elongated local triangulation the shortest edge path can noticeably exceed the true geodesic (straight-along-surface) distance — and it does so *unevenly by direction*, because triangulation quality differs by direction. An insufficient margin therefore clips one side of a decal before the other: observed 2026-07, a heart decal's right lobe clipped while the left stayed intact at a 1.8× margin (documented in the `WalkRadius` doc comment). The flat 0.03 m pad covers small decals on coarse or sparse mesh regions, where even a generous multiplier gives too little absolute slack.

## The tangent frame: `SurfaceDecalBaker.TangentFrame`

```csharp
var reference = Math.Abs(Vector3.Dot(normal, Vector3.UnitY)) > 0.95f ? Vector3.UnitX : Vector3.UnitY;
var tangent   = -Vector3.Normalize(Vector3.Cross(normal, reference));
var bitangent = Vector3.Cross(normal, tangent);
// then, when |rotationDeg| > 0.001:
//   rotate tangent and bitangent about `normal` by rotationDeg · π / 180
```

At rotation 0 the decal is upright on the gear. **The axis directions (including the negation of the tangent) are empirical, calibrated against in-game results** — on 2026-07-21 the analytic "viewer frame" derivation rendered decals upside down. The doc comment carries the standing warning: change this frame only with a visual in-game check, never on analytic grounds alone.

## The bake: triangle acceptance in `SurfaceDecalBaker.Bake`

`Bake` first validates the layer (normalizable normal, positive world size; a colorset decal with `IdRemap` set is skipped with a warning if `PaletteRows` is empty or its count differs from `PaletteColors`). When baking a material effect onto a sibling texture (`effectSlot != null`), the world size is scaled by `max(0.01, layer.EffectScale)`.

It computes the projection with `WalkRadius(worldWidth, worldHeight)`, then takes the index buffer via `mesh.IndicesWithShapes(layer.SurfaceShapes)` — the shape keys captured at stamp time, so the bake rasterizes the same morphed surface that was clicked when placing.

A triangle is accepted only if **all** of:

1. `TriangleEditable[t]` — stays on the source material; context geometry maps into a different texture and must never be rasterized into this one.
2. Part filter: when `SurfaceLimitToPart` and `SurfacePart >= 0`, `TriangleParts[t]` must match — the projection stays on the clicked connected part and off overlapping pieces (linings, variant panels).
3. Attribute filter: `(TriangleAttributeMasks[t] & ~layer.SurfaceAttributes) == 0` — geometry hidden at stamp time is not baked.
4. All three vertices are `Reached` by the walk.
5. Decal-plane vertex coordinates, computed as

   ```
   d = ( Local.X / worldWidth + 0.5, Local.Y / worldHeight + 0.5 )
   ```

   (the world-unit projection normalized to the 0..1 decal square), are not all on the same outside side of the square.

Accepted triangles are collected **once** and feed both the density measurement below and the rasterization — the two passes must agree on the footprint. Alongside acceptance, `Bake` accumulates:

```
decalArea += |cross(d1 − d0, d2 − d0)|                       // decal-space, ×2 actual area
texelArea += |cross(t1 − t0, t2 − t0)|                       // texel-space, ×2 actual area
```

where `t_i = (Uvs[i].X · target.Width, Uvs[i].Y · target.Height)`. Both sums are twice the triangle areas, so the factor cancels in the density ratio.

## Pre-shrink of oversized decals: `SurfaceDecalBaker.PrepareDecalPixels`

The aggregate decal-pixels-per-texel density over the whole footprint:

```csharp
var density = texelArea > 1e-3
    ? Math.Sqrt(decalArea * decal.Width * decal.Height / texelArea)
    : 0.0;
```

If the layer is a colorset decal (`IdRemap`) or `density <= 2.0`, the decal is used at its original size. Otherwise it is resized by

```csharp
var factor = 2.0 / density;
var width  = Math.Max(1, (int)Math.Round(decal.Width  * factor));
var height = Math.Max(1, (int)Math.Round(decal.Height * factor));
```

i.e. shrunk toward the footprint's texel density but with **2× headroom** left. Rationale (doc comment): a detail-dense decal squeezed onto few texels aliases under per-texel taps no matter the tap count; ImageSharp's resize filters any shrink ratio correctly, and the 2× headroom keeps *local* density variation (UV stretch differs per triangle) within reach of the rasterizer's up-to-4×4 subsample grid. Colorset decals are exempt because resampling invents blend colors between palette entries, and every pixel must nearest-map to an extracted palette color.

After the shrink, `ImageFilters.SharpenPremultiplied(pixels, width, height, 0.6f)` is applied (see below): a heavy shrink area-averages sub-texel detail into faint smears, and the sharpen puts the contrast back.

## Sharpening after heavy shrinks: `ImageFilters.SharpenPremultiplied`

`ModGeneration/ImageFilters.cs`. Correct linear downscaling fades sub-texel detail: a line thinner than a texel area-averages into a faint smear, where a texture artist would redraw it as a thin *full-contrast* line — which is why hand-authored tattoos read sharper than a filtered shrink at the same resolution. The filter is an unsharp mask over **premultiplied** RGBA:

1. Convert to float planes with color premultiplied by alpha: `r = R/255 · A/255`, etc.
2. Blur each plane with `Blur3` — a separable 3×3 Gaussian, kernel `[1 2 1]/4` per axis, edge-clamped.
3. Push each pixel away from its blurred neighborhood:

   ```
   sharpened = clamp(x + amount · (x − blur(x)), 0, 1)      // applied to R, G, B and A planes
   ```

4. Un-premultiply (`color = c/a · 255`); fully transparent results become `(0,0,0,0)`.

Premultiplying first keeps fully transparent pixels from dragging edge colors toward their meaningless RGB, so soft edges sharpen without dark halos; sharpening the alpha plane along restores the coverage contrast of fine lines. Both call sites (surface bake in `PrepareDecalPixels`, flat stamp in `TextureCompositor.ApplyDecal`) use `amount = 0.6`; the flat path applies it only when `sourceWidth > 2 · resizedWidth`.

## Rasterization: `SurfaceDecalBaker.RasterizeTriangle`

Each accepted triangle is rasterized in **texture (texel) space** with barycentric interpolation of the decal-plane coordinates:

- Vertex UVs are scaled to texel coordinates `a, b, c = uv · (target.Width, target.Height)`. Degenerate triangles (`|cross(b−a, c−a)| < 1e-6`) are skipped. The loop covers the clamped integer bounding box.
- For each texel center `p = (x + 0.5, y + 0.5)`:

  ```
  w0 = cross(b − p, c − p) / area
  w1 = cross(c − p, a − p) / area
  w2 = 1 − w0 − w1                       // inside iff w0, w1, w2 ≥ 0
  local = d0·w0 + d1·w1 + d2·w2          // decal-plane coordinate, rejected outside [0,1]²
  ```

### Minification: bilinear tap vs subsample grid

The barycentric mapping from texel space to decal space is affine, so **one texel's footprint in decal space is constant across the triangle**. It is measured once per triangle:

```
l0    = LocalAt(minX + 0.5, minY + 0.5)
stepX = LocalAt(origin + (1,0)) − l0
stepY = LocalAt(origin + (0,1)) − l0
```

Where the decal is denser than the texel grid a single tap skips source pixels and aliases, so the tap count adapts:

```csharp
nx = Math.Clamp((int)MathF.Ceiling(MathF.Max(|stepX.X|, |stepY.X|) * decalWidth),  1, 4);
ny = Math.Clamp((int)MathF.Ceiling(MathF.Max(|stepX.Y|, |stepY.Y|) * decalHeight), 1, 4);
```

The pre-shrink in `PrepareDecalPixels` keeps the density within reach of this 4×4 cap. At `nx = ny = 1` the texel takes a single bilinear tap (`SampleBilinear`, which maps `u` to `u·(width−1)` and lerps the 2×2 neighborhood); otherwise `SampleArea` runs.

**Colorset decals (`IdRemap`) always keep the single nearest-style tap** (`nx = ny = 1`): averaged colors would no longer nearest-map to the extracted palette.

### `SampleArea`: alpha-weighted (premultiplied) averaging

`SampleArea` spreads an `nx × ny` grid of bilinear taps across the texel's decal-space footprint, at offsets `((s + 0.5)/n − 0.5)` along `stepX`/`stepY` from the texel's center. Subsamples falling outside the `[0,1]²` decal square are skipped — they count as transparent, because they are outside the decal. Accumulation weights color by alpha:

```
a += s.A;   r += s.R · s.A;   g += s.G · s.A;   b += s.B · s.A
result.RGB = (r, g, b) / a                 // premultiplied average
result.A   = a / (nx · ny)                 // coverage over the whole grid, skipped taps included
```

Weighting color by alpha is the premultiplied average: soft edges stay soft without transparent pixels dragging the color toward black.

### Per-texel write

Depending on the layer mode (all three branches share the same footprint):

- **Material effect** (`effectSlot` set): `TextureCompositor.ApplyEffectPixel` (see [[The Composite and Build Pipeline]]) applies normal smoothing or a mask finish; the sample only gates via its alpha vs `layer.AlphaThresholdByte`.
- **Colorset decal** (`IdRemap`): samples below the alpha threshold are skipped; otherwise `DecalQuantizer.NearestIndex` picks the palette entry, and `IdMapTexel.StampRow` / `StampGradient` writes the claimed colorset row (or gradient pair blend) into the id-map texel.
- **Color decal**: the sample is tinted (`DecalQuantizer.ApplyTint`), then alpha-blended into **RGB only** with `alpha = sample.A/255 · opacity`; the target texel's alpha channel is never touched (it can carry material data — see the pipeline page).

## Mesh acquisition: `ModelUvReader`

`ModelUvReader` (with `ModGeneration/MdlMeshReader.cs` doing the binary decoding — see [[Models, UVs and Race Paths]]) parses `.mdl` files via `Penumbra.GameData`'s `MdlFile` and produces a `MaterialMesh` (`ModGeneration/MaterialMesh.cs`): bind-pose positions, normals, UVs, a triangle index list, per-triangle attribute masks, part ids and editability flags, plus shape-key data — everything surface decals need for viewport picking and baking.

### File resolution

`LoadModelBytes` tries the stored actual path first, then a fresh Penumbra resolve, then vanilla game data. The fresh resolve exists because the stored snapshot can be absent or stale — resource trees do not always carry a usable actual path for model nodes; on 2026-07-29 a modded hair `.mdl` came through as its game path, silently rendering the *vanilla* mesh under the mod's textures.

### Vertex and index decoding (`ReadMeshes`, `TryReadMeshVertices`)

Only LOD 0 is read. Per mesh, the vertex declaration is scanned for Position, Normal and UV usage-index-0 elements; supported formats are `Single3/Single4`, `Half4` and `NByte4` (decoded as `byte/255·2−1`) for vectors, `Single2/Single4`, `Half2/Half4` for UVs. Indices are 16-bit. UVs are wrapped into the base 0..1 tile by `WrapUv` — modded models sometimes place UV islands in a different tile (e.g. V in −1..0); an exact integer on a tile's far edge maps to 1 so islands touching that edge stay intact.

Per-triangle attribute masks come from the submesh whose index range contains the triangle (`SubMesh.AttributeIndexMask`), letting the picker and the bake skip variant geometry the game currently hides.

### Editable vs dimmed-context triangles

`ReadMeshes` takes an `isEditableMaterial` predicate over the raw mdl material strings. Meshes whose material matches are editable; with `includeContext`, meshes of *other* materials are concatenated too but flagged `TriangleEditable = false` — dimmed orientation geometry whose UVs belong to a different texture, so it is never picked, seeded or baked onto (but *is* part of the adjacency graph, see above).

### Body skin: the SmallClothes model set

Body skin materials (`chara/human/cXXXX/obj/body/bYYYY/material/…`, matched by `BodySkinMaterialPattern`) have no model of their own — the game has no nude body model; the SmallClothes equipment models (`e0000`) *are* the nude body, and worn gear models merely embed the skin patches they expose. `GetBodyMesh` therefore loads and merges the whole SmallClothes set for the race:

```
chara/equipment/e0000/model/{race}e0000_top.mdl   (chest)
chara/equipment/e0000/model/{race}e0000_dwn.mdl   (legs)
chara/equipment/e0000/model/{race}e0000_glv.mdl   (hands)
chara/equipment/e0000/model/{race}e0000_sho.mdl   (feet)
```

(`BodyModelSetForRace`) so tattoos can be placed anywhere on the body. The race code comes from the recorded worn top model (`BodyTopModelPattern`), *not* from the material path — body-mod families deliberately use foreign race codes in material paths (e.g. bibo's c0101-pathed material on a c0201 body). Each model resolves through Penumbra so modded bodies load; resolution results are cached with a 1 s TTL (`ResolveBodyModels`) because the UI asks every frame and each resolve is four IPC round trips.

Which materials count as the editable canvas is decided by `ComputeEditableBodyMaterials`: the source material itself (after race substitution, mirroring the game's load-time substitution in `SubstituteBodyRace`) plus every body material painting the **same diffuse texture** — body mods split the body into several materials sharing one full-body texture, and a decal must continue across those seams. Everything else in the set is dimmed context; materials with their own distinct diffuse (nails, claws, accents) are offered separately via `GetBodyOverlayMaterials`. The merged mesh's `GamePath` is deliberately the material path, not a model path — it must not look like an equipment model, or the live attribute-mask lookup would apply the worn gear's variant mask to the nude body.

### Shape keys (`ReadShapes`, `MaterialMesh.IndicesWithShapes`)

Shape keys are index-buffer swaps: each shape value replaces an index-buffer entry (relative to the shape mesh's index block) with a morphed alternate vertex. `ReadShapes` remaps `(BaseIndicesIndex, ReplacingVertexIndex)` pairs into the concatenated arrays. `IndicesWithShapes(shapeMask)` clones the index buffer and applies every enabled shape (up to 32, by bit index, in the model's own shape order so the game's enabled-shape bitmask lines up). The mask is captured at stamp time (`DecalLayer.SurfaceShapes`) so the bake targets the same morphed surface the user clicked.

### Part detection (`ComputeParts`)

Connected parts are computed by union-find: vertices are welded by position at 0.1 mm (same quantization as the adjacency graph), welded vertices are unioned, then vertices are unioned along every triangle edge. Each triangle gets the part id of its root. Separate mesh pieces — linings, straps, panels — get distinct ids, so a decal limited to its clicked part (`SurfaceLimitToPart`/`SurfacePart`) cannot leak onto overlapping geometry.
