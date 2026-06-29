# Performance and Packaging

Runtime booleans can be expensive, so ShatterKit Pro includes queueing, async execution, target grouping, and instancing-oriented debris paths.

## Performance Guidelines

- Use the smallest tool that matches the visual hit.
- Avoid high-frequency hits on very dense meshes without queueing.
- Use collision rebuild settings appropriate for the game.
- Keep small debris GPU-instanced where possible.
- Use target groups to apply simpler settings to background objects.
- Test on packaged builds, not only in editor.

## Async and Queueing

Async operations can prevent long boolean work from blocking the main gameplay path, but the final result still needs to be applied to scene state. Queueing helps limit how many heavy operations run at once.

Recommended starting point:

- Use a low concurrent operation count for predictable frame pacing.
- Raise concurrency only after measuring frame time on the target platform.
- Keep expensive collision rebuilds deferred or grouped when possible.

## Packaging Notes

The v0.2.8 plugin descriptor lists these supported target platforms:

- Win64
- Android
- Linux

The marketplace package should be built with the Unreal Engine BuildPlugin workflow for the target engine version and platform SDKs.

## Dependencies

The following Unreal Engine plugins are required:

- GeometryScripting
- GeometryProcessing
- EnhancedInput
- ProceduralMeshComponent

