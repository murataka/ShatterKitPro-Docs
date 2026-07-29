# Release Notes

## v0.3.3

Highlights:

- Fixes client-side registration of replicated runtime-converted Dynamic Mesh targets so repeated multiplayer destruction continues after the first accepted hit.
- Keeps the exact-instance conversion, scale-consistent runtime CSG, deterministic detached-piece presentation, runtime Voronoi fracture, presets, and LargeScale content prepared during the v0.3.2 development cycle.
- Rebuilds engine-matched Fab packages for Unreal Engine 5.5, 5.6, 5.7, and 5.8.

Compatibility and upgrade notes:

- Plugin descriptor version is `13`; public version is `0.3.3`.
- Internal API patch version is `1.3.13`.
- Use the package matching the project's exact Unreal Engine version.
- Recompile C++ projects and re-test project-specific multiplayer authority, collision profiles, and join-in-progress behavior after upgrading.

## v0.3.2

Highlights:

- Adds the interactive LargeScale Level Design district for zero-prep HISM façade destruction.
- Adds five editable RequestDestruction presets plus Interactive Range, Material Gallery, and Mixed Arena showcase maps, including thin hollow sphere and cylinder targets.
- Makes exact ISM/HISM instance conversion available through the replicated destruction path.
- Bakes non-unit instance scale into converted mesh vertices so world-space CSG remains consistent from every hit direction.
- Makes client-local detached-piece motion deterministic with a shared event frame, stable seeds, fixed-step simulation, and consistent source/parent collision filtering.
- Keeps cosmetic pieces local instead of adding per-frame transform and velocity replication.
- Moves more showcase and input behavior into readable Blueprint assets while retaining reusable low-level runtime operations.

Compatibility and upgrade notes:

- Plugin descriptor version is `12`; public version is `0.3.2`.
- Internal API patch version is `1.3.12`.
- Unreal Engine support targets 5.5, 5.6, 5.7, and 5.8; use an engine-matched package.
- Gameplay-critical rigid-body interactions still require a project-owned authoritative physics design.
- Recompile C++ projects and rebuild every engine-specific Fab package after upgrading.

## v0.3.1

Highlights:

- Adds Destruction Lab, Shatter Rush ASMR, Nanite Showcase, and the Blueprint-only Explosion Film sequence as self-contained customer-facing samples.
- Adds selectable tools, adjustable tool scale, free-fly controls, and UMG status feedback.
- Raises destruction queues to 8192 operations.
- Keeps persistent split islands alive when automatic cleanup is disabled.
- Reorganizes distributable assets under the plugin-owned content root and expands Fab validation.

## v0.3.0

Highlights:

- Selects target-material debris from the dynamic-mesh surface nearest the impact point instead of always preferring material slot zero.
- Supports authored initial transform arrays for instanced dynamic mesh actors across construction, PIE, and runtime rebuilds.
- Adds the first standalone hit conversion and destruction path for individual ShatterKit instanced dynamic mesh instances.
- Improves repeated-hit reliability by resuming deferred destruction events when an async boolean releases its target lock.
- Makes editor Voronoi/prefracture builds finalize reliably through a guarded core ticker.

Compatibility and upgrade notes:

- ShatterKit instanced dynamic mesh hit conversion was standalone-only in v0.3.0; v0.3.2 adds the replicated path.
- Material lookup falls back to material slot zero when the nearest surface material cannot be resolved.
- An empty initial-instance transform array retains the previous single identity-instance behavior.
- Recompile C++ projects, rebuild plugin binaries, and regenerate every engine-specific marketplace package after upgrading.

## v0.2.9

Highlights:

- Fixed a D3D12 editor crash where an instanced dynamic mesh shader expected `InstanceVF` but received a scene uniform buffer.
- Aligned the custom instanced dynamic mesh vertex factory with UE GPUScene behavior for UE 5.5, 5.6, 5.7, and 5.8.
- Rebuilt release packages to avoid stale plugin binaries or shader metadata.

Packaging notes:

- Regenerate marketplace project files from v0.2.9 or newer before upload.
- Users upgrading from v0.2.8 should let Unreal recompile shaders after the plugin update.

## v0.2.8

Highlights:

- Added marketplace package validation for Win64, Android, and Linux.
- Updated plugin metadata for Fab and marketplace readiness.
- Added a public documentation repository.
- Added detailed in-Blueprint documentation to the `TestActor` demo graph.
- Improved repeated runtime hit behavior.
- Improved small debris policy selection for Blueprint workflows.
- Fixed an instanced dynamic mesh hit proxy uniform buffer crash in editor rendering paths.
- Replaced the old `Spawn Extra Debris` style workflow with explicit small debris policies in public documentation.
- Expanded source-file legal headers for marketplace review.

Packaging notes:

- The plugin descriptor supports Win64, Android, and Linux.
- Package validation should be run with the matching Unreal Engine optional platform SDKs installed.
- Public documentation is separated from private source and package artifacts.
- Fab project file versions must match the supported engine versions listed on the Fab form.
