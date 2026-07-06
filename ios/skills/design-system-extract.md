---
name: design-system-extract
description: Extract the current design system (tokens, type, color, components, patterns) from existing UI before proposing changes.
when_to_use: When the user provides screenshots, Figma, code, or an existing app and wants redesign, audit, migration, or consistency work.
triggers:
  - "redesign this app"
  - "audit our current UI"
  - "extract our design system / tokens"
  - "make it consistent"
chains_to: [component-inventory, navigation-review, design-tokens-baseline]
---

# design-system-extract

Use this skill when the user provides screenshots, Figma files, code, brand material, or an existing app and asks for redesign, audit, migration, or consistency improvements.

## Goal

Extract the current design system before proposing changes.

## Procedure

1. Inventory typography roles.
2. Identify color roles and whether they are semantic or decorative.
3. Identify spacing, radius, icon, and surface patterns.
4. Capture component patterns and variants.
5. Note interaction states that exist or are missing.
6. Detect platform-native vs custom controls.
7. Identify inconsistencies and reusable patterns.
8. For Liquid Glass requests, flag custom blur/material surfaces and system chrome conflicts.

## Output format

```markdown
## Design System Extraction

### Sources reviewed
- ...

### Typography
| Role | Observed style | Notes |
|---|---|---|

### Color roles
| Role | Observed use | Risk / recommendation |
|---|---|---|

### Spacing and shape
- ...

### Components
| Component | Variants | States observed | Issues |
|---|---|---|---|

### Native iOS alignment
- ...

### Liquid Glass migration candidates
- ...

### Highest-leverage fixes
1. ...
```

## Do not

- Redesign before extracting.
- Treat screenshots as pure inspiration; they are constraints.
- Preserve inconsistency just because it exists.
- Replace familiar flows without explaining why.
