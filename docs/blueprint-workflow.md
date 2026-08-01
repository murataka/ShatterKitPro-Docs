# Blueprint Workflow

ShatterKit Pro is designed so common runtime destruction can be driven from Blueprint.

For the current stable workflow, `RequestDestruction (Hit)` is the main Blueprint function you need. Call it from any runtime gameplay moment where you have a hit result, such as weapon fire, projectile impact, melee overlap, or a scripted event. ShatterKit Pro will process actors that have been marked as targets or assigned to target groups with the `ShatterkitPro Targets` editor mode.

In normal Blueprint usage, you should not need to call extra low-level ShatterKit functions. Add destructible actors to target groups in the editor, then call `RequestDestruction (Hit)` at runtime with the hit and tool settings. For a working reference, inspect the included `TestActor4` Blueprint and its configurable HUD.

## Recommended Flow

1. Enter `ShatterkitPro Targets` editor mode.
2. Right-click selected actors and add them to ShatterKit targets or target groups.
3. Line trace or overlap at runtime to get a hit.
4. Build a tool transform from the hit location and direction.
5. Select the boolean operation, usually Subtract.
6. Call `RequestDestruction (Hit)`.
7. Let the target apply the boolean, split islands, and spawn debris.

The included `TestActor4` Blueprint demonstrates this flow with a camera trace and a single `RequestDestruction (Hit)` call. Press `O` to toggle its HUD; while open, the controller switches to UI-only input so custom tool mesh, scale, request behavior, collision, debris, and Voronoi options can be edited.

## RequestDestruction (Hit)

Common fields on the node:

- `Hit`: the trace or overlap hit result.
- `ToolHalfExtentCm`: base cutter size when using the default box tool.
- `Config.Operation`: `Subtract`, `Union`, or `Intersection`.
- `Config.ImpactSpeed`: visual/physics impulse strength for the hit.
- `Config.SmallDebrisPolicy`: when to request small debris.
- `Config.RareSmallDebrisChance`: chance used by `RareRandom`.
- `Config.SmallDebrisGroups`: tags/groups used by `SelectedGroupsOnly`.
- `Config.bSpawnBooleanResultAsDebris`: independently spawns the removed Boolean result as debris.
- `Config.bAffectNearbyComponents`: processes every eligible target inside the custom tool mesh's transformed world-space bounds; when disabled, only `Hit.Component` is processed.
- Voronoi intersection settings: optional cell count, gap, minimum triangles, maximum pieces, impact bias, impulse, and lifetime for partitioning the removed `Target ∩ Tool` volume.
- `Config.bAutoDestroySplitPieces`: whether detached split pieces can be cleaned up automatically.
- `ToolStaticMesh`: optional custom cutter mesh.
- `ToolWorldTransform`: world-space cutter location, rotation, and scale.

Older documentation may mention a `Spawn Extra Debris` boolean. Since v0.2.8, that control has been replaced by the explicit small debris policy enum.

The function is intentionally high level. It resolves the hit target, applies the configured boolean operation, handles eligible ShatterKit target groups, and routes the operation through the runtime destruction pipeline. For the stable Blueprint workflow, this is the function to call; additional lower-level helpers are mainly for advanced integrations and future versions.

## Presets and Editable Defaults

`Make Request Destruction Preset` provides five starting configurations:

- `Balanced`: general-purpose subtraction and splitting.
- `Projectile`: small repeatable hits.
- `Explosion`: a larger radial-style cut with stronger debris behavior.
- `Breach`: a deep structural opening.
- `Precision Cut`: a controlled shallow cut with persistent pieces.

The returned config is an ordinary Blueprint struct. Change its operation, tool shape/depth, debris policy, collision policy, queue priority, conversion rules, or cleanup behavior before calling `RequestDestruction (Hit)`. Projects can also store a configured struct as a Blueprint variable and expose its fields in Class Defaults.

## Debris Policy

Blueprints can choose a small debris policy instead of a simple boolean flag.

Recommended policies:

- `Never`: suppress optional small debris on every hit, including repeated hits.
- `Always`: use for high-impact showcase targets.
- `OnlyWhenBigPartDestroyed`: use for cleaner gameplay where every scratch should not emit debris.
- `RareRandom`: use for large scenes where debris should be occasional; controlled by `RareSmallDebrisChance`.
- `SelectedGroupsOnly`: use with actor/component tags or target subsystem groups listed in `SmallDebrisGroups`.

## Target Groups

Target groups let designers apply defaults to multiple actors:

- Brick.
- Glass.
- Metal.
- Generic destructible props.

Groups can control collision, simplification, conversion behavior, and destruction defaults.

The intended designer workflow is simple: use `ShatterkitPro Targets` editor mode, right-click selected actors, add them to the desired target group, save the level, and trigger `RequestDestruction (Hit)` at runtime. The Blueprint call does not require the user to manually find or manage every grouped object.

## Instanced Dynamic Mesh Hits

`RequestDestruction (Hit)` can resolve an individual ISM/HISM or ShatterKit instanced dynamic mesh instance from the impact point, remove that exact source instance, and convert it to a dynamic destruction target.

In v0.3.2 this path supports the replicated destruction flow: the server authorizes the request, clients hide the same source instance, rebuild the converted baseline, and apply the same Boolean event locally.

Version 0.3.3 also registers the reconstructed client target for subsequent replicated hits, fixing the case where multiplayer destruction could stop after the first accepted request.

Version 0.3.4 keeps later hits attached to stable island-local identities after a target splits. Persistent islands stay destructible; lifespan-bound Boolean, intersection, and Voronoi pieces are cosmetic and intentionally reject future destruction requests.

Non-unit instance scale is baked into the converted mesh while the runtime actor stays at unit scale. This keeps side impacts and other world-space CSG operations consistent with the visible pre-scaled source.

## Designer Notes

- Prefer tool sizes that visually match the projectile or hit object.
- Use a referenced/cooked `ToolStaticMesh` for custom cutter shapes in packaged builds.
- Keep collision rebuild settings conservative for high-frequency hits.
- Use queueing when many hits can happen in the same frame.
- Test packaged builds as well as PIE, especially when using complex source meshes.
- Inspect the editable RequestDestruction preset and LargeScale showcase Blueprints before creating a project-specific controller from scratch.
