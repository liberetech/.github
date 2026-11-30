---
name: 🤖 Task
about: Create a Task issue
title: ''
labels: ''
assignees: ''
type: "🤖 Task"

---

## Context

Describe the **technical problem**, not the work. Cover:
- What is broken, limiting, or missing in the system today (with paths / services / metrics when possible)
- What impact it has — on developers, oncall, performance, cost, risk
- Why it must be addressed now (incident, blocker for upcoming work, deprecation, SLA)

If you cannot answer these, the task is not ready — ask for context or mark `⚠️ NEEDS REFINEMENT`.

## Implementation Details

Proposed technical approach, requirements, or constraints. This is the only section where the *solution* lives.

## Screens

<!-- Only when the ticket changes a screen; remove it otherwise. -->
<!-- What to capture, in the format the repo that owns the screen documents, and the screenshots of the screen as it is today: the "before" the change is reviewed against. -->

```
What to capture
```

![state at width](./state-width.png)

## Acceptance Criteria

Observable, measurable outcomes that prove the problem above is mitigated. Examples:
- [ ] Metric `X` drops below `Y` after deploy
- [ ] Service `Z` no longer logs `<error>` under normal load
- [ ] New developers can run `<command>` without manual setup steps

Avoid pure task lists ("Create migration", "Refactor module") — those describe work, not resolution.
