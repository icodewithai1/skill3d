---
name: code-to-3d
description: Turn text briefs or reference images into renderable or manufacturable 3D models through an agentic neuro-symbolic generate-inspect-repair loop.
version: 1.1.0
---

# Code-to-3D

Use this skill to create 3D assets from a user brief by translating the request into a deterministic, parameterized scene program, executing that program, inspecting the result, and repairing the program until it passes acceptance checks.

## When to use

- Product concepts, props, furniture, packaging, architecture, characters, and stylized objects.
- Text-to-3D and image-conditioned image-to-3D requests, including single reference images and multi-view sets.
- Requests for a `.glb`, `.obj`, `.stl`, `.fbx`, `.blend`, or preview render.
- Requests where geometry must be edited, validated, or regenerated from a specification.

Do not use this skill to produce a flat illustration, an uneditable single image, or a model that is only described in prose without a scene program. A single image is a visual constraint, not proof of hidden geometry; inferred back-facing surfaces must be recorded as assumptions.

## Core principle

The neural component proposes intent and code. The symbolic component executes and verifies the code. Never treat a generated mesh as proof that the request is correct: every result must be checked against the brief and the geometry contract below.

```text
user brief and/or reference images
  -> normalize constraints
  -> neural scene-program proposal
  -> deterministic symbolic execution
  -> mesh/render inspection
  -> symbolic diagnosis + targeted patch
  -> repeat or finalize
```

The loop must be reproducible. Preserve the final scene program, the generator version, and the validation report alongside the exported asset.

## Inputs

Collect or infer these fields. Ask only for information that materially changes the result; otherwise record an assumption.

| Field | Required behavior |
| --- | --- |
| Subject | What is being modeled, including recognizable features. |
| Purpose | Render, 3D print, CNC, game asset, AR, or architectural visualization. |
| Units and scale | Prefer millimeters for fabrication and meters for scenes; state the unit in the manifest. |
| Axis convention | Use `Z` up and `Y` forward unless the user requires otherwise. |
| Style | Realistic, low-poly, stylized, technical, organic, or product visualization. |
| Geometry budget | Triangle count, file size, or a reasonable default for the purpose. |
| Constraints | Symmetry, watertightness, manifold, minimum wall thickness, overhang limits, separate parts, and material needs. |
| Reference images | One or more images with view labels, optional masks, depth, camera metadata, and scale references. |
| Image fit | Silhouette, landmark, edge, proportion, color, and material agreement targets where the input is image-conditioned. |
| Deliverables | Preview, mesh format, editable scene file, and optional turntable animation. |

If the brief is underspecified, choose safe defaults and state them in `report.md`:

- `Z` up, `Y` forward.
- Metric units.
- One named object per functional part.
- Clean topology for the target use case.
- Neutral studio lighting and an orthographic three-quarter preview.

## Input modes

- **Text-to-3D:** derive the scene program from the written brief and constraints.
- **Image-to-3D:** treat the image as a visual specification for silhouette, proportions, parts, materials, and style.
- **Text + image:** use the image for appearance and shape cues while allowing text to override ambiguous or unavailable details.

### Image-to-3D workflow

1. **Ingest references.** Copy or link the original images without altering them. Record file hashes, pixel dimensions, color space, view labels, masks, scale references, and any camera metadata.
2. **Analyze visually.** Extract the subject, silhouette, major parts, symmetry, proportions, topology cues, occlusions, material bands, lighting, and style. Keep observations separate from inferred 3D facts.
3. **Infer a 3D prior.** Decide which surfaces are visible, which are hidden, and which can be recovered from symmetry, profile, or part repetition. A single view should use conservative hidden-surface assumptions; multiple calibrated views should constrain the same world-space model.
4. **Encode image constraints.** Put the observations and fit targets in the scene program's `input` block. The neural step proposes geometry; the symbolic executor never reads pixels directly to create untracked mesh changes.
5. **Render and compare.** Render from each reference camera and compare silhouette overlap, landmarks, edge placement, proportions, and material regions. Use a mask-based metric when masks are available and a documented visual comparison otherwise.
6. **Repair from mismatches.** Patch named nodes or camera transforms from the measured mismatch. Do not make a global rewrite when one profile, dimension, or view transform is wrong.

