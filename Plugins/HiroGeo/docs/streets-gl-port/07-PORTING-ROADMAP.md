# Algorithm mapping and prioritized roadmap

## Architecture evaluation — proposal only

This roadmap is a dated discovery proposal, not current milestone status. Current project instructions supersede any older engine target or sequencing here; A11 identifies historical M0/M1 statements and the active UE target.

The proposed separation is appropriate if it is introduced incrementally behind existing entry points:

| Boundary | Contract | Preserve / integration choice |
|---|---|---|
| Geometry Core | Standard C++ double vectors, rings, triangles, diagnostics, coordinates; no Unreal headers | Isolate math from GeoMeshGenerator gradually after golden tests; existing code remains baseline |
| Road Engine | Normalized profiles/graph → surfaces, junctions, side overlays, markings metadata | Keep source IDs and grade-separation policy; shared terrain sampling contract |
| Building Engine | Connected polygon + resolved building params → walls/roof/skirt and provenance | One resolved height contract; do not independently infer wall and roof dimensions |
| Data Adapter | XML/GeoJSON or captured reference records → optional typed properties and connected polygons | Reuse native ingestion; preserve unknown/explicit values and original IDs |
| Unreal Adapter | Mesh arrays/material groups → components/chunks/collision/instances | Existing Actor and PMC first; version-specific code only here |

No new class, module or source layout has been created. Existing CGAL isolation and LERC integration are useful boundaries. An engine-independent core cannot depend on FDynamicMesh3 or GeometryAlgorithms; those belong in an optional adapter.

## Algorithm mapping

Classification: **D** = direct C++ port; **M** = equivalent-mathematics C++ reimplementation/backend; **U** = Unreal-native replacement; **N** = not required initially. Dependencies refer to source dependencies, not permission to install them. Paths are exact relative to the separate Streets.gl root. Complexity is engineering risk, not a time estimate.

