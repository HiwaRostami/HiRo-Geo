# Deterministic validation and benchmark plan

Status: **test definitions only**. No geometry executable, browser baseline, UE build, screenshot comparison, collision benchmark or performance measurement was run. All expected numbers below are analytical invariants, not measured Streets.gl output. No executable test files were created during documentation-only discovery.

## Reproducible input contract

Freeze a manifest containing: source snapshot hashes, normalized feature-schema version, physical units, canonical axes, tile origin/zoom, OSM epoch and typed feature IDs, all raw and resolved attributes, ring ownership, DEM values/hash, missing-height policy, algorithm settings, camera matrix and material mode. Both implementations receive the same normalized records and height field. Test in canonical local meters first; convert to Unreal centimeters only at the adapter boundary.

Reference baseline should run its geometry builders in an isolated harness after explicit approval. Do not invoke existing webpack configuration in this no-Git workflow: it may run Git for version metadata. Do not install dependencies during this milestone. Record prerequisites separately from actual test results. Compare geometry coverage rather than requiring the same diagonal from two triangulators.

Use fixed feature IDs `fixture:<case>:<index>`, stable input order and no vegetation/random instance generation. Units are meters; XY is horizontal, Z is up for fixtures. Rings below use implicit closure except when an explicit-closure test is specified. For reference input convert axes/ring orientation once, then compare back in canonical coordinates.

## Exact road fixture definitions

All roads default to roadway/asphalt, width 6, layer 0, height 0, no sidewalks, no markings unless stated. A shared coordinate is explicitly a shared node ID; a geometric crossing without shared ID is a separate case.

| ID | Deterministic input | Expected geometry/topology invariant |
|---|---|---|
| R01 straight | `[(0,0),(100,0)]`, width 6 | Flat footprint area 600 m²; bounds x=[0,100], y=[-3,3]; 2 surface triangles / 6 expanded triangle vertices before terrain cuts and optional attributes. |
| R02 curved polyline | `[(0,0),(20,0),(30,10),(30,30)]`, width 6 | Continuous ribbon, finite limited joins, no disconnected wedge; compare boundary to reference control-point output. This is a polyline, not a Bezier curve. |
| R03 T | Three arms center=(0,0), endpoints=(-30,0),(30,0),(0,30); all width 6 | One degree-3 junction; trimmed mouths meet polygon; no hole or duplicated independently capped ends. |
| R04 four-way | R03 plus endpoint=(0,-30) | One degree-4 junction and four coherent mouths. |
| R05 roundabout | Closed 16-node ring `p[k]=(20*cos(2*pi*k/16),20*sin(2*pi*k/16))`, k=0..15, width 4; 4 radial arms to radius 50 at k=0,4,8,12 | Ring interior remains open; 4 shared-node junctions; closed seam UV/position continuity. Exact trigonometric formula is the fixture definition. |
| R06 parallel | `[(0,0),(100,0)]` and `[(0,10),(100,10)]`, widths 6 | Two components, no junction; disjoint surfaces, combined area 1200 m². |
| R07 mixed widths | R03 with widths 4,8,12 in listed endpoint order | Mouth widths preserved; intersection does not use a single global width. |
| R08 bridge | Deck line `[(-40,0),(0,0),(40,0)]`, width 8, bridge=true, layer=1; deck top Z=8; water rectangle x=[-20,20],y=[-30,30], water Z=2, bed Z=-3; ground crossing `[(0,-30),(0,0),(0,30)]`, Z=0, separate node IDs | No cross-layer junction; deck above water by 6 m throughout water interval. This explicit physical target is not claimed as an automatic Streets.gl raw-tag behavior. |
| R09 tunnel | `[(0,-40),(0,40)]`, tunnel=yes, layer=-1; surface line `[(-40,0),(40,0)]`, separate IDs | Normalize grade separation; reference raw filter may omit underground feature. Record exclusion as expected policy, not a missing mesh defect. If native tunnel display enabled, no surface junction. |
| R10 side overlays | R01, width 6, sidewalk both, cycleway left; extension width 2 each | Left/right boundary widths follow qualifier branch; do not mirror the left cycle lane onto the right. Compare reference overlay result and visible mask. |
| R11 lanes/rail | R01 lanesForward=2, lanesBackward=1, width=9; separate parallel railway at y=20, width=3 | Correct directional lane UV region; railway uses rail semantics, not roadway stripes. |
| R12 fence/deck | R08 fence lines y=±4, x=-40..40, bottom Z=8, top Z=9.2 | Barrier bottom coincides with deck edge; absence of a fence feature must not be conflated with failed barrier extrusion. |
| R13 crossing without node | Two segments (-20,0)..(20,0), (0,-20)..(0,20), no shared vertex | Reference shared-vertex graph does not invent crossing node. Data adapter policy tested separately. |