For multiple images, require one shared scene program to satisfy all views. If views disagree, record the conflict and prefer the user-supplied scale, view labels, or text constraints over visual guesswork.

## Neuro-symbolic loop

Run at most five generation attempts by default. A failed attempt must produce a targeted program change; do not regenerate with only prose-level feedback.

```python
for attempt in range(1, max_attempts + 1):
    intent = neural_parse(user_brief, constraints, previous_feedback)
    program = neural_propose_program(intent, previous_program, previous_feedback)
    result = symbolic_execute(program)
    observations = inspect_geometry_and_render(result)
    if passes_acceptance(observations, constraints):
        finalize(result, program, observations)
        break
    previous_feedback = symbolic_diagnose(observations, constraints)
else:
    fail_with_diagnostic(result, observations, previous_feedback)
```

### 1. Neural intent and program proposal

The neural step may:

- infer missing dimensions from named proportions;
- extract shape, part, silhouette, material, and style constraints from reference images;
- choose a modeling strategy such as primitives, profiles, booleans, arrays, or subdivision;
- propose materials, part names, modifiers, and camera framing;
- edit a previous program in response to a concrete validation finding.

It may not:

- hide geometry in opaque generated Python;
- silently change units or axis conventions;
- claim watertightness, manifoldness, or printability without measurement;
- turn hidden pixels into unverified geometry or claim photogrammetric accuracy from one image;
- replace the entire program when a local patch would fix the issue.

### 2. Symbolic scene program

Use `templates/scene_program.json` as the canonical representation. A program contains:

- metadata: units, up axis, generator version, and target format;
- input mode, normalized prompt, reference-image records, and image-fit targets when applicable;
- materials: deterministic material definitions;
- nodes: parameterized objects and modifiers;
- operations: transforms, booleans, arrays, mirrors, bevels, and joins;
- camera and lights for the preview;
- export settings.

Every visible object must map to a named node or a named operation. Keep dimensions as numeric values with explicit units. Use stable IDs so a repair can modify one object instead of rewriting the scene.

### 3. Deterministic execution

Use Blender 4.x Python for the primary generator when available:

```bash
blender --background --factory-startup --python generate_scene.py -- \
  --program scene_program.json --output build/
```

The executor must:

- create only operations described by the program;
- apply transforms deterministically;
- assign meaningful object names and material slots;
- report the generated mesh statistics;
- export to the requested format;
- fail loudly on invalid numbers, missing nodes, or unsupported operations.

For non-Blender pipelines, use a deterministic geometry library such as `trimesh` or `manifold3d` and keep the same scene-program contract.

### 4. Inspection

Inspect both geometry and rendered output. Capture:

- bounds and physical dimensions in the declared unit;
- vertex and triangle counts;
- connected-component count;
- watertight/manifold status where required;
- normals, degenerate faces, NaNs, and duplicate vertices;
- minimum wall thickness for fabrication targets;
- image-fit metrics against every reference view when image input is present;
- material-slot and UV presence;
- a three-quarter preview render plus one orthographic view.

Use the validator in `scripts/validate_mesh.py` as a baseline. If it reports a problem, translate the report into a symbol-level patch.

### 5. Repair

Match the diagnosis to the smallest useful program change:

| Finding | Typical repair |
| --- | --- |
| Wrong proportions | Adjust named dimensions or profile points. |
| Silhouette mismatch | Adjust a profile, cross-section, camera transform, or part placement; do not compensate by distorting unrelated nodes. |
| Wrong view orientation | Correct the world-space axis or the reference camera before changing geometry. |
| Missing feature | Add a node or operation for that feature. |
| Self-intersection | Isolate the boolean, simplify the operand, or rebuild the affected node. |
| Non-manifold edge | Close the profile, fix the boolean order, or add a solidify/rim operation. |
| Too dense | Reduce subdivisions, use instancing, or simplify after shaping. |
| Too sparse | Add subdivision or bevels without changing the silhouette. |
| Materials missing | Assign the named material and export material metadata. |
| Camera obscures the object | Move the camera and lights, not the model. |
| Units mismatch | Rescale the whole scene and update the manifest. |
| Inferred hidden surface is wrong | Prefer symmetry/profile constraints from the visible side and mark the unresolved surface as an assumption. |
| Material region mismatch | Adjust material assignment or UV projection, not the silhouette. |

