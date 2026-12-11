# Source module map

Date: 2026-11-15. All paths below are relative to one of these verified roots:

- **H**: `C:\Users\Melal.co\Desktop\Source\Plugins\HiroGeo`
- **S**: `C:\Users\Melal.co\Desktop\Source\streets-gl`

File sizes and SHA-256 identities are in [SOURCE-SNAPSHOT.md](SOURCE-SNAPSHOT.md). Git state is unknown and was not queried.

## Existing HiRo modules

| Module | Type / loading | Responsibility / evidence |
|---|---|---|
| HiroGeo | Runtime / Default | Actor lifecycle, XML and GeoJSON loading, geometry, materials, terrain fetching, runtime mesh placement |
| HiroGeoCGAL | Runtime / PreDefault | Native straight skeleton and constrained triangulation; isolated exception/RTTI-enabled translation unit |
| HiroGeoLERC | Runtime / PreDefault | Native LERC elevation decode, vendored source and Apache notice |
| HiroGeoEditor | Editor / Default | Slate importer, map browser bridge, search/download UI, details customization |

`HiroGeo.uplugin` limits these modules to Win64 and enables ProceduralMeshComponent and WebBrowserWidget. Parent `Source.uproject` uses EngineAssociation 5.5. Runtime/editor separation exists already; it must not be replaced wholesale.

## Relevant HiRo files

| Exact path (H) | Responsibility |
|---|---|
| `Source/HiroGeo/Private/GeoMeshGenerator.cpp` | Building/roof meshes, roads, sidewalks, railways, fences, water, ground projection and terrain grid |
| `Source/HiroGeo/Public/GeoMeshGenerator.h` | Mesh generator interface and data contract |
| `Source/HiroGeo/Private/OSMLoader.cpp` | XML nodes/ways/relations, tags, geographic conversion, building-part assembly |
| `Source/HiroGeo/Public/OSMLoader.h` | Normalized feature records |
| `Source/HiroGeo/Private/GeoJSONLoader.cpp` | Additional geographic input |
| `Source/HiroGeo/Private/HiroGeoActor.cpp` | Async load/build; game-thread mesh application; ISM placement; elevation rebuild |
| `Source/HiroGeo/Private/HiroGeoElevationFetcher.cpp` | HTTP height tiles, decode/cache and retry lifecycle |
| `Source/HiroGeo/Private/CGALSkeletonGenerator.cpp` | UE-facing skeleton wrapper |
| `Source/HiroGeoCGAL/Private/CGALSkeletonImpl.cpp` | CGAL skeleton and CDT implementation |
| `Source/HiroGeo/Private/HiroGeoRoofDirection.h` | Existing compass/direction helpers |
| `Source/HiroGeo/Private/HiroGeoGenerationGate.h` | Generation lifecycle/stale-result guard |
| `Source/HiroGeo/Private/HiroGeoRustOsmAdapter.cpp` | Existing optional Rust XML adapter; preserve, do not introduce a new Rust dependency |
| `Source/HiroGeo/Private/HiroGeoOsmBenchmark.cpp` | Existing ingestion benchmark source; not executed |
| `Source/HiroGeo/Private/HiroGeoGeoJSONTests.cpp` | Existing automation tests; not executed |

The inventory below lists authored files, including the actual editor/resource paths rather than guessed replacements.

### Source/HiroGeo

- `Source/HiroGeo/HiroGeo.Build.cs`
- `Source/HiroGeo/Private/CGALSkeletonGenerator.cpp`
- `Source/HiroGeo/Private/GeoJSONLoader.cpp`
- `Source/HiroGeo/Private/GeoMeshGenerator.cpp`
- `Source/HiroGeo/Private/HiroGeo.cpp`
- `Source/HiroGeo/Private/HiroGeoActor.cpp`
- `Source/HiroGeo/Private/HiroGeoElevationFetcher.cpp`
- `Source/HiroGeo/Private/HiroGeoGenerationGate.h`
- `Source/HiroGeo/Private/HiroGeoGeoJSONTests.cpp`
- `Source/HiroGeo/Private/HiroGeoOsmBenchmark.cpp`
- `Source/HiroGeo/Private/HiroGeoRoofDirection.h`
- `Source/HiroGeo/Private/HiroGeoRustOsmAdapter.cpp`
- `Source/HiroGeo/Private/HiroGeoRustOsmAdapter.h`
- `Source/HiroGeo/Private/OSMLoader.cpp`
- `Source/HiroGeo/Public/CGALSkeletonGenerator.h`
- `Source/HiroGeo/Public/GeoJSONLoader.h`
- `Source/HiroGeo/Public/GeoMeshGenerator.h`
- `Source/HiroGeo/Public/HiroGeo.h`
- `Source/HiroGeo/Public/HiroGeoActor.h`
- `Source/HiroGeo/Public/HiroGeoElevationFetcher.h`
- `Source/HiroGeo/Public/OSMLoader.h`

