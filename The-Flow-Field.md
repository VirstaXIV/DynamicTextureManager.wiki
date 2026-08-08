# The Flow Field

The geodesic machinery procedural surface layers orient by, and the paint tools draw along. Implementation: `ModGeneration/SurfaceFlowField.cs` (transport walks, body flow, geodesic paths, boundary distance) and `ModGeneration/SurfaceFlowField.Charts.cs` (surface charts). Everything here runs on the **position-welded vertex graph** from `MaterialMesh.GetOrBuildAdjacency` — vertices welded by position at 0.1 mm, so a walk crosses UV-seam vertex duplicates as one continuous surface ([[Models, UVs and Race Paths]]).

Determinism is a hard rule throughout: adjacency neighbor lists are sorted, and every Dijkstra priority carries the vertex index as a tie-break, so equal-distance pops always order the same way. Identical inputs walk identical paths — part of the byte-identical build guarantee.

## Transport walks: `TransportWalk`

The primitive everything else builds on. From the vertex nearest an anchor (`NearestVertex`), a radius-bounded Dijkstra walks outward, accumulating tangent-plane displacement and **parallel-transporting** the anchor's tangent frame by the minimal rotation between consecutive vertex normals (`MinimalRotation`, shortest-arc quaternion). The result (`TransportField`) gives every reached vertex the anchor's flow direction carried across the surface, its geodesic distance, and accumulated (tangent, bitangent) coordinates in world units — effectively the decal-plane coordinates of a curved, surface-following projection. Surface decals project through the same walk ([[Surface Projection and Decal Baking]]).

Guide anchors on a procedural layer each run one walk; multiple anchors blend by inverse squared distance, and exclusion anchors instead fade the pattern out around themselves.

## Natural body flow: `BodyFlow`

How fur naturally lies on a body: away from the crown, following the surface — down the torso *and* down each limb, regardless of the bind pose (a plain world-down direction runs **across** the outstretched arms of a T-pose).

`ComputeBodyFlow` finds one **crown** per connected piece (its highest vertex, ties to the lowest index), runs a multi-source Dijkstra from every crown, and takes the tangent-plane **gradient** of the crown distance as the flow direction (`FallbackFlow` — world-down projected onto the surface — where the gradient degenerates). The along-flow **potential** is normalized per component as `crownDistance − crownY`, so near every crown it approximates world descent — separate canvases (body, face) carry approximately *continuous* potentials at their junction instead of each starting from zero at its own crown. Cached per mesh in a `ConditionalWeakTable`.

## Geodesic paths: `GeodesicPath`

The shortest path along the surface between two picked points, as a polyline of vertex positions. The paint tools lay dabs along it, so a couple of clicks draw a stripe that follows the body instead of cutting through space. Empty when the points don't connect (separate mesh pieces).

## Boundary distance: `BoundaryDistance`

Per vertex: geodesic distance to the mesh's **top open boundary** — the neck ring, where another canvas (the face) attaches. This drives the seam blend that fades directional patterns to the shared world frame at canvas junctions. Only boundary edges near the mesh's highest point count: bodies carry many *internal* open edges (unwelded part splits on the legs and elsewhere), and treating those as canvas junctions once wrapped half the legs in the world-frame blend, smearing the bands. Cached per mesh.

## Surface charts: `ComputeCharts`

Flow-aligned flattenings of the whole surface — each chart unfolds the mesh around one seed through a transport walk, giving 2D coordinates (X across the flow, Y along it, in meters) that are *continuous across UV seams*. Directional patterns sample the nearest charts per texel and cross-fade, so chart boundaries blur instead of cutting ([[The Procedural Surface Baker]]).

Construction (`ComputeChartsUncached`):

- **Seeding** is farthest-point sampling up to 8 charts: the first seed is the highest vertex; unreached vertices (disconnected mesh pieces) always come next; then the vertex farthest along the surface from every existing seed. Seeding stops early once everything lies close to some seed. Deterministic — ties break on vertex index.
- Each chart's **frame** points its bitangent along the natural flow at the seed (fur runs +Y along the flow), and the walk is unbounded so the chart covers everything reachable.
- **Quality** per vertex is the worst coordinate stretch toward any neighbor: near the chart's cut locus the unfolding tears (coordinates jump across a short edge) and quality fades smoothly to 0 there, handing over to a neighboring chart without any hard switch.
- Each chart carries a stable pattern **offset** (`ProceduralFields.Hash01`) decorrelating it from the others.

The result is cached per mesh instance.
