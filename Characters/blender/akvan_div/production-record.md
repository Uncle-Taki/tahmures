# Akvan Div — Character Production Record

**Character slug:** akvan_div  
**Owner / reviewer:** Project owner (pilot selection approved)  
**Target Godot project and version:** To be confirmed from the active 3D target project  
**Blender version:** 5.3.0 (recorded baseline; verify live session before changes)  
**Current stage:** Stage 2 — 3D blockout review  
**Current revision:** akvan_div_base_v02.blend  
**Last updated:** 2026-12-07

## 1. Scope and intended use

- **Pilot approval:** Owner approved Akvan Div as the pilot for the Tahmures native 3D character workflow on 2026-12-07.
- **Approval scope:** selection of Akvan Div as the workflow pilot and continuation of production planning.
- **Not approved by this decision:** v02 likeness, proportions, 3D depth, hidden surfaces, anatomy, production topology, materials, rig, animation, export, or Godot runtime readiness.
- **Intended target:** Native 3D character asset in Godot. GLB/glTF is the default interchange format unless the target project establishes another contract.
- **Style direction:** preserve the approved paper-cut / illustrated identity.
- **Explicit non-goals:** changing story canon, modifying approved 2D media, rebuilding the existing candidate from zero, or overwriting historical Blender scenes.

## 2. Source authority and provenance

| Input | Path / URL | Status | Hash / revision | Notes |
|---|---|---|---|---|
| Canonical 3D workflow | Characters/blender/CHARACTER_PRODUCTION_WORKFLOW.md | Approved workflow | main | Stage-gated Blender-to-Godot workflow |
| Character skill | .agents/skills/tahmures-character-design/SKILL.md | Project instruction | main | Routes work to canonical workflow |
| Current Blender candidate | Characters/blender/akvan_div/akvan_div_base_v02.blend | Candidate | v02 | Continue from this scene; preserve v01 and pre-build snapshot |
| Approved selected master | See shot-contract-v01.md and build-validation-report.md | Approved identity reference for scoped blockout | SHA256 47362a764bc38cce4e09ab022741a093a296fb69918344eb33bf6fa1829e6813 | Do not infer unapproved unseen details |
| Blockout shot contract | Characters/blender/akvan_div/shot-contract-v01.md | Evidence / proposal | v01 | 3D depth and hidden surfaces remain proposals |
| Build validation | Characters/blender/akvan_div/build-validation-report.md | Existing technical evidence | v02 | Independent reopen and recorded checks passed |
| Continuity audit | Characters/blender/akvan_div/09_CONTINUITY_AUDIT.md | Existing scoped audit | current recorded | No canon delta proposed |
| Godot target project | To be identified | Unknown | — | Confirm project path and version before integration |

## 3. Decisions and unknowns

| Decision | State | Evidence / approver | Follow-up |
|---|---|---|---|
| Use Akvan Div as the 3D workflow pilot | APPROVED | Owner approval, 2026-12-07 | Proceed with pilot workflow |
| Character identity: Akvan Div, she/her, Keeper of Scripts | APPROVED CANON | Existing continuity records | Preserve |
| Selected paper-puppet master for this blockout | APPROVED REFERENCE | Shot contract and reference hash | Preserve exact source |
| v02 likeness and proportions | PENDING_REVIEW | Existing front and three-quarter renders | Owner review |
| 3D depth and unseen surfaces | PROPOSED | Existing blockout | Review/approve or revise |
| Side and rear design | UNKNOWN | No approved side/rear design established | Do not invent as fact |
| Production anatomy and topology | PENDING | Static blockout evidence only | Define after blockout review |
| Palette/material interpretation | CANDIDATE | Six matte materials in v02 | Review after design gate |
| Production rig and animation | NOT_STARTED | Armature collection intentionally empty | Define actions and deformation needs |
| Target Godot project/version | UNKNOWN | Not yet established in this record | Identify before export/integration |

## 4. Stage status

Use only: NOT_STARTED, IN_PROGRESS, PENDING_REVIEW, APPROVED, REVISE, or BLOCKED.

