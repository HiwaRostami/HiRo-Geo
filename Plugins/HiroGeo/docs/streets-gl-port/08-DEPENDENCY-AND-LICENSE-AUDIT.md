# Dependency and license audit

## M6 atlas provenance resolution — 2 December 2026

The local Streets.gl root license is MIT; its commercial-use and redistribution grant applies to covered software when its notice is preserved. No texture-specific grant, copyright attribution or license file was found under `src/resources/textures`, so the marked asphalt, marked concrete and cycleway reference PNGs were **not** redistributed or used. M6 instead uses the original HiRo-generated assets listed in `Resources/CoreStreet/Textures/ASSET-PROVENANCE.md`, including reproducible generator and SHA-256 hashes. This resolves the M6 asset dependency without asserting rights over the reference bitmaps.

Date: 2026-11-15. This is a source/distribution inventory, not legal clearance. No dependency was installed, downloaded into the project, upgraded or replaced. A license for a wrapper does not relicense its underlying libraries or input datasets.

## Streets.gl root license — verified locally

`S/LICENSE` declares **MIT License**, with exact notice:

> Copyright (c) 2020-2023 StrandedKitty

The file grants use/modification/distribution subject to including its copyright and permission notice in copies or substantial portions, and contains the standard warranty disclaimer. Preserve the complete original LICENSE when distributing adapted substantial code. Root source identity and LICENSE hash are in SOURCE-SNAPSHOT.md. Official origin: https://github.com/StrandedKitty/streets-gl . This does not establish that the local tree matches a particular upstream commit.

For each future adapted source file, record original repository, exact original path, source content hash/revision when available, original symbol, adaptation date and material modifications. Keep a distribution-level third-party notices file. No source attribution header was inserted during discovery.

## Geometry dependency inventory and reuse decision

The previous M6 asset review below is retained as history: those reference resources remain unverified and unused. Active material integration now consumes only the project-authored textures listed above; the source UV algorithm adaptations retain the required Streets.gl MIT notice and source hashes.

| M6 local reference resource (not reused) | SHA256 | Asset-specific license |
|---|---|---|
| asphalt_road_diffuse.png | 680271f9dbf8bcd0da52cb4aac17219a7a2c8fe1dd2ff94a91703f4c47b786f9 | Unverified; not used |
| concrete_road_diffuse.png | 5daf0f33c2e8a21da3eed8949607aaeca8b985080b1c346e2e20725f7664180d | Unverified; not used |
| cycleway_diffuse.png | a50c683b9b4bbc473055d53b25a0f3b56573dd6c6760ae28fa695e37cbb27ec0 | Unverified; not used |

27 November M2 update (supersedes the earlier earcut reuse blocker for this scoped adaptation only): verified the existing local reference node_modules/earcut/package.json version 2.2.2 and its full ISC LICENSE (Copyright (c) 2016, Mapbox). Copied the required exact notice to EARCUT-LICENSE.txt. StreetJunctionTriangulation.h adapts the single-outer-ring ear/filter/cure/split algorithm without holes/z-order indexing; original source SHA256 93a88283ffd2d823a6067c61ba00ae72859a92663e8c7d7da23298664bcb46b8, with detailed scope in STREETS-GL-NOTICE.txt. Include the ISC notice when distributing this adaptation. No earcut.hpp adoption, new package installation or license clearance for unrelated dependencies is implied.

Versions below come from the local `package-lock.json`, not the semver ranges in package.json. A11 also checked the installed reference package manifests and LICENSE files on 2026-12-11. These establish the notices present for those exact local package versions, not transitive closure, permission to redistribute the entire package tree, or rights to assets/data.

