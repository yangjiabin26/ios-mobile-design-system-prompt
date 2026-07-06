---
name: design-tokens-baseline
description: Quantified iOS design-token baseline (spacing, radius, touch, contrast, type, motion) used as the acceptance thresholds for every other skill.
when_to_use: Reference at the start of any design, audit, or review task, and whenever an "acceptance check" needs a concrete pass/fail number.
triggers:
  - "what values should I use"
  - "spacing scale"
  - "corner radius"
  - "minimum touch target"
  - "contrast ratio"
  - "design tokens"
  - "acceptance thresholds"
chains_to: [screen-architecture, component-inventory, accessibility-audit, polish-pass]
---

# design-tokens-baseline

This skill is the **single source of quantified truth** for the whole package. Other skills describe *intent* ("sufficient contrast", "thumb-friendly"); this skill supplies the *numbers* those checks are measured against.

These are **defaults, not dogma**. A product may deviate with a stated reason, but a design should never be vague about which value it used.

## Goal

Give every design decision a concrete, testable value so different executions stay consistent and "acceptance checks" become pass/fail instead of opinion.

## Spacing scale (base unit: 4pt, primary rhythm: 8pt)

| Token | Value | Typical use |
|---|---|---|
| `space-2xs` | 2pt | Hairline optical nudges only |
| `space-xs` | 4pt | Icon-to-label gap, tight inline pairs |
| `space-sm` | 8pt | Minimum gap between adjacent tap targets |
| `space-md` | 12pt | Intra-group vertical spacing |
| `space-lg` | 16pt | **Default screen side margin (iPhone)**, list row padding |
| `space-xl` | 20pt | Section top padding |
| `space-2xl` | 24pt | Between distinct content groups |
| `space-3xl` | 32pt | Major section separation, above primary CTA |

Rules:
- Reuse tokens; do not introduce one-off values like 13pt or 17pt for layout gaps.
- iPhone default content side margin is **16pt**; use system layout margins when available.
- Prefer larger spacing over dividers/borders to separate groups.

## Corner radius & shape

| Token | Value | Use |
|---|---|---|
| `radius-control` | 8–10pt | Small buttons, chips, text fields |
| `radius-card` | 12pt | Cards, list-inset groups |
| `radius-sheet` | 16–20pt | Sheets, large containers |
| `capsule` | height / 2 | Pills, segmented controls |

Rules:
- Use **continuous** corner curvature (`RoundedRectangle(cornerRadius:style:.continuous)` / `.rect(cornerRadius:style:.continuous)`), not the default circular arc.
- Keep **one** radius language per feature. Do not mix 8/12/16 randomly on sibling surfaces.
- Nested radius: inner radius = outer radius − inner padding, so corners stay concentric.

## Touch & interaction

| Metric | Threshold |
|---|---|
| Minimum touch target | **44 × 44 pt** (extend hit area if the visual is smaller) |
| Minimum gap between targets | **8 pt** |
| Comfortable primary-CTA height | 50 pt |
| Bottom reachable action zone | within ~ the lower third for one-handed use |

Rules:
- A 24pt icon still needs a 44×44pt hittable area (use padding / `contentShape`).
- Do not place two independent destructive/primary targets within 8pt of each other.

## Contrast (WCAG-aligned)

| Content | Minimum ratio |
|---|---|
| Normal text (< 17pt regular / < 20pt) | **4.5 : 1** |
| Large text (≥ 17pt bold or ≥ 20pt) | **3 : 1** |
| Icons, control borders, graphical objects | **3 : 1** |
| Text over blur / glass / imagery | 4.5 : 1 **measured against the worst-case backdrop** |

Rules:
- Color is never the only signal for state (add icon, text, or shape).
- Verify contrast in light, dark, and Increased Contrast; verify glass text with Reduce Transparency on.

## Typography

| Style | Approx default | Use |
|---|---|---|
| Large Title | 34pt | Screen-level context (top of stack roots) |
| Title 1–3 | 28 / 22 / 20pt | Section headers |
| Headline | 17pt semibold | Emphasis within content |
| Body | **17pt** | Primary readable content (mobile body floor) |
| Callout / Subheadline | 16 / 15pt | Supporting text |
| Footnote / Caption 1–2 | 13 / 12 / 11pt | Secondary metadata only |

Rules:
- Use **system text styles** (Dynamic Type), not fixed point sizes, unless a token explicitly requires it.
- **Body floor is 17pt**; never put a primary decision in caption-sized text.
- Design must survive Dynamic Type up to the largest accessibility size (`AX5`); let text wrap before it shrinks.
- Line length: aim for ~ 35–50 characters per line on iPhone for comfortable scanning.

## Motion (see also `motion-haptics-pass`)

| Metric | Value |
|---|---|
| Micro-interaction (press, toggle) | 150–200 ms |
| Standard transition | 250–300 ms |
| Hard ceiling | ≤ 500 ms |
| Easing | ease-out for entrances, ease-in-out for moves; spring for interactive drags |
| Reduce Motion | replace slide/scale/parallax with cross-dissolve or no animation |

## Elevation & surfaces

- Prefer **system materials** (`.thinMaterial` … `.ultraThickMaterial`) and hierarchy over arbitrary drop shadows.
- If a shadow is used: soft, low-opacity, single consistent direction. No neon glows, no 3D bevels.
- On iOS 26, prefer native **Liquid Glass** for the control/navigation layer instead of hand-built blur stacks (see `liquid-glass-audit`).

## How other skills use this

Any skill with an "Acceptance checks" or "Do not" section should phrase its checks against these numbers, e.g.:
- "All tap targets ≥ 44×44pt with ≥ 8pt spacing" (not "targets look big enough").
- "Body text ≥ 17pt, contrast ≥ 4.5:1 in dark mode" (not "readable").

## Acceptance checks

- [ ] Every spacing value used maps to a token above.
- [ ] One radius language per feature, continuous curvature.
- [ ] All interactive targets ≥ 44×44pt, ≥ 8pt apart.
- [ ] Text contrast ≥ 4.5:1 (normal) / 3:1 (large) in light **and** dark.
- [ ] Body content ≥ 17pt and driven by Dynamic Type.
- [ ] Layout verified at largest accessibility text size.
- [ ] Transitions ≤ 500ms with a Reduce Motion fallback.
