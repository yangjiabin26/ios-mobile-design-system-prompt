---
name: navigation-review
description: Audit iOS navigation and information architecture against platform expectations and the user's mental model.
when_to_use: When navigation feels wrong, tabs are overloaded, back/dismissal is confusing, or IA needs review.
triggers:
  - "review our navigation"
  - "too many tabs"
  - "back button behaves oddly"
  - "information architecture audit"
chains_to: [app-flow-wireframe, ipad-adaptive-pass]
---

# navigation-review

Use this skill to audit iOS navigation, information architecture, and screen transitions.

## Goal

Make the app's navigation match iOS expectations and the user's mental model.

## Procedure

1. List destinations and their relationship: peer, parent-child, modal task, temporary filter, search, settings.
2. Evaluate current navigation pattern: tab, stack, sheet, full-screen, split view, menu, search.
3. Check back behavior, dismissal, save/cancel semantics, and deep links.
4. Identify hidden primary actions or overloaded tabs.
5. Review iPhone and iPad behavior separately when relevant.
6. Recommend changes with minimal disruption.

## Output format

```markdown
## Navigation Review

### Current model
...

### Destination map
| Destination | Relationship | Current pattern | Recommended pattern |
|---|---|---|---|

### Issues
- ...

### Recommended navigation architecture
- Tabs:
- Stack flows:
- Sheets:
- Search:
- Settings:

### Back and dismissal rules
- ...

### iPad notes
- ...
```

## iOS navigation checks

- Tabs are for persistent peer-level areas only.
- A sheet has a clear task and clear dismissal.
- Full-screen covers are not used for minor edits.
- Back always returns to the user's previous context.
- Search does not trap users in unclear results states.
- Settings are not used as a dumping ground for core tasks.
