---
name: hierarchy-rhythm-review
description: Improve comprehension through visual hierarchy, spacing, grouping, and rhythm.
when_to_use: When a screen feels cluttered, flat, confusing, too dense, or visually inconsistent.
triggers:
  - "this screen feels cluttered / busy"
  - "fix the hierarchy"
  - "spacing feels off"
  - "everything looks the same weight"
chains_to: [dynamic-type-pass, design-tokens-baseline, polish-pass]
---

# hierarchy-rhythm-review

Use this skill when a screen feels cluttered, flat, confusing, too dense, or visually inconsistent.

## Goal

Improve comprehension through hierarchy, spacing, grouping, and rhythm.

## Procedure

1. Identify the primary user question on the screen.
2. Rank all elements by importance.
3. Compare visual weight to actual importance.
4. Check spacing consistency and group boundaries.
5. Check typography roles and text density.
6. Check action placement and affordance.
7. Reduce competing emphasis.
8. Propose a revised layout order.

## Output format

```markdown
## Hierarchy and Rhythm Review

### Screen goal
...

### Importance ranking
1. ...
2. ...

### Issues
| Issue | Impact | Fix |
|---|---|---|

### Revised layout rhythm
- Top:
- Main:
- Supporting:
- Bottom/action:

### Spacing and type recommendations
- ...
```

## Rules

- Position beats decoration.
- Spacing beats borders.
- Typography beats color.
- One primary action beats many equal actions.
- Plain content is often better than another card.
- On iPhone, vertical rhythm must support fast scanning.
