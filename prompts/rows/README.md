# Row Prompt Notes

Use the accepted Neon Veyra base as the identity reference for every row.

Each row prompt should include:

- Character name: Neon Veyra.
- Current version: `v1.0.1`, unless making a variant.
- Base identity anchors from `character/neon-veyra.md`.
- Exact row action.
- Cell count and transparent background requirement.
- Negative constraints against floating effects, text, UI, shadow, glow, detached fragments, and identity drift.
- Row-specific checks from `workflow/row-qa-checklist.md`.

Do not allow row prompts to silently override the accepted base.

## v1.0.1 Notes

- Use the B2 rear-hair/headphone proportions from `runs/v1.0.1/accepted-base.png`.
- Prefer promoted base variants under `references/base-variants/neon-veyra/` when choosing the row identity reference.
- Preserve the black/red headphones restored from v1.0.0.
- For `idle`, describe the exposed shoulder as a dropped jacket/sleeve, not a cut-out or hole.
- For `review`, explicitly reject extra hands and props.
- For `failed`, explicitly preserve head scale against idle/waiting.
- For `waiting`, preserve hair edges and avoid chroma-fringe-prone loose strands.
- For `running`, reject third-hand reads, UI props, and detached elbow effects.
