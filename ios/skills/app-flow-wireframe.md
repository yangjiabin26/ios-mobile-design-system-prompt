---
name: app-flow-wireframe
description: Map a product task into a small set of coherent iOS screens, states, and transitions before visual design.
when_to_use: When the user needs a flow map, low-fidelity screen plan, or information architecture.
triggers:
  - "map the flow"
  - "what screens do I need"
  - "information architecture"
  - "wireframe the app"
chains_to: [screen-architecture, navigation-review]
---

# app-flow-wireframe

Use this skill when the user needs a flow map, low-fidelity screen plan, or information architecture for an iOS app.

## Goal

Turn a product task into a small number of coherent iOS screens and transitions before visual design begins.

## Procedure

1. Name the user goal.
2. Define entry points.
3. Map the happy path.
4. Map required alternate states: empty, loading, error, offline, permission denied, unauthenticated.
5. Choose navigation patterns: tab, stack, sheet, full-screen flow, search, or split view.
6. Describe each screen at low fidelity.
7. Identify the first screen to design in high fidelity.

## Output format

```markdown
## Flow Wireframe

### User goal
...

### Entry points
- ...

### Flow map
1. Screen A -> action -> Screen B
2. ...

### Screen inventory
| Screen | Purpose | Primary action | Navigation pattern | Key states |
|---|---|---|---|---|

### Low-fi screen notes
#### Screen name
- Top area:
- Main content:
- Bottom/action area:
- Empty/loading/error:

### Recommended first high-fidelity slice
...
```

## iOS rules

- Prefer NavigationStack for drill-in hierarchy.
- Use tabs only for persistent peer-level destinations.
- Use sheets for contained tasks that can be dismissed.
- Do not bury primary actions in menus.
- Design keyboard-visible form behavior early.
- Keep first launch simple; do not invent fake dashboards.
