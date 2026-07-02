# Debris and Instancing

ShatterKit Pro supports small debris and island splitting as separate concepts.

## Islands

Islands are larger disconnected parts produced by the boolean result. When auto splitting is enabled, these can become independent dynamic mesh actors.

Use islands for:

- Large chunks that should remain visually meaningful.
- Gameplay pieces that need collision.
- Destructible walls, blocks, or props where the broken shape matters.

## Small Debris

Small debris is used for impact detail. It can be generated when a hit happens, according to the selected `ESKitSmallDebrisSpawnPolicy`.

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

## Choosing a Policy

- `Always`: best for demos and hero moments.
- `OnlyWhenBigPartDestroyed`: good default for gameplay when debris should imply a meaningful break.
- `RareRandom`: useful for large worlds and repeated hits; the chance is deterministic per hit input.
- `SelectedGroupsOnly`: use when only some actors, components, or target groups should emit debris.

## Practical Notes

- Small debris is visual feedback; large separated pieces are islands.
- ISM/HISM and regular static mesh conversion paths both route through the same gameplay request, but targets must be convertible or registered for destruction.
- In multiplayer, avoid replicating every small debris fragment. Replicate the destruction event and let clients spawn local visual debris from the same policy.
- In packaged builds, make sure debris meshes and custom tool meshes are referenced by cooked content.
