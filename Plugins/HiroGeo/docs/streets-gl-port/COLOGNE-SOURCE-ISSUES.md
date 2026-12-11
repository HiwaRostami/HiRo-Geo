# Cologne source inventory — 27 November 2026

Reference: `C:/Users/Melal.co/Downloads/map (17).osm`. User-supplied totals are context, not runtime measurements. No tests or runtime validation performed.

| Priority | Source finding | Reference comparison / next evidence |
|---|---|---|
| F1, corrected | Grid fence pre-clip included `bSuppressOutline` buildings; `GenerateBuildingMeshes` excludes them. This could delete valid fences within a non-rendered cathedral outline. | Now skips suppressed outlines, matching common barrier preparation. Streets.gl constructs fences from supplied vertices as hugging geometry; its FenceBuilder does not itself clip building volumes. |
| F2, unresolved | Grid and common fence clips use raw heights, whereas final walls use terrain-shifted bases and part/nonpart height rules. Courtyard handling differs between these clips. | Candidate ways 211466086/091/092/093, 821422350 and 1041474758 require actual wall-span confirmation. A 2D crossing or layer match is insufficient. No penetration fix claimed. |
| R1 | Way 24592789 has `sidewalk=separate`; 31901074 and 131959462 lack a top-level `sidewalk` tag in the inspected subset. Core StreetEngine emits attached sidewalks only for explicit side/both tags. | Separate mapping alone does not prove duplicate generation. Check per-side tags and Legacy ownership before changing ribbons. |
| R2 | Way 8108227 explicitly has width=4 and sidewalk=both. Loader honors positive explicit width; Core carries source tags/width and has independent fallback logic. | Default width and attached-sidewalk width must be compared by road class against Streets.gl qualifiers; no blanket width scaling justified. |
| R3 | Core StreetEngine offsets sidewalks, unions road material families and subtracts carriageways; Legacy generates ribbons and junction hulls separately. | Curves, joins and cross-pipeline continuity require per-junction ownership evidence. Do not infer all visible seams have one cause. |
| R4, corrected | Previously asphalt footways could occupy conflicts before later carriageway material families, or merge with same-material carriageways. | BuildStreets now processes carriageway buckets before independent footway buckets and attached sidewalks, retaining material IDs and existing grade eligibility. UE build passed; runtime validation pending. |
| A1 | 15990106/15993541/160627783 are area=yes pedestrian polygons; 160627783 is layer=1, level=1. | HiRo ground composition differs from Streets.gl projected z-index composition. Audit area routing separately from linear pedestrian paths; no conversion to road ribbons justified. |
| V1 | Core Normalize elevation keys include layer/bridge/tunnel, not level. Road adapter partitions non-ground roads to Legacy. Fence 821422350 has layer=1 but no bridge tag in inspected data. | Layer/level are ordering/topology metadata, not reliable metric elevation. Preserve building passages and elevated rails until actual height evidence exists. |
| M1 | Core road adapter supplies UV-derived tangents/material IDs; Legacy area surfaces use UV1 atlas slices; terrain uses a separate biome MID. | Material/UV mismatch remains unconfirmed for the listed roads; preserve verified terrain/vegetation and barrier settings. |

## Deferred roof discrepancies

Remaining roof discrepancies are deferred by user instruction until identical-input Streets.gl comparison is possible. Preserve validated geometry; do not infer a defect from unmatched rendered inputs.

All six cathedral skillions have height45/roofheight10 and no roof:orientation. Part IDs, tagged downslope and footprint long-axis bearing respectively: 691247247 (67.5°/77.26°), 691247250 (112.5°/102.82°), 691247251 (45°/46.55°), 691247252 (135°/130.82°), 691247253 (157.5°/158.31°), 691247254 (22.5°/18.01°). First pair's ~10° directional skew is present in the source data; Streets.gl and HiRo prioritize the explicit direction. Logged vertex elevations match the reference slope formula within 0.000007 m. No slope-sign/height defect proven; visual pair identification remains unresolved.

North tower base206020152 explicitly pyramidal (height71/default roofheight4), upper207377042 min_height71/height157.38/roofheight61.6; Streets.gl's inspected stacking path does not flatten that base. Separate buttress1233649406 is flat at15 m and was emitted flat. Tower discrepancy remains deferred pending matching historical/current inputs.

Next roof action: compare identical input and matched roof/wall meshes and visual part identities. No further speculative shape/height changes.

## Separate performance issue: local versus online generation

Reported online ~6 s versus local >15 s is not a controlled comparison. Online/cache mode calls QueueMapBuild with selected bounds; local mode calls it with file path and derives file bounds. Local bounds extraction reads the complete XML file before the shared loader parses it. Both converge on SpawnHiroGeoActorAndBuild/GenerateAsync; asynchronous parsing uses LoadHiroGeoData. Cached DEM can bypass the provisional flat mesh; a cold DEM can cause flat generation followed by a terrain rebuild. Mesh preparation, collision creation and material preparation are shared downstream.

This establishes extra local file I/O and several cache/bounds confounders, not the actual time bottleneck. No matched input/bounds/settings/cache-state stage measurements exist under this iteration's no-runtime constraint. No timings invented, optimization implemented, or build requested solely for performance investigation. Next measurement must use identical file bytes, bounds, generation flags, DEM cache state and stage boundaries.
