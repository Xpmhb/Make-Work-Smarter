# Context Recovery

## Why recovery is needed

Long threads accumulate drafts, abandoned directions, repeated tasks, and later corrections. Reconstruct project state from evidence rather than summarizing the conversation chronologically.

## Recovery workflow

1. Find the latest approved Project Charter & State.
2. Identify explicit decisions made after that version.
3. Identify completed outputs and their acceptance evidence.
4. Identify new blockers, scope changes, and dependencies.
5. Find contradictions and unresolved assumptions.
6. Reconcile tasks: completed, active, blocked, deferred, duplicate, or obsolete.
7. Produce a proposed refreshed artifact.
8. Ask the user to approve material corrections.

## Evidence priority

Use:

1. approved project artifact
2. explicit later user decisions
3. actual completed artifacts or tool outputs
4. current facts and requirements
5. assistant recommendations
6. inferred assumptions

Never let assistant-generated text outrank a later user correction.

## Compression rules

Preserve:

- objective
- proof of completion
- scope
- confirmed decisions
- task state
- blockers
- unknowns
- key artifacts
- next action

Remove or summarize:

- repeated explanations
- rejected options
- obsolete drafts
- low-impact brainstorming
- conversation etiquette

Do not compress away unresolved contradictions or failed attempts that affect the current plan.

## Continuation-thread trigger

Recommend a new continuation thread when:

- the canonical artifact is repeatedly lost in unrelated discussion
- the thread contains several major superseded plans
- current work requires a clean context boundary
- the project changes into a materially different project

Before recommending the new thread, create a complete handoff artifact and a copy-ready opening prompt.
