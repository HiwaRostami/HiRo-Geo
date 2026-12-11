# Milestone 0 — Engineering discovery report

Date: 2026-11-15. Status: source audit delivered; implementation, build validation and visual parity are **not** approved or demonstrated.

## Scope and preservation

The actual plugin inspected is `C:\Users\Melal.co\Desktop\Source\Plugins\HiroGeo`. The project descriptor is `C:\Users\Melal.co\Desktop\Source\Source.uproject`. Reference code was inspected separately at `C:\Users\Melal.co\Desktop\Source\streets-gl`; it was not copied into the plugin. Official upstream: https://github.com/StrandedKitty/streets-gl . The local snapshot is identified by per-file SHA-256 in [SOURCE-SNAPSHOT.md](SOURCE-SNAPSHOT.md), not by an asserted upstream revision.

No Git commands were executed. Branch, HEAD, remote synchronization and uncommitted-change status are **unknown**. Existing files are user work regardless of inferred age. No source, configuration, assets, engine files or dependencies were changed; only this documentation directory was written. No backups, builds, installs, cache cleanup or implementation were performed. The snapshot covers 66 authored plugin source/config/resource/test files and 889 reference files, not every binary, asset or vendored header. It cannot establish whether pre-existing changes were committed.

## Findings answering the ten discovery questions

| Question | Evidence-based answer |
|---|---|
| 1. Road quality algorithms | `RoadGraph.initIntersections`, `IntersectionPolygonBuilder.getPolygon`, `RoadBuilder.build/getControlPoints`, endpoint trimming in `VectorPolylineHandler.processPathEnd`, lane UV selection, and `GeometryGroundProjector.project`-family grid clipping. `projected.vert` adds height with terrain-triangle interpolation. Correct profiles and the same terrain topology matter together. See report 02 for exact paths. |
| 2. Building quality algorithms | Ring assembly/classification, `Tile3DMultipolygon.getFootprint`, `HippedRoofBuilder` straight-skeleton faces, gable cap conversion, `OrientedRoofBuilder` footprint-triangle slicing, `SkillionRoofBuilder`, radial roof profiles, and shared roof skirts/facade-height overrides consumed by `WallsBuilder`. Metadata interpretation precedes all geometry. |
| 3. Direct C++ candidates | Width/default tables, road control-point construction, junction trimming, profile roof slicing, wall/roof UV rules, normal rules, coordinate formulas, typed feature records and deterministic batching. Preserve numeric semantics explicitly; do not blindly translate JavaScript null/undefined to zero. |
| 4. Unreal replacements | Mesh upload/components, rendering/material submission, collision cooking, instancing, visibility and task scheduling. CPU terrain-conforming clipping remains necessary when replacing the browser height-displacement shader. Unreal's rendering does not replace the road or roof algorithm. |
| 5. HiRo limitations | Existing substantial implementation must be preserved: XML/GeoJSON ingestion, async build, PMC meshes, native CGAL/CDT, terrain/LERC, roads/railways/water/fences already exist. Differences include segment ribbons with outside join wedges rather than reference control points; snapped/layered junction rules; lost lane direction metadata; different oriented/automatic roof branches; pitch heuristics; outline suppression by part centroid; per-part terrain offsets; and different coordinate projection. These are source differences, not proven causes of each screenshot defect. |
| 6. Missing data | Directional lane counts, explicit-value presence, typed OSM references, preprocessed OMBB and exact tile rings/relations, bridge areas and independent barrier features, matched terrain sampling and data epoch. Raw OSM can supply many attributes, but a raw export alone is not the processed vector input of the live reference. |
| 7. Minimum sequence | Freeze normalized reference fixtures and coordinate convention; preserve complete metadata; establish geometry validators; port road surfaces/junctions and terrain conformity; port building parameter/roof-skirt contracts; integrate batched Unreal output; then tune performance. Report 07 defines gates. |
| 8. Reuse | Prefer existing XML/LERC and adapter infrastructure. Consider audited `earcut.hpp` for equivalent triangulation; keep existing CGAL bridge only after distribution-license clearance. Use a small spatial index or UE adapter index instead of adding JavaScript rbush. Do not import browser dependencies or the entire project. |
| 9. Engine risks | Installed targets are UE 5.5.4 and **5.7.1**, not an arbitrary 5.7 patch. Both have relevant mesh APIs, but headers are not compile certification. Build.cs warning settings changed; static-mesh build/collision behavior and CGAL/GMP/MPFR ABI require separate target tests. Report 06. |
| 10. Complexity | High: data parity, road junctions/terrain, skeleton and oriented roofs, part ownership. Medium: widths/profiles/wall UV, chunk output and cache invalidation. Low: isolated constants and parameter transfer once semantics are fixed. No duration or speed claims are made without measurements. |

