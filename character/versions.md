# Neon Veyra Versions

## v1.0.3 - Regenerated Decoded Rows with Yellow-Key Cleanup

Date: 2026-06-27

Status: Produced and packaged for user review.

Change level: `PATCH`.

Lineage:

- Preserved v1.0.2 history and created a new `runs/v1.0.3` run.
- Copied `runs/v1.0.2/state-bases/original/` into `runs/v1.0.3/state-bases/original/` as source evidence.
- Regenerated all decoded row strips from the original state bases instead of using `runs/v1.0.2/decoded/*.png` as pose reference.
- Switched decoded chroma background to pure `#FFFF00` and normalized the generated strips before extraction.
- Added a tight pale mint-white/green attached outer outline around the character and legal close effects.
- Revised `failed` after user feedback so the row clearly reads as broken headphones shocking/electrocuting Neon Veyra.
- Preserved close foreground projection interfaces for `waiting` and `running` in purple / blue-violet / pink-violet with no readable text.
- Checked under-eye markings, abdomen markings, hairstyle against `idle`, row-to-row height, black-background residue, and GIF preview frame counts.

Atlas:

- Size: `1536x1872`
- Cell size: `192x208`
- Rows: `idle`, `running-right`, `running-left`, `waving`, `jumping`, `failed`, `waiting`, `running`, `review`
- Format: `WEBP`, `RGBA`
- Transparent RGB residue: `0`

Key artifacts:

- Source bases: `runs/v1.0.3/state-bases/original/`
- Normalized decoded row strips: `runs/v1.0.3/decoded/`
- Final spritesheet: `runs/v1.0.3/final/spritesheet.webp`
- Packaged spritesheet: `packaged/neon-veyra/spritesheet.webp`
- Local Codex pet: `C:\Users\god94\.codex\pets\neon-veyra\spritesheet.webp`
- Contact sheet: `runs/v1.0.3/qa/contact-sheet.png`
- Black-background audit: `runs/v1.0.3/qa/contact-sheet-black-background.png`
- Markings and hair audit: `runs/v1.0.3/qa/markings-hair-focus-audit.png`
- Height audit: `runs/v1.0.3/qa/row-height-audit.json`
- GIF preview audit: `runs/v1.0.3/qa/gif-preview-audit.json`
- Validation report: `runs/v1.0.3/final/validation.json`
- Packaged validation report: `runs/v1.0.3/final/packaged-validation.json`

## v1.0.2 - User-Provided State Bases to Multi-Pose Rows

Date: 2026-06-27

Status: Produced and packaged for user review.

Change level: `PATCH`.

Lineage:

- Started from nine user-provided state base images in `C:\Users\god94\Desktop\v1.0.2`.
- Confirmed the filenames map to the full Codex pet state contract: `idle`, `running-right`, `running-left`, `waving`, `jumping`, `failed`, `waiting`, `running`, and `review`.
- Rejected and removed an early deterministic prototype that only moved one base image per row.
- Generated all 9 rows as true multi-pose animation strips grounded in the matching state base.
- Regenerated `waving` after user feedback that the first 4-frame row was not satisfactory.
- Regenerated `failed` to remove floating shock symbols and loose detached debris.
- Added QA evidence for user-requested checks: under-eye markings, abdomen markings, hairstyle consistency against `idle`, and row-to-row height consistency.

Atlas:

- Size: `1536x1872`
- Cell size: `192x208`
- Rows: `idle`, `running-right`, `running-left`, `waving`, `jumping`, `failed`, `waiting`, `running`, `review`
- Format: `WEBP`, `RGBA`
- Transparent RGB residue: `0`

Key artifacts:

