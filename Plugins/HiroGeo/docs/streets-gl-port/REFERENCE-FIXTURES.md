# Deterministic reference fixtures

2026-11-20. Authoritative definitions: `Core/tests/ReferenceFixtures.h`. Portable exported input: `Core/fixtures/reference-city.json`. `Core/tests/ExportFixtures.cpp` exports this fixed dataset; it is not a general JSON parser or production CLI. Future Streets.gl comparisons must consume this data or an equivalent normalized capture, not independently downloaded data.

Origin is longitude 6.95 / latitude 50.94, local equirectangular projection, vertical origin 40 m, unknown source datum. The fixture is synthetic, not measured Cologne geometry. Coordinates in the C++ fixture are local meter offsets, converted once to explicit WGS84 doubles in the exported JSON. Every node has ele=40; the elevated road has ele=48 and layer=1.

| IDs | Case | Expected |
|---|---|---|
| Ways 101, nodes 1/2/3 | Straight road, width 6, reverse oneway, forward 1/backward 0 | Direction and explicit zero retained |
| Ways 101/102 | T-junction (remove 103) | One degree-3 junction |
| Ways 101/102/103 | Four-way intersection | One degree-4 junction |
| Way 104, nodes 6/7/8 | Curved polyline, width 4.5 | Three ordered points, two segments |
| Way 102 | Width 3 | Distinct from widths 6 and 4.5 |
| Way 105 | Elevated road | Bridge=true, layer=1, ele=48; does not join ground roads |
| Way 106 | Rail on shared source node | Separate network connectivity |
| Way 201 | Rectangle, flat roof, height 0 | Zero remains valid, no default substitution |
| Way 202 | Concave polygon, gabled roof, NE bearing | Six footprint vertices, bearing 45 degrees |
| Ways 203/204, relation 301 | Multiple building parts, hipped/flat roofs | Explicit parent and part role retained; roof height 3 on 203 |
| Ways 205/206, relation 302 | Polygon with hole | One outer and one inner ring, opposite winding |

Raw input: 34 nodes, 12 ways, 2 relations. Normalized expected output: 6 roads, 5 buildings, 1 intersection of degree 4, zero diagnostics. Removing 103 produces the T case. Deleting node 2 must produce a missing-node diagnostic. Repeated normalization compares source order and point coordinates deterministically.

Additional tests construct a decoded two-outer building with a string source ID, preserving explicit zero height; invalid bowtie, duplicate, touching/overlapping hole and overflow fixtures; and a fixed four-vertex/two-triangle mesh with two material sections, two UV channels, one custom four-component attribute and provenance. This mesh has zero degenerates and consistent unit normals. None of these roof descriptors generates a roof in Milestone 1.

Reproduce after standalone build:

```powershell
& '<build-directory>/hirogeo_fixture_export.exe' 'Core/fixtures/reference-city.json'
ctest --test-dir '<build-directory>' --output-on-failure
```

Export completed and JSON was parsed successfully: counts above verified. Expected geometry-generation timing, memory, collision time, draw calls and Streets.gl rendered similarity are NOT RUN. Full roadmap road/building tests remain in Milestone 0 report 09; this milestone establishes their deterministic input foundation only.
