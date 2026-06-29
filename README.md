# ShatterKit Pro Documentation

![ShatterKit Pro thumbnail](assets/shatterkitpro-thumbnail.jpg)

ShatterKit Pro is an Unreal Engine plugin for runtime boolean destruction. It is built for gameplay use cases where a tool mesh hits a target mesh, removes or intersects volume, splits disconnected islands, and can spawn small debris while keeping multiplayer traffic compact.

This repository contains public documentation only. It does not include plugin source code, plugin binaries, private package links, or marketplace submission files.

## Highlights

- Runtime boolean operations: subtract, union, and intersect.
- Blueprint-friendly hit requests for gameplay tools and destructible targets.
- Automatic island splitting after destruction.
- Optional small debris generation, including GPU-instanced debris rendering paths.
- Replicated runtime destruction with low bandwidth event replication.
- Async and queued operation support for predictable gameplay behavior.
- Supported target platforms in the plugin descriptor: Win64, Android, and Linux.

## Documentation

- [Quick Start](docs/quick-start.md)
- [Blueprint Workflow](docs/blueprint-workflow.md)
- [Networking](docs/networking.md)
- [Debris and Instancing](docs/debris-and-instancing.md)
- [Performance and Packaging](docs/performance-and-packaging.md)
- [Release Notes](docs/release-notes.md)
- [Support](docs/support.md)

## Requirements

ShatterKit Pro targets Unreal Engine 5.5 and depends on these Unreal Engine plugins:

- GeometryScripting
- GeometryProcessing
- EnhancedInput
- ProceduralMeshComponent

## Core Concepts

Most runtime workflows have two roles:

- Target: the mesh that can receive destruction.
- Tool: the volume used to apply the boolean operation.

In gameplay, a hit request normally carries impact data, a tool transform, operation settings, and optional debris behavior. The server can replicate compact destruction events, while clients apply the same deterministic runtime operation locally.

## Documentation Status

These docs currently cover the public v0.2.8 feature set and will be updated as the Fab listing and plugin releases evolve.

