# Tahmures 3D Character Production

This directory is the home for native 3D character production in Tahmures.

## Start here

1. Read the [canonical production workflow](CHARACTER_PRODUCTION_WORKFLOW.md).
2. Use the [character production record template](templates/character-production-record.md).
3. Read the character-specific README, worklog, source contract, and latest validation evidence before changing a character.
4. Use the companion agent skill at [.agents/skills/tahmures-character-design/SKILL.md](../../.agents/skills/tahmures-character-design/SKILL.md) to route focused work.

## Default production target

- **DCC:** Blender 5.3, with the running version checked at session start.
- **Runtime:** native 3D asset inside the actual Godot project.
- **Interchange:** GLB/glTF by default, subject to the target project's import contract.
- **Style:** preserve the approved Tahmures illustrated / paper-cut visual language; do not infer photorealism from the move to 3D.

The character remains a 3D mesh with its skeleton, materials, and required animation clips in Godot. A 2D render or sprite export is a separate derivative, not the default deliverable.

## Current pilot

**Akvan Div** is the first workflow pilot. Continue from [the existing Blender candidate](akvan_div/README.md), not from a blank scene.

Current recorded state:
- static editable blockout candidate at v02;
- Blender 5.3.0;
- six modular mesh objects and six matte materials;
- front and three-quarter review views;
- armature collection reserved but empty;
- 3D depth, hidden surfaces, anatomy, topology, and final performance still require review;
- no production rig, character animation, GLB delivery, or Godot runtime integration is claimed.

The next gate is owner review of the actual v02 blockout. Do not proceed to production rigging until the design and deformation requirements are approved.

## Boundaries

This workflow does not replace the 2D character recovery candidate or the chapter-specific 2D animation pipeline. Keep their source files, approvals, and output contracts separate. Do not reorganize existing character folders solely to match the new-character template.
