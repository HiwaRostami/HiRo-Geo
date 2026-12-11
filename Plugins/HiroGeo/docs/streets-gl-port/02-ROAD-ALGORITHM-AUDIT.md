# Road, sidewalk, railway and bridge audit

Source root S: `C:\Users\Melal.co\Desktop\Source\streets-gl`; H: plugin root from report 01. Source inspection, not runtime validation. The complete portability table is in report 07.

## Actual generation chain

`PBFVectorFeatureProvider` â†’ `VectorTilePolylineQualifierFactory` â†’ normalized path descriptors â†’ `VectorPolylineHandler.setRoadGraph` â†’ `RoadGraph.initIntersections` / `buildIntersectionPolygons` â†’ endpoint trims â†’ `RoadBuilder.build` â†’ `Tile3DProjectedGeometryBuilder` â†’ terrain grid clipping â†’ typed tile buffers â†’ `projected.vert` terrain displacement.

| Exact source path (S) | Symbol | Inputs â†’ outputs | Algorithm / dependencies |
|---|---|---|---|
| `src/lib/tile-processing/vector/qualifiers/factories/osm/helpers/getPathParamsFromTags.ts` | `getPathParamsFromTags` | Raw string tags â†’ path defaults | Classification tables distinguish roadway, footway, cycleway and material; default roadway lanes usually 2, links/track often 1; raceway default width 6 m. |
| `src/lib/tile-processing/vector/qualifiers/factories/vector-tile/helpers/getPathWidth.ts` | `getPathWidth` | Width, defaults, lane count â†’ width | Explicit width, then default width, else 4 m for one lane / 3 m per lane. Defaults must not silently override present zero/invalid values. |
| `src/lib/tile-processing/vector/qualifiers/factories/vector-tile/VectorTilePolylineQualifierFactory.ts` | `fromTags` | Typed tile properties â†’ one or more descriptors | Road plus optional cycleway/footway side overlays; extension widths 2 m, different branches for asymmetric sides. Helpers parse lane directions/materials. |
| `src/lib/road-graph/RoadGraph.ts` | `addRoad`, `initIntersections`, `buildIntersectionPolygons` | Vertex chains, widths, group IDs â†’ graph/intersections | RBush vertex boxes with آ±0.01 search extent; links previous/next directions. Not segment-crossing discovery. |
| `src/lib/road-graph/IntersectionPolygonBuilder.ts` | `getPolygon`, `Segment.getTrimmedEnd` | Center + direction/width strips â†’ polygon + trim points | Sort by angle; neighboring offset-line intersections, projected candidates and sorted segment progress. Requires â‰¥3 branches. MathUtils/Vec2. |
| `src/lib/tile-processing/tile3d/handlers/VectorPolylineHandler.ts` | `setRoadGraph`, `getPathBuilderVertices`, `processPathEnd` | Path graph / endpoints â†’ adjusted vertex sequence | Two-direction continuation supplies adjacent tangent vertex; higher-degree ends use intersection trim points. |
| `src/lib/tile-processing/tile3d/builders/RoadBuilder.ts` | `build`, `getControlPoints`, `buildSegment` | Polyline, width, neighbor endpoints, side, UV settings â†’ position/UV/border arrays | Bisector offsets, reflected points, join triangles; bisector magnitude limited to width أ— 5; open/closed paths and half-width sides. Two triangles per ordinary segment, additional joins. |
| `src/lib/tile-processing/tile3d/builders/SurfaceBuilder.ts` | `build` | Multipolygon, orientation/stretch/UV scale â†’ surface arrays | Earcut footprint through Tile3DMultipolygon; planar or OMBB-oriented UV. |
| `src/lib/tile-processing/tile3d/builders/Tile3DProjectedGeometryBuilder.ts` | `addPath`, `addPolygon`, `projectAndAddGeometry` | Road or polygon triangles â†’ subdivided projected mesh | Calls terrain projector; sets texture ID, up normals and terrain usage mask. |
| `src/lib/tile-processing/tile3d/builders/GeometryGroundProjector.ts` | `project`, `projectLineSegment` | Triangle/attributes or line + grid â†’ clipped fragments | Triangle/triangle intersection, convex fan, barycentric attribute interpolation; line cuts at terrain-cell triangle boundaries. |
| `src/resources/shaders/projected.vert` | `main`, `sampleHeight` | Subdivided positions + terrain ring â†’ displaced positions | Alternating terrain diagonals and three-sample interpolation; must reproduce geometry effect in CPU Unreal path, not copy WebGL. |
| `src/lib/tile-processing/tile3d/builders/FenceBuilder.ts` | `build` | Polyline + min/top heights + UV scales â†’ vertical mesh | Independent barrier geometry; projected-line cuts preserve height conformity. |
| `src/lib/tile-processing/tile3d/builders/Tile3DProjectedGeometryBuilder.ts` | `addExtrudedPath` | Width/height/material â†’ top surface and sides | RoadBuilder top plus FenceBuilder sides following projected border. Used for wall-style extrusions, not proof of universal bridge rail generation. |
| `src/lib/tile-processing/tile3d/providers/Tile3DFromVectorProvider.ts` | `getCollection` | Normalized collection â†’ feature categories | Builds roadway junction polygons and material vote; groups projected, hugging, extruded, masks and instances. |