## Important boundaries of the reference

The active `CombinedVectorFeatureProvider` requests processed PBF tiles. The existence of an Overpass provider does not mean the live application uses raw OSM. Its building-outline cleanup is called by the Overpass provider, not the active PBF path. The official README also describes modified Planetiler preprocessing and separately prepared coastlines. That backend was not present in the inspected local reference tree; full backend equivalence is an open gate.

The road graph groups coincident **vertices**, not arbitrary crossing segments. Its grouping is by path class, not a demonstrated bridge-layer topology solver. A vector area tagged `type=bridge` becomes pavement; fences are separate polyline features. No universal automatic guardrail creation or complete tunnel solid generator was established. Do not attribute every visible bridge to a hidden algorithm.

A completely identical image is not an acceptance claim: rendering, textures, camera, data epoch and optional terrain differ. The requested target is equivalent topology and geometry with identical normalized features and height field. Screenshot pairs alone cannot isolate an algorithm defect.

## Evidence and completion limits

The full reference tree was inventoried; geometry/data/worker paths were read selectively in detail. This is not a claim that all 889 files or every renderer shader were reviewed line by line. Root package manifests, lockfile, README, LICENSE, test/configuration structure and relevant shaders were inspected. Existing tests are mainly render-graph tests; no road/roof golden suite was found in that test inventory.

No executable reference baseline, engine compile, geometry benchmark, collision timing or reproduced Cologne/Zurich export was run. Deterministic fixture definitions and analytical invariants are recorded in report 09; measured goldens remain a prerequisite to implementation acceptance.

External lookup errors were preserved rather than silently treated as evidence:

- Epic web API URLs ending in `GeometryFramework/UDynamicMeshComponent?application_version=5.7` and `GeometryCore/FDynamicMesh3?application_version=5.7` returned “URL ... is not accessible via this tool”. Read-only installed headers supplied API evidence instead.
- `https://github.com/StrandedKitty/straight-skeleton/blob/main/LICENSE` returned `Failed to fetch ...: DisabledError`.
- Raw GitHub LICENSE requests for earcut v2.2.2, polylabel v1.1.0, rbush v3.0.1, simplify-js v1.2.4, pbf v3.2.1, polybooljs master, straight-skeleton master and earcut.hpp master each returned `Failed to fetch <URL>: DisabledError`. The affected external-license retrieval operation stopped. Exact locked-package notices remain unverified; report 08 lists these gates. No directory-access failure occurred in the required local roots.

## Deliverables

[01 — Module map](01-SOURCE-MODULE-MAP.md) · [02 — Roads](02-ROAD-ALGORITHM-AUDIT.md) · [03 — Buildings](03-BUILDING-ALGORITHM-AUDIT.md) · [04 — Mathematics](04-GEOMETRY-MATH-AUDIT.md) · [05 — Data](05-DATA-PIPELINE-AUDIT.md) · [06 — Unreal](06-UNREAL-COMPATIBILITY.md) · [07 — Roadmap and mapping table](07-PORTING-ROADMAP.md) · [08 — Dependencies/licenses](08-DEPENDENCY-AND-LICENSE-AUDIT.md) · [09 — Validation](09-VALIDATION-AND-BENCHMARK-PLAN.md).

**Next action requires explicit approval of Milestone 1.** Source discovery does not authorize a C++ port, dependency installation or changes to existing implementations.

## Final documentation verification

Verified on 2026-11-15: all ten requested numbered Markdown reports exist and are nonempty; internal report links and explicit reference `src/` paths resolve. The final SHA-256/size comparison matched all **66** recorded HiRo authored files and all **889** recorded reference files, with zero missing or changed entries. This proves preservation within the recorded baseline only, not Git cleanliness or a whole-disk audit. No Git operation was performed.

The source audit and documentation deliverables are complete within available evidence. Exact-version third-party notice verification, reference processed-data capture, executable geometry goldens and target builds remain explicitly unresolved/not run; they must not be represented as passed. Milestone 1 remains unstarted.
