---
name: make-clickable-prototype
description: Define a tap-through prototype and state flow that proves the core task, not every branch.
when_to_use: When the user asks for a prototype, interaction flow, tap-through behavior, or clickable demo plan.
triggers:
  - "make a prototype"
  - "clickable demo"
  - "tap-through flow"
  - "interactive mockup"
chains_to: [screen-architecture, gesture-interaction-pass]
---

# make-clickable-prototype

Use this skill when the user asks for a prototype, interaction flow, tap-through behavior, or clickable demo plan.

## Goal

Define a prototype that demonstrates the core task, not every possible branch.

## Procedure

1. Pick the task the prototype must prove.
2. List screens and overlays.
3. Define tap targets and transitions.
4. Include state changes: loading, validation, success, error, cancellation.
5. Define prototype fidelity: lo-fi, hi-fi, SwiftUI demo, Figma prototype, or HTML tap-through.
6. Note what is intentionally out of scope.

## Output format

```markdown
## Clickable Prototype Plan

### Prototype goal
...

### Screens and overlays
| ID | Name | Purpose |
|---|---|---|

### Interaction map
| From | User action | To | Transition / feedback |
|---|---|---|---|

### Required states
- ...

### Prototype constraints
- ...

### What this prototype should prove
- ...
```

## Checks

- Can someone complete the core task without explanation?
- Are all taps obvious?
- Does the prototype show feedback after action?
- Are modal dismissals and back behavior clear?
- Does it include at least one failure or recovery path when relevant?
