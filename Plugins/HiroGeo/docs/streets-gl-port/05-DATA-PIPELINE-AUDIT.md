# Geographic data and feature parity

## Verified input paths

`S/src/lib/tile-processing/vector/providers/CombinedVectorFeatureProvider.ts::getCollection` currently calls PBFVectorFeatureProvider. Overpass and Mapbox providers are constructed but are not the active fallback chain. A commented feature-clipping call must not be treated as executed behavior.

`PBFVectorFeatureProvider.ts::fetchTile` obtains `https://tiles.streets.gl/vector/{z}/{x}/{y}`, decodes protobuf using pbf and generated `pbf/vector_tile.js`, then uses `PBFTileDecoder` and geometry handlers. `src/app/Config.ts` and `src/app/world/worker/WorkerInstance.ts` establish tile settings; workers request geometry at zoom 16. Do not confuse the slippy-map raster UI with these geometry tiles.

| Exact source path under S | Function/class | Input → output |
|---|---|---|
| `src/lib/tile-processing/vector/providers/PBFVectorFeatureProvider.ts` | `getCollection`, `fetchTile` | Tile coordinates → typed vector collection |
| `src/lib/tile-processing/vector/providers/pbf/PBFTileDecoder.ts` | `PBFTileDecoder` | Protobuf tile / tag type map → decoded layers/features |
| `src/lib/tile-processing/vector/providers/pbf/PBFGeometryParser.ts` | `PBFGeometryParser` | Delta-coded commands → point/line/ring coordinates |
| `src/lib/tile-processing/vector/providers/pbf/VectorTile.ts` | `VectorTile` types | Typed geometry and feature tag schema |
| `src/lib/tile-processing/vector/handlers/VectorTilePolygonHandler.ts` | `inputRingToVectorRing` | Ring winding → outer/inner roles |
| `src/lib/tile-processing/vector/providers/OverpassVectorFeatureProvider.ts` | `getCollection` | Raw Overpass elements → normalized collection with outline cleanup |
| `src/lib/tile-processing/tile3d/providers/Tile3DFromVectorProvider.ts` | `getCollection` / coordinate transform methods | Features + requested heights → categorized 3D features |
| `src/lib/math/MathUtils.ts` | `degrees2meters`, `meters2tile`, `getMercatorScaleFactor` | WGS84 / projected values → local tile frame/scales |
| `src/app/terrain/TerrainHeightProvider.ts` | `getHeightGlobalInterpolated` | Global projected point → piecewise-linear terrain height or missing |
| `src/app/terrain/TerrainHeightLoader.ts` | `TerrainHeightLoader` | Height tile requests → cached/downsampled bitmaps with ownership |

The PBF parser interprets MoveTo=1, LineTo=2, ClosePath=7 with delta/zigzag coordinates. It scales by **extent - 1**. Substituting the common extent denominator changes edges. Closed polylines use a near-endpoint closure tolerance; polygons explicitly close. Geometry coordinates are rotated by the 3D provider (`new x=tileSize-old y`, `new y=old x`); OMBB corners are transformed and reordered too.

## Raw OSM is not equivalent to the live vector tiles

