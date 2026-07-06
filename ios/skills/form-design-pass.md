---
name: form-design-pass
description: Design and review iOS forms and text entry — keyboard avoidance, input types, inline validation, autofill, and error recovery.
when_to_use: Any screen with text entry, pickers, toggles, sign-in/sign-up, checkout, settings edits, or multi-field input.
triggers:
  - "design a form"
  - "sign in / sign up screen"
  - "checkout form"
  - "input validation"
  - "keyboard is covering the field"
  - "text field / picker / toggle"
chains_to: [accessibility-audit, dynamic-type-pass, gesture-interaction-pass, polish-pass]
---

# form-design-pass

Forms are the highest-frequency, highest-failure surface on mobile. Design them for fast, forgiving completion — not for looking tidy when empty.

## Goal

Make data entry fast to complete, hard to get wrong, and easy to recover from — with correct keyboards, validation, and autofill.

## Procedure

1. List every field; mark required vs optional (label the smaller set).
2. Order fields by the user's mental model, not by database schema.
3. Assign the correct keyboard and semantics per field (see table).
4. Define keyboard avoidance: focused field must stay visible; primary action reachable.
5. Define validation timing: on-blur or on-submit, never noisy per-keystroke for format.
6. Define error presentation: inline, next to the field, specific and recoverable.
7. Define success/submit states: loading on the button, disabled-with-reason, confirmation.
8. Run Dynamic Type and VoiceOver checks (labels tied to fields, error announced).

## Input type mapping (SwiftUI)

| Field | keyboardType | textContentType | Notes |
|---|---|---|---|
| Email | `.emailAddress` | `.emailAddress` | `.autocapitalization(.never)`, no autocorrect |
| Password | default | `.password` / `.newPassword` | secure entry; support Passwords autofill & Passkeys |
| Name | default | `.name` / `.givenName` | words capitalization |
| Phone | `.phonePad` | `.telephoneNumber` | |
| Numeric code (OTP) | `.numberPad` | `.oneTimeCode` | enables SMS autofill |
| Amount / quantity | `.decimalPad` | — | |
| Address | default | `.fullStreetAddress` / postal | enable autofill |
| Search | — | — | use `.searchable`, not a bare field |

## Rules

- **Correct keyboard per field** — never make users switch keyboard planes for an email or number.
- **Autofill is a feature, not optional** — set `textContentType` so Passwords, contacts, addresses, and OTP fill work.
- **Keyboard avoidance** — the focused field and the primary action must stay visible; scroll content, do not cover it. Provide a keyboard toolbar (Done / next-field) when useful.
- **Validate at the right time** — validate format on blur or submit; reserve per-keystroke feedback for strength meters or availability checks. Never block typing.
- **Errors are specific and local** — "Enter a valid email like name@example.com" beside the field, not a top banner saying "Error".
- **Never rely on placeholder as the label** — placeholders disappear on focus and fail VoiceOver and Dynamic Type. Use a persistent label.
- **Submit button** — disabled only with a visible reason; show loading state during async; do not double-submit.
- **Preserve input on error** — never clear a form because one field failed.
- **Destructive/irreversible submits** — confirm, and prefer undo where possible.

## Output format

```markdown
## Form Design Pass: [Form name]

### Fields
| Field | Required | Keyboard | Content type | Validation | Error copy |
|---|---|---|---|---|---|

### Layout & keyboard behavior
- Field order rationale:
- Keyboard avoidance:
- Primary action reachability:

### Validation strategy
- Timing:
- Error presentation:
- Success/submit states:

### Accessibility
- Label association:
- Error announcement (VoiceOver):
- Dynamic Type behavior:

### Risks
- ...
```

## Acceptance checks

- [ ] Every field has a persistent label and correct keyboard/content type.
- [ ] Autofill works for credentials, address, and OTP where relevant.
- [ ] Focused field and primary action stay visible with keyboard open.
- [ ] Errors are inline, specific, recoverable; input is preserved on failure.
- [ ] Targets ≥ 44pt; contrast and Dynamic Type per `design-tokens-baseline`.