## Exact building fixture definitions

Common values: terrain Z=0, minHeight=0, total height=12, levels=3, roofHeight=0, flat roof, no smoothing unless specified. Use neutral material for geometry comparisons.

| ID | Input | Analytical expected result |
|---|---|---|
| B01 rectangle | Outer `[(0,0),(20,0),(20,10),(0,10)]` | Footprint 200 m²; flat roof Z=12; 2 roof triangles and 8 wall triangles for unsplit hard-edged reference-free baseline (no bottom). Render duplication may change vertex count. |
| B02 concave | Outer `[(0,0),(12,0),(12,4),(4,4),(4,12),(0,12)]` | Area 80 m²; 4 footprint triangles without Steiner points; no triangle covering notch. |
| B03 courtyard | Outer square (0,0)..(20,20); hole `[(6,6),(6,14),(14,14),(14,6)]` | Area 336 m²; hole remains empty; 8 footprint triangles for 8 boundary vertices and one hole, no Steiner points; interior-facing courtyard walls. |
| B04 multi-polygon | B01 plus translated B01 by (40,0), one source ID, separate outer ownership | Two connected components; combined area 400 m²; skeleton per component; shared source identity survives batching. |
| B05 gabled | B01, roofHeight=4, totalHeight=12; explicit oriented basis ridge along X | Eaves Z=8, ridge Z=12 at y=5; wall skirt and roof share boundary heights. Compare exact reference orientation mapping independently. |
| B06 hipped | B01, roofHeight=4, totalHeight=12 | Eaves Z=8; skeleton ridge from (5,5,12) to (15,5,12); no gable walls at x=0/20. |
| B07 parts | Outline B01; part A rectangle x=[0,10],y=[0,10], min=0,height=12; part B x=[10,20],y=[0,10],min=0,height=20; stacked part C x=[2,8],y=[2,8],min=12,height=24 | Preserve parts/identity; no arbitrary floating offset; outline policy compared separately; C spans Z=12..24. |
| B08 missing height | B01 with only building=yes; remove height/levels/roof fields | Resolve raw default levels=1 and 4 m level-height policy; compare foundation/roof defaults using raw helper independently from typed-vector helper. |
| B09 skillion | B01, direction=N and then E; roofHeight=4,height=12 | Plane remains within specified total-height bounds; direction rotates high edge under documented compass/axis mapping; skirt matches plane at all vertices. |
| B10 presence | Four variants: missing roofHeight; explicit 0; explicit 4; roofLevels=0 | Variants must retain presence through adapter. Snapshot expected raw-helper and vector-helper outputs separately; do not force false equivalence. |
| B11 profile/concavity | B02 with oriented gable/gambrel/round/saltbox; repeat B03 | No triangles spanning notch/courtyard; profile height field and skirt coherent. Reference-specific triangle counts require future golden capture. |
| B12 radial | Concave U: `[(0,0),(12,0),(12,12),(8,12),(8,4),(4,4),(4,12),(0,12)]`, pyramid | Centroid may lie outside usable footprint; use reference interior-pole fallback. Record reference radial limitations rather than inventing hole support. |
| B13 foundation | B01 on plane Z=0.1*x; metadata-absent versus explicit-height variants | Terrain extrema 0 and 2 m; reference foundation variant uses max height plus foundation walls; ordinary variant uses minimum. |

Repeat B01–B06 with reversed winding, duplicate closing vertex, one repeated adjacent point and one collinear inserted point. Valid normalized coverage should remain stable. Bow-tie `[(0,0),(10,10),(0,10),(10,0)]` must produce an explicit diagnostic or a documented repair; never silently accept invalid triangles as parity.

## Terrain, coastlines and seam fixtures

T01 plane: grid coordinates x,y in {0,10,20,30,40}, heights `0.1*x+0.2*y`. Clip R01 restricted to x=[0,40] and arbitrary diagonal triangles; every output point must satisfy the same plane plus configured offset.

T02 saddle: one cell corners (0,0,0),(10,0,0),(10,10,10),(0,10,0), run each diagonal orientation and neighboring parity. At the center, one diagonal interpolation gives 5 and the other 0; the test detects accidental bilinear interpolation (2.5). Translate across tile boundaries and retain the same canonical grid ownership.

