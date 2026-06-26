# Row QA Checklist

Use this checklist after extracting frames and before asking the user for final approval. Deterministic validation is required, but it does not replace visual QA.

## Required Boards

Create these review artifacts for every production pass:

- Contact sheet on checkerboard.
- Contact sheet or atlas on black background.
- Per-row GIF previews.
- Focused audit board for every row changed after the first full contact sheet.
- Before/after comparison for every local repair.

## Global Checks

| Check | Reject if |
| --- | --- |
| Identity | Face, hair, headphones, outfit, palette, or body proportion drifts from the accepted base. |
| Components | Body parts, effects, or fragments appear detached unless the state explicitly allows an attached effect. |
| Framing | Sprite is clipped, touches cell edges unexpectedly, or overlaps neighboring cells. |
| Transparency | White/black/yellow backgrounds, hidden RGB residue, or chroma fringe remain visible. |
| Motion | GIF has unintended size popping, reversed timing, static loop, or wrong state semantics. |
| Effects | Speed lines, dust, shadows, glows, UI props, text, symbols, or decorative floating marks appear. |

When a problem is subtle, use `workflow/vision-toolchain.md` for measurable support: component counts, alpha-residue scans, edge-noise checks, black-background composites, frame overlays, and SSIM/proportion comparisons. These checks support visual review; they do not replace it.

## Row-Specific Checks

| Row | State | Checks |
| --- | --- | --- |
| 0 | `idle` | Calm loop only. Check default head/body proportion, face clarity, outfit construction, and any accepted legacy design. Exposed shoulder must read as dropped jacket/sleeve, not a cut-out hole. |
| 1 | `running-right` | Faces/moves right. Check alternating directional cadence, no speed lines, no cropped limbs, and palette consistency. |
| 2 | `running-left` | Faces/moves left. Compare against `running-right` for jacket color, prop side, timing, and silhouette. |
| 3 | `waving` | Wave must come from the hand/limb pose only. Reject wave marks, motion arcs, sparkles, or extra props. |
| 4 | `jumping` | Motion must come from body position only. Reject shadows, dust, landing marks, floor cues, and detached effects. |
| 5 | `failed` | Check head scale against idle and waiting. Reject oversized head drift, detached tears/smoke/stars, and edge noise on crouched frames. |
| 6 | `waiting` | Must be distinct from idle but preserve identity. Check hair-edge residue, hand count, and no UI/request symbols. |
| 7 | `running` | Shows active task work, not directional sprinting. Reject third-hand reads, detached flames, UI props, and effects at the elbow when the hand is already near the face. |
| 8 | `review` | Shows focus through pose/eyes/head tilt. Reject extra hands, papers, magnifiers, UI, punctuation, or symbols. |

## Repair Review

For each repaired row, record:

- The exact row and frame numbers.
- The user-visible problem in concrete terms.
- The invariant layers that must not move.
- The chosen repair source, such as accepted base, previous version row, or local frame.
- The rejected alternatives and why they failed.
- The final artifact paths used for approval.

## Neon Veyra v1.0.1 Known Rules

- Rear hair/head mass behind headphones must remain compact from the B2 base.
- Headphones restored from v1.0.0 must stay aligned to the accepted B2 head.
- Row0 idle exposed shoulder is the jacket falling off the shoulder; it is not a jacket hole.
- Row0 final structure uses v1.0.0 idle outfit/body/jacket with v1.0.1 head, headphones, and hair.
- Review row has a known extra-hand risk.
- Failed row has a known oversized-head risk.
- Waiting row has a known hair-edge fringe risk.
- Running row frame 00 has a known elbow-flame / third-hand read risk.
