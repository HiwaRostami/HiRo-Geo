# Building footprint, wall and roof audit

S is the separate Streets.gl root from report 01. All parameters below are normalized projected-meter geometry parameters, before Unreal centimeter/axis conversion. Source findings are not a diagnosis proven against the user's Cologne input.

## Input semantics and topology

| Exact source path (S) | Symbols | Inputs → outputs | Evidence |
|---|---|---|---|
| `src/lib/tile-processing/vector/handlers/OSMRelationHandler.ts` | `getClosedMultipolygonRings`, `resolvePartialRings`, `addMember` | Raw relation/member ways → closed role-labelled rings | Join partial ways; `Ring.fixDirection`; building relation outline output suppressed, parts marked. Incomplete rings can be filtered out. |
| `src/lib/tile-processing/vector/handlers/VectorTilePolygonHandler.ts` | `inputRingToVectorRing` | Decoded tile rings → outer/inner VectorAreaRing | Clockwise test defines outer in the input coordinate system. Do not reuse that sign after a reflection without conversion. |
| `src/lib/tile-processing/vector/qualifiers/factories/osm/helpers/getBuildingParamsFromOSMTags.ts` | `getBuildingParamsFromOSMTags` | Raw S3DB tags → building descriptor | Height/levels/minimums, roof shape/height/direction/material, windows and foundation defaults. |
| `src/lib/tile-processing/vector/qualifiers/factories/vector-tile/helpers/getBuildingParams.ts` | `getBuildingParams` | Processed typed tags → descriptor | Separate defaults; not interchangeable with the raw-tag helper. |
| `src/lib/tile-processing/vector/VectorBuildingOutlinesCleaner.ts` | `deleteBuildingOutlines` | Areas and parts → retained areas | AABB broadphase + PolyBool difference; suppress outline if remaining/original area <0.1. Called in Overpass provider, not current PBF provider. |
| `src/lib/tile-processing/tile3d/builders/Tile3DMultipolygon.ts` | `getFootprint`, `getStraightSkeleton`, `getOMBB`, `getPoleOfInaccessibility` | Rings → triangles, skeleton, rectangle, interior pole | earcut, straight-skeleton package, OMBB helpers, polylabel. Caches results within feature. |
| `src/lib/tile-processing/tile3d/handlers/VectorAreaHandler.ts` | `handleBuilding`, `getRequestedHeightPositions` | Descriptor + terrain samples → roof/walls/foundation | Samples ring points; tracks minimum/maximum; uses maximum for foundation buildings and minimum otherwise. Roof output passes skirt and height override into walls. |

Simple 3D Buildings behavior is implemented through explicit helpers, not inferred from a name. `height` is total building height including roof when roof height is resolved. Fallback level height is 4 m; fallback levels 1. Explicit height/minHeight constrain roofHeight. Missing levels may be derived by rounding `(height-roofHeight)/4`. Only-roof handling sets a high minimum. Missing, zero, negative and malformed values must remain distinguishable until normalization finishes.

Raw roof-level parsing treats nonpositive values differently from the typed vector helper, whose nonpositive roofLevels path uses 0.6. This is a real adapter discrepancy to capture in fixtures, not an invitation to combine both defaults. Foundation eligibility also depends on metadata presence. The reference suppresses windows on very short walls and only-roof objects.

## Footprint limitations to account for

`Tile3DMultipolygon.getFootprint` triangulates each outer with the inner-ring collection. Its skeleton input selects the first outer plus inner rings. Consequently, do not feed unrelated multiple outers and all holes into one skeleton call. Normalize connected polygons and assign each hole to its containing outer in the adapter; retain shared source identity. The buffer converter merges extruded features with the same OSM reference for ownership.

Earcut is used on footprint and skeleton-face polygons; this is not Unreal's CDT. Geometrically equivalent triangulations may have different diagonals/counts. Validate coverage and topology before strict buffer equality.

## Roof dispatch and actual mathematics

All paths in the following table are under `src/lib/tile-processing/tile3d/builders/roofs/` (S); class names match file basenames.

