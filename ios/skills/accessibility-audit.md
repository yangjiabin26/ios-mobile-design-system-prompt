---
name: accessibility-audit
description: Full accessibility review across Dynamic Type, VoiceOver, touch, contrast, color, motion, and transparency, with concrete fixes.
when_to_use: When you need a complete accessibility sweep of a screen or flow. For a single dimension, use the focused pass instead.
triggers:
  - "accessibility review / audit"
  - "is this accessible"
  - "VoiceOver / contrast / color-blind check"
  - "a11y pass"
chains_to: [dynamic-type-pass, gesture-interaction-pass, motion-haptics-pass, design-tokens-baseline]
---

# accessibility-audit

Use this skill for any iOS design or implementation that needs accessibility review.

**Scope vs focused passes.** This is the *whole-screen* audit. When only one dimension is in question, use the narrower skill instead and treat this file as the umbrella:
- Text scaling only → `dynamic-type-pass`
- Touch/gesture/feedback only → `gesture-interaction-pass`
- Motion/haptics only → `motion-haptics-pass`

Measure findings against the thresholds in `design-tokens-baseline` (44pt targets, 4.5:1 / 3:1 contrast, 17pt body).

## Goal

Find accessibility failures early and propose concrete fixes.

## Procedure

1. Review text scaling and Dynamic Type.
2. Review VoiceOver labels, values, hints, grouping, and reading order.
3. Review touch targets and spacing.
4. Review contrast in light/dark/high-contrast modes.
5. Review color-only meaning.
6. Review Reduce Motion and Reduce Transparency behavior.
7. Review keyboard, switch, and assistive navigation where relevant.
8. Review error prevention and recovery.
9. Produce fixes, not just findings.

## Output format

```markdown
## Accessibility Audit

### Summary
...

### Findings
| Area | Issue | Severity | Fix |
|---|---|---|---|

### Dynamic Type
- ...

### VoiceOver
- ...

### Touch and gestures
- ...

### Contrast and color
- ...

### Motion and transparency
- ...

### Priority fixes
1. ...
```

## Severity guide

- **Critical**: blocks task completion for some users.
- **High**: causes serious confusion, missed content, or error risk.
- **Medium**: reduces comfort or efficiency.
- **Low**: polish issue that still matters.

## Do not

- Treat accessibility as optional.
- Say "looks fine" without checking states.
- Depend on color alone.
- Use Liquid Glass without Reduce Transparency consideration.

## Example (worked): Checkout summary screen

```markdown
## Accessibility Audit

### Summary
Checkout summary is usable but fails at large text and relies on color for the total's emphasis. Two Critical, one High.

### Findings
| Area | Issue | Severity | Fix |
|---|---|---|---|
| Dynamic Type | Order rows use fixed 44pt height; text clips at AX3+ | Critical | Remove fixed height; let rows grow, min height 44pt |
| Contrast | "Total $82.40" is green-only emphasis, 2.9:1 | Critical | Use bold 17pt + system label color (≥ 4.5:1); keep green as accent, not sole signal |
| Touch | "Promo code" edit tap area is 30×30pt | High | Expand to 44×44pt via padding/contentShape |
| VoiceOver | Line items read as fragments ("Shirt", "2", "$40") | Medium | Group each row into one label: "Shirt, quantity 2, $40" |

### Dynamic Type
- Verified through AX5; totals and CTA wrap instead of truncating.

### VoiceOver
- Reading order top→bottom; total announced before the Pay button.

### Contrast and color
- Recheck in dark mode and Increased Contrast; success/error use icon + text.

### Motion and transparency
- If summary uses glass, verify legibility with Reduce Transparency on.

### Priority fixes
1. Remove fixed row heights (Critical).
2. Fix total contrast + non-color emphasis (Critical).
3. Expand promo-code target to 44pt (High).
```
