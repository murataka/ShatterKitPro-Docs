# Blueprint Workflow

ShatterKit Pro is designed so common runtime destruction can be driven from Blueprint.

## Recommended Flow

1. Line trace or overlap to get a hit.
2. Build a tool transform from the hit location and direction.
3. Select the boolean operation, usually Subtract.
4. Choose the debris policy.
5. Call the hit request function on the target or destruction router.
6. Let the target apply the boolean, split islands, and spawn debris.

## Debris Policy

Blueprints can choose a small debris policy instead of a simple boolean flag.

Recommended policies:

- Always spawn small debris: use for high-impact showcase targets.
- Spawn small debris only when hit destroys big part: use for cleaner gameplay.
- Rarely spawn debris randomly: use for large scenes where debris should be occasional.
- Spawn debris for selected groups only: use with target groups and presets.

## Target Groups

Target groups let designers apply defaults to multiple actors:

- Brick.
- Glass.
- Metal.
- Generic destructible props.

Groups can control collision, simplification, conversion behavior, and destruction defaults.

## Designer Notes

- Prefer tool sizes that visually match the projectile or hit object.
- Keep collision rebuild settings conservative for high-frequency hits.
- Use queueing when many hits can happen in the same frame.
- Test packaged builds as well as PIE, especially when using complex source meshes.