### Source/HiroGeoEditor

- `Source/HiroGeoEditor/HiroGeoEditor.Build.cs`
- `Source/HiroGeoEditor/Private/HiroGeoActorCustomization.cpp`
- `Source/HiroGeoEditor/Private/HiroGeoEditor.cpp`
- `Source/HiroGeoEditor/Private/HiroGeoJSBridge.cpp`
- `Source/HiroGeoEditor/Private/SHiroGeoImporterWindow.cpp`
- `Source/HiroGeoEditor/Public/HiroGeoActorCustomization.h`
- `Source/HiroGeoEditor/Public/HiroGeoEditor.h`
- `Source/HiroGeoEditor/Public/HiroGeoJSBridge.h`
- `Source/HiroGeoEditor/Public/SHiroGeoImporterWindow.h`

### Source/HiroGeoCGAL

- `Source/HiroGeoCGAL/HiroGeoCGAL.Build.cs`
- `Source/HiroGeoCGAL/Private/CGALSkeletonImpl.cpp`
- `Source/HiroGeoCGAL/Private/HiroGeoCGAL.cpp`
- `Source/HiroGeoCGAL/Public/CGALSkeletonImpl.h`
- `Source/HiroGeoCGAL/Public/HiroGeoCGAL.h`

### Source/HiroGeoLERC

- `Source/HiroGeoLERC/HiroGeoLERC.Build.cs`
- `Source/HiroGeoLERC/Private/HiroGeoLercDecoder.cpp`
- `Source/HiroGeoLERC/Private/HiroGeoLERCModule.cpp`
- `Source/HiroGeoLERC/Public/HiroGeoLercDecoder.h`

### Config

- `Config/FilterPlugin.ini`

### Resources

- `Resources/Icon.png`
- `Resources/Icon2.png`
- `Resources/Logo.ico`

### Tests

- `Tests/Fixtures/minimal-city.osm`
- `Tests/Fixtures/overpass-real-20261105.osm`
- `Tests/Fixtures/sample.lerc`

## Reference subsystem map

| Root/path (S) | Role / boundary |
|---|---|
| `src/lib/tile-processing/vector/providers` | Active PBF provider plus alternate Overpass/Mapbox implementations |
| `src/lib/tile-processing/vector/handlers` | Geometry to area/polyline/node feature handlers; ring assembly |
| `src/lib/tile-processing/vector/qualifiers/factories` | Separate raw OSM and processed vector-tag interpretation |
| `src/lib/road-graph` | Shared-vertex topology, junction boundaries and trims |
| `src/lib/tile-processing/tile3d/builders` | Road/surface/wall/roof/terrain-projector mesh algorithms |
| `src/lib/tile-processing/tile3d/handlers` | Feature dispatch, requested heights and material selection |
| `src/lib/tile-processing/tile3d/buffers` | Per-tile typed-array aggregation and feature identity |
| `src/lib/math` | Coordinates, intersections, vectors, bounding boxes and OMBB |
| `src/app/world/worker` | Worker transport, tile lifecycle and transferable buffers |
| `src/app/systems/MapWorkerSystem.ts` | Bounded worker selection |
| `src/app/systems/TileSystem.ts` | Tile requests, culling/removal, height ownership |
| `src/app/terrain` | Elevation cache, LERC handling and terrain sampling |
| `src/resources/shaders/projected.vert` | Final terrain height displacement of subdivided surfaces |
| `src/lib/render-graph/tests` | Existing render-graph tests; not road/roof golden tests |
| `src/resources` | Renderer materials, textures, models; copying not proposed |

## Configuration and tests

`package.json` defines webpack build/dev, eslint, tsc and Jest scripts. `package-lock.json` is v3 and records exact package versions/integrities. No node_modules directory was present. `jest.config.ts` uses ts-jest and maps `~/` to src. `webpack.config.js` loads browser assets, shaders and worker bundles; its top-level version lookup can invoke Git when environment overrides are absent. **Do not execute it in this no-Git workflow.** `tsconfig.json`, `tsconfig.prod.json`, `.eslintrc.json` and `.github` belong to the browser tooling boundary, not the C++ core. The complete tree manifest includes them.