| File / class | Inputs → outputs | Mathematics and dependencies |
|---|---|---|
| `FlatRoofBuilder.ts` | Multipolygon at min/top height → flat surface | Footprint triangulation and UV layout. |
| `HippedRoofBuilder.ts` | RoofParams + straight skeleton → roof mesh | Each skeleton face uses distance to its defining boundary edge, normalized by maximum skeleton distance. Angle, if present, changes roof height via tan(angle), and returns facadeHeightOverride. Triangulates each face with earcut. |
| `GabledRoofBuilder.ts` | Skeleton/roof parameters → modified gable roof + skirt | Detects suitable triangular end faces, moves shared skeleton vertices to boundary intersections and removes end caps; recomputes height normalization. Not equivalent to returning a hip roof. |
| `GambrelRoofBuilder.ts` | Skeleton-based roof profile → broken-slope mesh | Extends the gabled/skeleton treatment with a multi-slope profile. Preserve face splitting and skirt contract. |
| `MansardRoofBuilder.ts` | Skeleton parameters/profile → mansard mesh | Skeleton-based slope changes; not simply scaling the polygon about its centroid. |
| `OrientedRoofBuilder.ts` | Footprint, OMBB, orientation/direction, profile splits → mesh + skirt | Triangulates footprint first, splits every triangle at profile bands, evaluates heights, then constructs boundary skirt from the same profile. Concavity/holes are supported through the underlying triangulation, subject to connected-ring limitation. |
| `OrientedGabledRoofBuilder.ts` | Oriented profile → gable mesh | Uses OrientedRoofBuilder; selected when orientation is along/across. |
| `OrientedGambrelRoofBuilder.ts` | Oriented broken-slope profile → roof | Same splitter with different profile. |
| `OrientedRoundRoofBuilder.ts` | Curved profile → rounded roof | Profile normals and subdivision; not a flat or skeleton fallback. |
| `OrientedSaltboxRoofBuilder.ts` | Asymmetric profile → saltbox | Same oriented splitter and shared skirt. |
| `QuadrupleSaltboxRoofBuilder.ts` | RoofParams → compound profile | Dedicated builder; do not alias it to a generic gabled roof. |
| `SkillionRoofBuilder.ts` | Footprint, direction/OMBB, angle or height → inclined plane + skirt | Direction rotation uses `-degreesToRadians(direction)-pi/2`; fallback OMBB orientation; angle changes height by span*tan(angle), returning facade override. |
| `CurvedRoofBuilder.ts` | First outer ring + radial profile → roof triangles/normals/UV | Area centroid; if outside uses polylabel; radial profile, smoothing threshold and collapsed-apex handling. Not general hole-preserving skeleton roof. |
| `PyramidalRoofBuilder.ts` | Radial two-point profile → apex roof | Inherits CurvedRoofBuilder; interior-point choice is essential for concave footprints. |
| `DomeRoofBuilder.ts`, `OnionRoofBuilder.ts` | Different radial profiles → dome/onion | Shared curved builder. Radial profiles may legitimately extend outside footprint. |
| `RoofUtils.ts`, `splitPolygon.ts` | Profile polygon and split line → parts/normals | Line-edge intersections and sorting; odd intersection count can throw. Numerical edge cases need tests. |

Dispatch lives in `src/lib/tile-processing/tile3d/builders/Tile3DExtrudedGeometryBuilder.ts::addRoof`. `buildRoofSafe` falls back to flat when the builder returns null. The call to `RoofGeometryValidator` is commented out in the inspected source. The validator itself is an AABB containment test with tolerance/allow-overshoot flag, not a full manifold/self-intersection proof. Do not copy it as sufficient validation.

## Walls, openings, normals and UV

`src/lib/tile-processing/tile3d/builders/WallsBuilder.ts::build` accepts per-vertex heights, minimum height, closed/open chain, levels, window width and textures; returns position/normal/UV/texture data. `getWallPositions` emits vertical faces; `getSegmentsNormals` weights segment normals; `getEdgeSmoothness`/`getWallNormals` smooth selected corners. The configured building threshold is 30 degrees (`src/app/Config.ts`).

`getWalls` tracks continuous smooth wall lengths, resets at hard corners, rounds the window count, and adapts actual window width. `getWallUVsAndTextureIds` chooses wall/window textures and vertical UVs using levels. Windows are texture regions, not verified boolean openings or interior geometry. Polygon inner rings create courtyard walls; this must not be confused with doors/windows cut into a wall.

`Tile3DExtrudedGeometryBuilder.addWalls` consumes the roof's skirt and `facadeHeightOverride`. This shared contract is central: independent wall and roof height guesses can leave a floating tower or an oversized gable despite a valid roof triangle algorithm.

## Existing HiRo differences

Evidence: `Source/HiroGeo/Private/GeoMeshGenerator.cpp`, `OSMLoader.cpp`, `Public/OSMLoader.h`, and `Source/HiroGeoCGAL/Private/CGALSkeletonImpl.cpp`.

- Existing native CGAL skeleton/CDT is present; it is not necessary to introduce Rust or WebAssembly to obtain skeletons.
- `GenerateRoofMeshes` treats missing roof height with synthesized pitch and historical eaves-height behavior; it has a prominence floor. The reference resolves total height and returns a common facade override. A height mismatch can occur before triangulation.
- The existing oriented branch uses a convex-footprint route/fallback; the reference slices triangulated footprint parts. Existing automatic gable handling can retain hip behavior rather than the reference end-face transformation.
- Pyramidal center selection and additional shape heuristics differ from the reference centroid/interior-pole contract. Do not correct Cologne by hard-coded landmark IDs or a single apex offset.
- `ComputeBuildingTerrainOffsets` uses minimum footprint height. The reference has conditional maximum-height foundation placement plus foundation walls when the range exceeds 0.5 m.
- `AssembleBuildingParts` can suppress an outline when a part centroid is inside it. Reference raw cleanup uses area difference; active vector preprocessing may already handle outlines. This can remove too much building volume.
- Scalar defaults conflate explicit/missing roof height and levels. Preserve presence bits and source tags in a future adapter.

## Required validation

Use deterministic rectangular, concave, courtyard, disconnected multi-polygon, profile-direction and stacked-part cases from report 09. For Cologne, retain exact way/relation/part IDs, tag snapshots and normalized rings; compare roof apex/ridge positions, eave profiles, part bottom/top heights and skirt continuity. The original OSM data and reference processed features must match before calling a visual difference an algorithm failure. No screenshot-specific fix or new C++ was made.
