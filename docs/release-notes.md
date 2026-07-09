# Release Notes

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