## Road width, intersections and markings

Graph groups are roadway=0, footway=1, cycleway=2, railway=3, tramway=4. Polygon junction generation in the provider is called for group 0. A degree-two vertex is continuation, not an independently filled intersection. Crossing lines without shared vertices do not become junctions automatically. The native adapter must preserve intended network splits and avoid merging grade-separated ways.

RoadBuilder is a ribbon/control-point builder, not a spline engine and not a general polygon union. Its bisector/reflection behavior matters at sharp turns. UV progress accumulates along a ribbon edge; replacing this with a centerline-only measure changes markings at bends. The path handler chooses UV regions from forward/backward lanes and texture IDs. Junction materials are voted from connected asphalt/concrete/cobble descriptions and require sufficient valid directions; they are not always a painted rectangle.

Road markings are primarily texture/UV semantics. The reference railway handler layers Railway, RailwayTop and Rail textures with repeat tied to width; it is not generating a complete sleeper-and-steel engineering model. A native road texture applied to a railway can therefore be wrong even when its centerline is correct.

## Sidewalks and curbs

Vector-tile qualifiers derive wider footway and cycleway overlays, respecting left/right/both. Layering and z-index determine visible strips. These overlays should not be confused with a general polygonal sidewalk network solver. Generic `addExtrudedPath` and barrier builders exist, but this audit did not establish universal explicit curb solids on every road. Do not invent such reference support. HiRo already creates curb-side quads; compare both visible boundary and intended surface ordering rather than triangle counts alone.

## Terrain and elevation contract

The reference splits geometry against a regular terrain triangulation **before** the shader adds terrain height. Barycentric UV interpolation ensures cuts do not reset textures. Grid parity, tile origin, axis rotation, height sample locations and border clipping form one contract. Uniform resampling every 5 m or sampling only road corners does not guarantee the same surface as a terrain mesh with different diagonals.

The CPU replacement must clip horizontal surfaces against the actual shared terrain mesh, then use its piecewise-linear height plus semantic surface offset. Bridges need an independent deck profile; rail/road/barrier profiles on the same deck must agree. Water is not a terrain-height sample for a bridge. Surface offsets alone do not resolve water intersections or missing deck areas.

`TerrainHeightProvider.getHeightGlobalInterpolated` samples triangles using parity and a texel-Y offset; it is not ordinary bilinear interpolation. `projected.vert` has its own transformed coordinates. Tests must compare world-space results, not match the apparent parity formulas without the axis conversion.

## Bridges, tunnels, fences: verified scope

`src/lib/tile-processing/vector/qualifiers/factories/vector-tile/VectorTileAreaQualifierFactory.ts:202` maps `type=bridge` and `apron` to `pavement`. These processed polygons help fill deck surfaces. The inspected PBF typed-tag map does not expose a generic raw `layer/bridge/tunnel` field as a path-elevation contract. Upstream filtering and feature preparation must be established before claiming complete raw-tag parity.

Fences are emitted from `type=fence` through `getFenceParams` and `VectorPolylineHandler.handleFence`. A visible fence in a reference screenshot may be an independent OSM barrier; it does not prove every `bridge=yes` way auto-generates fences. Preserve barrier identifiers, minHeight/height/material and deck association. `osm/helpers/isUnderground.ts` classifies tunnel/location/negative level/underground parking for filtering; it is not a tunnel volume builder.

## HiRo comparison and actionable gaps

`H/Source/HiroGeo/Private/GeoMeshGenerator.cpp::GenerateRoadMeshes` already splits shared source vertices, resamples, creates road/cycle/sidewalk ribbons and curb faces, and constructs junctions. Its junction key snaps XY to a 25 cm grid with layer; reference uses an RBush coincidence window in projected coordinates. Its `EmitJoin` fills an outside wedge between segment normals. This is not the same control-point algorithm. Preserve current implementation until side-by-side fixtures justify replacement.

`RoadVertex` samples ground plus offsets and clamps eligible elevated points to `SampleBridgeFloorZ`; `SetBridgeWaterClearance`, `GenerateWaterMeshes`, `ProjectOntoGround`, and `GenerateGroundMesh` already exist. Therefore â€œno terrain supportâ€‌ would be false. The integration order, eligibility masks, common coordinate frame and elevated profile need numeric testing. The current screenshots alone do not prove which stage failed.

`FGeoRoad` retains width, type, Layer and side flags but lacks equivalent forward/backward lane semantics and a universal typed OSM identity. `FGeoRailway` retains an elevated flag rather than the full layer/elevation policy. This prevents faithful materials and reliable per-feature diagnosis. Separate road, railway, bridge deck, barrier and ground-area features in the proposed adapter without deleting existing structures.

## Acceptance targets

Use report 09 fixtures. Require continuous junction boundaries, no spurious intersection for an overpass, no projected triangles crossing a terrain diagonal without splitting, finite UVs, coherent lane direction, and deck/barrier bottoms on the same elevation profile. Record terrain and flat-mode results separately. No road parity or speed result is claimed in this milestone.
