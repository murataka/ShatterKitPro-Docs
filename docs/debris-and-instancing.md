# Debris and Instancing

ShatterKit Pro supports small debris and island splitting as separate concepts.

## Islands

Islands are larger disconnected parts produced by the boolean result. When auto splitting is enabled, these can become independent dynamic mesh actors.

Use islands for:

- Large chunks that should remain visually meaningful.
- Gameplay pieces that need collision.
- Destructible walls, blocks, or props where the broken shape matters.

## Small Debris

Small debris is used for impact detail. It can be generated when a hit happens, according to the selected debris policy.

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

- Always spawn small debris: best for demos and hero moments.
- Spawn only when a big part is destroyed: good default for gameplay.
- Rare random debris: useful for large worlds.
- Selected groups only: use when only some materials should emit debris.

