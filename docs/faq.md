# Frequently Asked Questions

## General

### What is ShatterKit Pro?

ShatterKit Pro is an Unreal Engine plugin for runtime mesh boolean operations and destructible gameplay. It can subtract, union, or intersect tool volumes with targets, split disconnected islands, generate optional debris, rebuild collision, and replicate compact destruction events.

### Which Unreal Engine versions are supported?

The current ShatterKit Pro v0.3.1 packages support Unreal Engine 5.5, 5.6, 5.7, and 5.8. Install the package that matches the exact Unreal Engine version used by your project.

### Which target platforms are supported?

The runtime modules are allow-listed for Win64, Android, and Linux. The editor module is allow-listed for Win64 and Linux. Always validate a packaged build on the intended device because runtime boolean cost, collision cooking, and available platform SDKs vary by platform.

### Is ShatterKit Pro a Blueprint or C++ plugin?

ShatterKit Pro is a code plugin with a Blueprint-friendly gameplay API. A Blueprint-only game can use the high-level `RequestDestruction (Hit)` workflow without writing runtime C++. C++ APIs remain available for projects that need a deeper custom integration.

### Does the plugin require third-party content?

No. The distributable samples use ShatterKit Pro content and Unreal Engine assets. The plugin depends on Unreal Engine's GeometryScripting, GeometryProcessing, EnhancedInput, and ProceduralMeshComponent plugins, which are enabled through the plugin descriptor.

### What sample content is included?

The customer-facing content includes Destruction Lab, Shatter Rush ASMR, Nanite Showcase, and the Blueprint-only Explosion Film sequence. These samples demonstrate gameplay tools, performance testing, runtime conversion, cinematic destruction, materials, debris, and island splitting.

## Setup and Blueprint Usage

### What is the fastest way to make an actor destructible?

Open the `ShatterkitPro Targets` editor mode, create or select the level's Target Manager, select the actors, and use `Add Selected to Targets` or add them to a target group. Save the level, then call `RequestDestruction (Hit)` from gameplay when a trace, projectile, overlap, or scripted event produces a valid hit.

### Do I need to replace every Static Mesh Actor manually?

No. ShatterKit Pro can register ordinary static meshes as targets and convert eligible targets to dynamic meshes when destruction is requested. Target groups and tag-based population are useful when a level contains many destructible actors.

### Which Blueprint node should I use?

For the normal gameplay workflow, use `RequestDestruction (Hit)`. It accepts the hit result, tool size or optional tool mesh, tool transform, boolean configuration, impact settings, collision settings, and debris policy. The included `TestActor` Blueprint is the minimal reference implementation.

### Can I use custom cutter shapes?

Yes. Assign a referenced `ToolStaticMesh` and provide its world transform. In a packaged or multiplayer build, ensure the tool asset is cooked. Replicated custom tool meshes must also be added to the Target Manager's network tool mesh whitelist.

### Can ShatterKit Pro add geometry as well as remove it?

Yes. Use the `Union` operation to add an intersecting tool volume to a ShatterKit target. This can support Blueprint construction systems, repairs, welding, terrain additions, or bridge-building mechanics. The new tool must overlap the existing target volume; a floating tool that does not intersect the target produces no union result.

### Can I use Intersection instead of Subtract?

Yes. `Intersection` keeps only the volume shared by the target and tool. It is useful for masks, extraction effects, localized selection, and custom geometry workflows. `Subtract` remains the common choice for damage, while `Union` is the common choice for construction.

### Why does a destruction request do nothing?

Check the following:

- The hit actor or component is registered as a ShatterKit target and is not tagged `SKP_NoDestruction`.
- The target allows destruction.
- The tool volume actually intersects the target.
- The tool transform is in world space and has a meaningful scale.
- The operation was not skipped by a non-intersection or group filter.
- The queue is not full and the target is not permanently blocked by another operation.
- A custom tool mesh is cooked and, for networking, whitelisted.

### Why does the entire mesh disappear after a small hit?

This usually means the tool volume covers most of the target, the source mesh is thin or not watertight, or automatic cleanup removes the remaining pieces. Reduce the tool size, give thin surfaces usable thickness, inspect normals and open boundaries, keep the largest island in the target, and disable automatic split-piece cleanup when surviving chunks must remain.

### What is the difference between islands and small debris?

Islands are disconnected parts of the boolean result and can remain as meaningful dynamic pieces with collision. Small debris is optional impact detail intended for short-lived, GPU-friendly fragments. Use islands for gameplay-relevant chunks and debris for visual feedback.

### Can detached pieces remain destructible?

