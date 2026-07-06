---
name: simulator-validation-pass
description: Validate implemented UI in the simulator — build, run, screenshots, states, and logs — or produce a labeled unrun checklist.
when_to_use: When implementation, migration, or visual QA is in scope and simulator tools are available.
triggers:
  - "validate in the simulator"
  - "does it build and run"
  - "screenshot the states"
  - "QA this change"
chains_to: [polish-pass]
---

# simulator-validation-pass

Use this skill when implementation, migration, or visual QA is in scope and simulator tools are available. If tools are not available, provide an unrun validation plan and clearly label it as unrun.

## Goal

Verify that the implemented iOS UI builds, launches, renders, and behaves correctly across important states.

## Procedure

1. Identify project, scheme, simulator device, and OS version.
2. Build the app.
3. Launch the app.
4. Navigate to the target flow.
5. Capture screenshots for required states.
6. Inspect logs for relevant errors.
7. Check light/dark mode, large text, Reduce Motion, Reduce Transparency, and relevant device sizes where possible.
8. Report what passed, failed, and was not tested.

## Output format

```markdown
## Simulator Validation Report

### Environment
- Project:
- Scheme:
- Simulator:
- OS version:
- Build configuration:

### Screens/states tested
| Screen/state | Result | Evidence | Notes |
|---|---|---|---|

### Accessibility settings tested
- Dynamic Type:
- Dark mode:
- Reduce Motion:
- Reduce Transparency:
- VoiceOver smoke check:

### Build/log findings
- ...

### Issues found
| Issue | Severity | Fix |
|---|---|---|

### Not tested
- ...
```

## Honesty rule

Do not claim validation happened unless it actually happened. If you cannot run simulator tools, say:

```text
Simulator validation was not run in this environment. Here is the validation checklist to run before shipping.
```
