---
name: ipad-adaptive-pass
description: Adapt an iOS design across size classes and iPad — split view, multitasking, pointer, and keyboard — instead of stretching iPhone screens.
when_to_use: When the app is iPad-aware or universal, or when a layout must respond to regular/compact width, multitasking, or external pointer/keyboard.
triggers:
  - "make it work on iPad"
  - "universal app layout"
  - "split view / sidebar"
  - "size classes"
  - "Stage Manager / multitasking"
  - "pointer or keyboard support"
chains_to: [navigation-review, screen-architecture, accessibility-audit, polish-pass]
---

# ipad-adaptive-pass

iPad is not a big iPhone. Reconsider structure by size class rather than scaling one layout up.

## Goal

Produce layouts that adapt to width, multitasking, pointer, and hardware keyboard while keeping one coherent design system.

## Procedure

1. Identify target devices and whether the app must run in Split View / Slide Over / Stage Manager.
2. Map behavior by **horizontal size class**, not device: `compact` (iPhone, iPad multitasking narrow) vs `regular` (iPad full width).
3. Choose the navigation shell: `NavigationStack` (compact) ↔ `NavigationSplitView` (regular) via `.navigationSplitViewStyle`.
4. Decide content reflow: single column (compact) → columns/grid/sidebar (regular). Do not just widen the phone column.
5. Cap readable content width; do not let body text run edge-to-edge on large canvases.
6. Add pointer interactions (hover, `.hoverEffect`) and keyboard support (shortcuts, focus, `.focusable`, Tab order) where relevant.
7. Verify every multitasking width down to the narrowest supported.
8. Run Dynamic Type and VoiceOver in both size classes.

## Rules

- **Design by size class, not device model.** An iPad in narrow Split View is `compact` — reuse the iPhone layout there.
- **Sidebar/split only when it earns it** — peer navigation with meaningful detail, not to fill space.
- **Readable width cap** — constrain text columns (`.frame(maxWidth:)` / readable content guides); use the freed space for whitespace or secondary panes, not longer lines.
- **Reflow, don't stretch** — move to multi-column, grid, or master-detail; never present a lone centered phone column on iPad.
- **Pointer & keyboard are first-class on iPad** — hover states, key commands, and focus order for productivity flows.
- **Multitasking is required, not optional** — layout must survive continuous width changes and the narrowest split.
- Keep the **same tokens** (`design-tokens-baseline`) across size classes; only structure changes.

## Output format

```markdown
## iPad / Adaptive Pass: [Screen or flow]

### Size-class behavior
| Aspect | Compact | Regular |
|---|---|---|
| Navigation shell | | |
| Content layout | | |
| Primary action placement | | |

### Multitasking
- Narrowest supported width:
- Reflow behavior:

### Pointer & keyboard
- Hover:
- Key commands / shortcuts:
- Focus order:

### Readable width
- Content max width:

### Risks
- ...
```

## Acceptance checks

- [ ] Behavior defined by size class; compact reuses the iPhone layout.
- [ ] Regular width uses split/columns/grid, not a stretched single column.
- [ ] Text has a readable max width; no edge-to-edge long lines.
- [ ] Layout holds at the narrowest multitasking width.
- [ ] Pointer + keyboard support present where the flow warrants it.
- [ ] Same design tokens across size classes.
