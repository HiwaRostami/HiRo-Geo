# Unreal Engine compatibility audit

## Installed versions and evidence scope

Read-only `Engine/Build/Build.version` inspection:

| Installation | Actual version | Changelist | Result |
|---|---|---|---|
| `C:\Program Files\Epic Games\UE_5.5` | 5.5.4 | 40574608 | Headers and module rules inspected |
| `C:\Program Files\Epic Games\UE_5.7` | 5.7.1 | 48512491 | Headers and module rules inspected; does not certify 5.7.0 or every future patch |

No build or engine modification was performed. Parent `Source.uproject` associates with 5.5; this was not changed. Web documentation lookups for two 5.7 API pages failed (report 00); actual installed headers establish the limited API comparison below.

Paths below are relative to each installation's `Engine/`.

| Capability | Exact header | 5.5.4 / 5.7.1 observations | Proposed use |
|---|---|---|---|
| UDynamicMeshComponent | `Source/Runtime/GeometryFramework/Public/Components/DynamicMeshComponent.h` | Both expose SetMesh(FDynamicMesh3&&), EditMesh, NotifyMeshUpdated, UpdateCollision and bUseAsyncCooking. Async distance-field callback differs/deprecated in 5.7. | Frequently edited chunk previews; UObject updates on Game Thread. Do not assume collision or render updates are free. |
| FDynamicMesh3 | `Source/Runtime/GeometryCore/Public/DynamicMesh/DynamicMesh3.h` | Present in both; non-UObject topology container, still Unreal-dependent | Worker-owned private mesh or adapter conversion, no concurrent mutation of a displayed mesh. |
| UStaticMesh | `Source/Runtime/Engine/Classes/Engine/StaticMesh.h` | Both expose BuildFromMeshDescriptions with FBuildMeshDescriptionsParams | Finalized static urban chunks; evaluate runtime/editor availability of chosen build options, materials, collision and derived data. |
| UInstancedStaticMeshComponent | `Source/Runtime/Engine/Classes/Components/InstancedStaticMeshComponent.h` | AddInstances exists in both with world-space/navigation flags | Repeated identical mesh assets, not arbitrary unique building footprints. |
| UHierarchicalInstancedStaticMeshComponent | `Source/Runtime/Engine/Classes/Components/HierarchicalInstancedStaticMeshComponent.h` | AddInstances and BuildTreeAsync present; latter virtual in inspected 5.7 header | Repeated meshes when hierarchy/culling benefits measured; tree rebuild costs matter. |
| ProceduralMeshComponent | `Plugins/Runtime/ProceduralMeshComponent/Source/ProceduralMeshComponent/Public/ProceduralMeshComponent.h` | CreateMeshSection overloads including multiple UV channels; bUseAsyncCooking present | Preserve existing upload path initially; batch sections and separate collision. |
| Async | `Source/Runtime/Core/Public/Async/Async.h` and `Async/ParallelFor.h` | Available in both | Bounded CPU jobs with immutable input; completion queued to Game Thread. |

## Actual module rules

`Source/Runtime/GeometryCore/GeometryCore.Build.cs` publicly depends on Core in both. 5.7 adds private AutoRTFM and uses `CppCompileWarningSettings.UnsafeTypeCastWarningLevel`; 5.5 uses `UnsafeTypeCastWarningLevel` directly. This is not a guarantee that every old warning property fails, but warrants a target-specific build check.

`Source/Runtime/GeometryFramework/GeometryFramework.Build.cs` publicly lists Core, CoreUObject, Engine, RenderCore, RHI, PhysicsCore, InteractiveToolsFramework, MeshDescription, StaticMeshDescription, SkeletalMeshDescription, GeometryCore and MeshConversion. Editor/Program branches add editor UI dependencies. It is not an engine-independent package.

