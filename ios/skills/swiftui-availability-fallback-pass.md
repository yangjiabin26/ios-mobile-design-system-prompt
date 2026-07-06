---
name: swiftui-availability-fallback-pass
description: Review iOS 26-only API gates and pre-iOS 26 fallback behavior so a migration doesn't break older targets.
when_to_use: Whenever iOS 26-only APIs, Liquid Glass, or modern SwiftUI APIs may affect older deployment targets.
triggers:
  - "does this break older iOS"
  - "availability gate / #available"
  - "fallback for iOS 25 and below"
  - "minimum deployment target"
chains_to: [simulator-validation-pass]
---

# swiftui-availability-fallback-pass

Use this skill whenever iOS 26-only APIs, Liquid Glass, or modern SwiftUI APIs may affect older deployment targets.

## Goal

Prevent a visual migration from breaking older supported iOS versions.

## Procedure

1. Identify the minimum deployment target.
2. List every iOS 26-only API or behavior.
3. Verify each usage has an availability gate when needed.
4. Define pre-iOS 26 fallback visuals.
5. Check that fallback preserves hierarchy, readability, and action affordance.
6. Identify tests for both new and old OS paths.
7. Document risks.

## Output format

```markdown
## Availability and Fallback Review

### Deployment assumptions
- Minimum iOS:
- iOS 26-only APIs used:
- Fallback required: yes/no

### Availability table
| Feature | iOS 26 behavior | Pre-iOS 26 fallback | Gate needed | Risk |
|---|---|---|---|---|

### Fallback quality checks
- ...

### Required validation
- Build on iOS 26 SDK
- Run iOS 26 simulator path
- Run pre-iOS 26 simulator path if supported
- Check dark mode and Dynamic Type on both paths
```

## Rules

- Never assume latest-only unless the user says so.
- Do not use new visual APIs without fallback when the app supports older systems.
- Fallback is not a degraded afterthought; it must still read well.
- Availability gates belong near the affected view or component abstraction.
