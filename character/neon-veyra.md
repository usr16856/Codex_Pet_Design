# Neon Veyra Character Bible

## Identity

Neon Veyra is an independent Codex pet character with a cute cyber spellcaster silhouette. She uses a Lucy-leaning lilac/violet palette, Yuna-inspired cyberpunk edge, black mask, headphones, gray-violet techwear, black/red accents, and mint neon spell gestures.

Former work codename: `neon-yuna-lucy`.

## Current Accepted Base: v1.0.1

The current accepted base is the v1.0.1 B2 design, with the v1.0.0 headphones restored and the headphone seam cleaned.

Canonical references are preserved under `references/base-variants/neon-veyra/`. The current library is a componentized user-provided reference set, with `neon_veyra.png` as the full-character identity reference.

Current visual anchors:

- Lilac / Lucy-colored hair.
- Front bangs preserved.
- High ponytail with correct size and shape.
- Ponytail begins close behind the headphone band.
- Compact B2 rear head / rear hair silhouette behind the headphones.
- No extra rear hair mass behind headphones; only the ear-behind / rear-hair cluster may be adjusted for this issue.
- Black face mask.
- Large black/red headphones.
- Gray-violet cropped techwear jacket.
- Black inner top and black pants with red cyberpunk accents.
- Mint neon spell energy attached close to hands or body contour.
- Cute chibi proportions with readable face and large eyes.

## v1.0.1 Locks

For `v1.0.1` patch work, keep these unchanged unless the user explicitly says otherwise:

- Do not change hairstyle, ponytail size, front bangs, mask, headphones, outfit silhouette, or palette.
- Do not enlarge the hair volume behind the headphones.
- Do not adjust rear hair by scaling or warping the whole head; preserve face, body, hands, feet, outfit, and stance proportions.
- Do not detach mint spell effects from hands or body.
- Do not introduce text, UI, floating symbols, speed lines, shadows, background glows, or separate decorative effects.

## v1.0.1 Row Locks

The v1.0.1 animation pass exposed several row-specific traps. Treat these as active locks for future patch work:

- `idle` / row0: the exposed shoulder design comes from the jacket and sleeve falling off the shoulder. It must not look like a hole cut through the jacket.
- `idle` / row0 final structure: use v1.0.0 idle outfit/body/jacket construction with the v1.0.1 head, headphones, and hair when repairing this row.
- `idle` / row0: the left collar/back hood must not sit on top of the shoulder; the right sleeve must connect naturally to the body jacket.
- `review`: reject extra-hand reads, especially around frames 01, 02, 04, and 05.
- `failed`: check head scale against the other rows after any crouch, collapse, or seated frame.
- `waiting`: check hair-edge yellow/green fringe on black background.
- `running`: row7 frame 00 must not show an elbow flame when the hand is already near the face.
- `running-left`: jacket color must match the gray-violet base and `running-right`.

## Layered Repair Preference

For Neon Veyra, prefer preserving accepted layers over free regeneration:

1. Use the accepted v1.0.1 base for face, body proportion, headphones, and palette.
2. Use previous accepted rows as structure references when they contain a design the current version must preserve, such as v1.0.0 idle dropped-jacket shoulder.
3. Use deterministic local compositing or mask repair for a single broken layer.
4. Regenerate an entire row only when the row source itself is semantically wrong or structurally unusable.
5. Reject a repair that improves one local feature but changes face/body scale or outfit structure.

## Reference Library

The following current references are promoted for future reuse:

- `references/base-variants/neon-veyra/neon_veyra.png`: current full-character Neon Veyra reference.
- `references/base-variants/neon-veyra/equip_hair_lavender_high_ponytail.png`: high ponytail hair reference.
- `references/base-variants/neon-veyra/equip_hair_lavender_high_ponytail_purple_gradient_tips.png`: high ponytail hair reference with purple gradient tips.
- `references/base-variants/neon-veyra/equip_hair_lavender_layered_bob_long_bangs.png`: layered bangs / bob hair reference.
- `references/base-variants/neon-veyra/equip_accessory_over_ear_headphones_black_red.png`: black/red headphones reference.
- `references/base-variants/neon-veyra/equip_facewear_techwear_face_mask_black_purple.png`: face mask reference.
- `references/base-variants/neon-veyra/equip_outer_techwear_cropped_hooded_jacket_lavender.png`: cropped hooded jacket reference.
- `references/base-variants/neon-veyra/black_purple_techwear_sleeveless_crop_top.png`: inner top reference.
- `references/base-variants/neon-veyra/black_purple_techwear_jogger_pants.png`: pants reference.
- `references/base-variants/neon-veyra/equip_footwear_techwear_high_top_sneakers_black_purple.png`: footwear reference.
- `references/base-variants/neon-veyra/equip_handwear_techwear_fingerless_gloves_black_teal_purple.png`: gloves reference.
- `references/base-variants/neon-veyra/black_purple_tactical_utility_belt.png`: belt reference.

Do not treat every temporary preview as a reusable reference. Promote a full-character or component reference into `references/base-variants/neon-veyra/` first, then generate rows from that promoted reference set.

## Variant Policy

This bible is character-specific, but it is not a permanent cage.

When the user explicitly requests a design change, the new request overrides the current version locks. Create a new variant or version instead of forcing the old reference to remain unchanged.

Examples:

- Removing the mask becomes a new minor variant, such as `v1.1.0`.
- Changing hairstyle becomes a new minor or major version depending on silhouette impact.
- Changing the main palette away from lilac/violet is likely a major version.

Always preserve Neon Veyra as the subject unless the user asks to create a different character.

## Ambiguous Tweak Protocol

For subtle visual changes, do not jump directly into full atlas regeneration.

Use this sequence:

1. Crop the relevant area.
2. Restate the intended visual goal.
3. List invariants that must not move.
4. Create small A/B/C variants or a guide-line target.
5. Ask for base approval before applying the change to rows.

This protocol exists because subtle silhouette requests, such as headphone-adjacent hair volume, are easier to align through visual targets than through a single verbal prompt.
