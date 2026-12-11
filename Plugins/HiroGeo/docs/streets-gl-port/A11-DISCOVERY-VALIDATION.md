# A11 — A1–A10 discovery validation

**Result: conditional readiness.** The inspected Streets.gl client contracts are sufficiently source-backed to port documented algorithm slices, but the discovery does not justify claiming or implementing complete parity across all subsystems. Several construction contracts are still unresolved in the local client, some inputs are produced by an unavailable backend, and no identical-input reference goldens have been captured. The A12 HiRo comparison is complete in `A12-ARCHITECTURE-GAP-ANALYSIS.md`; these evidence and parity blockers remain open.

## Audit scope and method

Reused the A1–A10 reports and Graphify graphs; no full source/index rescan was performed. Targeted source checks covered the A10 call chain in `src/app/{App.ts,SystemManager.ts}`, `src/app/systems/{TileSystem,TileLoadingSystem,MapWorkerSystem,SceneSystem,RenderSystem}.ts`, `src/app/world/worker/{MapWorker,WorkerInstance}.ts`, `src/lib/tile-processing/tile3d/{providers/Tile3DFromVectorProvider.ts,buffers/Tile3DFeaturesToBuffersConverter.ts}`, `src/lib/render-graph/RenderGraph.ts`, and `src/app/render/{PassManager.ts,passes/GBufferPass.ts}`. The material/geometry and per-feature source references remain in A3–A9. Findings below distinguish direct source behavior from backend, data, license or measurement gaps.

## Corrections and reconciliation

1. The master’s introductory runtime item previously said worker-to-GPU lifecycle tracing was still needed. A2/A9/A10 now establish the observed message flow, transferable-buffer handoff, main-thread tile attachment, lazy GPU upload, render-graph execution and tile disposal. The master summary now reflects that and retains shutdown/cancellation/resource risks.
2. The master’s broad module note said worker message variants were unreconstructed. The observed `Start`, `Success`, `Error`, `RequestHeight` and `Height` messages are now listed; the full dependency DAG for every renderer subsystem and backend is still unknown.
3. `04-GEOMETRY-MATH-AUDIT.md` said Earcut internals were unavailable. The exact local 2.2.2 source and ISC license are present in `Source/streets-gl/node_modules/earcut/`; that historical statement is corrected. The source algorithm is summarized below. This closes source availability, not differential validation or general triangulator equivalence.
4. `06-UNREAL-COMPATIBILITY.md` and the M6 row in `07-PORTING-ROADMAP.md` mentioned UE 5.7.1 as a required target. Those comparisons are historical only; both documents now state the project’s active UE 5.5.4 target.
5. `08-DEPENDENCY-AND-LICENSE-AUDIT.md` marked exact package notices unavailable after failed network retrieval. Targeted inspection found matching local manifests and LICENSE files for the installed versions: earcut 2.2.2 ISC, polylabel 1.1.0 ISC, rbush 3.0.1 MIT, polybooljs 1.2.0 MIT, simplify-js 1.2.4 BSD-2-Clause, straight-skeleton 2.0.1 MIT wrapper, and pbf 3.2.1 BSD-3-Clause. This verifies package-level notices only. Transitive packages, CGAL/Wasm payload, untracked source revisions, texture/model/font/data rights and distribution scope remain separately gated.
6. `00-DISCOVERY-REPORT.md` is explicitly a 2026-11-15 point-in-time report. Its “M1 unstarted/no baseline” statements are not current status and are not rewritten as current findings. `SOURCE-SNAPSHOT.md` likewise identifies a dated local baseline, not current Git state or upstream revision.

## Source-closable triangulation gap: Earcut 2.2.2

`src/lib/tile-processing/tile3d/builders/Tile3DMultipolygon.ts::getFootprint` supplies outer and hole rings to the imported `earcut` function. The exact dependency source inspected is `node_modules/earcut/src/earcut.js`, SHA-256 `93a88283ffd2d823a6067c61ba00ae72859a92663e8c7d7da23298664bcb46b8`; its package `LICENSE` is ISC, Copyright (c) 2016 Mapbox. Relevant functions are `earcut`, `linkedList`, `filterPoints`, `eliminateHoles`, `findHoleBridge`, `earcutLinked`, `isEar`, `indexCurve`, `cureLocalIntersections` and `splitEarcut`.

