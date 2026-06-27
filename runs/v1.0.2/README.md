# Neon Veyra v1.0.2 Run

This run updates Neon Veyra from nine user-provided state bases in `C:\Users\god94\Desktop\v1.0.2`.

## Production Summary

- Confirmed the source folder contains exactly nine PNG bases matching the Codex pet states.
- Rejected and removed an early deterministic prototype that only shifted one base image per row.
- Generated true multi-pose row strips for all nine states, grounded in the matching user-provided base.
- Regenerated `waving` after user feedback that the first 4-frame row was not satisfactory.
- Regenerated `failed` once to remove floating shock symbols and loose detached debris.
- Extracted frames, composed the final `1536x1872` WebP atlas, rendered GIF previews, and updated the packaged pet.

## User-Requested QA Gates

- Under-eye face markings must remain present where the face angle exposes them.
- Abdomen markings must remain present where the torso is visible.
- Hairstyle must be compared against `idle`; dynamic rows may show motion-swept hair, but must not become a different hairstyle.
- Row-to-row height differences must be checked so no row reads as a different character scale.

## Retained Files

- `accepted-base.png`
- `pet_request.json`
- `state-bases/original/*.png`
- `decoded/*.png`
- `final/spritesheet.webp`
- `final/validation.json`
- `final/packaged-validation.json`
- `qa/contact-sheet.png`
- `qa/contact-sheet-black-background.png`
- `qa/markings-hair-focus-audit.png`
- `qa/row-height-audit.json`
- `qa/row-strip-review-board.png`
- `qa/visual-audit.json`
- `qa/previews/*.gif`
- `qa/review.json`
- `qa/run-summary.json`

## Validation

- Final atlas: `WEBP`, `RGBA`, `1536x1872`.
- Cell size: `192x208`.
- Transparent RGB residue: `0`.
- Deterministic frame inspection: no errors, no warnings.
- Packaged atlas validation: no errors, no warnings.

## Package

- Repository package: `packaged/neon-veyra/`
- Local Codex pet install: `C:\Users\god94\.codex\pets\neon-veyra\`
