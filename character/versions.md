# Neon Veyra Versions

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
