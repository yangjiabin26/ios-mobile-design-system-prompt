---
name: ios-native-direction
description: Commit to a native iOS visual direction when no complete brand or design system exists.
when_to_use: When the user needs a visual direction and there is no finished brand/design system to follow.
triggers:
  - "what should this look like"
  - "pick a visual style"
  - "give it a direction"
  - "no brand yet"
chains_to: [app-flow-wireframe, screen-architecture, design-tokens-baseline]
---

# ios-native-direction

Use this skill when the user needs a visual direction for an iOS app and no complete brand or design system exists.

## Goal

Commit to an iOS-native visual direction that supports the product's task, tone, and implementation constraints.

## Inputs

- App category and core task
- User type and context
- Existing brand constraints, if any
- Minimum iOS target
- Whether Liquid Glass is desired or appropriate

## Procedure

1. Define the product personality in one sentence.
2. Choose a native iOS direction rather than a generic style trend.
3. Define typography, color behavior, surface behavior, icon style, motion tone, and control treatment.
4. Explain why the direction fits the task.
5. Identify what not to do.
6. Include implementation notes for SwiftUI or design handoff.

## Direction archetypes

Use these as starting points, not templates:

- **Calm Utility**: quiet surfaces, clear forms, minimal ornament, fast task completion.
- **Data Clarity**: readable lists, strong hierarchy, sparing charts, no dashboard clutter.
- **Personal Companion**: friendly language, soft empty states, reassuring feedback, no childish decoration.
- **Premium Native**: refined spacing, semantic color, controlled Liquid Glass, restrained motion.
- **Clinical Trust**: high contrast, explicit labels, clear error recovery, no ambiguous icons.

## Output format

```markdown
## iOS Native Direction

### Product personality
...

### Recommended direction
...

### Visual system
- Typography:
- Color:
- Surfaces:
- Icons:
- Motion:
- Controls:

### Liquid Glass stance
Use / avoid / defer, because ...

### Anti-patterns to avoid
- ...

### SwiftUI handoff notes
- ...
```

## Checks

- Does this feel native to iOS?
- Can it work in light and dark mode?
- Does it survive Dynamic Type?
- Is it implementable without custom gimmicks?
- Does it avoid AI-looking mobile UI tropes?