The local README and official repository describe modified Planetiler preprocessing (https://github.com/strandedkitty/planetiler), coastline polygon filling from https://osmdata.openstreetmap.de/data/water-polygons.html and Esri Terrain3D elevation. The backend source and exact served dataset revision were not inspected in this milestone. A raw `.osm` bounding-box export may lack relation members, coastline closure outside the box, upstream-derived properties and already-filtered outlines. Server-side simplification/clipping rules cannot be reverse-invented from screenshots.

For comparison use two separate test levels:

1. **Algorithm parity:** capture one normalized VectorFeatureCollection and one height field; feed both geometry implementations exactly those records, including OMBB and source references.
2. **End-to-end ingestion parity:** freeze raw OSM and the matching processed vector snapshot, then compare normalized records before any mesh is generated. Report source-data differences separately.

## Attribute preservation matrix

| Attribute | Reference requirement | Current HiRo evidence / gap | Proposed adapter action |
|---|---|---|---|
| Identity | `osmId`, `osmType`, per-feature references | BuildingPartId exists; no equivalent universal typed IDs in road/rail contracts | Preserve 64-bit ID plus node/way/relation type through mesh diagnostics |
| Road width/material | Width, pathType, surface, laneMarkings | Width/type/colors retained; semantic material fidelity incomplete | Keep normalized enums and raw tags; separate absent and invalid |
| Lanes | lanes, lanesForward, lanesBackward, oneway | Total lanes influences width/marking flag; directional counts lost | Preserve all directional values and source orientation |
| Side extensions | sidewalkSide, cyclewaySide | Side flags retained | Match width and overlay semantics rather than merely flag names |
| Grade separation | Processed bridge area, independent rail/barrier features | Road Layer; rail elevated bool; bridge clearance path exists | Preserve full raw layer/bridge/tunnel semantics as adapter metadata; distinguish reference display behavior from desired physical deck |
| Building dimensions | height/minHeight, levels/minLevel, roofHeight/roofLevels | Scalars exist but presence/defaults conflated | Optional values until policy resolution; total-height invariant |
| Roof shape/orientation | roofShape, roofDirection, roofAngle, roofOrientation | Existing shape/direction fields and heuristics | Normalize compass, units and basis once; preserve explicit zero |
| Roof footprint basis | `@ombb00` through `@ombb31` | No equivalent precomputed OMBB input | Compute equivalently or carry captured values for algorithm parity |
| Building parts | isPart / relation roles / outlines | Centroid suppression and flat-cap suppression | Retain parent/part role and connected polygons; compare coverage before removing outline |
| Holes | Correct outer ownership | Single outer + holes per building record | Split multi-outers with preserved shared ID; assign holes by containment |
| Coastlines | Preprocessed water polygons incl. out-of-tile context | Raw relation/water data with local ground carving | Require closed topology/context; don't cap open coastlines at arbitrary bbox edges |
| Terrain | Tile identity, interpolation, physical scale and missing-data state | Native LERC fetch/cache exists; local-origin sampling differs | Shared canonical frame, identical samples, triangle parity and explicit missing height |
| Barriers | fenceType, wallType, height/minHeight | Fence generation exists | Preserve independent objects and associate height with bridge decks when intended |

## Current HiRo ingestion

`H/Source/HiroGeo/Private/OSMLoader.cpp` parses nodes/ways/relations and normalizes features. `LatLonToLocal` uses local equirectangular conversion with radius 6371000 and cos(center latitude), then float conversion; this differs from Streets.gl Mercator. `GeoMeshGenerator` subsequently reflects Y and scales. This is not evidence of a universal units bug, but exact reference geometry requires a canonical transformation and latitude-aware scale.

`GeoJSONLoader.cpp` is an existing alternate path. `HiroGeoRustOsmAdapter.cpp` is existing optional work; it remains untouched. The native C++ XML path is the initial-port strategy. The discovery does not remove or add Rust.

## Water and shorelines

Reference water is also represented by projected surfaces and renderer/terrain integration. Do not claim its source contains a complete hydrological flat-water/bathymetry solver. HiRo's existing `GenerateWaterMeshes`, `SetBridgeWaterClearance` and ground carving are separate responsibilities. The user's requirement for a level water body and recessed bed should be tested as an explicit target contract; a bridge deck must remain independent of bed height. Shoreline topology, island holes and bank-to-water continuity require identical polygon data first.

## Unresolved data evidence

The user's historic Cologne/Zurich screenshots do not supply exact frozen processed features. Current fixture files are small and cannot identify every cathedral part or bridge barrier from the images. No per-landmark IDs, missing-attribute count or visual error percentage is fabricated. Before a parity claim, retain bounds, timestamp/epoch, tile IDs, content hashes, source tags, connected rings, DEM hashes, active terrain setting and camera matrix.
