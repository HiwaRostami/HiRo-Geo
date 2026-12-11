
# Streets.gl subsystem discovery checklist

Close each item with exact source path/symbol, caller/callee order, data contract, evidence and known limits.

## Mandatory per-subsystem construction-pipeline record

For **every subsystem below**, its discovery report must trace the actual Streets.gl path end to end and record each field here. Reuse verified reports by linking exact sections; do not duplicate them. Mark unsupported or unverified behavior `Unknown` with the evidence gap rather than inferring an algorithm. A subsystem is not complete until its fields and source references are covered.

- [ ] Inputs, schemas/tags, feature classification and filters
- [ ] Preprocessing, caller/callee execution sequence and decision branches
- [ ] Algorithms in ordered steps or concise pseudocode
- [ ] Intermediate data structures and contracts between stages
- [ ] Dependencies, edge cases, failure paths and fallback behavior
- [ ] Geometry/topology generation, including coordinate and elevation transforms
- [ ] UV, material and shader/texture assignment where applicable
- [ ] Output buffers, transfer/conversion stages and resource ownership/disposal
- [ ] Performance techniques, batching, caching, parallelism and known costs
- [ ] Exact source paths and symbols for each asserted stage; explicit unknowns

## Project and runtime
- [x] High-level source responsibility map from 01-SOURCE-MODULE-MAP.md
- [x] App entry, initialization order, frame update order and verified system dependency path (startup source-traced; shutdown unresolved)
- [x] Worker Start/Success/Error/RequestHeight/Height flow, queue scheduling and transferable buffers (cancellation/termination unresolved)
- [x] Tile removal, height-cache tracking, worker completion and tile mesh/resource disposal traced in A2/A9 (application shutdown and several source-evident lifecycle risks remain)
- [ ] Build/config/environment flags and runtime feature switches (NON-BLOCKING for reference geometry discovery; runtime feature matrix not exhaustively audited)
- [x] A3 client acquisition-to-geometry-input pipeline documented in STREETSG-L-MASTER-ARCHITECTURE.md (server preprocessing evidence remains unavailable)
- [x] A4 shared feature dispatch, polygon/polyline construction, terrain clipping, precision and buffer-output path documented in STREETSG-L-MASTER-ARCHITECTURE.md (specialized subsystem algorithms remain open below)
- [x] A5 road/junction/sidewalk classification through render buffers documented in STREETSG-L-MASTER-ARCHITECTURE.md and 02-ROAD-ALGORITHM-AUDIT.md (junction union coverage, crossing/curb details and several importer-specific cases remain explicitly open)
- [x] A6 building/roof classification through terrain, walls, roof dispatch and typed-buffer ownership documented in STREETSG-L-MASTER-ARCHITECTURE.md and 03-BUILDING-ALGORITHM-AUDIT.md (active backend part assembly and dependency internals remain unknown)
- [x] A7 terrain/elevation, masks, water, bridge/tunnel evidence, rail, vegetation, barriers, land-use and other geographic-feature pipelines documented in STREETSG-L-MASTER-ARCHITECTURE.md (backend provenance and listed subsystem-specific unknowns remain open)
- [x] A8 material classification, UV/texture-array contracts, feature-family shaders, render passes, CPU/GPU flow and asset-license limits documented in STREETSG-L-MASTER-ARCHITECTURE.md (asset-specific grants and some shader/backend details remain unverified)
- [x] A9 tile selection/eviction, raster and instance LOD, worker/frame scheduling, terrain caches, batching, CPU/GPU lifetime, failures and cancellation limits documented in STREETSG-L-MASTER-ARCHITECTURE.md (measured costs and several cleanup/retry risks remain open)
- [x] A10 integrated startup-to-first-rendered-urban-scene flow, numbered call/data transformations, parallel worker/elevation branches, render graph, frame updates, evidence classes and unknowns documented in A10-INTEGRATED-EXECUTION-FLOW.md
- [x] A11 validates A1-A10, reconciles source/document contradictions, closes locally inspectable Earcut/notice gaps, and classifies remaining gaps in A11-DISCOVERY-VALIDATION.md
- [x] A12 compares every subsystem against active HiRo source, classifies status and inactive candidates, carries A11 blockers, and orders acceptance gates in A12-ARCHITECTURE-GAP-ANALYSIS.md; this is not parity acceptance