Existing plugin fixtures: `Tests/Fixtures/minimal-city.osm`, `overpass-real-20261105.osm`, `sample.lerc`. They were preserved; they are not a complete Cologne or Zurich comparison dataset.

## Function navigation index

Line numbers refer to this snapshot only. This index supports navigation; it does not claim every listed method was exhaustively reviewed.

### H/Source/HiroGeo/Private/GeoMeshGenerator.cpp

- 271: `void FGeoMeshGenerator::AddQuad(`
- 310: `void FGeoMeshGenerator::AddTriangle(`
- 339: `void FGeoMeshGenerator::AddDoubleSidedQuad(`
- 350: `void FGeoMeshGenerator::AddPolygonTriangulated(`
- 511: `bool FGeoMeshGenerator::AddPolygonWithHolesTriangulated(`
- 541: `void FGeoMeshGenerator::AddExtrudedPolygon(`
- 584: `void FGeoMeshGenerator::AddSkillionExtrudedPolygon(`
- 682: `bool FGeoMeshGenerator::IsPointInTriangle2D(const FVector2D& P, const FVector2D& A, const FVector2D& B, const FVector2D& C)`
- 693: `float FGeoMeshGenerator::ComputeSignedArea2D(const TArray<FVector>& P)`
- 706: `float FGeoMeshGenerator::SignedDistanceToLine(`
- 720: `bool FGeoMeshGenerator::SplitPolygon2D(`
- 919: `void FGeoMeshGenerator::TriangulatePolygon2D(`
- 999: `void FGeoMeshGenerator::ComputeFootprintBounds(`
- 1014: `FVector FGeoMeshGenerator::ComputePolygonCentroid(const TArray<FVector>& FP)`
- 1024: `bool FGeoMeshGenerator::IsLongerAlongX(const TArray<FVector>& FP)`
- 1056: `void FGeoMeshGenerator::ComputeDataBounds(`
- 1243: `void FGeoMeshGenerator::AddRoofGeometry(`
- 1386: `void FGeoMeshGenerator::AddPyramidalRoof(`
- 1432: `void FGeoMeshGenerator::AddSkillionRoof(`
- 1504: `void FGeoMeshGenerator::AddMansardRoof(`
- 1536: `void FGeoMeshGenerator::AddDomeRoof(`
- 1945: `void FGeoMeshGenerator::AddRoundRoof(`
- 2301: `bool FGeoMeshGenerator::AddStraightSkeletonRoof(`
- 2429: `void FGeoMeshGenerator::AddSkeletonHippedRoof(`
- 2743: `void FGeoMeshGenerator::AddSkeletonGabledRoof(`
- 3076: `void FGeoMeshGenerator::AddGambrelRoof(`
- 3258: `void FGeoMeshGenerator::AddSkeletonMansardRoof(`
- 3399: `bool FGeoMeshGenerator::ValidateCDTIndices(`
- 3780: `void FGeoMeshGenerator::GenerateRoofMeshes(`
- 4065: `void FGeoMeshGenerator::GenerateBuildingMeshes(`
- 4502: `void FGeoMeshGenerator::GenerateRoadMeshes(`
- 5065: `void FGeoMeshGenerator::SetBridgeWaterClearance(const TArray<FGeoWater>& Waters,`
- 5107: `void FGeoMeshGenerator::GenerateWaterMeshes(`
- 5238: `void FGeoMeshGenerator::ProjectOntoGround(FMeshData& Mesh, const TBitArray<>* Eligible)`
- 5340: `void FGeoMeshGenerator::GenerateGroundMesh(`
- 5551: `void FGeoMeshGenerator::GenerateRailwayMeshes(`
- 5699: `void FGeoMeshGenerator::GenerateFenceMeshes(`
- 5795: `void FGeoMeshGenerator::GeneratePowerLineMeshes(`
- 6029: `void FGeoMeshGenerator::GeneratePitchMarkings(`
- 6134: `void FGeoMeshGenerator::GeneratePOIMarkers(`
- 6202: `void FGeoMeshGenerator::AppendOSMTreeTransforms(`
- 6246: `void FGeoMeshGenerator::GenerateVegetationMeshes(`
- 6341: `void FGeoMeshGenerator::GenerateVegetationTransforms(`

