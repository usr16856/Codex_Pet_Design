# Neon Veyra v1.0.1 Run

This run preserves the retained v1.0.1 production evidence after cleanup. Transient candidates, diagnostics, decoded strips, extracted frames, prompts, and temporary repair folders were removed during the convergence pass.

## Retained Files

- `accepted-base.png`
- `pet_request.json`
- `final/spritesheet.webp`
- `final/validation.json`
- `final/packaged-validation.json`
- `qa/contact-sheet.png`
- `qa/contact-sheet-black-background.png`
- `qa/focused-repair-audit.png`
- `qa/previews/*.gif`
- `qa/review.json`
- `qa/latest-issues-edge-cleanup-pass2.json`
- `qa/row0-v100-jacket-fix-cleanup-report.json`
- `qa/run-summary.json`

## Production Summary

- Generated all 9 Codex pet rows for Neon Veyra v1.0.1.
- Repaired `idle`, `running-left`, `review`, `running`, `failed`, and `waiting` after visual review.
- Preserved the v1.0.0-style dropped-jacket idle design in row0.
- Cleaned edge noise and detached visual artifacts found during final review.
- Validated the final atlas with no blocking errors and no transparent RGB residue.
- Updated `packaged/neon-veyra/spritesheet.webp` after explicit user approval.

## Base References

Reusable base and accessory references are preserved outside this run folder:

- `references/base-variants/neon-veyra/neon_veyra.png`
- `references/base-variants/neon-veyra/equip_accessory_over_ear_headphones_black_red.png`
- `references/base-variants/neon-veyra/equip_hair_lavender_high_ponytail.png`
- Additional user-provided component references are stored in `references/base-variants/neon-veyra/`.

The older `v1.0.1-*` base variant images were replaced on 2026-06-26 by the componentized reference set from `C:\Users\god94\Desktop\Neon Veyra References`.

## Cleanup Notes

- Removed heavy preview, diagnostic, candidate, frame, decoded, prompt, and tmp artifacts.
- Kept final QA evidence required to review the packaged v1.0.1 atlas.
- Kept base variants in `references/base-variants/neon-veyra/` so future work does not depend on transient preview files.
