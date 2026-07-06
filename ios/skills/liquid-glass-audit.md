---
name: liquid-glass-audit
description: Audit custom surfaces before iOS 26 Liquid Glass migration — decide where glass belongs before writing any code.
when_to_use: When the user mentions iOS 26, Liquid Glass, SwiftUI modernization, custom blur/materials, or wants to modernize navigation chrome.
triggers:
  - "migrate to Liquid Glass"
  - "iOS 26 glass effects"
  - "modernize our blur / materials"
  - "should this be glass"
chains_to: [liquid-glass-migration-slice, swiftui-availability-fallback-pass, design-tokens-baseline]
---

# liquid-glass-audit

Use this skill when the user mentions iOS 26, Liquid Glass, SwiftUI modernization, custom blur, materials, visual migration, tab bars, toolbars, sheets, or glass effects.

> **API note.** iOS 26 / Liquid Glass API names in this package (`glassEffect`, `GlassEffectContainer`, `glassEffectID`, `.buttonStyle(.glass)` / `.glassProminent`) reflect the intended approach. Confirm exact names and signatures against the current Xcode/SDK before implementing.

## Goal

Separate "where should glass appear?" from "write all the code now." Identify a safe migration map before changing visuals or implementation.

## Procedure

1. Identify the target flow and product goal.
2. Start from the iOS 26 baseline when implementation is in scope.
3. List every custom visual surface:
   - backgrounds
   - blur stacks
   - material layers
   - cards
   - chips
   - buttons
   - tab bars
   - toolbars
   - sheets
   - search surfaces
   - floating actions
   - overlays
4. Classify each surface:
   - migrate to native Liquid Glass
   - keep as plain content
   - convert to system control
   - remove as decoration
   - defer until later
5. Flag readability, contrast, motion, transparency, performance, and availability risks.
6. Recommend the first migration slice.
7. Do not implement code until the audit is clear.

## Output format

```markdown
## Liquid Glass Audit

### Flow audited
...

### Baseline assumptions
- iOS target:
- Xcode/SDK:
- SwiftUI/UIKit:
- Fallback required:

### Surface inventory
| Surface | Current issue | Treatment | Reason |
|---|---|---|---|

### Surfaces to keep plain
- ...

### Surfaces to migrate to native Liquid Glass
- ...

### Surfaces to remove or simplify
- ...

### Risks
| Risk | Severity | Mitigation |
|---|---|---|

### Recommended first slice
...
```

## Liquid Glass rules

- Do not glass everything.
- Content stays readable.
- Controls and navigation may elevate above content.
- Prefer native APIs over custom blur.
- Reserve tint for semantic emphasis or primary actions.
- Include fallback requirements before implementation.

## Example (worked): Music player flow audit

```markdown
## Liquid Glass Audit

### Flow audited
Now-Playing screen + mini-player + tab bar.

### Baseline assumptions
- iOS target: 26; minimum deployment 17
- Xcode/SDK: 26 (confirm API names)
- SwiftUI/UIKit: SwiftUI
- Fallback required: yes (iOS 17–25)

### Surface inventory
| Surface | Current issue | Treatment | Reason |
|---|---|---|---|
| Tab bar | Custom blurred UIView stack | Migrate to native Liquid Glass | System chrome; elevates above content |
| Mini-player bar | Hand-built .ultraThinMaterial + shadow | Migrate to native glass control layer | High-traffic control surface |
| Album art card | Glass over artwork | Keep plain | Content layer; glass hurts readability |
| Lyrics panel | Translucent card, low contrast | Keep plain, raise contrast | Reading surface, must stay legible |
| Play/pause FAB | Custom circular blur | Convert to .buttonStyle(.glassProminent) | Primary action, benefits from tint |

### Surfaces to keep plain
- Album artwork, lyrics, track list content.

### Surfaces to migrate to native Liquid Glass
- Tab bar, mini-player, transport controls (wrap in GlassEffectContainer).

### Surfaces to remove or simplify
- Redundant drop shadows once native glass provides elevation.

### Risks
| Risk | Severity | Mitigation |
|---|---|---|
| Lyrics illegible over glass | High | Keep lyrics on plain surface; test Reduce Transparency |
| iOS 17–25 has no glass API | High | Availability-gate + material fallback (see fallback pass) |
| Over-tinting transport controls | Medium | Reserve tint for primary play control only |

### Recommended first slice
Mini-player + transport controls (highest traffic, clear win, contained).
```
