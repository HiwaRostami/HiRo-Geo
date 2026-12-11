# Shared data contract

2026-11-15 architecture amendment. This specifies the host-independent target contract and distinguishes it from the untested Milestone 1 seed. See [CORE-AND-ADAPTER-ARCHITECTURE.md](CORE-AND-ADAPTER-ARCHITECTURE.md).

## Normalized feature records

All records use standard C++ values, with no host object pointers. Raw source records remain available for diagnostics and future interpretation. Missing, valid and invalid parsed attributes are distinct; an explicit zero or false is valid. Unknown tags remain verbatim UTF-8 strings. Derived defaults must retain their provenance and must not overwrite supplied values.

| Record | Required contents | Seed status |
|---|---|---|
| Source identity | Source namespace, feature kind, stable numeric OSM ID or lossless external string ID | Numeric OSM IDs present; external string identity pending |
| Raw data | Geographic nodes, ordered way node references, relation members/roles and tags | Standard maps and records present; XML adapter untested |
| Road | Ordered points/node IDs, width, lanes including forward/backward, oneway, raw tags and memberships | Present; parsing and unknown-value coverage need tests |
| Road segment / intersection | Stable source linkage, endpoint indices, incident segments, network class and grade context | Basic node/grade connectivity present; network-class policy pending |
| Building | Separate polygon outers/holes, disconnected polygons, part ownership, tags, height/levels, roof shape/height/direction/angle | Present as seed records; ownership and geometry parity untested |
| Elevation | Optional source elevation, bridge/tunnel/layer, datum, source, sampling/resolution policy | Basic attributes/datum present; complete provenance and resolved policy pending |
| Terrain sample | Location in declared frame, optional elevation, datum/source identifier | Present; sample-grid/frame package pending |
| Diagnostics | Stable code, source identity, element reference, severity and reason | Basic code/source/element present; severity/reason policy pending |

Outer rings are implicitly closed and counterclockwise in East/North coordinates; holes are clockwise. Removing a repeated closing coordinate is normalization, not permission to weld nearby distinct vertices. Reject or diagnose self-intersection, unassigned holes and invalid coordinates rather than silently inventing repaired topology. Preserve all explicit parent relationships; do not flatten multipart buildings into one footprint.

OSM relation/way identity and GeoJSON string IDs must not be conflated. Road direction is preserved before any winding normalization. Intersections require network and grade policy; a 2D crossing alone is insufficient. XML and GeoJSON input adapters must feed the same semantic normalization, without duplicate host-specific defaults.

## Frame and elevation package (required, pending implementation)

Every normalized dataset and mesh package carries a schema version and immutable frame: geographic origin (longitude/latitude degrees), projection identifier/parameters, horizontal unit and scale policy, vertical origin, vertical unit, vertical datum and tile/chunk identity. Positions are doubles relative to that common origin. Geographic source coordinates remain available through provenance.

Canonical axes: X East, Y North, Z Up, right-handed. Distances and heights must explicitly distinguish projected meters from physical meters when using Web Mercator. No per-feature origin inference or implicit latitude scaling. Adjacent chunks sample the same terrain triangles and use the same boundary ownership rule. Height sources with unknown/incompatible datums cannot silently be treated as interchangeable.

Terrain samples, road surfaces/decks and building bases use the declared frame and elevation policy. A layer number is never multiplied by an arbitrary height. Missing terrain/deck data produces a diagnostic or declared fallback, not zero. Any vertical separation needed for surface semantics is named, unit-bearing and recorded rather than hidden in mesh upload code.

## Standard mesh output (proposed; not yet in Data.h)

| Structure / stream | Definition and invariants |
|---|---|
| MeshPackage | Schema version, frame, chunk ID, mesh buffers, semantic material table, provenance and diagnostics; no UObject or renderer handles |
| Positions | `vector<Vec3>` doubles in canonical frame; finite values; hard edges/UV seams may intentionally duplicate positions |
| Indices | `vector<uint32_t>` triangle-list indices; count divisible by three; every index in bounds; partition before exceeding capacity |
| Normals | Per-vertex finite unit Vec3 values; count equals vertex count when present; absence explicitly declared for intentional later computation |
| UV sets | Named or numbered `vector<Vec2>` streams, per vertex; finite values, no forced [0,1] clamping because tiled UVs are valid |
| MaterialId | Stable semantic key/string mapped by adapters to host assets; no host material pointer or engine texture enum |
| MeshSection | First index, index count and MaterialId; triangle-aligned, nonoverlapping valid ranges covering renderable triangles |
| Source spans | Triangle ranges linked to source feature IDs and geometry roles; many spans may reference one source; retain all contributing IDs for shared junctions |
| Bounds | Derived finite bounds in the package frame, or explicitly absent for empty geometry |
| Geometry role | Road surface, rail, sidewalk, barrier, wall, roof, terrain, water or other semantic role; supports validation and material binding |

Front faces use counterclockwise orientation relative to outward normals. Adapter transforms with a negative determinant must reverse winding; normals use the inverse-transpose and normalization. Axis/unit conversion occurs once at the adapter boundary. Empty streams and empty geometry are supported with explicit status; a failed feature must not be reported as successful empty geometry.

Mesh sections need not correspond one-to-one to source features: material grouping can reduce sections while provenance retains triangle ownership. Collision is host-managed; optional future simplified collision geometry uses the same plain buffer contract. Do not require a particular host's mesh, LOD, collision or instancing API in Core.

## Ownership and determinism

Inputs are immutable during a generation job. Outputs own their buffers and move to the caller after completion. Views, if added, must state lifetimes. Stable ordering uses source IDs, member order and documented tie breakers, not hash-table iteration or worker completion order. Tests compare topology exactly where applicable and floating values using documented scale-aware tolerances; cross-compiler bitwise identity is not promised.

No stable STL binary ABI is promised across applications. Future language bindings require an isolated versioned C ABI and explicit allocation/release ownership. Schema evolution must be versioned and missing attributes remain distinguishable from explicit zeros.

## Required tests before acceptance

Metadata round trips including zero/false/invalid values; directional lanes; bridge/layer/network separation; relation roles and multipart ownership; GeoJSON string identifiers; holes and winding; coordinate round trips; elevation consistency; mesh indices/normals/UV/section ranges/provenance; deterministic repeated runs. Current execution status for all: **NOT RUN**. Fixtures and mesh output structures remain pending. This document does not assert visual parity with Streets.gl.
