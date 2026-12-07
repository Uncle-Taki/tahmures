# Tahmures 3D Character Production Workflow

**Status:** Adopted project workflow  
**Default target:** A native 3D character asset imported into and used by Godot  
**Creation environment:** Blender 5.3 (verify the running version for every production session)  
**Exchange format:** GLB/glTF by default, unless the target Godot project specifies another supported contract  
**Pilot:** Akvan Div, continuing from the existing Characters/blender/akvan_div/ candidate

This document is the canonical production workflow for native 3D character work in Tahmures. The companion skill at .agents/skills/tahmures-character-design/SKILL.md routes work through it.

## 1. Purpose and scope

Create reusable, visually consistent, technically validated 3D characters in Blender and deliver them as real 3D assets inside Godot. The character's mesh, skeleton, materials, and required animation clips remain 3D at runtime. Rendering a 3D model to 2D sprites may be a later derivative for a specific shot, but it is not the default character deliverable.

This workflow is separate from, and does not replace:

- Characters/godot-character-library-recovery-01/, the existing 2D cutout/recovery candidate;
- Characters/animations/, the chapter-specific 2D visual/animation production;
- the canonical book narrative, approved character specifications, or owner-approved art.

Preserve the project's stylized paper-cut / illustrated visual language where that is the approved art direction. Moving to 3D does not mean changing the character into photorealism or inventing design details.

## 2. Production principles

1. **Approved identity is authoritative.** The story, approved character specification, selected master reference, reference-conflict decisions, and owner approvals outrank generated suggestions.
2. **Separate fact from proposal.** Canon facts, approved visual facts, inferred 3D construction, and unapproved design proposals must be labelled separately.
3. **Do not invent unseen views.** If side, back, anatomy, costume construction, or hidden surfaces are not established by approved references, mark them as proposals and request review at the relevant gate.
4. **Work non-destructively.** Preserve source art, approved files, historical Blender scenes, and prior accepted revisions. Use versioned working copies and additive outputs.
5. **Build from large forms to small details.** Silhouette and proportions precede surface detail, UVs, final materials, and rigging.
6. **Rig for actual performance needs.** Define required actions before choosing the rig complexity. Do not create a complex face or finger rig without a use case.
7. **Verify visually and mechanically.** A successful Python call, saved file, or GLB export is not proof of visual quality or runtime readiness.
8. **Use explicit gates.** Do not silently promote a candidate to approved or production-ready.
9. **Keep provenance.** Record reference paths/hashes, Blender version, scripts, outputs, validation, decisions, and unresolved risks.
10. **Human approval owns artistic decisions.** Automated checks support review; they do not approve likeness, anatomy, style, or performance.

## 3. Authority and source audit

Before touching a character, inspect the current repository state and read:

- the canonical story and narrative-continuity record where character identity or chronology matters;
- the character specification and approved master reference;
- the current approved-reference and conflict registers;
- the character's README, worklog, shot contract, geometry source, and latest validation report;
- this workflow and the Tahmures character-design skill;
- the local Blender bridge README, runbook, and OpenAPI contract when using the bridge.

Record:

- character slug and current working revision;
- approved source images and their hashes where practical;
- accepted, candidate, rejected, and historical material;
- the intended target Godot project and its actual version;
- unresolved choices that affect geometry, proportions, materials, rigging, or animation.

If references conflict, stop and document the conflict. Do not pick a preferred version based on visual intuition alone. Do not modify manuscript continuity or approved media while performing standalone 3D work unless the task explicitly includes that scope.

## 4. Production roles

These are responsibility boundaries for task routing. They may be performed by one orchestrating agent using different focused instructions; they are not a claim that separate autonomous agents are installed.

