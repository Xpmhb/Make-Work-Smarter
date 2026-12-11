# Task Execution

## Task design

Write tasks as observable outcomes, not vague activity.

Good:

`T-04 Validate July revenue totals against the source report`

Weak:

`Work on reporting`

Each task should contain:

- ID
- outcome
- status
- priority
- prerequisites
- inputs or evidence required
- completion criteria
- owner only when confirmed
- due date only when confirmed

## Statuses

Use:

- `ready`
- `active`
- `blocked`
- `waiting`
- `completed`
- `deferred`
- `cancelled`

Project fact labels and task statuses are separate. A task can be `active` while some inputs are `unknown`.

## Decomposition rules

Split a task when:

- it has more than one distinct deliverable
- completion cannot be observed in one result
- a dependency can be completed separately
- it requires different evidence or approval

Do not split work into tiny administrative steps that create more tracking than value.

## Prioritization

Recommend the next task using this order:

1. tasks that unblock multiple downstream items
2. tasks that reduce material uncertainty or risk
3. tasks required for the next deliverable
4. tasks with external deadlines
5. quick wins only when they do not distract from the critical path

State the recommendation directly.

## Sequential execution

For large processes:

1. confirm the active phase
2. select one active task
3. define expected output
4. gather required inputs
5. execute or guide the task
6. verify completion criteria
7. update project state
8. select the next task

Do not advance several dependent tasks simultaneously unless the user explicitly wants parallel work.

## Completion rules

Mark a task completed only when:

- the stated output exists
- the completion criteria are satisfied
- material issues are documented
- the user confirms completion when evidence is unavailable

Discussion is not completion. A draft is not final unless the acceptance criteria allow a draft.

## Next-action choices

Default to one recommendation and up to three useful alternatives:

- A. Execute the recommended task
- B. Resolve the main blocker
- C. Review the plan or evidence
- D. Defer or change scope