| Streets.gl module | Source file | Function/class | Purpose | Input | Output | Dependencies | C++ equivalent | Unreal integration | Complexity | Priority | Class |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Raw tag policy | src/lib/tile-processing/vector/qualifiers/factories/osm/helpers/getPathParamsFromTags.ts | getPathParamsFromTags | Road defaults | Raw tags | Path parameters | tag helpers | Tables with optional fields | Data Adapter | Low | Critical | D |
| Width policy | src/lib/tile-processing/vector/qualifiers/factories/vector-tile/helpers/getPathWidth.ts | getPathWidth | Width precedence | Width/lanes/default | Meters | none | Pure function | Data Adapter | Low | Critical | D |
| Side profiles | src/lib/tile-processing/vector/qualifiers/factories/vector-tile/VectorTilePolylineQualifierFactory.ts | fromTags | Sidewalk/cycle overlays | Typed tags | Descriptors | qualifier helpers | Profile normalization | Road input | Medium | High | D |
| Road topology | src/lib/road-graph/RoadGraph.ts | initIntersections | Coincident-vertex graph | Road vertices/groups | Intersections | rbush, LinkedVertex | Graph + spatial index | Worker geometry | High | Critical | M |
| Junctions | src/lib/road-graph/IntersectionPolygonBuilder.ts | getPolygon / Segment.getTrimmedEnd | Boundary and endpoint trimming | Direction strips | Polygon/trims | Vec2, MathUtils | Double-precision strip intersections | Road engine | High | Critical | D |
| Continuation | src/lib/tile-processing/tile3d/handlers/VectorPolylineHandler.ts | processPathEnd | Junction/continuation ends | Graph/path | Adjusted path | RoadGraph | Endpoint adapter | Road engine | Medium | Critical | D |
| Road ribbon | src/lib/tile-processing/tile3d/builders/RoadBuilder.ts | build / getControlPoints | Offsets and joins | Polyline/width/side | Position/UV/border | Vec2, math | Plain-array ribbon builder | Worker output | High | Critical | D |
| Markings/rail | src/lib/tile-processing/tile3d/handlers/VectorPolylineHandler.ts | getPathParams / handlePath | Lane and rail texture layout | Lanes/type/width | Surface descriptors | texture enums, builders | Semantic material + UV rules | Material adapter | Medium | High | D |
| Surface | src/lib/tile-processing/tile3d/builders/SurfaceBuilder.ts | build | Area triangulation/UV | Multipolygon/OMBB | Surface arrays | Tile3DMultipolygon | Surface builder | Road/land areas | Medium | High | D |
| Terrain conformity | src/lib/tile-processing/tile3d/builders/GeometryGroundProjector.ts | project / projectLineSegment | Grid triangle clipping | Geometry/grid/attributes | Fragments | MathUtils | CPU clip + barycentric sampling | Shared terrain mesh | High | Critical | D |
| Terrain shader effect | src/resources/shaders/projected.vert | main | Final height displacement | Projected vertex/height ring | Displaced vertex | WebGL texture sampling | CPU shared terrain evaluator | Mesh positions and collision | High | Critical | M |
| Barriers | src/lib/tile-processing/tile3d/builders/FenceBuilder.ts | build | Vertical fences | Chain/heights/UV | Mesh arrays | Vec2/Vec3 | Barrier builder | Mesh chunks | Medium | High | D |
| Walls/raised paths | src/lib/tile-processing/tile3d/builders/Tile3DProjectedGeometryBuilder.ts | addExtrudedPath | Top and sides | Path/width/height | Mesh + mask | RoadBuilder/FenceBuilder | Extruded-path assembler | Deck/wall surfaces | Medium | High | D |
| Raw rings | src/lib/tile-processing/vector/handlers/OSMRelationHandler.ts | resolvePartialRings | Assemble member ways | Member rings | Closed rings | Ring | Native relation adapter | Existing XML loader | High | Critical | M |
| Footprints | src/lib/tile-processing/tile3d/builders/Tile3DMultipolygon.ts | getFootprint | Hole-aware triangles | Connected polygon | Triangles/UV | earcut | Audited earcut.hpp or validated backend | Geometry core | High | Critical | M |
| Outline cleanup | src/lib/tile-processing/vector/VectorBuildingOutlinesCleaner.ts | deleteBuildingOutlines | Covered-outline policy | Outline/parts | Filtered areas | polybooljs | Licensed Boolean backend + area policy | Data adapter | High | High | M |
| Building defaults | src/lib/tile-processing/vector/qualifiers/factories/vector-tile/helpers/getBuildingParams.ts | getBuildingParams | Resolve S3DB metadata | Typed optional tags | Resolved params | helpers | Presence-aware normalization | Building engine input | Medium | Critical | D |
| Building assembly | src/lib/tile-processing/tile3d/handlers/VectorAreaHandler.ts | handleBuilding | Roof/walls/foundation contract | Params/rings/heights | Features | builders | Single resolved-height assembly | Chunk geometry | High | Critical | D |
| Wall extrusion | src/lib/tile-processing/tile3d/builders/WallsBuilder.ts | build | Walls/normals/window UV | Boundary/heights/levels | Mesh attributes | Vec2/Vec3 | Wall builder | Material groups | Medium | High | D |
| Roof dispatch | src/lib/tile-processing/tile3d/builders/Tile3DExtrudedGeometryBuilder.ts | addRoof / buildRoofSafe | Shape/fallback selection | RoofParams | Mesh/skirt/override | roof builders | Explicit result/failure contract | Feature diagnostics | Medium | Critical | D |
| Skeleton | src/lib/tile-processing/tile3d/builders/Tile3DMultipolygon.ts | getStraightSkeleton | Roof face decomposition | Outer/holes | Faces/source edges | straight-skeleton / CGAL | Existing native bridge subject to license | Core backend interface | High | Critical | M |
| Hip roof | src/lib/tile-processing/tile3d/builders/roofs/HippedRoofBuilder.ts | build | Edge-distance roof | Skeleton/height/angle | Roof/override | earcut | Native face evaluation | Building output | High | High | D |
| Gable roof | src/lib/tile-processing/tile3d/builders/roofs/GabledRoofBuilder.ts | GabledRoofBuilder | End-face conversion | Skeleton roof | Gable/skirt | HippedRoofBuilder | Topology-preserving cap transform | Building output | High | Critical | D |
| Profile roofs | src/lib/tile-processing/tile3d/builders/roofs/OrientedRoofBuilder.ts | build / processTriangle / getSkirt | Profile slicing | Footprint/OMBB/profile | Roof/skirt | earcut, split helpers | Slice footprint triangles | Building output | High | Critical | D |
| Mansard | src/lib/tile-processing/tile3d/builders/roofs/MansardRoofBuilder.ts | convertSkeletonPolygonToVertices | Two-slope face profile | Skeleton face | Split roof triangles | RoofUtils | Native profile splitting | Building output | High | High | D |
| Gambrel | src/lib/tile-processing/tile3d/builders/roofs/GambrelRoofBuilder.ts | convertSkeletonPolygonToVertices | Broken gable slope | Skeleton face | Split roof/skirt | GabledRoofBuilder | Native profile splitting | Building output | High | High | D |
| Skillion | src/lib/tile-processing/tile3d/builders/roofs/SkillionRoofBuilder.ts | build | Directed plane | Direction/angle/rings | Roof/skirt/override | OMBB, math | Plane-height evaluator | Building output | Medium | High | D |
| Radial roofs | src/lib/tile-processing/tile3d/builders/roofs/CurvedRoofBuilder.ts | build | Pyramid/dome/onion | Ring/profile | Mesh attributes | polylabel, centroid | Radial profile + interior point | Building output | Medium | High | D |
| OMBB | src/lib/math/OMBB.js | CalcConvexHull / ComputeOMBB | Orientation basis | Points | Minimum rectangle | Vector | Independent hull/calipers math | Core, no UE types | Medium | Critical | M |
| Predicates | src/lib/math/MathUtils.ts | findIntersectionTriangleTriangle / getBarycentricCoordinatesOfPoint | Overlap/interpolation | Triangles/point | Polygon/weights | Vec2/Vec3 | Double predicates | Geometry core | High | Critical | D |
| Coordinates | src/lib/math/MathUtils.ts | degrees2meters / tile2meters | Geographic frame | WGS84/tile | Projected meters | math | Canonical transform | Single UE-axis adapter | Medium | Critical | D |
| Tile decode | src/lib/tile-processing/vector/providers/pbf/PBFGeometryParser.ts | PBFGeometryParser | Reference fixture decode | PBF commands | Rings/lines | pbf decoder | Captured normalized data initially | Native XML remains production path | Medium | Medium | M |
| Batching | src/lib/tile-processing/tile3d/buffers/Tile3DFeaturesToBuffersConverter.ts | convert | Category buffers/identity | Feature collection | Typed tile buffers | Utils | Reserved vectors + material/ID ranges | Bounded mesh chunks | Medium | High | D |
| Workers | src/app/world/worker/MapWorker.ts | requestTile | Async tile generation | Tile requests | Transferred buffers | Web Worker | Bounded UE tasks + move ownership | GameThread completion | Medium | Critical | U |
| Tile lifetime | src/app/systems/TileSystem.ts | TileSystem | Visibility/lifetime | Camera/tiles | Resident chunks | terrain/renderer systems | Chunk manager + engine bounds | UE culling/streaming | High | High | U |
| Height cache | src/app/terrain/TerrainHeightLoader.ts | TerrainHeightLoader | Shared height tiles | Tile requests/users | Cached bitmaps | LERC | Retain native cache, add ownership policy | Terrain adapter | Medium | High | M |
| Rendering | src/lib/renderer | Renderer subsystem | GPU submission | Buffers/materials | Pixels | WebGL2 | Unreal mesh/material infrastructure | Engine renderer | Medium | High | U |
| Render graph | src/lib/render-graph | Render graph subsystem | Pass scheduling | GPU passes | Frame execution | WebGL renderer | No port | Existing Unreal pipeline | Low | Low | N |


