---
name: motion-haptics-pass
description: Review iOS motion and haptics — durations, easing, purpose, Reduce Motion fallback, and semantic feedback mapping.
when_to_use: When adding or reviewing transitions, animations, gestures with movement, or haptic feedback.
triggers:
  - "add animation"
  - "transition between screens"
  - "haptic feedback"
  - "reduce motion"
  - "the animation feels off / too slow"
chains_to: [gesture-interaction-pass, accessibility-audit, polish-pass]
---

# motion-haptics-pass

Motion should explain change, not decorate it. Haptics should confirm meaning, not fire constantly.

## Goal

Make every animation purposeful, correctly timed, and safe under Reduce Motion; make every haptic semantically meaningful and sparse.

## Motion procedure

1. For each animation, state its **job**: orient (where did this come from?), confirm (it worked), or direct attention.
2. Assign duration and easing from `design-tokens-baseline`:
   - micro-interaction 150–200ms · standard transition 250–300ms · ceiling ≤ 500ms.
   - ease-out for entrances, ease-in-out for moves, spring for interactive drag.
3. Prefer animating `opacity` and `transform` (position/scale) for performance.
4. Define the **Reduce Motion** fallback for every non-trivial animation (cross-dissolve or none — no slide/scale/parallax).
5. Remove motion that has no job (looping decorative animations, bouncing empty states).

## Haptics procedure

1. Map each haptic to a meaning, not a moment:
   - `.selection` (`UISelectionFeedbackGenerator`) — value changes in a picker/segmented control.
   - `.success` / `.warning` / `.error` (`UINotificationFeedbackGenerator`) — outcome of an action.
   - `.impact(.light/.medium/.heavy)` (`UIImpactFeedbackGenerator`) — hitting a boundary, snapping, or a physical-feeling event.
2. Fire haptics on **completion or boundary**, not on every scroll tick or tap.
3. Never use haptics as the *only* feedback — pair with a visible state change.
4. Respect the system: do not override Silent/vibration-off expectations for non-essential feedback.

## Rules

- **Every animation has a job or it is deleted.**
- **Duration ≤ 500ms**; anything longer must be an intentional, cancellable, progress-bound sequence.
- **Reduce Motion is mandatory**, not optional — provide the fallback in the same spec.
- **Haptics are seasoning** — sparse, semantic, and always paired with a visual cue.
- Do not animate layout-driving properties (width/height/frame) when a transform will do.
- Motion must never block input or delay task completion.

## Output format

```markdown
## Motion & Haptics Pass: [Screen or flow]

### Motion inventory
| Animation | Job (orient/confirm/attention) | Duration | Easing | Reduce Motion fallback |
|---|---|---|---|---|

### Haptics
| Trigger | Generator/type | Meaning | Paired visual |
|---|---|---|---|

### Removed motion
- ...

### Acceptance checks
- ...
```

## Acceptance checks

- [ ] Every animation has a stated job; decorative loops removed.
- [ ] Durations within tokens (≤ 500ms) with correct easing.
- [ ] Reduce Motion fallback defined for each animation.
- [ ] Haptics are semantic, sparse, and paired with a visual cue.
- [ ] No animation blocks input or task completion.
