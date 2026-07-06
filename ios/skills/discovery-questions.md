---
name: discovery-questions
description: Kickoff protocol for unclear product/design tasks — ask the fewest questions whose answers change the design.
when_to_use: When a design task is ambiguous, greenfield, or missing user/task/platform/implementation context.
triggers:
  - "design an iOS app"
  - "make a mobile app UI"
  - "create an onboarding flow"
  - "improve this app"
  - "I need a UI/UX prompt"
  - "not sure yet"
chains_to: [app-flow-wireframe, ios-native-direction]
---

# discovery-questions

Use this skill when a design task is ambiguous, greenfield, missing product context, or likely to change direction based on user answers.

## Goal

Ask the fewest questions needed to make responsible iOS design decisions.

## Trigger phrases

- "Design an iOS app"
- "Make a mobile app UI"
- "Create an onboarding flow"
- "Improve this app"
- "I need a UI/UX prompt"
- "Not sure yet"
- Any request with missing user, task, platform, or implementation constraints

## Procedure

1. Identify what is already known.
2. Ask only questions whose answers change the design.
3. Group questions by product, platform, content, and implementation.
4. Give default assumptions so the user can proceed without answering everything.
5. Avoid visual-style questions until the user, job, and flow are clear.

## Question set

Ask up to 7 questions from this list:

1. What is the primary job the app helps users complete?
2. Who is the primary user, and where are they using the app?
3. Which flow matters most right now: onboarding, home, search, detail, create, checkout, profile, settings, or another flow?
4. Is this iPhone-only, iPad-aware, or universal?
5. Is the app SwiftUI, UIKit, mixed, or design-only?
6. What is the minimum iOS deployment target?
7. Do you have screenshots, Figma files, code, brand guidelines, or design tokens?
8. Are there accessibility requirements beyond normal iOS support?
9. Should the design target iOS 26 Liquid Glass, or stay conservative for older systems?
10. What should users feel: fast and utilitarian, calm and premium, playful and friendly, clinical and trusted, or another tone?

## Output format

```markdown
## Discovery

### What I know
- ...

### Questions that matter
1. ...
2. ...

### Safe assumptions if you want to proceed now
- ...

### Recommended next skill
`app-flow-wireframe` or `ios-native-direction`
```

## Do not

- Ask 20 questions.
- Ask about colors before understanding the task.
- Block progress when assumptions are safe.
- Treat "make it modern" as a sufficient direction.
