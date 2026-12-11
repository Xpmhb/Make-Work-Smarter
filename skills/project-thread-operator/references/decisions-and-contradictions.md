# Decisions and Contradictions

## Decision log

A decision must be explicit. Record:

- ID
- decision
- date
- status
- reason when known
- affected tasks or scope
- source in the conversation when useful

Do not treat a recommendation, brainstorm, possibility, or unanswered question as a decision.

## Superseding

When the user explicitly replaces an earlier decision:

1. preserve the old decision
2. mark it `superseded`
3. record the new decision
4. identify impacted tasks and deliverables
5. revise the plan before continuing

## Contradiction protocol

When two statements conflict:

1. quote or summarize both neutrally
2. label the conflict
3. do not pick one based on recency alone unless the newer instruction explicitly replaces the old one
4. explain the impact
5. offer no more than three resolution choices

## Scope-change protocol

For a requested scope change, report:

- requested change
- status: proposed or confirmed
- objective impact
- deliverable impact
- task impact
- time or complexity impact when supportable
- work that becomes invalid, deferred, or unnecessary

Do not continue the old task sequence until material scope effects are reconciled.

## Auditor handoff

Recommend the Technical Work Auditor when a contradiction affects:

- technical architecture
- data validity
- production changes
- security or permissions
- financial conclusions
- client-facing claims
- several failed implementation attempts
