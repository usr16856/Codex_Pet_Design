# Neon Veyra v1.0.3

Regenerated decoded row strips from `runs/v1.0.2/state-bases/original/` without using `runs/v1.0.2/decoded/*.png` as pose reference.

## Final Paths

- Final run spritesheet: `runs/v1.0.3/final/spritesheet.webp`
- Packaged spritesheet: `packaged/neon-veyra/spritesheet.webp`
- Local Codex pet spritesheet: `C:\Users\god94\.codex\pets\neon-veyra\spritesheet.webp`

## Source And Decoded

- Source evidence: `runs/v1.0.3/state-bases/original/`
- Normalized decoded strips: `runs/v1.0.3/decoded/`
- Chroma key: `#FFFF00`

## QA Artifacts

- Contact sheet: `runs/v1.0.3/qa/contact-sheet.png`
- Black-background audit: `runs/v1.0.3/qa/contact-sheet-black-background.png`
- Markings and hair audit: `runs/v1.0.3/qa/markings-hair-focus-audit.png`
- Row-height audit: `runs/v1.0.3/qa/row-height-audit.json`
- GIF previews: `runs/v1.0.3/qa/previews/`
- GIF preview audit: `runs/v1.0.3/qa/gif-preview-audit.json`
- Frame inspect report: `runs/v1.0.3/qa/review.json`
- Run summary: `runs/v1.0.3/qa/run-summary.json`

## Verification

The selected final atlas uses the hatch-pet deterministic pipeline with `#FFFF00` chroma key:

```powershell
python C:\Users\god94\.codex\skills\hatch-pet\scripts\extract_strip_frames.py --decoded-dir runs\v1.0.3\decoded --output-dir runs\v1.0.3\frames --states all --chroma-key '#FFFF00' --key-threshold 70 --method auto
python C:\Users\god94\.codex\skills\hatch-pet\scripts\inspect_frames.py --frames-root runs\v1.0.3\frames --json-out runs\v1.0.3\qa\review.json --require-components --chroma-adjacent-threshold 70 --chroma-adjacent-pixel-threshold 900
python C:\Users\god94\.codex\skills\hatch-pet\scripts\compose_atlas.py --frames-root runs\v1.0.3\frames --output runs\v1.0.3\final\spritesheet.png --webp-output runs\v1.0.3\final\spritesheet.webp
python C:\Users\god94\.codex\skills\hatch-pet\scripts\validate_atlas.py runs\v1.0.3\final\spritesheet.webp --json-out runs\v1.0.3\final\validation.json
python C:\Users\god94\.codex\skills\hatch-pet\scripts\make_contact_sheet.py runs\v1.0.3\final\spritesheet.webp --output runs\v1.0.3\qa\contact-sheet.png
python C:\Users\god94\.codex\skills\hatch-pet\scripts\render_animation_previews.py --frames-root runs\v1.0.3\frames --output-dir runs\v1.0.3\qa\previews
```

Validation result: `1536x1872`, `WEBP/RGBA`, unused cells transparent, transparent RGB residue `0`, no errors, no warnings.
