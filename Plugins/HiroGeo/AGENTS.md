# Project guidance

- All geometry fixes must be globally applicable and dataset-independent. Cologne is the primary validation dataset, not a special-case implementation target. Never hardcode geographic coordinates, OSM IDs, building names or city-specific exceptions. Preserve previously validated behavior and support future cross-region regression validation.

- Standalone, DCC-agnostic C++ Core is the primary architecture; Unreal Engine 5.5.4 is the active adapter target. Streets.gl output parity is the initial goal. Cologne is the primary validation dataset; Zurich remains a cross-region regression reference.

## Engineering methodology

- **Horseshoe Model:** reconstruct the current and reference implementations into explicit architectural/algorithm contracts before forward engineering a replacement. Follow evidence from raw input through final mesh output; preserve validated behavior throughout.
- **Architecture Reconstruction:** reuse discovery reports, Graphify indexes and `docs/streets-gl-port/ROAD-SIDEWALK-PIPELINE-COMPARISON.md`; verify the active source paths, Core/Legacy routing, coordinate frames, grade domains, ownership and adapter boundaries. Graphs and historical reports are navigation aids, not current-source authority.
- **Mandatory Streets.gl subsystem discovery:** before proposing or porting behavior, document each relevant reference subsystem's actual end-to-end construction pipeline in `docs/streets-gl-port/STREETSG-L-SUBSYSTEM-DISCOVERY-CHECKLIST.md`: inputs and feature classification; preprocessing and execution sequence; algorithms or pseudocode; intermediate structures; dependencies and decision branches; edge cases and fallback behavior; geometry, UV and material generation; output buffers and resource ownership; performance techniques; and exact source paths/symbols. Reuse verified reports, mark unknowns explicitly, and never invent undocumented behavior. Close a subsystem only when this evidence is recorded; visual resemblance alone is insufficient.
- **Gap and Dependency Analysis:** separate source-data/importer differences, algorithm differences and proven defects. Record reference symbols, current behavior, missing contracts, prerequisites and uncertainty. Use the existing comparison report's milestone plan; avoid duplicate investigations and reports.
- **Incremental Algorithm Porting:** port one confirmed dependency-ready algorithm slice at a time into the independent C++ Core, with UE 5.5.4 limited to adaptation/rendering. Streets.gl source is the algorithmic reference; visual differences alone do not justify geometry changes. Preserve provenance, materials, grade separation and validated fixes; never use dataset-specific branches. Defer performance optimization.
- **Differential and Regression Validation:** compare identical input, bounds, resolved tags, units, elevation/cache state and generation paths. Inspect intermediate contracts and final geometry against reference output, distinguish contact from penetration and appearance from geometry, and retain focused regression evidence. Define acceptance criteria and tolerances before claiming parity. The user performs manual runtime validation; build success is not visual acceptance. Respect each task's authorization for builds/tests; target UE 5.5.4 only.
- **Licensing:** follow `docs/streets-gl-port/08-DEPENDENCY-AND-LICENSE-AUDIT.md`. Before adapting or redistributing code, record its original repository/path/symbol and source hash or revision, retain required copyright/license notices, and check dependency/transitive licenses independently. A wrapper license does not cover its native backend or dataset; unresolved license evidence is a reuse/release blocker.

## Graphify workflow

- Before broad exploration, consult `graphify-out/graph.json`; for Streets.gl algorithm parity, consult `graphify-streets-out/graph.json`. Specify `--graph` when querying the reference graph.
- Graphs are navigation aids, not authoritative source code. Read the actual source files before changing them, and check the coverage and integrity reports for limitations.
- Refresh relevant graphs after changes when useful using the manual commands in `graphify-out/GRAPHIFY_WORKFLOW.md`. HiRo Geo refresh uses Graphify's local per-file extraction cache; the installed extractor bypasses that cache for JavaScript and TypeScript. Avoid unnecessary full rescans and semantic extraction.

## Tool and validation rules

- Use the existing Graphify graphs for architecture discovery and Streets.gl comparisons before broad repository searches. Refresh a graph only when relevant structural changes require it.
- Prefer Serena MCP for semantic symbol lookup, references, and targeted code inspection.
- Use supported RTK commands explicitly when automatic hooks are unavailable; avoid wrapping a command twice.
- Preserve separate Clangd compilation databases for Core C++17 and Unreal Engine 5.5.4.
- Keep Core independent of Unreal Engine and other DCC applications. Target Unreal Engine 5.5.4 only; use Cologne as primary validation and Zurich for cross-region regression. Achieve Streets.gl parity before unrelated improvements.
- Minimize token usage, file reads, tool output, and report length. Do not run unnecessary builds or tests. Do not perform Git operations without explicit authorization.

- Geometry acceptance prioritizes visual fidelity, mesh validity, shared-boundary continuity and measured performance. Bounded synchronized shared-vertex displacement is permitted under docs/architecture/GEOMETRY-APPROXIMATION-CONTRACT.md when topology, connectivity and provenance are preserved. Existing mesh validation and regression thresholds remain mandatory.
