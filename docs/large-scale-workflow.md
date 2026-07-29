# Large-Scale and Zero-Prep Workflow

ShatterKit Pro is designed for level-design iteration where destructible buildings and props can be placed, scaled, tested, and changed without preparing prechunk assets or destruction Data Assets for every revision.

## Included Showcase

Open:

`/ShatterkitPro/ShatterkitPro/Samples/LargeScaleLevelDesign/Maps/LV_SKP_LargeScale_LevelDesign`

The map contains a generated building district assembled from HISM façade modules. A hit resolves one exact source instance, removes that instance, creates a runtime Dynamic Mesh target, and applies the selected `RequestDestruction` profile.

The showcase demonstrates:

- Large HISM instance counts.
- Exact-instance conversion at the impact point.
- Projectile, Breach, Explosion, Precision Cut, and Balanced presets.
- Runtime CSG without prechunking or a required Data Asset.
- Resettable, repeatable level-design testing.
- Replicated source-instance removal and deterministic client-local detached pieces.

## Controls

- `LMB` or `RMB`: fire.
- `F` or `Tab`: focus the next generated façade or direct-placement target.
- `R`: reset the district.
- `M`: cycle the destruction profile.
- `WASD`: move.
- `E` / `Q`: move vertically.
- `Shift`: sprint.
- `Alt`: precision movement.
- Mouse: look.

## Blueprint Entry Points

The supplied `BP_SKP_LargeScale_LevelDesign` and `BP_SKP_LargeScale_Controller` assets expose the showcase as editable Blueprint content. The reusable low-level tracing, conversion, generated-geometry, and destruction operations live in the plugin runtime; project-specific input routing and presentation can remain in Blueprint.

For a production level:

1. Place ordinary Static Mesh, ISM, or HISM content.
2. Register targets with the Target Manager when the project requires group policy or strict target filtering.
3. Obtain a gameplay `Hit Result`.
4. Start from `Make Request Destruction Preset` or edit an `FSKitRequestDestructionConfig`.
5. Call `RequestDestruction (Hit)`.
6. Measure queue, CSG, collision-cook, and rendering cost on target hardware.

`bRequireRegisteredTarget` can enforce authored target membership. Auto-conversion options can be enabled for workflows where eligible scene meshes should become destructible on demand.

## Scaled Instances

When an instance has non-unit or non-uniform scale, ShatterKit Pro bakes that scale into the converted Dynamic Mesh vertices and keeps the runtime actor at unit scale. Runtime CSG therefore operates on the visible pre-scaled shape instead of stretching a side impact according to the original actor transform.

## Multiplayer Model

The server authorizes the destruction request and replicates the compact event, exact source-instance identity, and converted baseline information. Clients perform the same CSG locally.

Detached cosmetic pieces are not replicated every frame. They use a shared event start frame, stable motion seed, fixed-step integration, and consistent source/parent collision filtering. Gameplay state such as health, score, ammunition, construction cost, and permission remains the responsibility of the game.

## Performance Guidance

- HISM keeps untouched façade rendering inexpensive; only hit instances are converted.
- Prefer localized tools and conservative collision rebuilding.
- Queue bursts instead of allowing unlimited concurrent Boolean work.
- Keep cosmetic debris client-local when authoritative rigid-body interaction is not required.
- Use packaged-build profiling for real CPU, collision-cook, and rendering measurements.
