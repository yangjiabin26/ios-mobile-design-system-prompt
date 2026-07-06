---
name: ux-writing-pass
description: Review and rewrite iOS interface copy — labels, buttons, empty/error states, permissions, and notifications — for clarity, specificity, and voice.
when_to_use: When copy is vague, generic, filler-heavy, or when writing CTAs, empty states, error messages, permission prompts, or notification text.
triggers:
  - "improve the copy / microcopy"
  - "what should this button say"
  - "empty state text"
  - "error message wording"
  - "permission prompt copy"
  - "notification text"
chains_to: [ios-ai-slop-check, screen-architecture, polish-pass]
---

# ux-writing-pass

Interface copy is UI. Words carry as much of the hierarchy and trust as layout does.

## Goal

Make every string help the user decide or act, in the product's voice, understandable when truncated or translated.

## Procedure

1. Inventory strings by role: titles, section headers, labels, buttons/CTAs, helper text, empty states, errors, permission prompts, notifications.
2. For each, apply the test: does it help the user decide or act? Can it be shorter without losing meaning? Does it describe the goal, not the implementation?
3. Rewrite CTAs to name the outcome ("Save workout", "Start check-in", "Add medication").
4. Rewrite empty states to guide the first action, not to decorate absence.
5. Rewrite errors to say what happened and how to recover, in plain language.
6. Rewrite permission prompts to explain the user benefit before the system dialog.
7. Strip filler ("seamless", "powerful", "next-generation", "AI-powered", "unlock your potential") unless it means something concrete.
8. Check truncation, Dynamic Type wrapping, and localization length.

## Rules

- **Specific over generic** — "Continue" only when the next step is obvious; otherwise name it.
- **Goal-oriented, not interface-oriented** — describe the user's outcome, not the widget.
- **Errors help recovery** — cause + fix + preserved work, never just "Something went wrong" with no path.
- **Empty states are onboarding** — one clear next action, honest about why it is empty.
- **Permissions earn the yes** — pre-permission education explaining the benefit before the OS prompt.
- **No filler, no fake precision** — drop marketing adjectives; label example data as examples.
- **Sentence case** for most iOS UI; consistent terminology (don't call the same thing "trip" here and "journey" there).
- **Write for translation** — avoid idioms and text baked into fixed-width containers.

## Output format

```markdown
## UX Writing Pass: [Screen or flow]

### Copy review
| Location | Current | Issue | Rewrite |
|---|---|---|---|

### CTAs
| Context | Weak | Specific rewrite |
|---|---|---|

### States
- Empty:
- Error:
- Permission priming:

### Terminology & voice notes
- ...
```

## Acceptance checks

- [ ] Every CTA names its outcome (no ambiguous "Continue").
- [ ] Empty states guide a first action; errors give a recovery path.
- [ ] Permission prompts explain the benefit before the system dialog.
- [ ] No filler adjectives or fake precision; consistent terminology.
- [ ] Copy survives truncation, Dynamic Type wrapping, and localization.
