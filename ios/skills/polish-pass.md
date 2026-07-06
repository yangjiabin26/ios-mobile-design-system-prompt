---
name: polish-pass
description: Final umbrella gate before delivery — runs product, native, content, hierarchy, states, accessibility, navigation, system, and slop checks.
when_to_use: As the last step before delivering any design, prototype, redesign, or migration plan.
triggers:
  - "final review before delivery"
  - "is this ready to ship"
  - "polish pass"
  - "last check"
chains_to: [design-tokens-baseline]
---

# polish-pass

Use this skill as the final gate before delivering a design, prototype, redesign, or migration plan.

## Goal

Catch the issues that make otherwise good iOS work feel unfinished.

## Procedure

Run these passes in order. Measure every quantitative check against `design-tokens-baseline`.

1. Product clarity: Does the screen or flow solve one clear job?
2. iOS nativeness: Does it use platform patterns and controls appropriately?
3. Content discipline: Is every label useful and concise? (`ux-writing-pass`)
4. Visual hierarchy: Is there one readable path? (`hierarchy-rhythm-review`)
5. Interaction states: Are default, pressed, disabled, loading, error, success, and empty states covered?
6. Forms, if any: Correct keyboards, autofill, validation, keyboard avoidance. (`form-design-pass`)
7. Accessibility: Dynamic Type, VoiceOver, contrast (4.5:1 / 3:1), touch (≥ 44pt). (`accessibility-audit`)
8. Motion & haptics: Purposeful, ≤ 500ms, Reduce Motion fallback. (`motion-haptics-pass`)
9. Navigation: Back, dismissal, tabs, sheets, search, deep links. (`navigation-review`)
10. Adaptivity, if universal: Size-class behavior, iPad reflow, pointer/keyboard. (`ipad-adaptive-pass`)
11. Design system: Components, tokens, variants, reuse.
12. AI slop: Remove generic generated-looking decoration. (`ios-ai-slop-check`)
13. Liquid Glass, if relevant: audit, slice, fallback, validation.

## Output format

```markdown
## Polish Pass

### Final verdict
Ready / Ready with fixes / Not ready

### Must fix
1. ...

### Should fix
1. ...

### Nice to have
1. ...

### Checks completed
| Area | Result | Notes |
|---|---|---|

### Delivery notes
- ...
```

## Ready criteria

A design is ready only when:

- The core task is obvious.
- Primary action is clear.
- Text can scale.
- Important states are designed.
- Navigation is predictable.
- The system can be reused.
- Accessibility risks are addressed.
- Implementation constraints are not ignored.
