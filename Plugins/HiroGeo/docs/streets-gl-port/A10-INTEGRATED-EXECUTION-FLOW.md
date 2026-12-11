# A10 — Streets.gl integrated execution flow

This document integrates source-verified A1–A9 findings from application startup through the first frame that draws urban tile geometry. It describes the local Streets.gl client path, not unavailable server-side preprocessing. “Source fact” means directly visible in the cited implementation; rationale is labeled only where source comments or documentation state it. No latency, memory, or throughput conclusions are inferred.

## Numbered execution trace

1. **Module entry and frame loop.** Webpack enters `src/app/App.ts`; module evaluation constructs the exported `App` singleton. `App.init` creates `SystemManager`, registers Settings and UI, starts resource loading, then immediately starts `App.update`/`requestAnimationFrame`. Each callback schedules its successor, computes `deltaTime`, runs `SystemManager.updateSystems` in insertion order, and reports frame time. World systems do not exist until the resource-load promise resolves.

2. **Startup resource gate.** `ResourceLoader.addFromJSON` queues configured images/GLTF, skipping unused aircraft entries. `ResourceLoader.load` iterates the request map and awaits each load in order, populating its singleton map and UI progress. After successful resolution, `App.init` constructs the world systems in this order: Controls, MapTime, Terrain, Tile, Scene, CursorStyle, Picking, TileObjects, SlippyMap, Vehicle, Render, MapWorker, TileLoading. `SystemManager.addSystems` first constructs/registers the batch, then calls each `postInit` in order. A resource rejection/error path that settles the gate is not established by this client code.

3. **Per-frame prerequisites.** `SystemManager.updateSystems` invokes system updates in registration order. Terrain updates height requests and area loaders; Tile updates visible vector tiles; Scene attaches completed tiles and updates transforms/frustums; SlippyMap updates raster-map coverage; Render updates pass inputs and draws; MapWorker has no frame work; TileLoading dispatches a queued request. This is frame order, not a claim that asynchronous work completes in that order. On early frames, camera/frustum and world objects are initialized by their respective `postInit` methods.

4. **Select vector tiles.** In non-Slippy navigation, `TileSystem.updateTiles` builds a world-space camera-frustum hull from near/far corners, projects its boundary into tile coordinates, enumerates intersected tiles, fills missing row cells, deduplicates, and sorts by tile-center distance. Existing tiles are marked in-frustum; absent coordinates are queued. `removeCulledTiles` prunes farthest off-frustum entries only when the tile map exceeds `Config.MaxConcurrentTiles` (150); this is not a hard cap on visible tiles. Input is camera/frustum state; output is an ordered list of tile coordinates and queue callbacks.

5. **Bounded dispatch.** On the same or a later frame, `TileLoadingSystem.update` removes at most one `QueueItem` via `TileSystem.getNextTileToLoad`. It asks `MapWorkerSystem.getFreeWorker` for the first worker below `MaxTilesPerWorker` (1); `WorkersCount` is `min(4, navigator.hardwareConcurrency)`. It also requires an enabled Overpass endpoint, although the active provider path is PBF; if none is available, this dispatch branch does not run. `loadTile` awaits `onBeforeLoad`, which creates/registers a `Tile` and claims nearby zoom-12 height tiles, then sends Start parameters to the worker.

6. **Worker initialization and provider input.** `MapWorker.requestTile` increments that worker's queue count, stores a promise keyed by `x,y`, and posts Start. In `WorkerInstance`, the first message awaits `SkeletonBuilder.init`; then Start configures terrain-height use and calls `fetchTile`. `fetchTile` creates `Tile3DFromVectorProvider` with endpoints and an asynchronous terrain callback and calls `getCollection({x,y,zoom:16})`. Separate workers can execute their tile jobs concurrently; each is independently limited by the main-thread queue counter. Network/provider completion order is nondeterministic and no tile completion order is promised.

7. **Acquire and decode vector data.** `Tile3DFromVectorProvider.getCollection` calls the combined vector provider; the active branch is `PBFVectorFeatureProvider`. It fetches the configured vector-tile endpoint, decodes protobuf layers/tags and geometry commands, converts extent coordinates to tile-local coordinates, classifies supported descriptors, rotates/transforms features into the worker world frame, and prepares handlers. A non-success fetch/decode path throws to the worker error branch; constructed Overpass/Mapbox providers are not active automatic fallback in this call path. Server preprocessing and served-data revision remain unknown.