| Role | Responsibility | Must not silently do |
|---|---|---|
| Character Director / Orchestrator | Track source authority, scope, stage, decisions, dependencies, and gates | Override owner approvals or change story canon |
| Character Art Director | Translate approved identity into silhouette, proportions, palette, costume, and turnaround requirements | Invent unsupported identity details |
| 3D Modeler / Sculptor | Build and refine the Blender geometry | Change approved design while solving geometry |
| Topology Reviewer | Check mesh integrity and deformation suitability | Declare a rig-ready mesh from polygon counts alone |
| Materials Artist | Prepare UVs, textures, and reusable materials | Change the approved palette without review |
| Rigging Specialist | Build armature, controls, weights, and pose tests | Rig before mesh and performance requirements are approved |
| Animation Specialist | Create only required actions and validate motion | Treat a static pose or camera move as character animation |
| Godot Integration Specialist | Import and test the actual 3D asset in the target project | Claim runtime success from a successful export alone |
| QA / Evidence Reviewer | Reproduce checks, inspect renders, record failures and evidence | Convert missing evidence into a pass |

## 5. Stage-gated workflow

A stage can be repeated when review finds a problem. Later work must not hide a failed earlier gate.

### Stage 0 — Intake, source audit, and production brief

**Inputs:** approved story/character identity, reference set, current project files, intended use and target runtime.

**Work:**
- Inspect current branch/worktree and preserve existing changes.
- Identify source-of-truth documents and exact approved reference files.
- Record approved facts, visual decisions, proposals, and unknowns separately.
- Define where the character will appear, the camera distance, and the actions actually required.
- Confirm the target Godot project/version and the Blender version in use.

**Deliverables:** character production record, source/provenance list, task scope, unresolved-decision list, and initial acceptance criteria.

**Exit gate:** no unresolved source conflict is being silently guessed; the task and target runtime are explicit.

### Stage 1 — Character design lock

**Work:**
- Establish role, silhouette, body proportions, head/body ratio, costume layers, palette, material language, and approved props.
- Prepare front, side, back, and three-quarter views as needed.
- Mark each view as approved, derived, or proposed. Do not present inferred side/back details as source truth.
- Define the range of expressions and body actions required by the intended scenes.
- Define scale references and camera/readability requirements.

**Deliverables:** character brief, approved-reference board, turnaround or view set, palette/material notes, and action requirements.

**Exit gate:** owner accepts the 3D design direction and any new interpretations that materially affect identity.

### Stage 2 — 3D blockout

**Work:**
- Create a versioned Blender scene or isolated collection; preserve the original scene.
- Build primary masses and silhouette before detail.
- Use modular objects where they aid iteration, material assignment, or rigging.
- Compare front, side, back, and three-quarter views against the reference set.
- Review black silhouette, neutral clay, proportions, grounding, and camera readability.
- Record coordinate, scale, orientation, object naming, and collection conventions.

**Deliverables:** editable .blend blockout, reproducible build source where practical, orthographic/three-quarter renders, and a blockout validation report.

**Exit gate:** owner accepts the silhouette, proportions, and new 3D volume/depth interpretation. No production detail pass before this gate.

### Stage 3 — Production modeling and deformation-ready geometry

**Work:**
- Refine approved forms, anatomy, clothing, hair, accessories, and hidden surfaces.
- Use sculpting only where it improves the chosen stylized look; it is not mandatory for every character.
- Separate deforming surfaces from rigid costume pieces and props.
- Retopologize or rebuild areas that are not suitable for the intended deformation or runtime budget.
- Check normals, manifold state, duplicate/internal geometry, intersections, thin surfaces, object origins, transforms, and mesh naming.
- Establish joint topology around shoulders, elbows, wrists, hips, knees, ankles, neck, and face only to the extent required by the planned rig.

**Deliverables:** approved production mesh, topology/deformation review, updated source/build scripts, and comparison renders.

**Exit gate:** mesh is visually accepted and technically suitable for UVs and the planned rig. Polygon count alone is not an acceptance criterion.

### Stage 4 — UVs, materials, and textures

**Work:**
- Create appropriate UV layouts and texel density for the intended camera and runtime.
- Build a controlled reusable material set consistent with the approved palette and illustrated style.
- Create textures only where they add value; prefer geometry/material simplicity where it preserves the art direction.
- Pack or deliberately locate texture dependencies; avoid missing local paths.
- Review in neutral lighting and in a representative Godot scene.

