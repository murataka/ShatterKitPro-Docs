# Performance and Packaging

Runtime booleans can be expensive, so ShatterKit Pro includes queueing, async execution, target grouping, and instancing-oriented debris paths.

## Performance Guidelines

- Use the smallest tool that matches the visual hit.
- Avoid high-frequency hits on very dense meshes without queueing.
- Use collision rebuild settings appropriate for the game.
- Keep small debris GPU-instanced where possible.
- Use target groups to apply simpler settings to background objects.
- Test on packaged builds, not only in editor.
- Remember that deterministic detached pieces spend local client CPU rather than network bandwidth; fixed-step catch-up is bounded but should still be profiled under heavy bursts.

## Async and Queueing

Async operations can prevent long boolean work from blocking the main gameplay path, but the final result still needs to be applied to scene state. Queueing helps limit how many heavy operations run at once.

Recommended starting point:

- Use a low concurrent operation count for predictable frame pacing.
- Raise concurrency only after measuring frame time on the target platform.
- Keep expensive collision rebuilds deferred or grouped when possible.

`SKP Max Concurrent Operations` is a throttle, not a promise that all work is free. Higher values can improve throughput, but too much parallel work can still pressure CPU, memory, collision rebuilds, render updates, and final game-thread application.

## Packaging Notes

The v0.3.4 plugin descriptor lists these supported target platforms:

- Win64
- Android
- Linux

The marketplace package should be built with the Unreal Engine BuildPlugin workflow for the target engine version and platform SDKs.

Checklist:

- Build each Fab project version with the same Unreal Engine version listed on the Fab form.
- Install optional platform SDK/toolchains before validating Android or Linux support.
- Keep `PlatformAllowList` or `PlatformDenyList` on every `.uplugin` module.
- Keep private project files, package links, and credentials out of public docs.
- Verify the documentation URL and support URL are public.
- Test both PIE and packaged builds when using custom `ToolStaticMesh` cutters.

Custom tool meshes:

- Reference or otherwise cook the mesh asset used as `ToolStaticMesh`.
- Add replicated tool meshes to the relevant target whitelist for multiplayer.
- If a tool mesh is missing in a packaged build, the runtime may fall back to bounds/default cutter behavior.

## Dependencies

The following Unreal Engine plugins are required:

- GeometryScripting
- GeometryProcessing
- EnhancedInput
- ProceduralMeshComponent
- PCG