T03 water/shore: outer rectangle x=[0,100],y=[0,60] with island hole x=[40,60],y=[20,40]. Flat water Z=2, bed Z=-3, bank Z=3. Water area 5600 m²; island not filled; bed lower than water; banks meet shoreline without gaps. Repeat split at x=50 and compare merged geometry to the unsplit polygon. This is the user's physical target; reference water rendering alone is not proof of a bathymetry solver.

T04 incomplete coastline: open polyline [(0,0),(20,10),(40,0)] crossing the region boundary. Expected: request/context requirement or diagnostic; no invented filled land/water polygon. T05 missing DEM texel: explicit missing flag must propagate to chosen fallback and diagnostics; do not convert missing into legitimate sea level without recording it.

## Metrics and proposed acceptance thresholds

Thresholds below are proposed initial tolerances, not measured results or guaranteed universal values. Freeze them with fixtures before implementation comparisons.

| Metric | How to measure | Proposed acceptance |
|---|---|---|
| Geometry correctness | Symmetric difference area, boundary Hausdorff distance, connected components/holes | Correct components/holes; synthetic area error <=1e-6 m² or scale-relative tolerance; documented tolerance per dataset |
| Vertex / triangle count | Count expanded vertices, unique welded positions and indexed triangles separately | Record all three; exact count only for defined simple baseline, otherwise explain triangulation differences |
| Degenerate triangle count | Repeated indices/nonfinite coordinates/near-zero cross product | 0 unexpected degenerates; threshold scaled to local units |
| Normal consistency | Dot normal with oriented face; length and hard-edge checks | Finite unit normals within 1e-4; correct facing; no unintended smoothing across gables |
| UV validity | Finite values, seam continuity and phase across cuts | No NaN/Inf; interpolation error <=1e-5 for synthetic fixtures; UV need not lie in [0,1] |
| Roof/terrain surface distance | Sample interior and boundary, not only vertices | Synthetic <=1e-5 m; real reference comparison initial <=0.01 m after canonical conversion |
| Mesh generation time | Monotonic CPU wall time per stage and total | Report median/p95, cold/warm separately; no target speedup claimed yet |
| Peak memory | Process peak plus worker/output allocations | Report MB, baseline subtraction and concurrency; include temporary conversion buffers |
| Collision generation time | Request-to-ready wall time and GameThread work | Separate cook/application time; record cancellation and async behavior |
| Draw calls | Unreal Insights/stat capture with fixed viewport/settings | Record section/material/chunk counts; browser draw calls are not directly equivalent |
| Visual similarity | Matched camera, neutral shaded/depth/normal/silhouette renders | Report geometry masks and distance images; exclude water color/tree type; no claimed pixel identity |
| Responsiveness | GameThread frame times during import/apply | Record p95/max and longest stall; proposed 4 ms application budget per frame, tune to target hardware |

## Benchmark protocol

After implementation approval: run one worker first for reproducibility, then bounded concurrency; use identical fixed datasets at 1, 4 and 16 adjacent tiles, record feature counts rather than assuming comparable complexity. Separate download, decode, normalization, graph, terrain clipping, roof/wall generation, packing, GameThread apply and collision. Search/download seconds are not geometry speed.

Use one warmup plus 10 measured runs per configuration, reporting all failures and median/p95/min/max; do not discard slow runs. Cold cache tests require a separate temporary test cache, never clearing the user's caches. Record CPU/RAM/GPU, OS, engine patch, build configuration, source hashes, data hashes and settings. Run both UE 5.5.4 and 5.7.1. Do not reuse compiled DLLs between engines.

Test repeated import, cancellation, actor deletion during work, closing importer, terrain completion after cancellation and stale generation results. Verify no off-thread UObject mutation and no stale component application. Benchmark invalid input handling and huge polygons separately.

## Golden-output capture and acceptance workflow

1. Export normalized input records and height fields with identities/hashes. Confirm the reference and native pipeline consume the same arrays before comparing meshes.
2. Capture reference builder outputs in canonical coordinates before renderer transforms. Capture native outputs at equivalent stage; separate fallback diagnostics.
3. Compare area/boundaries/heights, then normals/UV/material IDs. Treat differing triangulation as allowed only if topology and sampled surface match.
4. Apply through existing Unreal adapter, capture depth/normal/silhouette plus final scene. Verify collision separately.
5. For Cologne cathedral and river bridges, capture the actual relation/part/barrier/deck data and camera; no fixed landmark result is claimed from historic screenshots.
6. Store metrics and artifact hashes in a later benchmark report. Only declare a case passing when evidence exists. If reference itself fails a case, record reference limitation and explicit native target deviation.

Current result matrix: all executable geometry tests, UE compatibility builds, performance measurements and visual goldens are **NOT RUN**. This milestone supplies reproducible definitions and expected invariants only.