**Deliverables:** UVs, material/texture assets, dependency manifest, Blender preview renders, and material validation report.

**Exit gate:** appearance is accepted and all dependencies are reproducible.

### Stage 5 — Rigging and skinning

**Work:**
- Define skeleton hierarchy, naming, root/pivot conventions, and required controls.
- Separate deforming mesh parts from rigid attachments.
- Create the armature and bind/weight-paint the approved mesh.
- Test representative neutral, extreme, and contact poses.
- Inspect shoulders, elbows, wrists, hips, knees, ankles, neck, face, clothing intersections, and rigid props as applicable.
- Use Rigify or another rigging aid only if compatible with the project's actual export and runtime needs; generated controls do not prove good skinning.

**Deliverables:** editable rig, documented hierarchy, weight/deformation checks, pose renders, and a rig validation report.

**Exit gate:** required poses preserve the approved silhouette and show no unacceptable deformation or attachment failures.

### Stage 6 — Character animation

**Work:**
- Derive the action list from approved storyboards, shot contracts, gameplay needs, or explicit owner requirements.
- Create only the required clips first (for example: idle, walk, turn, gesture, interaction, sit/kneel).
- Define root-motion versus in-place behavior and clip naming.
- Check loop closure, foot contact, hand/object contact, timing, body balance, and transitions.
- Distinguish character motion from camera motion and from static staging.
- Capture representative frames and playbacks for review.

**Deliverables:** named animation actions, preview renders, action manifest, and animation QA report.

**Exit gate:** owner accepts the required performance and the clips pass technical playback checks.

### Stage 7 — Export and native Godot integration

**Default delivery:** GLB/glTF, unless the target project has an established alternative.

**Blender export checks:**
- correct units, scale, forward/up orientation, and root transform;
- intended object hierarchy, mesh names, pivots, armature, and skinning;
- expected animation clips and naming;
- materials, textures, alpha modes, and image paths;
- no unintended cameras, lights, references, helpers, or hidden proxies;
- export settings recorded and repeatable.

**Godot checks:**
- import the exported file into the actual target project;
- verify model scale, orientation, skeleton, materials, textures, and animation list;
- instantiate it in a representative 3D scene with project lighting/camera;
- play each required animation and inspect transitions and deformation;
- check runtime warnings, missing resources, and relevant performance budgets;
- preserve the imported source and scene/prefab conventions used by the project.

**Deliverables:** versioned GLB/glTF, export settings, Godot import/scene, runtime captures, and integration report.

**Exit gate:** the character works as a 3D asset in Godot. A file existing on disk or exporting without an error does not satisfy this gate.

### Stage 8 — Acceptance, packaging, and maintenance

**Deliverables:**
- native editable .blend source;
- reproducible scripts and reference/provenance manifest;
- approved renders and review evidence;
- exported GLB/glTF and dependencies;
- Godot integration scene and runtime evidence;
- stage status, approvals, known limitations, and hashes;
- concise worklog and next bounded task.

**Exit gate:** required visual and technical approvals are recorded. Keep rejected and historical versions identifiable; do not delete them as cleanup.

## 6. Required inspect–execute–verify loop

Every Blender MCP task follows this loop:

1. **Inspect:** read current scene, active character, objects, collections, transforms, materials, and current revision.
2. **Plan:** state the intended change, target objects, expected result, and checks before mutation.
3. **Execute:** make one small, bounded change batch. Keep operations reproducible in a script or recorded payload where practical.
4. **Validate:** run relevant geometry/scene assertions and inspect the returned result.
5. **Render:** capture actual front/side/back/three-quarter or pose views appropriate to the task.
6. **Review:** compare actual output with approved references and the current gate criteria.
7. **Checkpoint:** save a new version, record evidence and update the worklog/production record.

If a command times out, inspect the scene before retrying: Blender may have completed work after the HTTP caller timed out. Never blindly replay a mutation.

## 7. Blender MCP bridge operating rules

