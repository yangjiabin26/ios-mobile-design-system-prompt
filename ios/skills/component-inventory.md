---
name: component-inventory
description: Catalog reusable components with purpose, variants, states, constraints, and SwiftUI mapping.
when_to_use: When a project needs reusable UI structure, design-system cleanup, or implementation handoff.
triggers:
  - "component inventory"
  - "what components do we have"
  - "reusable UI / design-system cleanup"
  - "handoff to engineering"
chains_to: [design-tokens-baseline, screen-architecture]
---

# component-inventory

Use this skill when a project needs reusable UI structure, design-system cleanup, or implementation handoff.

## Goal

Create a practical component inventory with variants, states, constraints, and SwiftUI mapping.

## Procedure

1. Identify components by user purpose, not visual appearance.
2. Group components by role: navigation, input, action, content, feedback, overlays, system surfaces.
3. Define anatomy, states, variants, and usage rules.
4. Mark platform-native components vs custom components.
5. Identify components that should be deleted or merged.
6. For Liquid Glass, define which wrappers or controls get glass treatment.

## Output format

```markdown
## Component Inventory

### Component groups
- Navigation:
- Actions:
- Inputs:
- Lists and rows:
- Cards and surfaces:
- Feedback:
- Overlays:

### Component table
| Component | Purpose | Variants | States | Native mapping | Notes |
|---|---|---|---|---|---|

### Merge/delete candidates
- ...

### Token dependencies
- Typography:
- Color:
- Spacing:
- Shape:
- Motion:

### Liquid Glass rules, if relevant
- ...
```

## Checks

- Does each component have a reason to exist?
- Are states complete?
- Are variants limited and named by purpose?
- Can the design be implemented without one-off exceptions?
