---
name: liquid-glass-migration-slice
description: Plan and implement one high-traffic Liquid Glass migration slice with fallback and reusable patterns.
when_to_use: After liquid-glass-audit, when the user wants to implement or specify one migration slice.
triggers:
  - "implement the glass migration"
  - "migrate the tab bar / sheet / detail to glass"
  - "do one slice first"
chains_to: [swiftui-availability-fallback-pass, simulator-validation-pass]
---

# liquid-glass-migration-slice

Use this skill after `liquid-glass-audit` when the user wants to implement, specify, or plan one Liquid Glass migration slice.

> **API note.** Confirm `glassEffect`, `GlassEffectContainer`, `glassEffectID`, and `.buttonStyle(.glass)` / `.glassProminent` names and signatures against the current Xcode/SDK before shipping code.

## Goal

Migrate one high-traffic flow safely and extract reusable decisions.

## Good first slices

- Tab root
- Detail screen
- Sheet
- Search surface
- Onboarding flow
- Floating action cluster
- Toolbar-heavy editor

Avoid full-app sweeps until one slice is validated.

## Procedure

1. Select one slice and explain why it is first.
2. Define what remains unchanged.
3. Define native Liquid Glass treatments.
4. Define fallback behavior for older iOS versions.
5. Define component patterns created by the slice.
6. Define states to validate: default, scroll, loading, empty, error, modal, dark mode, large text, Reduce Transparency.
7. Provide SwiftUI-oriented notes only when implementation is in scope.
8. Hand off to `swiftui-availability-fallback-pass` and `simulator-validation-pass`.

## Output format

```markdown
## Liquid Glass Migration Slice

### Selected slice
...

### Why this slice first
...

### What changes
| Area | Before | After | API / pattern |
|---|---|---|---|

### What stays plain
- ...

### Fallback behavior
- ...

### Reusable patterns created
- ...

### States to validate
- ...

### Risks and mitigations
- ...
```

## SwiftUI notes

Prefer:

- `glassEffect`
- `GlassEffectContainer`
- `glassEffectID`
- `.buttonStyle(.glass)`
- `.buttonStyle(.glassProminent)`
- `#available(iOS 26, *)` where fallback is required

Use `glassEffectID` only when a morphing transition clarifies continuity. Do not add it just because it exists.
