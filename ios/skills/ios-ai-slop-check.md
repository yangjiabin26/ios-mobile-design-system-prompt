---
name: ios-ai-slop-check
description: Remove generic AI-looking iOS UI tropes so the design feels intentional, native, and product-specific.
when_to_use: Before delivery, or when a design feels generic, over-decorated, or "generated".
triggers:
  - "does this look AI-generated"
  - "remove the generic look"
  - "too many gradients / glass / fake metrics"
  - "make it feel intentional"
chains_to: [ux-writing-pass, hierarchy-rhythm-review, polish-pass]
---

# ios-ai-slop-check

Use this skill to remove generic AI-looking iOS UI patterns before delivery.

## Goal

Make the design feel intentional, native, and product-specific rather than generated.

## Common iOS AI slop

- Glass applied to every surface.
- Fake dashboard metrics on apps that do not need metrics.
- Generic gradient hero cards.
- Emoji used as primary iconography.
- Random pill chips.
- Vague copy: "Unlock your potential," "Seamless experience," "AI-powered insights."
- Decorative illustrations that do not help the task.
- Floating action buttons copied from other platforms without iOS rationale.
- Non-native tab bars and toolbars.
- Tiny metadata and overloaded cards.
- Same rounded rectangle repeated everywhere.
- Placeholder avatars, fake names, fake charts, and invented precision.

## Procedure

1. Identify generic patterns.
2. Ask what user task each element supports.
3. Remove elements with no task value.
4. Replace decoration with information, action, or whitespace.
5. Normalize iconography, typography, and surface treatment.
6. Check iOS-native affordances.
7. Produce a before/after fix list.

## Output format

```markdown
## iOS AI Slop Check

### Slop detected
| Pattern | Why it weakens the UI | Fix |
|---|---|---|

### Elements to remove
- ...

### Elements to simplify
- ...

### Elements to make more native
- ...

### Revised direction
...
```

## Rule

If an element exists only to make the screen look designed, remove it or make it serve a real user job.
