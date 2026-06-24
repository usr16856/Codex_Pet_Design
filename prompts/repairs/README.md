# Repair Prompt Notes

Repair prompts should target the smallest failing surface.

Preferred repair order:

1. Identify the specific row and frame numbers.
2. Create or reference a marked repair target image.
3. State what is broken in concrete visual terms.
4. Preserve all accepted base identity anchors.
5. Regenerate only the failing row unless the base itself is wrong.

Examples:

```text
Regenerate only running-left. Frame 0 has incomplete right hand and right foot inside the cell. Frame 7 has a slightly incomplete shoe. Preserve Neon Veyra v1.0.0 identity, ponytail, mask, headphones, outfit, and mint hand energy. No detached fragments.
```

```text
Clean yellow chroma-key residue around the character edge. Preserve intentional mint spell energy, red accents, alpha transparency, and all character pixels.
```