Verified algorithm, in source order:

```text
normalize outer ring into circular doubly linked list with requested winding
normalize each hole ring in opposite winding
for holes sorted by leftmost x:
    find a visible bridge from its leftmost point to the outer ring
    splice the hole into the outer boundary; filter duplicate/collinear nodes
if flat coordinate count > 80 * dimension:
    compute outer bbox and build Morton/z-order links for candidate pruning
while polygon has more than two edges:
    find a convex ear with no blocking reflex vertex; emit its source indices
    remove ear node and continue after the next node
if a full pass finds no ear:
    filter duplicate/collinear nodes; retry
    cure local intersections; retry
    split on a valid diagonal and recursively triangulate both rings
return flat triangle index list
```

Facts/limits: output indices address original coordinate records; ring orientation is normalized in the linked list. The fast path uses z-order pruning only above its source threshold. Hole bridges are constructed by `findHoleBridge` and `splitPolygon`; the no-ear path emits local repair triangles before final diagonal recursion. This is the reference dependency’s actual fallback behavior, not a proof that malformed input is repaired without artifacts or that its numeric output matches another implementation. The ISC notice and source hash were already recorded for the scoped one-outer-ring HiRo adaptation in `STREETS-GL-NOTICE.txt`; this summary does not authorize broader copying or claim tests/goldens passed.

## Portability assessment by subsystem

| Subsystem | Can its documented method be ported without inventing it? | Readiness / gap class |
|---|---|---|
| Application lifecycle, scheduling and worker transport | Yes for the observed client path in A2/A9/A10. | **NON-BLOCKING** to geometry-method porting. Cancellation, shutdown, worker-map cleanup and error recovery are not implemented as reference contracts; do not copy source-evident lifecycle defects as desirable behavior. |
| PBF client decode and feature dispatch | Yes for the client protobuf decoder, tag mapping and provider call path in A3. | **EXTERNAL / BLOCKING** for end-to-end equivalence: server-side Planetiler preprocessing, exact served snapshot and derived tags are not in the local source tree. Raw OSM cannot be assumed equivalent to processed PBF. |
| Shared polygon/polyline geometry | Yes for described wrappers, terrain clipping and Earcut 2.2.2. | **PARTIAL**: full Earcut source is now known; external skeleton/polylabel/Boolean behavior is only as complete as each audit. Do not extend an algorithm beyond its traced inputs and fallback contract. Exact-input goldens remain **BLOCKING** to parity claims. |
| Roads, junctions and sidewalks | RoadBuilder control points, widths/material IDs/UVs and several side paths are documented. | **BLOCKING** for a complete junction/sidewalk port: the checklist leaves fill/triangle-union semantics and several crossing/curb/continuity cases open. Port only source-defined segments and overlays until those contracts are closed. |
| Buildings and roofs | Wall/window generation, height rules and named roof builders are documented in A6/03. | **PARTIAL / EXTERNAL**: active backend relation/part assembly and its data revision are unavailable; selected geometry fallbacks/validator limitations remain. Builder methods can be ported for normalized inputs, but not backend assembly behavior. |
| Terrain and elevation | Client grid interpolation, terrain projection, shaders and mask inputs are source-backed in A4/A7/A8. | **EXTERNAL / BLOCKING** for numeric dataset parity: service source, served DEM version, vertical datum and nodata contract are not established. The local client method itself can be ported with explicit inputs/fallbacks. |
| Bridges and tunnels | Classification/filtering evidence exists; `type=bridge` mapping to pavement can provide a deck surface. | **BLOCKING** for generic structure parity: no general deck/profile/tunnel-volume construction method is established. `isUnderground` is a filter, not a tunnel builder; do not invent one. |
| Rail, barriers, water, land use and vegetation | Mapped feature-specific dispatch/builders/material paths are source-backed in A7. | **PARTIAL**: port only enumerated feature methods; backend derivation, model/species selection, some level/deck relations and edge cases remain **EXTERNAL/UNKNOWN**. No generic fallback should be fabricated. |
| Materials, UVs and rendering | A8/A10 establish texture IDs, UV conventions, shaders, passes and buffer submission. | **PORTABLE CONTRACT** for source-defined behavior. Exact UE visual parity is an adapter comparison for A12; assets require independent provenance and may not be copied based on source-code MIT alone. |
| Runtime quality and performance | Queue limits, caches, transfer paths and resource disposal calls are documented in A9/A10. | **NON-BLOCKING** to geometry algorithm discovery, but runtime error/cancellation and tracker-identity risks need separate correction before relying on equivalent lifecycle behavior. No benchmark or memory bound is established. |