| Dependency / version | Role | License evidence and confidence | Redistribution / decision |
|---|---|---|---|
| earcut 2.2.2 | Footprint and roof-face triangulation | Installed manifest declares ISC; exact `node_modules/earcut/LICENSE` is present; source path/hash recorded in A11 | Preserve ISC notice for any adapted code. No `earcut.hpp` adoption or C++ equivalence claim. |
| polylabel 1.1.0 | Interior point fallback | Installed manifest declares ISC; exact package LICENSE is present; depends on tinyqueue | Direct notice found; audit tinyqueue/transitives before code reuse/distribution. |
| rbush 3.0.1 | Road vertex spatial index | Installed manifest declares MIT; exact package LICENSE is present; depends on quickselect | Direct notice found; audit quickselect/transitives before reuse. Native C++ index still requires independent license review. |
| polybooljs 1.2.0 | Building outline Boolean subtraction | Installed manifest declares MIT; exact package LICENSE is present; no direct package dependency listed | Direct notice found; algorithm adaptation still requires source path/hash and output validation. |
| simplify-js 1.2.4 | Non-building/non-junction area simplification | Installed manifest declares BSD-2-Clause; exact package LICENSE is present; no direct package dependency listed | Preserve copyright, conditions and disclaimer if adapted; no C++ port is thereby approved. |
| straight-skeleton 2.0.1 | Straight skeleton wrapper | Installed manifest declares MIT and package LICENSE is present; backend is CGAL/Wasm | Wrapper notice is verified; CGAL/Wasm binary/source and redistribution terms remain unresolved. |
| pbf 3.2.1 | Processed vector tile decode | Installed manifest declares BSD-3-Clause; exact package LICENSE is present; depends on ieee754 and resolve-protobuf-schema | Direct notice found; audit transitive packages before reuse. Not required for initial native XML input. |
| lerc 4.0.4 (reference npm) | Elevation decode | Exact npm package notice not verified; separate native HiRo LERC has verified Apache-2.0 LICENSE/NOTICE | Reuse existing native decoder, preserving its own notices/version provenance; don't equate npm and vendored versions. |
| earcut.hpp (candidate, unpinned) | Native triangulator | Official upstream project found; candidate ISC, exact selected version/notice not retrieved | Not approved dependency. Pin and inspect before reuse; geometric equivalence tests required. |

Primary upstream references checked or identified:

- https://github.com/mapbox/earcut/blob/main/LICENSE — current upstream ISC evidence, not the locked version.
- https://github.com/mourner/simplify-js — upstream BSD-2-Clause evidence.
- https://github.com/StrandedKitty/straight-skeleton — wrapper/CGAL relationship.
- https://github.com/mapbox/earcut.hpp — candidate native implementation.
- https://www.cgal.org/license.html — package-specific licensing, not a blanket MIT permission.

## Existing native dependencies — verified evidence

| Existing path under HiRo | Evidence | Implication |
|---|---|---|
| `Source/ThirdParty/CGAL/include/CGAL/Straight_skeleton_2.h` | `SPDX-License-Identifier: GPL-3.0-or-later OR LicenseRef-Commercial`; copyright 2005–2008 Fernando Luis Cacciola Carballal | Commercial/proprietary distribution must establish applicable rights; do not treat isolation in a DLL as automatic clearance. |
| `Source/ThirdParty/CGAL/include/CGAL/license/Straight_skeleton_2.h` | Generated license-check file states use under GPLv3+ absent applicable commercial license | Its own LGPL header does not change the skeleton package license. |
| `Source/ThirdParty/CGAL/include/CGAL/license/Triangulation_2.h` | Generated check likewise refers to GPLv3+ for package usage | CDT licensing must be reviewed independently of skeleton wrapper code. |
| `Source/ThirdParty/CGAL/include/CGAL/version.h` | Version 6.1.1-I-900, release date 20260527 | Exact native package differs from JavaScript wrapper version; Build.cs compatibility macros are not version provenance. |
| `Source/HiroGeoCGAL/HiroGeoCGAL.Build.cs` | Links `gmp.lib` and `mpfr.lib` | Binary provenance, versions and corresponding license/relinking obligations remain unverified. No compatibility clearance claimed. |
| `Source/ThirdParty/CGAL/include/boost/predef/version.h` | Boost Software License 1.0 header | Preserve applicable Boost notices; this one header is not a complete vendored dependency audit. |
| `Source/HiroGeoLERC/Private/ThirdParty/Lerc/LICENSE` | Apache License 2.0 | Preserve license and applicable notices; mark modifications if made in future. |
| `Source/HiroGeoLERC/Private/ThirdParty/Lerc/NOTICE` | LERC, Copyright 2015–2026 Esri; patent notice and Apache clause 3 reference | Preserve NOTICE with distribution; don't omit patent attribution. |

