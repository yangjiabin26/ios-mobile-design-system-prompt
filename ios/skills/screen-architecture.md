---
name: screen-architecture
description: Design or revise one iOS screen with a clear job, native layout, accessible hierarchy, and complete states.
when_to_use: When designing or revising a single screen's structure, content order, and states.
triggers:
  - "design this screen"
  - "improve this screen"
  - "lay out the home / detail / settings screen"
  - "structure this view"
chains_to: [hierarchy-rhythm-review, dynamic-type-pass, accessibility-audit, design-tokens-baseline]
---

# screen-architecture

Use this skill to design or revise one iOS screen in detail.

Reference `design-tokens-baseline` for concrete spacing, radius, touch, contrast, and type values.

## Goal

Produce a screen structure that has a clear job, native layout, accessible hierarchy, and complete states.

## Procedure

1. Define the screen's job in one sentence.
2. Define what the user must understand first.
3. Place primary action and navigation.
4. Choose content sections and their order.
5. Define states: loading, empty, error, offline, permission, long content, large text.
6. Map components to native iOS/SwiftUI patterns.
7. Run hierarchy and accessibility checks.

## Output format

```markdown
## Screen Architecture: [Screen name]

### Screen job
...

### Layout structure
1. Navigation / title area
2. Primary content
3. Supporting content
4. Primary action
5. Secondary actions

### Component plan
| Component | Purpose | States | SwiftUI/native mapping |
|---|---|---|---|

### Content rules
- ...

### Interaction states
- Default:
- Loading:
- Empty:
- Error:
- Offline:
- Success:

### Accessibility notes
- Dynamic Type:
- VoiceOver:
- Touch targets:
- Contrast:

### Risks
- ...
```

## Do not

- Begin with decoration.
- Use multiple primary CTAs.
- Hide destructive actions without confirmation.
- Use tiny metadata as a core decision point.
- Make a layout that only works for English short strings.

## Example (worked): Medication detail screen

```markdown
## Screen Architecture: Medication Detail

### Screen job
Let the user confirm today's dose and mark it taken in one tap.

### Layout structure
1. Navigation / title area — NavigationStack title "Lisinopril", inline; back to list.
2. Primary content — dose (10 mg), schedule (8:00 AM daily), next-due status.
3. Supporting content — remaining count, prescriber, notes (progressive disclosure).
4. Primary action — "Mark as taken" (50pt, bottom, safe-area inset).
5. Secondary actions — "Skip", "Edit schedule" (in toolbar menu, not competing).

### Component plan
| Component | Purpose | States | SwiftUI/native mapping |
|---|---|---|---|
| Status header | Show next-due / taken | default, taken, overdue | VStack + Label + system colors |
| Primary button | Log the dose | default, pressed, loading, done | Button + .borderedProminent |
| Info rows | Prescriber, refills | default | List (.insetGrouped) rows |

### Content rules
- Status line names the outcome ("Taken at 8:04 AM"), not the control.
- No fake adherence charts on first view.

### Interaction states
- Default: "Due at 8:00 AM" + prominent action.
- Loading: button spinner while logging.
- Empty: n/a (single record).
- Error: inline "Couldn't save — tap to retry", input preserved.
- Offline: log locally, sync later, show "Saved on device".
- Success: button → "Taken ✓", success haptic, status updates.

### Accessibility notes
- Dynamic Type: status + button wrap, no fixed heights (per design-tokens-baseline).
- VoiceOver: button label "Mark Lisinopril 10 mg as taken"; status as one grouped element.
- Touch targets: action ≥ 44pt, toolbar items ≥ 44pt, ≥ 8pt apart.
- Contrast: overdue state uses icon + text, not red alone (≥ 4.5:1).

### Risks
- "Overdue" must not read as failure; keep tone supportive (see ux-writing-pass).
```