Preserve the old program as `scene_program.attempt-N.json` and record the patch in `report.md`.

## Acceptance gate

Finalize only when all applicable checks pass:

- the model exists and opens in the requested format;
- dimensions and orientation match the brief;
- no NaNs, infinities, or degenerate faces remain;
- required watertight/manifold and printability checks pass;
- triangle count is within the declared budget;
- named parts and materials are preserved;
- preview shows the complete silhouette and requested features;
- image-conditioned results meet the declared silhouette/landmark/material fit threshold for every supplied view;
- hidden surfaces inferred from a single image are explicitly marked as assumptions;
- `scene_program.json`, `manifest.json`, and `report.md` are present;
- regeneration from the saved program produces an equivalent result.

For print-ready output, additionally check minimum wall thickness, overhangs, and the print bed volume. For game output, check the target triangle budget, texture sizes, and origin/pivot placement.

## Output bundle

Write all deliverables into a timestamped build directory:

```text
build/
  model.glb
  model.obj
  model.stl
  preview.png
  orthographic.png
  image_fit.json
  scene_program.json
  manifest.json
  report.md
  references/
    front.png
    front_mask.png
```

Only include formats the user requested, but always include the scene program, preview, manifest, and report. Preserve supplied reference images in `references/` when the user allows it; otherwise record their hashes and paths in the manifest.

## Manifest

`manifest.json` must make the result auditable. Include at least:

```json
{
  "subject": "short normalized subject",
  "input_mode": "image",
  "units": "mm",
  "up_axis": "Z",
  "generator_version": "code-to-3d/1.0.0",
  "target_formats": ["glb"],
  "reference_images": [
    {
      "path": "references/front.png",
      "view": "front",
      "sha256": "optional-hash",
      "masks": "references/front_mask.png"
    }
  ],
  "parts": [
    {"name": "body", "bounds": [100, 40, 25], "triangles": 4820}
  ],
  "validation": {
    "watertight": true,
    "manifold": true,
    "image_fit": {
      "front_silhouette_iou": 0.86,
      "passed": true
    },
    "passed": true
  },
  "assumptions": [
    "Back-facing surfaces were inferred from visible-side symmetry."
  ]
}
```

## Example

Brief: “A compact blue desk organizer with three pen cups and a small tray, printable in one piece, about 180 mm wide.”

Expected shape of the response:

1. Normalize the brief to millimeters, `Z` up, and a 180 mm target width.
2. Propose a symbolic program with a base tray, three hollow cylindrical cup nodes, and a bevel modifier.
3. Execute the program and export `model.glb` and `model.stl`.
4. Validate dimensions, watertightness, wall thickness, and the three distinct cup openings.
5. Patch only the affected nodes if a cup is too thin or the tray is not watertight.
6. Save the final program and report every assumption.

Image-to-3D example: given one front image of a chair plus “make it printable,” analyze the silhouette, legs, seat proportions, and visible material, infer only the hidden back structure justified by symmetry or a text constraint, then render from the estimated front camera and repair the named chair parts until the silhouette and landmark checks pass. Mark the hidden back surfaces as assumptions instead of presenting them as observed geometry.

## Safety and quality rules

- Never claim a mesh is printable because it renders correctly.
- Never invent measurements that matter to function; mark them as assumptions.
- Never present inferred hidden geometry as observed from an image; distinguish evidence from assumptions in the report and manifest.
- Never optimize only the hero view when multiple reference images are supplied.
- Keep separate functional parts separate unless the user explicitly asks for one-piece fabrication.
- Avoid destructive edits that make later parameter changes impossible.
- Prefer a smaller, clean model over a dense model with unverifiable detail.
- Stop after the attempt limit and report the exact failing checks instead of silently accepting an invalid asset.
