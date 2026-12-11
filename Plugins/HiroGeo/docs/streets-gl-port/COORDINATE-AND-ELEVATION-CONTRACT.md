# Coordinate and elevation contract

Implemented foundation, 2026-11-20. Coordinate mathematics lives in `Source/HiroGeo/Public/SharedGeometry/Coordinates.h`; Unreal conversion lives only in `Source/HiroGeo/Public/Adapters/UnrealCoordinates.h` and the Unreal wrapper. Existing production transforms remain unchanged.

## Canonical frame

- Geographic input is WGS84 longitude, latitude in degrees, double precision; longitude first. No projected or host coordinates are accepted as geographic input.
- Core local axes are X East, Y North, Z Up, right-handed. Mesh vertices are doubles. Indices refer to the common per-vertex streams.
- `GeographicMetadata` records origin, projection, vertical origin in meters, datum, elevation source and chunk ID. Schema v1 fixes units: horizontal projected meters and vertical physical meters. No implicit engine world units.
- `LocalEquirectangular` uses radius 6,371,000 m and origin-latitude cosine. It matches the local approximation profile, not a survey-grade global projection.
- `WebMercator` uses half-world 20,037,508.34 m and latitude limit 85.0511287798066 degrees. Horizontal distances are projected; vertical heights are not multiplied by Mercator scale. `PhysicalToProjectedScale` returns the origin-scale factor; it is not a substitute for varying local scale across large regions.
- Projection subtracts a shared origin before host conversion; longitude delta chooses the nearest world copy. Features extending more than half a world are outside this local-frame contract.
- `ToLocalElevation` subtracts vertical origin; `ToAbsoluteElevation` restores it. Mesh Z is local. Raw elevation metadata and terrain samples remain absolute source meters.
- Datum Unknown is explicit; no ellipsoid/geoid conversion is implemented. Callers must resolve incompatible datums before combining datasets.

## Adapter profiles

These are chosen geographic mappings, not claims that each application assigns geographic directions automatically.

| Host profile | Canonical local (E,N,U) to host | Scale | Determinant sign | Inverse |
|---|---|---|---|---|
| Unreal HiRo convention | (E,-N,U) | 100 cm/m | Negative | (X/100,-Y/100,Z/100) |
| Future Unity profile | (E,U,N) | 1 unit/m | Negative | (X,Z,Y) |
| Future Blender profile | (E,N,U) | 1 unit/m, configured | Positive | Identity |
| Future 3ds Max profile | (E,N,U) | Explicit system units per meter, positive | Positive | Divide by that scale |

Only the Unreal mathematics adapter is implemented. Unity/Blender/Max mappings have mathematical contract tests, not application integration tests. Unity's native front-face convention must be accounted for by its future renderer adapter; mathematical CCW output is not an assertion about the native renderer default. The same explicit renderer-front-face check is required for every host.

Normals use the inverse-transpose of the linear transform, then normalization. For the implemented uniform scaling/reflection this reduces to (nx,-ny,nz). Translation and vertical-origin subtraction never apply to normals. Canonical triangles are CCW when viewed from outside with outward normals. A negative-determinant transform reverses oriented geometry: swapping indices 1 and 2 restores mathematical normal agreement. Any additional change required by the host front-face convention is a separate upload policy. No production mesh upload was changed here.

`FHiroGeoSharedDataAdapter::ToUnreal(Frame, Point)` is a compatibility convenience accepting absolute source Z: it subtracts origin once before calling the local-point adapter. `Adapters::ToUnrealCentimeters` accepts already-local Z. These entry points must not be chained with a second origin subtraction.

## Shared elevation and boundaries

`SampleTriangle` evaluates one declared terrain triangle using barycentric interpolation. It rejects degenerate triangles, out-of-triangle points and nonfinite heights. All future surfaces must sample the same terrain topology; no separate road/building interpolation grid.

`SurfaceHeight` requires a resolved deck for elevated geometry and never substitutes ground for a missing deck. Layer is topology, not altitude. `BuildingBase` exposes the explicit minimum/maximum sample policy and rejects missing samples. Neither helper chooses production policy or modifies the existing generators. Explicit offsets must have semantic justification, units and provenance; no arbitrary sinking/floating workaround is introduced.

All chunks in one dataset share an immutable frame. Boundary ownership and persistent terrain-grid cache keys are not implemented yet. Future chunking must assign a deterministic owner by chunk key and preserve source IDs on shared edges; independent per-tile origins require an explicit package-to-package transform, never coordinate equality comparisons across frames.

## Executed verification

PASS on MSVC 14.44/C++17 and 14.38/C++20: origin and east/north axes, geographic round trips, antimeridian continuity, latitude rejection, local/absolute elevation round trip, barycentric sampling, invalid terrain, missing deck/base values, Unreal axes and units, reflected winding and normals, Unity mapping mathematics, and positive-scale Blender/Max profile invariants. Round-trip tolerance is 1e-7 for fixture values. These are small deterministic tests, not geodetic accuracy or visual-parity benchmarks. See `evidence/milestone-1/ctest-*.log`.
