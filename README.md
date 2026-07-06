# iOS Mobile Design System Prompt

A system prompt and procedural skill library for designing, auditing, modernizing, and migrating iOS mobile app interfaces.

It helps an AI assistant behave like a senior iOS product designer who understands native iOS UX, SwiftUI implementation constraints, accessibility, Dynamic Type, navigation architecture, design-system thinking, and iOS 26 Liquid Glass migration.

This is not a prompt for producing pretty static screens only. It is designed to produce UI and UX decisions that can survive implementation, accessibility review, fallback requirements, and simulator-backed validation.

## What this is

Most generic design prompts create mobile screens that look like narrow web pages: gradient cards, fake dashboards, ambiguous icons, non-native navigation, over-decorated empty states, and text that cannot scale.

This package rejects those habits and replaces them with an iOS-specific operating model:

- iOS-native patterns before novelty
- content and task clarity before decoration
- system fonts, semantic colors, safe areas, and SF Symbols by default
- Dynamic Type, VoiceOver, Reduce Motion, Reduce Transparency, and high contrast as baseline constraints
- interaction states for every control
- reusable SwiftUI-friendly components instead of one-off screens
- Liquid Glass treated as a platform migration, not a visual skin
- iOS 26 availability checks and non-glass fallback behavior when needed
- simulator validation for implemented migrations

## What's included

```text
ios-mobile-design-system-prompt/
├── README.md
├── LICENSE
└── ios/
    ├── system-prompt.md
    └── skills/
        ├── README.md
        ├── design-tokens-baseline.md
        ├── discovery-questions.md
        ├── ios-native-direction.md
        ├── app-flow-wireframe.md
        ├── screen-architecture.md
        ├── make-clickable-prototype.md
        ├── form-design-pass.md
        ├── design-system-extract.md
        ├── component-inventory.md
        ├── navigation-review.md
        ├── ipad-adaptive-pass.md
        ├── accessibility-audit.md
        ├── dynamic-type-pass.md
        ├── gesture-interaction-pass.md
        ├── motion-haptics-pass.md
        ├── ux-writing-pass.md
        ├── liquid-glass-audit.md
        ├── liquid-glass-migration-slice.md
        ├── swiftui-availability-fallback-pass.md
        ├── simulator-validation-pass.md
        ├── ios-ai-slop-check.md
        ├── hierarchy-rhythm-review.md
        └── polish-pass.md
```

Every skill carries YAML frontmatter (`name`, `description`, `when_to_use`, `triggers`, `chains_to`). See `ios/skills/README.md` for the **intent → skill routing table**. `design-tokens-baseline.md` holds the quantified values (spacing, radius, 44pt touch, 4.5:1/3:1 contrast, 17pt body, motion timing) that every acceptance check is measured against.

## How to use

Paste `ios/system-prompt.md` as the system prompt for an LLM that supports custom system instructions. Keep the files in `ios/skills/` available as procedures. When a user request matches a skill, load that skill and follow its steps.

Typical chains:

```text
Greenfield iOS app:
discovery-questions -> ios-native-direction -> app-flow-wireframe -> screen-architecture -> make-clickable-prototype -> polish-pass

Existing app redesign:
design-system-extract -> component-inventory -> navigation-review -> screen-architecture -> accessibility-audit -> polish-pass

iOS 26 Liquid Glass migration:
design-system-extract -> liquid-glass-audit -> liquid-glass-migration-slice -> swiftui-availability-fallback-pass -> simulator-validation-pass -> polish-pass

Single screen improvement:
screen-architecture -> hierarchy-rhythm-review -> dynamic-type-pass -> gesture-interaction-pass -> polish-pass

Form / data-entry flow:
form-design-pass -> accessibility-audit -> dynamic-type-pass -> ux-writing-pass -> polish-pass

Universal (iPhone + iPad):
app-flow-wireframe -> ipad-adaptive-pass -> navigation-review -> screen-architecture -> polish-pass
```

All quantitative decisions (spacing, radius, touch, contrast, type, motion) resolve against `design-tokens-baseline`.

## Design references

This package was shaped by these reference ideas:

- Apple Human Interface Guidelines as the platform baseline for Apple interface design: https://developer.apple.com/design/human-interface-guidelines/
- Apple Accessibility guidance, including scalable text and system accessibility settings: https://developer.apple.com/design/human-interface-guidelines/accessibility
- Apple Typography guidance, including Dynamic Type behavior: https://developer.apple.com/design/human-interface-guidelines/typography
- Apple SF Symbols guidance for consistent platform iconography: https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- Apple Materials guidance for Liquid Glass and standard materials: https://developer.apple.com/design/human-interface-guidelines/materials
- OpenAI Codex Liquid Glass use case for audit-first, slice-based migration, native APIs, availability gates, and simulator validation: https://developers.openai.com/codex/use-cases/ios-liquid-glass
- The structure of `claude-design-system-prompt`, which combines a main system prompt with procedural skills: https://github.com/Trystan-SA/claude-design-system-prompt

## Core rule

```text
Audit first. Design natively. Migrate one slice. Use system APIs. Preserve fallback. Validate states. Extract reusable patterns.
```