8. **Prepare terrain and shared feature inputs.** Provider transformation creates nodes, polylines and areas, normalizes coordinates/scale, gathers height requests and constructs the road graph/intersection additions before feature handlers build outputs. When elevation is requested, `WorkerInstance.getTerrainHeight` posts `RequestHeight` with transferable Float64 XY positions and waits for a matching Height response. `MapWorker.processMessage` synchronously invokes the main-thread `MapWorkerSystem` callback, which samples `TerrainHeightProvider` for each point and returns transferred Float64 heights. This round trip blocks that worker's dependent continuation but permits other workers and the main event loop to run. With terrain disabled the worker emits zeros. Exact backend vector preparation is unavailable.

9. **Construct feature geometry.** Provider handlers dispatch decoded features to road graph/RoadBuilder, area/surface, building wall/roof, barrier, railway, water, vegetation/instance, label and other builders according to A3–A7. Common projected polygon geometry goes through the geometry builder, surface triangulation, then terrain-grid clipping/projection; specialized categories use their own builders. Feature outputs preserve family-specific typed attributes, material/texture IDs, UVs and bounds. Detailed algorithms and open subsystem cases are linked in the A4–A7 sections and audits; this integrated step does not collapse them into one geometry algorithm.

10. **Convert and return worker buffers.** `Tile3DFeaturesToBuffersConverter.convert` groups/merges feature buffers and generates per-type instance LOD0/LOD1 Float32 interleaved arrays; the LOD1 source applies heat-map thinning where configured. `WorkerInstance.sendBuffers` posts Success with transferable buffers from `getTile3DBuffersTransferables`. A rejected provider/build promise is caught and posted as Error. These worker tasks are concurrent across workers; each individual provider’s internal async boundaries are described in A3/A4.

11. **Receive, attach and prepare GPU objects.** `MapWorker.processMessage` resolves/rejects the `x,y` promise and adjusts queue length. On success, `TileLoadingSystem.loadTile` calls the queue item’s `onLoad`; `TileSystem.addTile` ignores late results for disposed tiles, ignores null payloads, or calls `Tile.load` and computes instance bounds. `SceneSystem.updateTiles` attaches newly loaded tiles beneath the scene wrapper on its update. In the following RenderSystem update, `getObjectsToUpdateMesh` finds renderable objects without meshes and `updateMesh(renderer)` creates GPU attributes/meshes. This is main-thread work; transfer buffers move ownership, but no explicit CPU-side post-upload clearing contract is established for every tile buffer.

12. **Select and execute render passes.** `RenderSystem.update` updates dynamic Screen/Bloom inputs from visibility/settings, refreshes labels, creates missing meshes and calls `RenderGraph.render`. `PassManager` registers passes and shared resources. Each render builds a dependency graph, culls unused graph nodes, topologically sorts with Kahn’s algorithm, attaches physical resources, invokes sorted pass render methods, updates the resource pool, and resets transient attachments. Therefore pass order is dependency-driven and can change with visibility/settings; registration order is not asserted as execution order. Within `GBufferPass.render`, source order is skybox, extruded meshes, aircraft, terrain, projected meshes, hugging meshes, instances, then object-ID output. Tile meshes are frustum tested. G-buffer output feeds deferred shading and then configured screen/post-process passes, including optional SSAO, shadows, SSR, TAA, DoF and bloom. Exact enabled graph varies with settings; A8 documents shader/resource contracts.

13. **Subsequent frames and eviction.** The RAF loop repeats system updates. Tile selection follows camera movement; `TileSystem` updates tile distance/frustum state and removes eligible off-frustum tiles under pressure. `TileSystem.removeTile` removes tile-object associations, attempts to release height references, disposes tile meshes and removes the map entry. Terrain loaders mark source tiles used per viewport, bound concurrent requests and evict least-recently-used unused sources beyond configured thresholds. Raster SlippyMap tiles use a separate ancestor fallback/cache. Instance batches are rebuilt for camera and shadow views from visible per-tile LOD buffers. No worker cancellation, app shutdown protocol, total memory ceiling or measured performance envelope is established; A9 records source-evident lifecycle risks.

## Call chain and data flow

