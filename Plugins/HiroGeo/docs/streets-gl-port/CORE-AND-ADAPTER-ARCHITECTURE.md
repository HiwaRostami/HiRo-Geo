# HiRo Geo: standalone Core and host adapters

Architecture amendment, 2026-11-15. Proposed contract; implementation continuation awaits owner approval. This document supersedes host-coupled interpretations of the Milestone 0 roadmap. It does not authorize Road or Building Engine implementation.

## Dependency boundary

The Core owns semantic normalization, projection/elevation policy, geometry mathematics, validation and plain mesh output. Road/intersection, building/wall/roof and terrain geometry belong here when their later milestones are authorized. The Core must compile without an Unreal installation.

```mermaid
flowchart TD
  Readers["Input adapters: existing XML / GeoJSON readers"] --> Core["Standalone C++ Core"]
  Fixtures["Deterministic normalized fixtures"] --> Core
  Core --> Output["Versioned MeshPackage and diagnostics"]
  Output --> Unreal["Unreal adapter: 5.5.4 / 5.7.1"]
  Output --> Future["Future Unity / Blender / 3ds Max adapters"]
  Output --> SDK["Future standalone SDK / CLI"]
  Unreal --> Scene["Unreal components, materials and collision"]
```

Arrows show data flow. Compile-time dependencies point from every adapter to Core contracts, never from Core to an adapter. The SDK/CLI can also invoke Core directly. Input adapters translate transport/parser objects into Core-owned raw records; tag interpretation is Core policy, not duplicated by hosts.

Forbidden in Core: Unreal headers, UObject, FVector, FString, TArray, engine macros, engine logging, engine task APIs, GeometryCore/FDynamicMesh3, host allocators, render handles and any Unity/Blender/Max SDK types. A library being called GeometryCore does not make it host independent.

## Existing component allocation

Paths below are relative to this plugin. Allocation describes responsibility, not an instruction to move existing implementations now.

| Existing component | Core responsibility | Host responsibility and preservation |
|---|---|---|
| `Source/HiroGeo/Public/SharedGeometry/{Data,Normalize,Coordinates,Validation}.h` | Seed standard-C++ records, normalization and mathematics | Currently inside an Unreal module directory; independent build target remains to be added |
| `Source/HiroGeo/Public/OSMLoader.h`, `Source/HiroGeo/Private/OSMLoader.cpp` | Interpretation of tags, identifiers, relations and coordinates through normalized records | Existing XML parsing and Unreal containers remain operational; no loader replacement |
| Existing GeoJSON ingestion | Same normalized feature contract as XML | Existing reader stays; a lossless normalized GeoJSON bridge is still required |
| `Source/HiroGeo/Public/HiroGeoSharedDataAdapter.h`, `Source/HiroGeo/Private/HiroGeoSharedDataAdapter.cpp` | No host work belongs in Core | Copy loader records into standard values and translate Core coordinates into Unreal |
| Existing GeoMeshGenerator road/building routines | Future pure road/roof/wall mathematics and mesh generation | Preserve current generators as baseline; no migration in this amendment |
| Existing HiroGeoCGAL bridge and constrained triangulation | Potential independent geometry backend behind plain value contracts | Preserve present exception/RTTI and build isolation; no CGAL rewrite or new dependency |
| Existing HiroGeoLERC / terrain processing | Decoded height samples, interpolation and future terrain geometry mathematics | Preserve decoder and current integration; HTTP acquisition, engine caches and lifecycle remain host-side |
| Existing generation Actor and async pipeline | Reentrant CPU computation accepting owned input values | Scheduling, cancellation lifecycle, Game Thread mesh/component updates and generation gate remain Unreal-side |
| HiroGeoEditor and mesh/material/component code | None | UI, asset references, material binding, collision cooking, scene lifetime, instancing and engine LOD facilities |

## Minimal integration and directory plan

Keep all existing modules, configuration, assets and generators. After approval, establish a small `Core/` build root alongside `Source/`, with a CMake target and standalone tests. Initially the target may compile the existing four new standard-C++ headers directly through an explicit include directory; the directory name alone is not a dependency. Do not copy them into a second implementation. Moving these new headers to `Core/include/hirogeo/` is optional later, with forwarding headers if necessary; moving legacy generators is outside Milestone 1.

Use `hirogeo_core` as a C++17 target and `hirogeo_core_tests` as a CTest executable. A header-only seed can use an INTERFACE target; add compiled sources only when required. Compile tests in a translation unit which includes no UE headers or PCH. The Unreal adapter consumes the same implementation with the host toolchain. No Unreal dependency, toolchain discovery, download, FetchContent or package installation is permitted in the standalone build.