Yes. Keep automatic cleanup disabled when persistent split islands should remain in the world. ShatterKit Pro v0.3.1 no longer applies an unconditional five-second lifespan to those pieces. Explicit cleanup settings should be used when a project wants temporary fragments.

### Does ShatterKit Pro preserve materials?

The runtime pipeline preserves usable material assignments where possible. Impact-aware debris can select the target material nearest the hit, with material slot zero as a fallback. Complex booleans may still expose source-mesh issues, so verify material slots, normals, UVs, and interior-material settings on production assets.

### How should collision be configured?

Use the least expensive collision mode that satisfies gameplay. `ComplexAsSimple` can be appropriate for detailed, non-simulating runtime targets. Convex or simpler collision may be better for physics pieces. Defer or coalesce collision updates when many operations occur close together, and test collision in a packaged build.

## Multiplayer

### Is destruction replicated?

Yes. The intended flow is server-authoritative: the server accepts the gameplay event and replicates compact destruction data, while each client applies the same runtime operation locally. ShatterKit Pro does not send a complete replacement mesh for every hit.

### Does ShatterKit Pro replicate my inventory, score, or building cost?

No. ShatterKit Pro replicates supported destruction and boolean events. Inventory, score, resource costs, placement permission, and anti-cheat validation are game-specific state and should be implemented as server-authoritative gameplay logic by the project.

### Can Union-based construction replicate?

Yes. Route the `Union` request through the supported replicated ShatterKit event path and keep the target and custom tool configuration deterministic on every machine. The server should validate placement and resource cost before accepting the construction request.

### Are custom tool meshes replicated automatically?

The event carries a compact tool mesh identifier rather than the mesh asset itself. Add custom tool meshes to the Target Manager's network whitelist and make sure the assets are cooked so every client can resolve the same cutter.

### Does join-in-progress restore previous destruction?

Projects that require persistent late-join state should test and design around their destruction-history requirements. Compact live event replication and late-join reconstruction are different concerns; keep authoritative history or a project-specific snapshot strategy when a late client must reproduce all earlier operations.

### Are individual instanced dynamic mesh conversions supported in multiplayer?

Not yet. Individual ShatterKit instanced dynamic mesh hit conversion remains standalone-only in v0.3.1. It is intentionally rejected in networked worlds until source-instance removal and the converted dynamic baseline have a dedicated replication protocol.

## Performance and Packaging

### How can I improve runtime performance?

Start with small tool volumes, moderate source-mesh density, conservative collision rebuilding, and a low concurrent-operation count. Use target groups for background objects, GPU-instanced small debris, deferred collision updates, and queueing for burst damage. Measure in a packaged build on the target hardware.

### Should I increase the maximum queue size or add multiple managers?

One primary Target Manager is normally enough. ShatterKit Pro v0.3.1 supports queues up to 8192 operations, but a larger queue only stores more pending work; it does not make boolean processing free or automatically improve frame rate. Tune concurrency and request frequency before adding architectural complexity.

### Why is performance poor with many destructible meshes and Virtual Shadow Maps?

Many large non-Nanite meshes can overflow the Virtual Shadow Map marking queue independently of the boolean cost. Limit unnecessary shadow casters, reduce shadow coverage, use appropriate mesh/rendering strategies, and avoid large numbers of movable shadow-casting lights. Profile rendering and destruction separately.

### Does Nanite stay enabled after runtime conversion?

Nanite source assets can be used in showcase and conversion workflows, but runtime editable Dynamic Mesh geometry is a different rendering path from the original Nanite static mesh. Treat conversion as a runtime representation change and profile the resulting dynamic target rather than assuming the original Nanite cost characteristics remain.

### Why does a custom tool work in PIE but look like a box in a packaged build?

The custom tool mesh was likely not cooked or could not be resolved. Reference the asset from cooked content, include it in the build, and add it to the network tool mesh whitelist when applicable. Missing custom tools can fall back to the bounds/default cutter.

### Is Voronoi or prefracture production-ready?

Voronoi/prefracture is still in development. Use the runtime boolean, island-splitting, and debris workflows as the current production path, and validate any prefracture workflow carefully before depending on it in shipped content.

## Support

### What should I include in a support report?

Include the ShatterKit Pro version, Unreal Engine version, target platform, PIE or packaged-build status, target mesh type, operation, tool shape and transform, collision settings, debris policy, reproduction steps, and relevant log warnings. Before-and-after screenshots and a minimal reproduction level are especially useful.

### Where can I get support?

Use the public [ShatterKit Pro documentation issue tracker](https://github.com/murataka/ShatterKitPro-Docs/issues). Do not post private package links, license information, credentials, or confidential project content in a public issue.
