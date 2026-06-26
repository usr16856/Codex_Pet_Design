# Codex Pet Design

Source-controlled design home for Codex pet characters.

## Current Character

**Neon Veyra** is the first tracked character in this repo. She started as the `neon-yuna-lucy` work codename, but is now treated as an independent character with her own design bible, version history, QA artifacts, and package output.

- Character bible: [character/neon-veyra.md](character/neon-veyra.md)
- Version log: [character/versions.md](character/versions.md)
- Base variants: [references/base-variants/neon-veyra](references/base-variants/neon-veyra)
- Production workflow: [workflow/pet-production.md](workflow/pet-production.md)
- Row QA checklist: [workflow/row-qa-checklist.md](workflow/row-qa-checklist.md)
- Local vision toolchain: [workflow/vision-toolchain.md](workflow/vision-toolchain.md)
- Change report workflow: [workflow/change-report.md](workflow/change-report.md)
- New pet prompt template: [prompts/neon-veyra-new-pet-template.md](prompts/neon-veyra-new-pet-template.md)
- Current accepted run: [runs/v1.0.1](runs/v1.0.1)
- Installable package: [packaged/neon-veyra](packaged/neon-veyra)

## Repo Structure

```text
character/              Character identity, current locks, and version policy
workflow/               Reusable Codex pet production and QA process
prompts/                Prompt patterns used for base, rows, and repairs
references/             Historical or visual references
runs/                   Accepted production runs with QA artifacts
packaged/               Codex-compatible pet package outputs
reports/                Change reports generated from completed work
```

## Versioning

Use semantic versioning for character releases:

- `PATCH`: cleanup, validation, crop/fringe fixes, no intended design change.
- `MINOR`: visible variant while preserving identity, such as no mask or outfit changes.
- `MAJOR`: identity-level change, such as primary silhouette, core palette, or role change.

The current accepted design is `v1.0.1`.