Future SDK language bindings should use a separately versioned C ABI with opaque handles or explicit POD buffer views, ownership and release functions. Do not expose STL containers as a stable cross-DLL ABI. In-process C++ callers may use standard containers with matching compiler/runtime settings. Neither ABI nor future host adapters are implemented in Milestone 1.

## Data and coordinate boundary

See [SHARED-DATA-CONTRACT.md](SHARED-DATA-CONTRACT.md). Core values use double precision, a declared local frame, and explicit units/datum. Canonical axes are East, North, Up. Unreal centimeters, axis reflection, winding changes and normal transformation belong only in the Unreal adapter. Unity/Blender/Max conventions must not influence algorithms.

The seed `Coordinates.h` currently contains `ToUnrealCentimeters` / `FromUnrealCentimeters`. Although they use no engine types, they encode a host convention and must move into the adapter on resumption. No source was changed for this amendment.

Projection is declared, never inferred. A Web Mercator parity profile distinguishes projected horizontal distance from physical distance and vertical meters; any scale conversion is explicit and tested. Preserve the existing geographic path until comparison tests permit integration. Shared features must use the same frame across tile boundaries, with stable source IDs and an explicit tile ownership rule. Layer values are topology, not meters; missing height is not zero. Elevated roads need an explicit resolved deck policy, not offsets chosen to hide submerged geometry.

## Independent verification design

Planned commands, not executed and not yet runnable because `Core/CMakeLists.txt` does not exist:

```powershell
cmake -S Core -B Core/build -DBUILD_TESTING=ON
cmake --build Core/build --config Release
ctest --test-dir Core/build -C Release --output-on-failure
```

The first test set covers metadata presence, relation ownership, axis/units round trips, elevation sampling, polygon/mesh invariants and deterministic fixtures. Run the standalone target with the installed MSVC toolchain; later verify another compiler when available without installing one. Engine integration must then build independently against UE 5.5.4 and UE 5.7.1. Existing M0 inspection found both installations; that is not build evidence. C++17 language compatibility alone does not prove MSVC ABI, backend or engine compatibility.

Pure computation is reentrant with caller-owned input and output, no global mutable scene state. Host task systems call it on workers; cancellation and diagnostics use plain values/interfaces. UObject creation and modification stay on the appropriate Unreal thread. Preserve existing async infrastructure. No performance improvement is claimed without execution and measurement.

## Risks and approval gates

| Risk / gap | Required action on approved continuation |
|---|---|
| No independent build target yet | Compile standalone without UE includes/PCH and test it before integration |
| Host conversion helpers in seed Core | Move conversions to adapter and test reflection/winding and round trips |
| Incomplete schema | Add frame metadata, string-capable external IDs, mesh streams/sections and validation contracts |
| XML-only initial normalized adapter | Add GeoJSON coverage; preserve unsupported raw tags and relation roles; test existing ingestion |
| Core policy versus legacy rendering | Keep integration opt-in until fixtures pass; do not silently switch production generators |
| Road/rail connectivity and missing grade metadata | Test network classes and unresolved values; never merge merely by XY overlap |
| CGAL redistribution and portability | Retain existing backend; resolve recorded license/ABI constraints before SDK distribution; no new library approved |
| LERC and external elevation data | Retain existing implementation/notices and expose declared sample datum/provenance |
| Cross-host material and normal conventions | Semantic material IDs, explicit mesh front faces, adapter-specific binding and transform tests |
| Cross-DLL C++ runtime ownership | Matching toolchain for in-process use; future C ABI isolated from Core algorithms |

The existing CGAL/LERC dependencies are not automatically bundled into the new standalone target. Standalone foundation tests can run without those backends; later backend-dependent tests must be labeled separately. No dependency was added or installed.

## Amendment verification and boundary

Documentation only was changed for this amendment. No Git operations, engine changes, source migration or Road/Building Engine port were performed. Standalone tests and UE builds: **NOT RUN**. Mesh output contract: **PROPOSED, not implemented**. Continue Milestone 1 only after owner approval; Road Engine requires its own subsequent approval, and Building Engine follows Road Engine validation.

## Future HiRo Geo Editor requirements (not implemented)

- Keep the Core modular and host-independent; the Editor must consume semantic Core interfaces rather than make Core depend on a DCC or Unreal.
- Give semantic objects stable identities across imports and incremental rebuilds.
- Store property overrides non-destructively, persist them, and support editing one or many objects without rewriting imported source data.
- Rebuild only dependency-affected outputs; combine spatial indexes, reusable caches and explicit dirty flags to bound work.
- Provide undo/redo for edits and overrides.
- Avoid requiring one Unreal Actor per semantic object; support batched/instanced representation with optional per-object interaction.