The repository's integrations/blender-mcp/ service is an authenticated local HTTP adapter to the installed Blender MCP add-on; it is not itself an MCP server. Read its README, RUNBOOK, and OpenAPI contract before changing or exposing it.

Use the documented routes for their intended purposes:
- health/status and scene routes for connectivity and read-only inspection;
- load-reference for approved repository images;
- execute for small, guarded modeling batches;
- viewport for actual visual inspection;
- save for a new versioned copy under Characters/blender/.

Operational safeguards:
- keep the bridge bound to loopback and bearer-authenticated;
- keep the token outside the repository and never print, commit, or paste it into prompts;
- respect the guarded Python/API allowlist and request limits;
- keep scripts small enough to inspect and validate between batches;
- use a new versioned filename; overwrite is disabled by default;
- check scene state after timeout before retry;
- do not start a second Blender add-on listener;
- do not activate a tunnel, publish an endpoint, install services, or change network/firewall settings without a separate explicit authorization.

## 8. Repository layout and versioning

For new character projects, use this structure unless an existing character contract requires otherwise:

~~~text
Characters/blender/<character_slug>/
├── README.md
├── WORKLOG.md
├── production-record.md
├── manifest.json
├── references/
│   ├── approved/
│   └── candidates/
├── scenes/
│   ├── <character>_blockout_v01.blend
│   ├── <character>_model_v01.blend
│   └── <character>_rig_v01.blend
├── scripts/
├── renders/
├── reports/
├── exports/
│   └── <character>_v01.glb
└── godot/
    ├── import-notes.md
    └── review-scene/
~~~

Do not reorganize an existing character directory merely to match this template. In particular, preserve the current Akvan Div layout and historical files.

Use monotonically increasing versions for meaningful scene changes. Never overwrite an accepted or historical .blend, reference, render, or export. Each production record should identify the source commit/revision, Blender version, reference hashes, scripts, evidence, approval state, and unresolved issues.

## 9. Pilot: Akvan Div

The existing Characters/blender/akvan_div/ candidate is the first workflow pilot; continue from it rather than rebuilding from zero.

Recorded baseline:
- editable candidate: akvan_div_base_v02.blend;
- Blender version: 5.3.0;
- six modular mesh objects and six matte materials;
- front and three-quarter inspection cameras/renders;
- packed, locked approved front reference;
- an intentionally empty armature reservation;
- static inspection only: no production rig, character animation, GLB delivery, or Godot runtime integration is claimed.

The selected paper-puppet master is an approved identity reference for this scoped blockout. The new 3D depth, hidden surfaces, anatomy, topology, and material interpretation remain proposals pending human review. The approved rear/side design and production anatomy/rig/performance are not established by the blockout report.

**Next gate:** review and accept/revise the actual v02 blockout, including likeness, proportions, depth, and any proposed unseen surfaces. Do not start a production rig or claim a complete 3D character before this gate and the later geometry/rig tests pass.

See Characters/blender/akvan_div/README.md, shot-contract-v01.md, build-validation-report.md, 09_CONTINUITY_AUDIT.md, and validation-v02.json for the current evidence.

## 10. Reusable acceptance checklist

A character is not complete merely because a .blend or .glb exists.

- [ ] Source authority, reference provenance, and character identity are recorded.
- [ ] Design/turnaround decisions are approved or explicitly labelled as proposals.
- [ ] Blockout silhouette and proportions are approved.
- [ ] Production geometry and deformation suitability are reviewed.
- [ ] UVs, materials, and texture dependencies are validated.
- [ ] Rig hierarchy, weights, and representative poses are validated.
- [ ] Required animation clips are reviewed and technically playable.
- [ ] GLB/glTF export settings and dependencies are recorded.
- [ ] The exported asset imports into the actual Godot project.
- [ ] Runtime scale, orientation, materials, skeleton, and animations are checked.
- [ ] Actual renders/captures, logs, hashes, and unresolved risks are recorded.
- [ ] Owner approvals are explicit and scoped to the reviewed revision.

Use Characters/blender/templates/character-production-record.md for each character. A missing or unreviewed item remains pending; do not convert it into a pass.