- Source bases: `runs/v1.0.2/state-bases/original/`
- Generated row strips: `runs/v1.0.2/decoded/`
- Final spritesheet: `runs/v1.0.2/final/spritesheet.webp`
- Packaged spritesheet: `packaged/neon-veyra/spritesheet.webp`
- Contact sheet: `runs/v1.0.2/qa/contact-sheet.png`
- Black-background audit: `runs/v1.0.2/qa/contact-sheet-black-background.png`
- Markings and hair audit: `runs/v1.0.2/qa/markings-hair-focus-audit.png`
- Height audit: `runs/v1.0.2/qa/row-height-audit.json`
- Validation report: `runs/v1.0.2/final/validation.json`
- Packaged validation report: `runs/v1.0.2/final/packaged-validation.json`

## v1.0.1 - Rear Hair / Headphone Proportion Patch

Date: 2026-06-25

Status: Accepted, user-validated, and packaged.

Change level: `PATCH`.

Lineage:

- Started from the accepted v1.0.0 Neon Veyra release.
- Reworked the ear-behind / rear-hair mass behind the headphones using the B2 base.
- Restored the v1.0.0 black/red headphones on top of the accepted B2 head.
- Cleaned the small hair/headphone seam residue near the left earcup.
- Generated and repaired all 9 Codex pet animation rows.
- Preserved the v1.0.0 idle exposed-shoulder design by using v1.0.0 idle outfit/body/jacket structure with the v1.0.1 head, headphones, and hair.
- Repaired row-specific issues found during review: review extra hands, idle split/cut artifacts, running-left jacket color drift, failed row head scale, failed/waiting edge noise, and running row frame 00 elbow-flame / third-hand read.

Atlas:

- Size: `1536x1872`
- Cell size: `192x208`
- Rows: `idle`, `running-right`, `running-left`, `waving`, `jumping`, `failed`, `waiting`, `running`, `review`
- Format: `WEBP`, `RGBA`
- Transparent RGB residue: `0`

Key artifacts:

- Accepted base: `runs/v1.0.1/accepted-base.png`
- Base variants: `references/base-variants/neon-veyra/`
- Final spritesheet: `runs/v1.0.1/final/spritesheet.webp`
- Packaged spritesheet: `packaged/neon-veyra/spritesheet.webp`
- Contact sheet: `runs/v1.0.1/qa/contact-sheet.png`
- Validation report: `runs/v1.0.1/final/validation.json`
- Packaged validation report: `runs/v1.0.1/final/packaged-validation.json`
- Production issue report: `reports/v1-0-1-production-issues/report.md`

## v1.0.0 - Accepted First Release

Date: 2026-06-24

Status: Accepted as the first Neon Veyra source release.

Lineage:

- Started under the temporary codename `neon-yuna-lucy`.
- Final base selected from the v10 greenline-refined design.
- User-approved ponytail shape and size.
- Rear head silhouette behind headphones reduced toward the green guide line.
- Running-left row regenerated after visual QA found incomplete limbs / shoe and detached fragments.
- Idle row regenerated to expose shoulder like Neon Yuna.
- Yellow / chroma fringe around the character cleaned and verified on black background.

Atlas:

- Size: `1536x1872`
- Cell size: `192x208`
- Rows: `idle`, `running-right`, `running-left`, `waving`, `jumping`, `failed`, `waiting`, `running`, `review`
- Format: `WEBP`, `RGBA`

Key artifacts:

- Accepted base: `runs/v1.0.0/accepted-base.png`
- Final spritesheet: `packaged/neon-veyra/spritesheet.webp`
- Contact sheet: `runs/v1.0.0/previews/contact-sheet.png`
- Validation report: `runs/v1.0.0/qa/validation.json`

## Version Rules

Use:

- `PATCH` for technical cleanup and QA repairs with no intended design change.
- `MINOR` for visible variants that preserve Neon Veyra identity.
- `MAJOR` for identity-level redesigns.

Suggested examples:

- `v1.0.2`: further fringe cleanup or atlas validation repair.
- `v1.1.0`: no-mask variant with the same hair, palette, and outfit.
- `v1.2.0`: hairstyle variant that still reads as Neon Veyra.
- `v2.0.0`: major redesign with a new silhouette or primary color identity.
