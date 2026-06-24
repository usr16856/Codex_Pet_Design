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

Only mirror `running-left` from `running-right` if the mirrored result preserves identity, direction semantics, and frame completeness. Otherwise generate or repair `running-left` independently.

## 4. QA Gates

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

## 5. Repair Patterns

Detached fragments:

- Use connected-component or visual component checks.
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
- Do not rely only on abstract words such as "smaller" or "less hair".
- Ask for approval on the local/base image before applying to animation rows.