| Stage | Status | Revision / evidence | Reviewer / date | Open issues |
|---|---|---|---|---|
| 0. Intake and source audit | IN_PROGRESS | Existing README, shot contract, continuity audit, build report | — | Reconfirm authoritative source set and target Godot project |
| 1. Character design lock | PENDING_REVIEW | Selected approved front master; side/rear unknown | — | Approve proportions and 3D interpretation |
| 2. 3D blockout | PENDING_REVIEW | akvan_div_base_v02.blend; front_v01.png; three_quarter_v01.png | Pilot selection approved 2026-12-07; blockout itself not approved | Human review of likeness, silhouette, proportions, depth |
| 3. Production modeling / topology | NOT_STARTED | — | — | Depends on blockout approval |
| 4. UVs / materials / textures | NOT_STARTED | Existing blockout materials are preliminary | — | Depends on design and geometry gates |
| 5. Rigging / skinning | NOT_STARTED | 03_Armature reserved and empty | — | Define deformation and action requirements |
| 6. Character animation | NOT_STARTED | No character animation | — | Define required clips |
| 7. GLB/glTF and Godot integration | NOT_STARTED | No export/runtime evidence | — | Identify target Godot project/version |
| 8. Acceptance / packaging | NOT_STARTED | — | — | Depends on all required gates |

## 5. Artifact manifest

| Artifact | Version | Path | Validation |
|---|---|---|---|
| Native Blender scene | v02 | Characters/blender/akvan_div/akvan_div_base_v02.blend | Existing independent Blender 5.3 reopen audit |
| Historical scene | v01 | Characters/blender/akvan_div/akvan_div_base_v01.blend | Preserve |
| Pre-build snapshot | historical | Characters/blender/akvan_div/session_before_build_v01.blend | Preserve |
| Modeling source | current | Characters/blender/akvan_div/build_geometry.py | Review payloads before execution |
| Geometry source record | current | Characters/blender/akvan_div/geometry-source.json | Existing report |
| Front review render | v01 | Characters/blender/akvan_div/front_v01.png | Visual evidence; not owner approval |
| Three-quarter review render | v01 | Characters/blender/akvan_div/three_quarter_v01.png | Visual evidence; not owner approval |
| Machine validation | v02 | Characters/blender/akvan_div/validation-v02.json | Existing checks |
| Saved-file audit | v02 | Characters/blender/akvan_div/saved-file-audit-v02.log | Existing checks |
| Build report | v02 | Characters/blender/akvan_div/build-validation-report.md | Existing technical evidence |

## 6. Validation results

| Check | Result | Evidence | Notes |
|---|---|---|---|
| Reference and identity provenance | PASS (scoped) | shot-contract-v01.md; build-validation-report.md | Does not approve 3D likeness |
| Silhouette and proportions | PENDING | front_v01.png; three_quarter_v01.png | Needs owner review |
| Mesh integrity and topology | PENDING | validation-v02.json; build-validation-report.md | Blockout checks are not production topology approval |
| UVs and texture dependencies | PENDING | — | Not yet a production stage |
| Material appearance | PENDING | Six matte materials | Candidate appearance only |
| Rig hierarchy and weights | PENDING | Empty armature collection | No production rig |
| Required pose deformation | PENDING | — | No skinning |
| Animation playback and contacts | PENDING | — | No character animation |
| Export settings and dependencies | PENDING | — | No GLB/glTF export |
| Godot import and runtime playback | PENDING | — | No runtime integration |

## 7. Approval record

| Revision / artifact reviewed | Decision | Scope of approval | Reviewer | Date |
|---|---|---|---|---|
| Akvan Div pilot selection | APPROVED | Use Akvan Div as the pilot for the canonical native 3D workflow; does not approve the v02 design or downstream technical stages | Project owner | 2026-12-07 |

## 8. Risks and unresolved issues

- The existing v02 is a static blockout, not a production-ready character.
- Side/rear design, hidden surfaces, anatomy, and production topology are not fully established by approved references.
- The target Godot project and exact version must be identified before integration planning.
- The actual v02 renders still require owner review; pilot selection approval is not blockout approval.

## 9. Next bounded task

**Task:** Prepare the v02 blockout review package and request a scoped visual decision.  
**Allowed files / objects to change:** Review copies/reports only; do not modify the v02 source scene or approved references during review preparation.  
**Expected outputs:** front, side if supported by approved reference, three-quarter and neutral-clay/silhouette review images; concise list of proposed versus approved details.  
**Validation to run:** confirm image provenance and current scene revision; reopen the saved scene non-destructively; verify renders correspond to the reviewed revision.  
**Stop condition:** stop before modeling changes, rigging, or materials refinement until the owner approves/revises the blockout.

## 10. Worklog

| Date | Revision | Change | Checks / evidence | Decision / next step |
|---|---|---|---|---|
| 2026-12-07 | workflow pilot | Owner approved Akvan Div as pilot | Approval recorded in this file and Akvan Div README | Prepare v02 visual review; blockout remains pending |
