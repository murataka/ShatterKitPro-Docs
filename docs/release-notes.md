# Release Notes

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