### H/Source/HiroGeo/Private/OSMLoader.cpp

- 18: `void FOSMLoader::Reset()`
- 57: `bool FOSMLoader::LoadOSMFile(const FString& FilePath)`
- 80: `bool FOSMLoader::LoadOSMFromString(const FString& OSMContent)`
- 145: `void FOSMLoader::ParseNodes(const FXmlNode* RootNode)`
- 197: `void FOSMLoader::ParseWays(const FXmlNode* RootNode)`
- 470: `void FOSMLoader::ParseRelations(const FXmlNode* RootNode)`
- 754: `void FOSMLoader::RemoveRedundantWaterwayCenterlines()`
- 812: `void FOSMLoader::ProcessBuildingWay(const FXmlNode* WayNode)`
- 867: `void FOSMLoader::ProcessRoadWay(const FXmlNode* WayNode)`
- 903: `void FOSMLoader::ProcessFenceWay(const FXmlNode* WayNode)`
- 969: `void FOSMLoader::ProcessPowerLineWay(const FXmlNode* WayNode)`
- 995: `void FOSMLoader::ProcessTreeRowWay(const FXmlNode* WayNode)`
- 1055: `void FOSMLoader::ProcessAerowayWay(const FXmlNode* WayNode)`
- 1088: `void FOSMLoader::ProcessRailwayWay(const FXmlNode* WayNode)`
- 1135: `void FOSMLoader::ProcessWaterWay(const FXmlNode* WayNode)`
- 1208: `void FOSMLoader::ProcessVegetationWay(const FXmlNode* WayNode)`
- 1324: `void FOSMLoader::ApplyBuildingTags(FGeoBuilding& Building, const TMap<FString, FString>& Tags)`
- 1456: `void FOSMLoader::ApplyRoadTags(FGeoRoad& Road, const TMap<FString, FString>& Tags)`
- 1543: `FVector2D FOSMLoader::LatLonToLocal(double Lat, double Lon) const`
- 1554: `void FOSMLoader::CalculateCenterPoint()`
- 1563: `void FOSMLoader::ConvertAllCoordsToLocal()`
- 1709: `void FOSMLoader::AssembleBuildingParts()`
- 1832: `float FOSMLoader::GetTagFloat(const TMap<FString, FString>& Tags, const FString& Key, float Default)`
- 1850: `bool FOSMLoader::ResolveNodeRefs(const TArray<int64>& NodeRefs, TArray<FVector2D>& OutPoints, TArray<FDoublePoint2D>& OutRawPoints) const`

### H/Source/HiroGeo/Private/HiroGeoActor.cpp

- 154: `void AHiroGeoActor::BeginPlay()`
- 160: `void AHiroGeoActor::EndPlay(const EEndPlayReason::Type EndPlayReason)`
- 175: `void AHiroGeoActor::SetAutomationElevation(TSharedPtr<FHiroGeoHeightmap> Heightmap, bool bCompleteInline)`
- 182: `bool AHiroGeoActor::CompleteAutomationElevation()`
- 194: `void AHiroGeoActor::Tick(float DeltaSeconds)`
- 203: `void AHiroGeoActor::UpdateDistanceLOD()`
- 242: `void AHiroGeoActor::PostActorCreated()`
- 259: `void AHiroGeoActor::LoadDefaultAssets()`
- 375: `void AHiroGeoActor::ApplyMaterials()`
- 525: `void AHiroGeoActor::SpawnVegetation(`
- 561: `void AHiroGeoActor::RemoveVegetation()`
- 584: `void AHiroGeoActor::RemoveModels()`
- 591: `void AHiroGeoActor::SpawnModels(`
- 837: `void AHiroGeoActor::Generate()`
- 842: `void AHiroGeoActor::GenerateAsync(TFunction<void()> OnPlaced, TFunction<void(bool)> Completion)`
- 848: `void AHiroGeoActor::GenerateInternal(TFunction<void(bool)> Completion, TFunction<void()> OnPlaced)`
- 895: `void AHiroGeoActor::GenerateLoaded(FHiroGeoLoadedData Data, uint32 ThisGenerationId, TFunction<void(bool)> Completion, TFunction<void()> OnPlaced)`
- 1961: `void AHiroGeoActor::RebuildMeshesWithHeightmap(`
- 2434: `void AHiroGeoActor::Clear()`