## Inputs and coordinates
- [x] Active client PBF provider, protobuf decoder, geometry commands and feature/descriptor classification traced (processed schema is not exhaustive; unknown keys are explicitly skipped)
- [x] Client tile zoom, extent scaling and XY/OMBB/POI transforms traced (server-side tile clipping unknown)
- [ ] Backend Planetiler config, served dataset revision and preprocessing (EXTERNAL; blocks raw-to-PBF equivalence)
- [x] Terrain provider interpolation identified
- [ ] Elevation source resolution, nodata/datum and service terms (EXTERNAL; blocks exact numeric parity); client cache lifecycle documented A9

## Geometry subsystems
- [x] Road graph, junction, RoadBuilder and trim symbols identified
- [x] Width/lane resolution and principal fallback/tag branches documented for vector-tile and raw OSM importers; unverified backend derivation remains noted
- [x] Sidewalk/cycleway, area pedestrian and independent footway routing documented; crossing connectors, curb ramps and some mixed-side continuity remain unknown
- [ ] Junction fill/triangle-union semantics across acute and degenerate cases (BLOCKING for complete junction parity; see A11 B1)
- [x] Building relation/part assembly, height/default rules, terrain bases/foundations and wall emission order traced; live PBF backend assembly limits recorded
- [x] Roof tags/default differences, supported roof dispatch, skeleton/profile algorithms, triangulation, UVs and fallback documented in 03-BUILDING-ALGORITHM-AUDIT.md
- [x] Terrain rings, elevation sources/interpolation, masks and water projections documented; shader/backend/nodata details explicitly limited
- [x] Bridge/tunnel/layer evidence and railway classification/render path documented; generic structure/deck contracts remain unknown
- [x] Barrier/fence and wall classification, geometry routes, heights/material inputs and unknown clipping behavior documented
- [x] Vegetation/tree classification, terrain sampling and instancing documented; backend species/density derivation remains unknown
- [x] Powerline, node objects, labels and other supported feature dispatch documented; unsupported/model-specific branches remain open

## Rendering and performance
- [x] Material families, shader inputs, culling/front-face and texture bindings traced in A8; unknown asset/backend behavior marked
- [x] UV, atlas, usage-mask and tangent contracts by feature documented across A5-A8
- [x] Mesh/index/attribute conversion, float formats and normal generation documented across A4 and A8
- [ ] CPU stage timings and allocation/copy counts (NON-BLOCKING to algorithm port; required before performance claims)
- [x] Worker versus main-thread work, request limits, height callbacks and completion synchronization documented in A2/A9 (cancellation and error recovery remain unresolved)
- [x] GPU upload, tile churn and resource disposal paths documented in A8/A9 (application shutdown and cache-owner defect recorded)
- [ ] Measured CPU/GPU memory bounds, allocation/copy counts, stage costs and collision-resource budget (NON-BLOCKING to source discovery; required before resource/performance claims)

## Validation and release
- [x] Existing subsystem reports and M2/M6 comparisons inventoried
- [ ] Source snapshot/fingerprints refreshed without Git assumptions (historical snapshot date is explicit; current source hash/revision required before exact code reuse)
- [ ] Differential fixtures cover each subsystem with identical normalized inputs (BLOCKING for parity claims; report 09 is a plan, not executed goldens)
- [ ] License/provenance checks complete for all reused code, assets and backend data (direct local package notices checked in A11; transitive/backend/assets/data remain open)
- [x] Open blockers and unverified findings classified in A11 and carried into the completed A12 comparison; parity gates remain open where marked