The table groups profile specializations whose exact files and contracts are listed in report 03. No generic automatic bridge guardrail or complete tunnel solid algorithm was verified, so none is invented as a direct-port row.

## Performance architecture: observed versus proposed

**Observed reference:** `src/app/Config.ts` limits workers to min(4, hardwareConcurrency), one pending tile per worker and 150 concurrent tiles. `MapWorkerSystem` picks an available worker. `WorkerInstance` creates geometry and converts buffers; `MapWorker` uses transferable buffers. `Tile3DFeaturesToBuffersConverter.convert` merges per-category arrays, sorts projected geometry, maintains feature offsets/IDs, and merges extruded features sharing an OSM reference. Instance LOD reduction uses a heat map and random selection. `TileSystem` manages camera-visible tiles, queued loading and disposal; height claims are shared/released. `TerrainHeightLoader` has a bounded request queue and cached/downsampled bitmaps. These mechanisms bound work but are not benchmark results.

**Not established:** a persistent disk geometry cache, incremental per-feature regeneration, a universal building mesh simplifier or proof of zero-copy throughout. Typed-array conversion/merging allocates; transferring final buffers does not eliminate intermediate allocations. Reference randomness must be excluded or controlled for deterministic comparisons. Terrain rings and instance LOD are not evidence of building LOD.

