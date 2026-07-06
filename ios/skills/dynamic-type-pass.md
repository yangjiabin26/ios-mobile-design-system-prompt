---
name: dynamic-type-pass
description: Stress-test text scaling and layout resilience up to the largest accessibility text sizes.
when_to_use: Focused pass for text scaling only — text-heavy screens, forms, rows, titles, cards, buttons.
triggers:
  - "does this survive large text"
  - "Dynamic Type check"
  - "text is clipping / truncating"
  - "accessibility text sizes"
chains_to: [accessibility-audit, design-tokens-baseline]
---

# dynamic-type-pass

Use this skill when reviewing text-heavy screens, forms, list rows, navigation titles, cards, buttons, or any layout that might break when text scales.

## Goal

Ensure the design remains usable at larger Dynamic Type and accessibility text sizes.

## Procedure

1. List all text elements by role.
2. Identify fixed-height containers, cramped rows, truncation points, and icon/text collisions.
3. Check primary actions at large text sizes.
4. Check forms with keyboard visible.
5. Check long names, long localized strings, and multi-line labels.
6. Recommend layout changes that scale.

## Output format

```markdown
## Dynamic Type Pass

### Text roles
| Text | Role | Scaling behavior | Risk |
|---|---|---|---|

### Layout risks
- ...

### Fixes
| Issue | Recommended fix |
|---|---|

### Acceptance checks
- ...
```

## Design rules

- Use system text styles when possible.
- Let text wrap before shrinking it.
- Avoid fixed heights for text-rich rows.
- Keep icon-only controls labeled for assistive technologies.
- Do not put primary decisions in caption-sized text.
- Use progressive disclosure instead of dense text blocks.