```text
webpack → App singleton → App.init
  ├─ SystemManager(Settings, UI)
  ├─ ResourceLoader.addFromJSON → sequential ResourceLoader.load
  └─ load resolved → SystemManager(world systems/postInit)
       └─ RAF App.update → SystemManager.updateSystems (registration order)
            ├─ TerrainSystem / TileSystem: frustum tiles → distance queue
            ├─ SceneSystem / SlippyMapSystem: attach tiles / raster fallback
            ├─ RenderSystem: inputs → lazy GPU meshes → RenderGraph
            ├─ MapWorkerSystem: pre-created workers (per-frame update is empty)
            └─ TileLoadingSystem: one queue item → worker Start
                 ├─ WorkerInstance: init skeleton → PBF provider
                 │    ├─ fetch/decode → normalized features → handlers/builders
                 │    └─ RequestHeight ⇄ main-thread height callback (if enabled)
                 └─ convert typed buffers → transferable Success or Error
                      → Tile.load → SceneSystem attachment → GPU mesh upload
                      → dependency-sorted render graph → screen
```

```mermaid
sequenceDiagram
    participant RAF as Browser RAF / App
    participant SM as SystemManager
    participant TS as TileSystem
    participant TL as TileLoadingSystem
    participant MW as MapWorkerSystem / MapWorker
    participant W as WorkerInstance(s)
    participant P as Tile3DFromVectorProvider
    participant H as Main-thread terrain provider
    participant R as RenderSystem / RenderGraph

    RAF->>SM: updateSystems(deltaTime), ordered systems
    SM->>TS: update → frustum tiles, queue
    SM->>TL: update → dequeue at most one
    TL->>TS: onBeforeLoad → create Tile, await height claims
    TL->>MW: requestTile(x,y,params)
    MW->>W: Start (transferred message)
    W->>P: getCollection(tile z=16)
    par Worker jobs across available workers
        P-->>W: feature collection / geometry
    and Optional elevation request
        W->>MW: RequestHeight(Float64 positions)
        MW->>H: synchronous point sampling
        H-->>MW: Float64 heights
        MW-->>W: Height (transferred)
    end
    W-->>MW: Success(buffers) or Error
    MW-->>TL: resolve/reject tile promise
    TL->>TS: onLoad(buffers)
    TS->>R: Tile.load; later SceneSystem attaches tile
    RAF->>R: later RenderSystem update → lazy mesh upload
    R->>R: dependency-sort graph → render passes → screen
```

## Evidence classes and unresolved links

- **Source facts:** call paths, insertion/update order, thresholds, queue operations, typed buffer transfer, rendering resource dependencies and disposal calls cited above.
- **Documented rationale:** the `TileSystem.claimHeightDataForTile` comment says neighboring height tiles are loaded “just in case” large features cross tile bounds. No broader performance rationale is documented.
- **Inference avoided:** a tile selected first is not necessarily the first urban tile rendered; provider, elevation and worker completion order can vary. The render graph’s topological order depends on active resource edges/settings.
- **Unknown:** server-side vector preprocessing/revision; precise render graph pass sequence under each setting combination beyond graph sorting; error/cancellation recovery; worker termination; all resource lifetimes; measured stage cost, bandwidth, frame budget and peak memory.

## Exact source references

All paths are relative to the local Streets.gl checkout (`Source/streets-gl`). Startup/update: `src/app/App.ts::{init,update}`; `src/app/SystemManager.ts::{addSystems,updateSystems}`; `src/app/world/ResourceLoader.ts::{addFromJSON,load}`. Scheduling: `src/app/Config.ts`; `src/app/systems/{TileSystem,TileLoadingSystem,MapWorkerSystem,SceneSystem,SlippyMapSystem,TerrainSystem}.ts`; `src/app/slippy-map/CameraViewport.ts`; `src/lib/core/Frustum.ts`; `src/lib/math/{ConvexHullGrahamScan.js,MathUtils.ts}`. Worker/data: `src/app/world/worker/{MapWorker,WorkerInstance}.ts`; `src/lib/tile-processing/tile3d/providers/Tile3DFromVectorProvider.ts`; `src/lib/tile-processing/vector/providers/{CombinedVectorFeatureProvider,PBFVectorFeatureProvider}.ts`; `src/lib/tile-processing/vector/providers/pbf/{PBFTileDecoder,PBFGeometryParser}.ts`; feature handlers/builders and converter are cross-referenced in A3–A7. GPU/render: `src/app/systems/RenderSystem.ts`; `src/app/render/PassManager.ts`; `src/lib/render-graph/RenderGraph.ts`; `src/app/render/passes/{GBufferPass,ShadowMappingPass,ShadingPass,ScreenPass}.ts`; tile GPU objects in `src/app/objects/`; material/shader source is listed in A8. Resource disposal/cache references are listed in A2/A9.