**GeometryAlgorithms is located in a plugin**, not at the initially probed Runtime module location:
`Plugins/Runtime/GeometryProcessing/Source/GeometryAlgorithms/GeometryAlgorithms.Build.cs`.
Both versions publicly depend on Core and GeometryCore, privately on Eigen; 5.7 also adds MikkTSpace and changed warning-settings access. Its module intentionally avoids CoreUObject. If selected, declare appropriate GeometryProcessing plugin/module dependencies; do not assume adding a header include is sufficient.

## Existing HiRo Build.cs state

- HiroGeo: Core, CoreUObject, Engine, InputCore, ProceduralMeshComponent, Json, HTTP, Projects, JsonUtilities, XmlParser, HiroGeoCGAL, HiroGeoLERC; conditional UnrealEd private dependency for editor.
- HiroGeoEditor: Slate/SlateCore/UnrealEd/EditorStyle/LevelEditor/WebBrowser/WebBrowserWidget/DesktopPlatform/ToolMenus plus runtime plugin and HTTP/JSON dependencies.
- HiroGeoCGAL: NoPCHs, unity disabled, exceptions and RTTI enabled; private CGAL includes, GMP/MPFR .lib linking; assertions/rounding-check-related definitions. Preserve isolation. Installed headers identify CGAL 6.1.1-I-900, while compatibility macros in Build.cs are not a trustworthy actual version pin.
- HiroGeoLERC: NoPCHs, unity disabled, exceptions enabled, `LERC_STATIC=1`, vendored decoder includes; legacy ShadowVariableWarningLevel setting requires build verification in 5.7.

No GeometryFramework/GeometryCore/GeometryAlgorithms dependency is currently listed in HiroGeo. For a future DynamicMesh adapter add explicit GeometryCore + GeometryFramework dependencies; for StaticMesh descriptions add MeshDescription/StaticMeshDescription as needed; for algorithm calls add GeometryAlgorithms and plugin dependency. Rendering internals such as RHI should be added only for directly used API. These are recommendations, not edits.

## Threading and mesh choices

Geometry workers own plain immutable inputs and private output arrays. UObject creation, component registration, material assignment, collision activation and scene modification are marshalled to the Game Thread. A worker-owned FDynamicMesh3 can be moved through a completion boundary; this does not authorize off-thread modification of UDynamicMeshComponent or its live mesh.

Existing `HiroGeoActor.cpp` already has ThreadPool work and GameThread completion for load/build/rebuild, with generation guards. Preserve that work. A long single GameThread ApplyMeshes phase can still freeze the UI despite worker geometry. Measure and spread component application across frames with a cancellation-aware budget in a later milestone.

| Workload | Initial recommendation | Risk to measure |
|---|---|---|
| Interactive changing geometry | Existing PMC first; compare DynamicMesh per bounded chunk | Update cost, sections, async cooking and memory |
| Mostly static city/buildings | Batched StaticMesh after geometry validated; keep feature-to-triangle metadata | Build/derived-data time and peak memory; unique materials increase sections |
| Long road network | Spatial chunks with seam agreement; separate bridge elevation policy | Single mega-mesh culling/collision cost and seam continuity |
| Repeated street assets | ISM/HISM | Instance count, tree rebuild, navigation updates |
| Collision | Simplified separate mesh/proxy and deferred cooking | Avoid cooking every decorative roof/marking; verify async completion on both targets |

Version-specific shims belong in Unreal adapters only. Pure geometry must not include ENGINE_MINOR_VERSION branches. UE 5.5.4 is the sole active target; any historical 5.7.1 header notes above are informational, and a compiled plugin DLL is never assumed reusable across engine versions.

## Required compatibility gate

For this project, target UE 5.5.4 only. After explicit implementation authorization, compile the focused Core/SourceEditor targets and validate packaged-runtime requirements only if distribution needs runtime import. Verify cancellation/destruction during pending work, collision availability, winding/UV transfer, material IDs and repeated imports. The 5.7.1 header comparison above is historical reference information, not an active target or build requirement. Static inspection is **pass for API presence**, **not run for compilation/runtime/ABI/performance**.