## Classified unresolved gaps

### BLOCKING — stop only the affected parity scope

- **B1 Junction fill/ownership:** exact reference coverage domain for acute/overlapping approaches and junction surfaces remains explicitly open in the checklist and road audit. Do not claim or implement an invented fill/ownership rule.
- **B2 Identical-input acceptance:** report 09 defines fixtures and protocol but does not contain executed reference-vs-HiRo goldens for every subsystem. A source-described algorithm can be implemented, but parity claims require captured matching normalized inputs and outputs.
- **B3 Full structure geometry:** the available source does not establish a generic bridge/tunnel volume or elevation construction algorithm. Limit the port to actual pavement/filter paths until evidence supplies the missing behavior.
- **B4 Direct dependency/backend reuse:** exact local notices close package-level license uncertainty for listed packages, but code reuse still requires source hash/revision and symbols plus transitive review. The straight-skeleton wrapper’s MIT notice does not settle CGAL/Wasm terms; native CGAL/GMP/MPFR distribution is also unresolved.

### EXTERNAL — not closable from this client checkout

- **E1 Processed vector-tile provenance:** backend preprocessing configuration, served OSM snapshot, simplification/clipping and derived-tag generation.
- **E2 Elevation provenance:** data-service/version, vertical datum, nodata and service caching/retention terms.
- **E3 External assets/data:** per-image/model/font and OSM/DEM service or dataset grants. Use authored/licensed assets and validated local data contracts; source MIT is not a data license.
- **E4 Provenance freshness:** source snapshot hashes date to 2026-11-15 and do not establish current Git/remote state. Git was not used. Before adapting exact code, record the current source hash/revision required by AGENTS.md.

### NON-BLOCKING to algorithm discovery; required before corresponding product claims

- **N1 Performance budgets:** no stage timing, allocation/copy count, peak CPU/GPU memory or steady-state tile churn measurements. Defer optimization; do not publish scalability claims.
- **N2 Lifecycle robustness:** worker cancellation/shutdown, retained `tilesInProgress` records, failed-tile retry, rejected-height-request recovery, and the vector height-cache owner/release identity mismatch are source-evident risks in A2/A9. These do not obscure construction formulas but do block claims of safe bounded lifecycle behavior until addressed.
- **N3 Unsupported/edge fallback validation:** some feature families, malformed geometry and roof/terrain failure paths have documented branches but no complete differential fixture results. Do not silently generalize observed fallback behavior.
- **N4 Full-render-graph matrices:** resource dependency/topological order is source-backed, while every settings combination and output has not been enumerated. This does not block the mesh-construction Core; it blocks claiming exact renderer-frame equivalence.

## Readiness decision and next boundary

A1–A10 are validated as a **bounded source-discovery set**, not complete closure of every row in the mandatory subsystem checklist. Source-faithful algorithm slices are available for documented road segments, selected surface/terrain operations, named building/roof builders, feature handlers and rendering contracts. Do not begin unverified junction fill, generic bridge/tunnel construction, PBF backend reproduction or dataset-exact elevation parity without the missing evidence. A11 closes document contradictions and available Earcut/package-notice questions only. The completed A12 comparison ranks the active HiRo gaps while preserving B/E/N statuses and does not recast missing inputs as algorithm defects.
