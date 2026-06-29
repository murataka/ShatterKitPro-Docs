# Quick Start

This page describes the minimal setup for testing runtime destruction in a level.

## 1. Enable Dependencies

Make sure the project has the required Unreal Engine plugins enabled:

- GeometryScripting
- GeometryProcessing
- EnhancedInput
- ProceduralMeshComponent

The ShatterKit Pro plugin descriptor enables these dependencies automatically when the plugin is installed.

## 2. Add a Destructible Target

Place a ShatterKit Pro dynamic mesh target in the level. The target should use a mesh that can be converted into a dynamic mesh at runtime.

Important target settings:

- Can receive destruction: enabled.
- Auto split disconnected pieces: enabled when you want large separated islands to become independent actors.
- Collision rebuild: enabled when the target needs gameplay collision after the hit.
- Debris policy: choose the behavior that matches the target and game mode.

## 3. Add a Tool

A tool is the volume used for the boolean operation. Typical tools are:

- Sphere hit volume.
- Box or cube hit volume.
- Static mesh tool placed at the hit transform.

For impact gameplay, keep the tool transform centered near the hit point and oriented along the impact direction.

## 4. Request Destruction

Use the Blueprint hit request node or the gameplay helper library to request destruction.

Common inputs:

- Hit result.
- Tool static mesh or procedural tool shape.
- Tool world transform.
- Operation, usually Subtract for destruction.
- Impact speed.
- Debris policy.
- Ignore actor or instigator when needed.

## 5. Test in PIE

Use Play In Editor and hit the target from multiple points. Expected behavior:

- The target mesh is carved at the hit location.
- Disconnected islands split into separate pieces when configured.
- Small debris appears according to the selected debris policy.
- The operation should not repair or undo previous hits.