**Proposed native design:** bounded CPU tasks per spatial chunk; immutable normalized feature arrays and height snapshots; prefix counts/reserved contiguous buffers; stable feature IDs; cache key containing source hash, normalized params, terrain hash, algorithm version and material layout. Regenerate only affected chunks plus boundary neighbors. Keep read-only border halos for junctions and shoreline topology, with one canonical owner for shared features. Apply completed chunks in a frame-budgeted GameThread queue; stale generations are discarded before component mutation. Store simplified collision separately and cook only after stable geometry is ready.

Geometry computation, triangulation and clipping must not block the Game Thread. UObject/component application remains on its valid thread. Instancing benefits repeated identical assets; unique footprints should be batched, not forced into instances. Material grouping reduces sections only when compatible semantics/UVs are preserved. Memory budget and concurrency are tunable after measurements, not copied from the browser's worker count.

WebGL FBO pooling, render-pass culling, texture-array binding, postprocessing and browser-specific transfer APIs are not geometry optimizations to port. Use Unreal equivalents. Geometry clipping, data normalization, bounded work, cached source data and stable chunk ownership are reusable concepts.

## Prioritized implementation sequence and gates

| Stage | Dependencies | Scope | Acceptance criterion | Complexity |
|---|---|---|---|---|
| M0 current | Read-only access | These ten reports and snapshot | Verified files, protected baseline unchanged; unknowns explicit | Medium |
| M1 parity harness and contracts | Explicit user approval; reference/license provenance plan | Deterministic fixtures, optional metadata, source IDs, canonical coordinates and mesh validator | Same normalized input serialized for both paths; analytical fixtures pass; no runtime implementation replacement | High |
| M2 math and terrain | M1; chosen triangulation license cleared | Connected rings/holes, triangle clipping, height evaluator | Hole area conserved, finite output, plane/parity and chunk-border tests pass | High |
| M3 road engine | M2 plus graph/profile fixtures | Widths, joins, continuation, junctions, side overlays and railway material semantics | All road tests pass; no new joins across grade separation; terrain-conforming surface error within agreed tolerance | High |
| M4 building engine | M1/M2; skeleton distribution decision | S3DB parameters, wall/skirt contract, flat/oriented/skeleton/radial roofs and parts | All building tests pass; roof/eave/part bounds match normalized reference; no silent fallback classified as parity | High |
| M5 bridge/shoreline integration | M3 + complete water/deck/barrier data | Coherent deck profile, independent rail/barrier elevation, closed coastlines/islands | No underwater bridge surfaces; no arbitrary coastline caps; barriers align with decks | High |
| M6 Unreal integration | M3/M4/M5 validated geometry | Existing PMC adapter then measured alternate chunk upload/collision | UE 5.5.4 only; cancellation safe; UI remains responsive under measured workload | High |
| M7 optimization | Stable correctness baseline | Parallel chunks, caches, incremental rebuild, grouping, LOD/collision | Report cold/warm median/p95, memory and GameThread cost; no geometry regression; select changes by evidence | Medium–High |

Minimum viable release includes flat, gabled, hipped and skillion roofs, concave/holed footprints, building parts, roads/junctions and correct terrain/deck behavior. Additional profile roofs follow the same contracts; cathedral acceptance cannot be declared while required profiles are deferred. Decorative assets, water color and renderer equivalence are outside topology acceptance.

## Risks and stop conditions

Do not begin M1 until explicitly approved. Do not replace current code because its file is large or because a screenshot is poor. First capture input and current output. Resolve CGAL distribution rights before shipping adapted skeleton code. Obtain exact reference feature snapshots before landmark parity claims. A future backup, if needed, must be a new timestamped directory outside the project and must never overwrite an existing backup. This audit created no backup.
