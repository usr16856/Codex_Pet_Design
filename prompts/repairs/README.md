# Repair Prompt Notes

Repair prompts should target the smallest failing surface.

Preferred repair order:

1. Identify the specific row and frame numbers.
2. Create or reference a marked repair target image.
3. State what is broken in concrete visual terms.
4. Preserve all accepted base identity anchors.
5. Check whether an accepted layer or previous accepted row can be reused.
6. Regenerate only the failing row unless the base itself is wrong.

When a previous accepted asset has the correct structure, prefer a deterministic local composite or mask patch over free regeneration. This is especially important for Neon Veyra row0 idle, where the v1.0.0 dropped-jacket outfit structure must be preserved while keeping the v1.0.1 head, headphones, and hair.

Every repair prompt should name the invariant layers that must not move: face, body scale, head scale, headphones, outfit structure, palette, hand count, and allowed attached effects.

Examples:

```text
Regenerate only running-left. Frame 0 has incomplete right hand and right foot inside the cell. Frame 7 has a slightly incomplete shoe. Preserve Neon Veyra v1.0.0 identity, ponytail, mask, headphones, outfit, and mint hand energy. No detached fragments.
```

```text
Clean yellow chroma-key residue around the character edge. Preserve intentional mint spell energy, red accents, alpha transparency, and all character pixels.
```

```text
Repair only idle row0. Preserve the v1.0.1 head, headphones, hair, face, body scale, and palette. Preserve the v1.0.0 dropped-jacket exposed-shoulder outfit structure. The shoulder must read as a sleeve falling down, not a jacket hole. Do not move the face or body proportions.
```
