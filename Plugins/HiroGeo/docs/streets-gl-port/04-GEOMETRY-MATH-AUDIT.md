# Geometry mathematics audit

Source root is S from report 01. Direct translation means preserving algorithm behavior with independent C++ value types; it does not imply legal clearance for every dependency.

| Exact source file | Function/class | Input → output | Verified algorithm and edge conditions |
|---|---|---|---|
| `src/lib/math/MathUtils.ts` | `degrees2meters`, `meters2degrees`, `degrees2tile`, `tile2meters` | Latitude/longitude or tile → coordinates | Spherical Web Mercator. `degrees2meters` returns northing as x and easting as second component. Circumference constant 40075016.68. |
| Same | `getMercatorScaleFactor`, `getMercatorScaleFactorForTile` | Latitude/tile → scale | Latitude-dependent scale, used for physical width/height matching. |
| Same | `getIntersectionLineLine`, `getIntersectionLineLineInfinite` | Two lines/segments → point/null | Distinguishes bounded and infinite cases. Preserve endpoint and parallel handling; add tests for near-collinearity. |
| Same | `getIntersectionsLineTriangle`, `findIntersectionTriangleTriangle` | Segment/triangles → points/convex overlap | Edge intersections plus contained vertices, ordered convex polygon. Used by terrain projector. |
| Same | `getBarycentricCoordinatesOfPoint` | Point + triangle → weights | Attribute interpolation; degenerate denominators must be excluded before use. |
| Same | `isTriangleDegenerate`, `getTriangleAreaSigned`, `getPolygonAreaSigned` | Vertices → validity/signed area | Separate checks; not a general self-intersection validator. |
| Same | `getPolygonCentroid`, `isPointInsidePolygon` | Ring → centroid/containment | Area centroid and point-in-polygon; used by radial roofs. |
| Same | `calculateNormal` | Three 3D positions → normal | Face cross product and normalization; reflection at UE adapter requires winding correction. |
| `src/lib/math/OMBB.js` | `CalcConvexHull`, `ComputeOMBB` | Points → convex hull → minimum-area rectangle | Hull edge sweep and rotating calipers. This file's hull routine is not the separate Graham-scan class. |
| `src/lib/math/ConvexHullGrahamScan.js` | `ConvexHullGrahamScan.getHull` | Point set → hull | Separate Graham-scan implementation with Brian Barnett attribution. Presence does not prove use by OMBB. |
| `src/lib/tile-processing/tile3d/builders/Tile3DMultipolygon.ts` | `getFootprint` | Rings + elevation/flip → flat triangles/UV/normals | Calls external **earcut**. No locally implemented ear-clipping algorithm was found inside this wrapper. |
| Same | `getStraightSkeleton` | First outer and holes → face polygons with defining edges | Calls `straight-skeleton` package; local wrapper caches result and catches errors. Package wraps CGAL/Wasm according to its upstream description; dependency implementation is not installed locally. |
| Same | `getPoleOfInaccessibility` | Polygon → interior point/radius | Calls polylabel with precision 1. Used as fallback when centroid lies outside. |
| `src/lib/tile-processing/tile3d/builders/GeometryGroundProjector.ts` | `project`, `triangulateConvex` | Triangle + attributes + terrain grid → fragments | Clips against each intersected grid triangle; convex fan triangulation; barycentric attributes. This is not a general concave ear-clipping replacement. |
| `src/lib/tile-processing/tile3d/builders/roofs/splitPolygon.ts` | `splitPolygon` | Polygon + infinite ray-line → pieces | Parametric edge intersections, sorted along line; throws on odd count. Robustness on exact vertices needs targeted tests. |
| `src/lib/tile-processing/tile3d/builders/roofs/RoofUtils.ts` | `splitSkeletonPolygon` | Skeleton face + split distance → lower/upper bands | Supports mansard/gambrel profile changes. |
| `src/lib/tile-processing/tile3d/builders/utils.ts` | `getRotationVectorsFromOMBB`, `signedDstToLine` | OMBB/direction or point/edge → basis/distance | Profile orientation and distance fields shared by roof builders. |
| `src/lib/tile-processing/vector/VectorBuildingOutlinesCleaner.ts` | `deleteBuildingOutlines` | Outline and parts → retained collection | PolyBool Boolean differences, not an in-house clipping kernel. |
| `src/lib/tile-processing/tile3d/builders/RoadBuilder.ts` | `getControlPoints` | Polyline/width → offset/join controls | Local strip offset with limited bisector, not a general polygon-offset library. |
| `src/lib/tile-processing/tile3d/builders/WallsBuilder.ts` | `getWallNormals`, `getWallUVsAndTextureIds` | Segments/levels/window rules → attributes | Weighted smooth normals and quantized window progression. |

## Triangulation selection

The lockfile pins earcut 2.2.2 and the local reference checkout contains `node_modules/earcut/src/earcut.js` and its ISC `LICENSE`. The initial 2026-11-15 audit did not review those internals; A11 now records the source algorithm and its fallback passes. This establishes the reference method, not numeric equivalence to HiRo CDT or passing C++ goldens. A candidate C++ port still needs its own pinned source, attribution and differential validation.

The existing native CGAL bridge uses interior straight skeletons and constrained Delaunay triangulation with domain marking. Keep this isolated. Straight skeleton, constrained triangulation, convex fan triangulation and roof profile clipping solve different problems; using one everywhere is incorrect.

## Winding, coordinates and numerical contract

Reference polygons classify winding in tile coordinates. Road/roof buffers use `(x,height,z)` while Unreal uses Z up. HiRo currently also reflects one geographic axis and scales meters to centimeters. Adopt one documented matrix at the adapter boundary, test its determinant and reverse triangle indices when necessary. Transform normals with the proper inverse-transpose; UVs are not world coordinates.

Use double precision for geographic conversion, clipping and skeleton input; subtract a stable tile/chunk origin before generating float render buffers. Preserve closed-ring conventions (exact duplicate last point versus implicit closure), source vertex ownership and hole assignment. Avoid an undocumented global weld tolerance that changes topology.

Proposed validation thresholds in report 09 are project choices, not inferred Streets.gl constants. Source constants such as the graph's 0.01 search extent, polylabel precision 1 and road bisector clamp are separately recorded.

## Degeneracy and failure policy

Reference checks are local and incomplete. `RoofGeometryValidator` is not active in the inspected safe-build path; its AABB check would not catch all wrong ridges. Null skeleton fallback to flat may preserve a visible building while losing intended shape. The port should return per-feature diagnostics with source identity and a declared fallback; never silently report a fallback as parity.

Required validator categories: finite coordinates/UV/normals, index bounds, repeated vertices, area, hole coverage, self-intersections, edge incidence, winding and surface distance. Roofs are intentionally open at their base unless wall/bottom assembly closes them; manifold tests must use the correct surface contract.

## Proposed C++ boundaries

Pure geometry core uses standard containers and value records, with no UObject, FVector, FDynamicMesh3 or engine headers. UE GeometryCore/GeometryAlgorithms are useful **adapter** options but still depend on Unreal Core; they cannot simultaneously be called an engine-independent core. Choose a licensed triangulation/skeleton backend behind interfaces, keep diagnostics stable, and compare backends using identical fixtures before replacement. No interfaces were implemented here.
