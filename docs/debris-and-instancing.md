# Debris and Instancing

ShatterKit Pro supports small debris and island splitting as separate concepts.

## Islands

Islands are larger disconnected parts produced by the boolean result. When auto splitting is enabled, these can become independent dynamic mesh actors.

Use islands for:

- Large chunks that should remain visually meaningful.
- Gameplay pieces that need collision.
- Destructible walls, blocks, or props where the broken shape matters.

Persistent split islands can receive later destruction requests. Split pieces configured with a lifespan, Boolean-result debris, intersection debris, and Voronoi output are cosmetic and are excluded from future target selection.

## Small Debris

Small debris is used for impact detail. It can be generated when a hit happens, according to the selected `ESKitSmallDebrisSpawnPolicy`.

`Spawn Boolean Result as Debris` is a separate request option. It does not override the selected small-debris policy: `Never` continues to suppress optional small debris across repeated hits.

When target-material debris and hit-material preference are enabled, ShatterKit Pro selects the material from the dynamic-mesh triangle nearest the impact point. If that triangle or material cannot be resolved, material slot zero remains the fallback.

Use small debris for:

- Dust-like visual breakup.
- Cubic fragments.
- GPU-friendly repeated pieces.
- Short-lived impact feedback.

## GPU-Instanced Debris

For repeated small pieces, GPU instancing is preferred over many separate actors. This keeps rendering cost lower and avoids flooding the world with individual components.

Good candidates:

- Small cube debris.
- Repeated chip fragments.
- Short-lived impact scatter.

Instanced dynamic mesh actors can also store an authored array of initial component-local transforms. The array is restored during runtime preparation and rebuilds; when it is empty, the actor keeps the legacy single identity instance.

Individual ISM/HISM and ShatterKit instanced dynamic mesh instances can be selected from a hit location and converted into a destructible Dynamic Mesh target. In v0.3.2 the replicated path hides the same exact source instance and rebuilds the converted baseline on each client.

Instance scale is baked into the runtime mesh during conversion. The converted actor remains at unit scale so Boolean results match the visible pre-scaled source from every hit direction.

## Detached-Piece Motion

Detached split pieces use ShatterKit Pro's lightweight kinematic simple-physics path by default; they are not automatically Chaos rigid bodies. The motion applies gravity, drag, angular velocity, bounce, friction, and trace-based world collision.

In multiplayer these cosmetic pieces remain local instead of replicating transform and velocity every tick. A shared event frame, stable seed, fixed-step integration, and consistent collision exclusions keep the result deterministic across clients. Use a project-owned authoritative physics solution when detached pieces must push players, carry gameplay state, or participate in server-authoritative rigid-body interactions.

## Choosing a Policy

- `Never`: disable optional small debris, including during repeated hits.
- `Always`: best for demos and hero moments.
- `OnlyWhenBigPartDestroyed`: good default for gameplay when debris should imply a meaningful break.
- `RareRandom`: useful for large worlds and repeated hits; the chance is deterministic per hit input.
- `SelectedGroupsOnly`: use when only some actors, components, or target groups should emit debris.

## Practical Notes

- Small debris is visual feedback; large separated pieces are islands.
- ISM/HISM and regular static mesh conversion paths both route through the same gameplay request, but targets must be convertible or registered for destruction.
- In multiplayer, avoid replicating every small debris fragment. Replicate the destruction event and let clients spawn local visual debris from the same policy.
- In packaged builds, make sure debris meshes and custom tool meshes are referenced by cooked content.
