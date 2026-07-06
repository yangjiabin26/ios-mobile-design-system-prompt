# Skills

Each skill is a self-contained procedure with YAML frontmatter (`name`, `description`, `when_to_use`, `triggers`, `chains_to`). Load the smallest skill that matches the user's request, then chain skills only when the task requires it.

`design-tokens-baseline` is the shared source of quantified values (spacing, radius, touch, contrast, type, motion). Any skill that needs a concrete threshold references it.

## Foundation

- `design-tokens-baseline`: quantified iOS token baseline and acceptance thresholds.

## Production

- `discovery-questions`: clarify ambiguous product and design tasks.
- `ios-native-direction`: commit to a native iOS visual direction.
- `app-flow-wireframe`: map tasks into flows and low-fidelity screens.
- `screen-architecture`: design a single screen's layout, states, and hierarchy.
- `make-clickable-prototype`: define a tap-through prototype.
- `form-design-pass`: design and review forms, input, and validation.

## System

- `design-system-extract`: extract tokens, typography, components, and patterns.
- `component-inventory`: catalog reusable components, variants, and states.
- `navigation-review`: audit navigation architecture.
- `ipad-adaptive-pass`: adapt across size classes, iPad, pointer, and keyboard.

## Liquid Glass / implementation

- `liquid-glass-audit`: identify what should and should not migrate to Liquid Glass.
- `liquid-glass-migration-slice`: plan one high-traffic migration slice.
- `swiftui-availability-fallback-pass`: review iOS 26 API gates and fallback behavior.
- `simulator-validation-pass`: validate build, run, screenshots, states, and logs.

## Review

- `accessibility-audit`: full accessibility audit (umbrella).
- `dynamic-type-pass`: focused text-scaling stress test.
- `gesture-interaction-pass`: focused touch and gesture review.
- `motion-haptics-pass`: focused motion and haptic review.
- `ux-writing-pass`: interface copy and microcopy.
- `hierarchy-rhythm-review`: visual hierarchy and rhythm.
- `ios-ai-slop-check`: remove generic AI-looking UI tropes.
- `polish-pass`: final umbrella review.

## Intent → skill routing

| The user is asking to… | Start with |
|---|---|
| Start something vague / greenfield | `discovery-questions` |
| Decide how it should look | `ios-native-direction` |
| Plan screens & flows | `app-flow-wireframe` |
| Lay out one screen | `screen-architecture` |
| Build a form / sign-in / checkout | `form-design-pass` |
| Make a clickable demo | `make-clickable-prototype` |
| Audit / redesign an existing app | `design-system-extract` → `component-inventory` |
| Fix navigation / too many tabs | `navigation-review` |
| Support iPad / universal | `ipad-adaptive-pass` |
| Know what values to use | `design-tokens-baseline` |
| Full accessibility sweep | `accessibility-audit` |
| Just text-scaling | `dynamic-type-pass` |
| Just touch/gestures | `gesture-interaction-pass` |
| Just motion/haptics | `motion-haptics-pass` |
| Improve copy | `ux-writing-pass` |
| Screen feels cluttered | `hierarchy-rhythm-review` |
| Kill the "AI look" | `ios-ai-slop-check` |
| Move to iOS 26 Liquid Glass | `liquid-glass-audit` → `liquid-glass-migration-slice` |
| Ship-readiness check | `polish-pass` |

## Umbrella vs focused passes

Use the focused pass when only one dimension is in question; use the umbrella when sweeping a whole screen:

- Accessibility umbrella `accessibility-audit` ⊃ `dynamic-type-pass`, `gesture-interaction-pass`, `motion-haptics-pass`.
- Delivery umbrella `polish-pass` runs all review skills as a final gate.
