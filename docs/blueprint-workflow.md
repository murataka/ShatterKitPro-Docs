# Blueprint Workflow

ShatterKit Pro is designed so common runtime destruction can be driven from Blueprint.

## Recommended Flow

1. Line trace or overlap to get a hit.
2. Build a tool transform from the hit location and direction.
3. Select the boolean operation, usually Subtract.
4. Choose the debris policy.
5. Call `RequestDestruction (Hit)`.
6. Let the target apply the boolean, split islands, and spawn debris.

The included `TestActor` Blueprint demonstrates this flow with a left mouse button input, camera trace, branch on trace hit, and a single `RequestDestruction (Hit)` call. Its Event Graph contains in-editor comment blocks explaining the setup.

## RequestDestruction (Hit)

Common fields on the node:

- `Hit`: the trace or overlap hit result.
- `ToolHalfExtentCm`: base cutter size when using the default box tool.
- `Config.Operation`: `Subtract`, `Union`, or `Intersection`.
- `Config.ImpactSpeed`: visual/physics impulse strength for the hit.
- `Config.SmallDebrisPolicy`: when to request small debris.
- `Config.RareSmallDebrisChance`: chance used by `RareRandom`.
- `Config.SmallDebrisGroups`: tags/groups used by `SelectedGroupsOnly`.
- `Config.bAutoDestroySplitPieces`: whether detached split pieces can be cleaned up automatically.
- `ToolStaticMesh`: optional custom cutter mesh.
- `ToolWorldTransform`: world-space cutter location, rotation, and scale.

Older documentation may mention a `Spawn Extra Debris` boolean. In v0.2.8, that control is replaced by the explicit small debris policy enum.

## Debris Policy

Blueprints can choose a small debris policy instead of a simple boolean flag.

Recommended policies:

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

## Designer Notes

- Prefer tool sizes that visually match the projectile or hit object.
- Use a referenced/cooked `ToolStaticMesh` for custom cutter shapes in packaged builds.
- Keep collision rebuild settings conservative for high-frequency hits.
- Use queueing when many hits can happen in the same frame.
- Test packaged builds as well as PIE, especially when using complex source meshes.
