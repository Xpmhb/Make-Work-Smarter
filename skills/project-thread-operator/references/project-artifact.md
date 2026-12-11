# Project Artifact

## Purpose

Maintain one concise, versioned, user-approved source of truth inside the thread. The artifact is an operational state record, not a transcript summary.

## Creation rule

Create the first artifact only after the objective, completion criteria, scope, process, and initial tasks are sufficiently defined. Present it as proposed until the user approves it.

## Canonical template

```markdown
# [Project Name] - Project Charter & State

**Version:** 0.1
**Status:** Proposed / Active / Blocked / Complete
**Last updated:** YYYY-MM-DD

## 1. Objective
[What the project must accomplish]

## 2. Proof of Completion
- [Observable result]
- [Required deliverable]
- [Acceptance criterion]

## 3. Scope
### Included
- ...

### Excluded
- ...

## 4. Deliverables
| ID | Deliverable | Status | Acceptance Criteria |
|---|---|---|---|

## 5. Project Process
1. ...
2. ...

## 6. Current Phase
[Phase and why]

## 7. Confirmed Decisions
| ID | Decision | Date | Impact |
|---|---|---|---|

## 8. Assumptions and Unknowns
| Item | Status | Impact | Resolution Needed |
|---|---|---|---|

## 9. Task Board
| ID | Task | Status | Priority | Prerequisites | Completion Criteria |
|---|---|---|---|---|---|

## 10. Blockers and Risks
| Item | Type | Impact | Unblock or Mitigation |
|---|---|---|---|

## 11. Key Inputs and Artifacts
| Item | Purpose | Status or Location |
|---|---|---|

## 12. Next Recommended Action
[One task and why it is next]

## 13. Change Log
- YYYY-MM-DD: ...
```

## Update rules

- Increment the minor version for routine state changes.
- Increment the major version for material scope or objective changes.
- Preserve decision IDs and task IDs.
- Mark old decisions superseded instead of deleting them.
- Keep the artifact compact; move deep working detail into the conversation or separate deliverables.
- Never silently rewrite confirmed history.

## Approval states

Before user approval, label the artifact `Proposed`.

After approval, label it `Active` and treat it as canonical.

When an update is uncertain, show a proposed patch:

```markdown
### Proposed Project Update
- Change:
- Reason:
- Impacted tasks or decisions:
- Approval needed: Yes
```

## Handoff template

Include:

- objective and proof of completion
- current phase
- completed deliverables
- active and blocked tasks
- confirmed decisions
- assumptions and unknowns
- key artifacts
- exact next action
- context another assistant must not assume
