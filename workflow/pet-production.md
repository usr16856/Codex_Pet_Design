# Codex Pet Production Workflow

This workflow records the process that worked for Neon Veyra and should be reused for future Codex pet production.

## 1. Character Lock

Start from the character bible and identify:

- Identity anchors.
- Current version locks.
- User-requested changes.
- Items that are explicitly allowed to change.

When a new user request conflicts with an older reference, the new user request wins. Preserve the old version as history instead of treating it as a permanent constraint.

## 2. Base First

Generate and approve the base before generating animation rows.

Before generating or repairing rows, create a short layer lock for the base:

- Head / face / hair silhouette.
- Headphone or prop placement.
- Body scale and stance.
- Outfit structure and palette.
- State-specific legacy designs that must be preserved.

When only one layer is wrong, do not regenerate or repaint accepted layers. Prefer a local guide, mask, deterministic composite, or small patch that keeps accepted face, body, outfit, and prop geometry unchanged.

## 2.1 Base Variant Preservation

When a base look is accepted or becomes a reusable branch, preserve it outside the run preview folder before generating rows from it.

- Store promoted base looks under `references/base-variants/<character-id>/`.
- Keep a `manifest.json` entry with source path, status, intended use, dimensions, and SHA256 hash.
- Use clear filenames that describe the full character or component, such as `neon_veyra.png` or `equip_accessory_over_ear_headphones_black_red.png`.
- Promote only user-accepted or clearly reusable variants. Keep rejected drafts, crops, masks, and overlays under `runs/<version>/previews`.
- If a future row or repair depends on a variant, reference the promoted base variant path, not a transient preview path.

For ambiguous micro-tweaks:

1. Use a local crop or guide-line reference.
2. Restate the target in concrete visual language.
3. State what must not change.
4. Create small variants when needed.
5. Continue only after the user approves the base.

## 3. Row Generation

Use one lightweight worker per visual job:

- One base worker.
- One worker per animation row.
- One final visual QA worker.

Limit image generation workers to two concurrent jobs.

Generate the full 9-row atlas:

1. `idle`
2. `running-right`
3. `running-left`
4. `waving`
5. `jumping`
6. `failed`
7. `waiting`
8. `running`
9. `review`

Use the accepted base reference for every row to avoid identity drift.

Treat `idle` as the identity and proportion gate. Review it before continuing to the remaining rows, because idle exposes the character's default head/body scale, outfit structure, and silhouette.

For rows with higher visual-risk patterns, add row-specific constraints before generation:

- `review`: reject extra hands, extra fingers, papers, UI, magnifying glasses, and floating symbols.
- `failed`: watch for head-size drift and edge noise after shrinking or crouching poses.
- `waiting`: watch hair-edge chroma residue and identity drift from idle.
- `running`: reject literal sprinting, third-hand reads, detached flames, UI props, and effects at the elbow when the hand is already near the face.
- `running-left`: compare jacket color and prop placement against `running-right`.
- `idle`: preserve any accepted legacy outfit construction; exposed shoulder must be caused by a dropped jacket/sleeve, not a cut-out hole.

Only mirror `running-left` from `running-right` if the mirrored result preserves identity, direction semantics, and frame completeness. Otherwise generate or repair `running-left` independently.

## 4. QA Gates

Use the local external vision tools in `workflow/vision-toolchain.md` when the task needs measurable image repair or diagnostics. Prefer deterministic masks, overlays, component checks, and comparison boards before asking image generation to redraw accepted layers.

Run deterministic checks:

- Extract strip frames.
- Inspect frames.
- Compose atlas.
- Validate atlas.
- Make contact sheet.
- Render animation previews.

Required atlas properties:

- `1536x1872`
- Transparent background
- `192x208` cells
- `WEBP`, `RGBA`
- No validation errors

Visual QA must include:

- Contact sheet review.
- GIF review for every row.
- Black-background preview to reveal chroma fringe.
- Row-level checks for direction, clipping, drift, and detached fragments.
- Focused audit boards for rows touched during repair.
- A black-background contact sheet before final user preview, not only after packaging.
- A comparison board whenever a repair reuses an older accepted version as a structural source.

Use `workflow/row-qa-checklist.md` as the row-by-row visual QA checklist for known failure modes. Use OpenCV/scikit-image checks for component counts, bounding boxes, alpha residue, edge noise, and frame-to-frame proportion drift when visual review identifies a risky row.

## 5. Repair Patterns

Accepted-layer compositing:

- If a previous accepted version has the correct structure, reuse that structure instead of asking image generation to redraw it.
- Composite accepted layers only within the failing surface, such as `v1.0.0` outfit/body with a `v1.0.1` head.
- Save before/after and candidate comparison boards so the user can review proportion changes.
- Treat generated fixes that move face/body/head proportions as failed even if the target local shape looks better.

Detached fragments:

- Use connected-component or visual component checks, preferably with OpenCV/scikit-image from the local vision toolchain.
- Remove only obvious detached debris when safe.
- Regenerate the affected row when the fragment is part of a larger generation flaw.

Frame looks cut even when edge pixels are clean:

- Treat this as visual incompleteness, not bbox clipping.
- Create a repair target image marking the broken frames.
- Regenerate only the failing row.

Yellow / green noise around the character:

- Diagnose as chroma-key residue or color spill.
- Check on black background.
- Remove yellowish spill pixels adjacent to transparency.
- Protect intentional mint/cyan energy and red accents.
- Recompose, validate, and re-render previews.

Ambiguous silhouette tuning:

- Use guide lines and local crops.
- Use mask overlays or SAM 2/rembg mask proposals for local regions such as hair, headphones, hands, and jacket layers when the boundary must stay precise.
- Do not rely only on abstract words such as "smaller" or "less hair".
- Ask for approval on the local/base image before applying to animation rows.

Issue-to-rule capture:

- When the user catches a visual problem that deterministic validation missed, add the concrete rule to the character bible or row QA checklist before the next related generation pass.
- Record rejected repair directions as well as accepted ones, especially when a local fix improves one feature but breaks overall proportion or outfit structure.