CGAL/GMP/MPFR distribution status is **unresolved**, not a finding that the current user lacks a license. No library was removed or modified. Confirm the distribution model and actual license entitlements before a release decision.

## Embedded mathematics and assets

`S/src/lib/math/ConvexHullGrahamScan.js` credits Brian Barnett, version 1.0.5; its local header does not provide a complete distinct license grant. `OMBB.js` contains rotating-calipers code without a separate license header in the inspected file. Preserve root MIT attribution, but do not assume root MIT settles all third-party provenance. Prefer a documented independent implementation of standard mathematics if provenance cannot be established; mathematical equivalence still needs tests.

Textures, models, fonts, input OSM and Esri terrain have separate rights/provenance. This milestone proposes geometry algorithms, not asset copying. The code MIT license is not a data-service or dataset redistribution license. Retain OSM/terrain attribution and review dataset/service terms separately before packaging snapshots or shipping cached data.

## Dependencies not proposed for native reuse

Browser UI: react/react-dom/react-icons/react-loading-skeleton/recoil. Visualization/debug: d3/dagre/dagre-d3. Browser compatibility: path-browserify/url. glTF asset loading: @loaders.gl/core and @loaders.gl/gltf. Astronomy: astronomy-bundle/suncalc. Build/test tools: TypeScript, webpack, esbuild-loader, ESLint, Jest/ts-jest and related plugins. These are not needed by the initial C++ geometry core; their licenses have not been approved for redistribution because reuse is not proposed. Unreal handles rendering, scene/components and materials under the applicable Unreal terms.

## Exact retrieval failures and remaining gate

At the 2026-11-15 audit, requests to the following raw URLs returned `Failed to fetch <URL>: DisabledError`. The later local package-file checks above resolved the direct notice for the exact installed versions of earcut, polylabel, rbush, polybooljs, simplify-js, straight-skeleton and pbf; the historical retrieval failure remains recorded. It did not resolve transitive dependencies, CGAL/Wasm provenance, other binaries or assets:

- https://raw.githubusercontent.com/mapbox/earcut/v2.2.2/LICENSE
- https://raw.githubusercontent.com/mapbox/polylabel/v1.1.0/LICENSE
- https://raw.githubusercontent.com/mourner/rbush/v3.0.1/LICENSE
- https://raw.githubusercontent.com/mourner/simplify-js/v1.2.4/LICENSE
- https://raw.githubusercontent.com/mapbox/pbf/v3.2.1/LICENSE
- https://raw.githubusercontent.com/velipso/polybooljs/master/LICENSE
- https://raw.githubusercontent.com/StrandedKitty/straight-skeleton/master/LICENSE
- https://raw.githubusercontent.com/mapbox/earcut.hpp/master/LICENSE

Those network retrievals stopped at the time and are retained as historical evidence. Local package notices now resolve the direct package-level question for the exact installed versions listed above. Before adapting/re-distributing implementation code, still record the selected source hash/revision and symbols, inspect source and every transitive/backend license (including `tinyqueue`, `quickselect`, PBF dependencies and the CGAL/Wasm payload), and confirm the intended distribution terms. No dependency is approved merely because it appears in this table.
