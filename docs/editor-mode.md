# Editor Mode

ShatterKit Pro includes an editor-only mode named `ShatterkitPro Targets`. It is designed to help level designers mark destruction targets, organize target groups, manage replicated tool mesh whitelists, and inspect ShatterKit-specific target state from the Unreal Editor.

This mode is part of the `ShatterkitProEditor` module. It is not used in packaged games.

The main purpose of the editor mode is to prepare actors for the simple runtime Blueprint workflow. Designers can right-click selected objects, add them to ShatterKit targets or target groups, and then let gameplay call `RequestDestruction (Hit)` at runtime. The runtime call will operate on eligible marked/grouped targets without requiring users to manually call additional low-level functions.

## Opening The Mode

Open the editor mode from Unreal's Modes panel and select `ShatterkitPro Targets`.

When the mode enters:

- It looks for an `ASKitTargetManager` in the current editor world.
- If no manager exists, it attempts to spawn one automatically.
- The new manager is marked as the preferred primary manager.
- The manager is initialized from its configuration.
- If auto-populate is enabled, targets are populated from tags.
- The `ShatterkitPro Tool Meshes` panel is opened by default.

If automatic manager creation fails, the editor shows a warning notification.

## Target Manager

The Target Manager is the level actor that owns target entries, target groups, conversion defaults, async limits, collision defaults, and the network tool mesh whitelist.

Important manager fields:

- `SKP_bPreferAsPrimaryManager`: marks the manager as the preferred manager when more than one exists.
- `SKP_TargetEntries`: explicit actors that should be treated as ShatterKit targets.
- `SKP_bAutoPopulateOnBeginPlay`: populates targets from tags at runtime.
- `SKP_MaxConcurrentOperations`: throttles async/queued boolean work.
- `SKP_NetToolMeshWhitelist`: allowed custom tool meshes for replicated destruction events.

The editor mode can create a manager for convenience, but the manager is a real level actor. Save the level after creating or modifying it.

## Viewport Context Menu

While `ShatterkitPro Targets` mode is active, the level viewport context menu receives a `ShatterkitPro Targets` section for selected actors.

Available actions:

- `Add Selected to Targets`: adds selected actors to the Target Manager target list.
- `Remove Selected from Targets`: removes selected actors from the target list.
- `Hard Exclude Selected from Destruction`: toggles the `SKP_NoDestruction` tag on selected actors and their components, and removes them from targets.
- `Tool Meshes...`: opens the tool mesh whitelist panel.
- `Add Selected to Group`: adds selected actors to a known ShatterKit group.
- `Create Target Manager`: spawns a Target Manager when the level does not already have one.

Group names are collected from the manager default group, selected actor/component tags, existing target tags, pending static mesh tags, and enabled target entries.

After actors are added this way, Blueprint gameplay can use a single `RequestDestruction (Hit)` call to affect them. The included `TestActor` Blueprint class is the recommended reference for this wiring.

## Hard Exclude

Hard exclude is a stronger opt-out than simply removing an actor from the current target list.

When enabled, ShatterKit adds the `SKP_NoDestruction` tag to:

- The selected actor.
- The selected actor's components.

The actor is also removed from the Target Manager's target list. Use this for floors, background meshes, blockers, or props that should never be affected by broad target matching.

To clear the exclusion, select the actor again and toggle `Hard Exclude Selected from Destruction`.

## Tool Meshes Panel

The `ShatterkitPro Tool Meshes` panel manages the current level Target Manager's `SKP_NetToolMeshWhitelist`.

Use it when Blueprint or C++ gameplay calls `RequestDestruction (Hit)` with a custom `ToolStaticMesh`.

Panel controls:

- Static Mesh picker: choose the mesh asset to allow.
- `Add`: adds the selected static mesh to the manager whitelist.
- List: shows whitelisted meshes with thumbnails, asset names, and object paths.
- `Remove Selected`: removes the selected whitelist entry.
- `Refresh`: reloads the list from the Target Manager.

Why this matters:

- Replicated destruction events use compact tool mesh ids.
- Tool mesh id `0` means the runtime should use the bounds/default cutter.
- Custom replicated tool meshes must be whitelisted so clients can resolve the same cutter.
- The mesh must also be referenced by cooked content for packaged builds.

If the panel says `No Target Manager in this level`, create or activate a Target Manager first.

## Group Coloration

The editor module registers a primitive color handler named `ShatterkitPro Groups`. It builds a color cache from the active Target Manager and assigns colors to:

- Registered dynamic ShatterKit targets.
- Pending static meshes known to the manager.
- Enabled target entries.
- Ungrouped ShatterKit targets.

This is meant as a visual inspection aid so designers can see which actors belong to ShatterKit groups.

## Destructables Viewport

The editor module also registers a ShatterKit-specific level viewport type named `Destructables`. This viewport type is intended for ShatterKit inspection workflows and is available only in the editor.

The mode also registers a hidden `ShatterkitPro Viewport` tab used internally by the editor module. ShatterKit tabs only spawn while `ShatterkitPro Targets` mode is active.

## Recommended Workflow

1. Open a level.
2. Enter `ShatterkitPro Targets` mode.
3. Let the mode create a Target Manager, or create one from the context menu.
4. Select actors that should receive destruction.
5. Use `Add Selected to Targets` or `Add Selected to Group`.
6. Use `Hard Exclude Selected from Destruction` for floors, non-gameplay meshes, and protected props.
7. Add custom tool meshes in the `Tool Meshes` panel when using custom `ToolStaticMesh` cutters.
8. Save the level.
9. Call `RequestDestruction (Hit)` from gameplay Blueprint at runtime.
10. Test in PIE and in a packaged build.

For most projects, this is the complete authoring loop. The user marks targets in editor mode and calls `RequestDestruction (Hit)` at runtime. Advanced helper functions are optional and are not required for the current stable workflow.

## Troubleshooting

No ShatterKit context menu:

- Confirm `ShatterkitPro Targets` mode is active.
- Confirm actors are selected in the level viewport.

Tool Meshes panel immediately closes:

- The panel only stays open while `ShatterkitPro Targets` mode is active.

No Target Manager:

- Re-enter the mode, or use `Create Target Manager` from the ShatterKit context menu.
- Save the level after the manager is created.

Custom tool mesh works in editor but not packaged build:

- Add the mesh to `SKP_NetToolMeshWhitelist`.
- Make sure the mesh asset is referenced by cooked content.
- Confirm the same plugin/project version is packaged for the target engine version.

Actor still receives destruction after removal:

- If broad group/tag matching re-adds it, use `Hard Exclude Selected from Destruction`.
- Check actor and component tags for group names that match manager rules.
