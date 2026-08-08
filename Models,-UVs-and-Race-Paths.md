# Models, UVs and Race Paths

How the plugin gets from a *material* game path to the geometry the viewport picks against and the bakers rasterize. Implementation:

- `ModGeneration/ModelUvReader.cs` — the service: mesh/UV caches, file resolution, the `GetMesh` routing
- `ModGeneration/ModelUvReader.Naming.cs` — the naming rules of body and face skin materials
- `ModGeneration/ModelUvReader.BodyAssembly.cs` — assembling the body canvas from the SmallClothes model set
- `ModGeneration/ModelUvReader.FaceAssembly.cs` — the face model and cross-race alignment
- `ModGeneration/MdlMeshReader.cs` — binary `.mdl` decoding (pure functions of the model bytes)
- `ModGeneration/MaterialMesh.cs` — the resulting mesh type; `ModGeneration/UvLayout.cs` — its UV seam layout

## What a `MaterialMesh` is

Bind-pose geometry of **all meshes using one material**, concatenated: positions and normals in model space, UVs, and a triangle index list — everything surface decals need to pick against in the 3D viewport and to bake with. Per triangle it carries:

- an **attribute mask** (skips variant geometry the game currently hides),
- a **connected-part id** (separate pieces — linings, straps, panels — get distinct ids, so a decal limited to its clicked part cannot leak onto overlapping pieces),
- an **editable flag** — context geometry from *other* materials of the same model set is included dimmed for orientation, but its UVs live in a different texture, so it is never picked, seeded or baked onto,
- a **unit index** for merged model sets (the body keeps the SmallClothes order: 0 top, 1 legs, 2 hands, 3 feet — this drives per-body-part weights in procedural bakes),
- **shape keys** in the model's own order: index-buffer swaps applied at pick time (`IndicesWithShapes`) so the ray hits the shaped surface the player actually sees.

`GetOrBuildAdjacency` builds the **position-welded vertex graph** (0.1 mm weld): UV-seam vertex duplicates join into one canonical vertex, connected along every triangle edge — including non-editable context triangles, so geodesic walks see the true connectivity of the underlying body. Neighbor lists are sorted so every walk is deterministic ([[The Flow Field]]).

`UvLayout.Build` extracts the material's UV **island boundaries**: UV-quantized edges used by exactly one editable triangle are seams; the texture preview draws them so you can see where islands end.

## Reading `.mdl` files: `MdlMeshReader`

Pure binary decoding, no policy: extract and concatenate the LOD-0 geometry of all meshes whose raw material string the caller accepts.

- `TryReadMeshVertices` decodes positions, normals and UV0 from the raw vertex streams (`Single`/`Half` formats, bounds-checked per format).
- `WrapUv` maps every UV into the base 0..1 tile — the game samples with wrap, and modded models sometimes place islands in a different tile (e.g. V in −1..0); raw values would draw seams and bake decals outside the texture. Exact integer values on a tile's far edge map to 1, so islands touching that edge stay intact.
- `ReadShapes` collects shape-key index swaps in the model's own shape order, so the game's enabled-shape bitmask applies by index.
- `ComputeParts` splits the geometry into connected parts through the 0.1 mm position weld.

## The race/path naming rules (`ModelUvReader.Naming.cs`)

The knowledge that makes body canvases work:

- **Body skin materials** (`chara/human/cXXXX/obj/body/bYYYY/material/…`) have **no model of their own** — the game has no nude body model. The SmallClothes equipment models (`chara/equipment/e0000/model/cXXXXe0000_{top,dwn,glv,sho}.mdl`, `BodyModelSetForRace`) *are* the nude body; worn gear models merely embed the skin patches they expose.
- **The race comes from the models actually worn**, not the material path (`BodyTopModelPattern`): body-mod families deliberately use foreign race codes in their material paths (e.g. bibo's c0101-pathed material on a c0201 female body). The material path's own race code (`BodyMaterialRace`) is only a fallback.
- **Race substitution** (`SubstituteBodyRace`): the game substitutes the wearer's race code into body material names referenced by models — a model authored as c0101 resolves its `mt_c0101b0001_bibo.mtrl` to `mt_c0201b0001_bibo.mtrl` on a c0201 body. Matching must do the same, or the torso of a mixed-authoring body mod never matches its own material.
- A body material *file name* (`mt_cXXXXbYYYY_*.mtrl`) maps back to its conventional game path via `BodyMaterialGamePath` — the race/body codes live in the name itself.
- **Face skin materials** keep their own model (unlike the body), and their paths carry the correct race/face ids — faces are per-character, no substitution.

## Assembling the body canvas (`ModelUvReader.BodyAssembly.cs`)

`GetBodyMesh` loads the whole SmallClothes set instead of whatever gear model the material was found on — tattoos must be placeable anywhere on the body, and gear models only embed the few skin patches they expose.

- `ResolveBodyModels` resolves the four model paths through Penumbra with a 1 s TTL cache (the UI asks every frame; each resolve is four IPC round trips).
- `ComputeEditableBodyMaterials` decides which materials of the set count as the **same editable canvas** as the source: the source material itself (after race substitution) plus every material painting the *same diffuse texture*. Body mods split the body into several materials sharing one full-body texture — a decal must continue across those seams, so the whole shared canvas is editable.
- `GetBodyOverlayMaterials` surfaces the rest: diffuse-paintable **overlay parts** referenced by the same four models but not part of the canvas — nails, claws, accents embedded directly in the SmallClothes models by mods like bibo. They become separate, addable canvases. Colorset-only pieces (piercings) and hair-shader pieces have no diffuse sampler and are excluded.
- `ResolvedBodyMaterialSlots` / `VanillaBodyMaterialNames` map material names to the SmallClothes slots referencing them — how the source picker decides what is *the* body canvas versus a hands/feet-only part, and how the vanilla-compat "body mirror" set is recognized ([[The Procedural Surface Baker]]).

## The face (`ModelUvReader.FaceAssembly.cs`)

`GetFaceMesh` derives the model path from the material path itself (`chara/human/cX/obj/face/fY/model/cXfY_fac.mdl`) and marks only the source material's own meshes editable — the face model also carries iris/brow/occlusion meshes whose UVs live in other textures.

`ApplyRacialHeadAlignment` handles a face authored for one race sitting on a body of another: raw model spaces differ by the racial pre-bone deformer the game applies at runtime — the face sat "a bit forward and down" of the neck. The neck/head bone's deform matrix from the game's `human.pbd` is inverted to map the face into the body's raw space, so preview and world-space patterns agree with the body. Single-bone is a rigid approximation — exactly the offset in question.

## File resolution

`LoadModelBytes` tries the recorded actual path first, then a fresh Penumbra resolve, then vanilla game data. The stored snapshot can be absent or stale — resource trees do not always carry a usable actual path for model nodes (a modded hair mdl once came through as its game path, silently rendering the *vanilla* mesh under the mod's textures) — so resolving fresh through the collection is the norm, like the body models do.
