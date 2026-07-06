---
name: gesture-interaction-pass
description: Review touch, gestures, and interaction feedback for discoverability, forgiveness, and native behavior.
when_to_use: Focused pass for touch/gesture/feedback — swipe actions, drag, long press, scroll, accidental activation.
triggers:
  - "review the gestures / interactions"
  - "swipe actions"
  - "taps have no feedback"
  - "gesture conflicts with swipe-back"
chains_to: [motion-haptics-pass, accessibility-audit, design-tokens-baseline]
---

# gesture-interaction-pass

Use this skill to review taps, gestures, feedback, haptics, swipe actions, drag, long press, scroll, and accidental activation risks.

For animation timing and haptic semantics specifically, hand off to `motion-haptics-pass`.

## Goal

Make interactions discoverable, forgiving, and native to iOS.

## Procedure

1. List all interactive elements.
2. Identify required gestures and whether they are discoverable.
3. Review touch target size and spacing.
4. Review pressed, loading, disabled, success, and error feedback.
5. Review destructive actions and undo.
6. Check gesture conflicts with system navigation, scroll, and swipe-back.
7. Check one-handed use and reach.
8. For Liquid Glass, ensure `.interactive()` is only on real controls.

## Output format

```markdown
## Gesture and Interaction Pass

### Interaction inventory
| Element | Action | Feedback | Risk |
|---|---|---|---|

### Gesture risks
- ...

### State fixes
- ...

### Haptic guidance
- ...

### Acceptance checks
- ...
```

## Rules

- Every tap needs visible feedback.
- Destructive actions need confirmation or undo.
- Swipe actions need accessible alternatives.
- Long press cannot be the only way to access a primary task.
- Drag gestures need clear affordance.
- Do not create custom gestures that conflict with system back navigation.
