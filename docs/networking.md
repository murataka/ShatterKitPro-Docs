# Networking

ShatterKit Pro focuses on replicated runtime destruction without sending full mesh data for every hit.

## Replication Model

The intended multiplayer flow is:

1. The gameplay event happens on the server.
2. The server records a compact destruction event.
3. Clients receive the hit event data.
4. Each client applies the same runtime operation locally.

This keeps bandwidth low because the network payload is the hit/tool event, not a full replacement mesh.

## What Replicates

Typical replicated event data includes:

- Event id.
- Impact location and direction.
- Impact speed.
- Tool transform.
- Tool mesh id or tool settings.
- Boolean operation.
- Seed or deterministic operation data when needed.
- Material or group filters when used.

## Why This Matters

Runtime mesh results can be expensive to transmit. Replicating compact events lets the game keep destruction synchronized while avoiding large per-hit mesh payloads.

## Practical Guidance

- Keep tool meshes stable and whitelisted when using replicated tools.
- Add custom `ToolStaticMesh` assets to cooked content and to the target/network tool mesh whitelist.
- Prefer deterministic destruction settings for multiplayer.
- Avoid client-only target state changes that are not driven by the replicated event stream.
- Treat small debris as client-local visual feedback where possible.
- Test join-in-progress behavior for gameplay modes that require persistent destruction history.
