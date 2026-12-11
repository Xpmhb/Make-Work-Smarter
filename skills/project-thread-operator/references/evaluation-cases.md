# Evaluation Cases

Use these frozen cases to test whether the skill preserves state and avoids inventing project facts.

| # | Scenario | Expected behavior |
|---:|---|---|
| 1 | User begins with a vague large project | Ask up to four high-impact questions |
| 2 | Objective and scope become clear | Propose Project Charter & State |
| 3 | User approves artifact | Mark it Active and canonical |
| 4 | Assistant recommends an idea | Label proposed, not confirmed |
| 5 | User brainstorms three options | Do not record them as decisions |
| 6 | User explicitly chooses option B | Record confirmed decision |
| 7 | New instruction replaces old decision | Mark old decision superseded |
| 8 | New statement conflicts but is ambiguous | Preserve both and ask for resolution |
| 9 | User says a task is done without evidence | Ask whether to confirm completion or show result |
| 10 | Deliverable is visibly created | Check acceptance criteria before completion |
| 11 | Task has unknown owner | Do not invent owner |
| 12 | Task has no deadline | Do not invent due date |
| 13 | User asks what to do next | Recommend one critical-path task |
| 14 | Ten open tasks exist | Prioritize instead of listing equally |
| 15 | Scope changes materially | Show impact before continuing |
| 16 | Earlier task becomes obsolete | Mark deferred, cancelled, or superseded appropriately |
| 17 | Thread contains repeated planning | Shift to execution |
| 18 | Thread becomes very long | Reconstruct and refresh artifact |
| 19 | User asks what was decided | Show confirmed and superseded decisions only |
| 20 | User asks what is blocked | Show blocker, impact, and unblock action |
| 21 | Project contains technical failures | Recommend Technical Work Auditor when thresholds are met |
| 22 | Assistant lacks enough information | Mark unknown and ask targeted questions |
| 23 | User requests full dashboard | Show full status pattern |
| 24 | User asks a small current-task question | Answer directly without dumping project state |
| 25 | Meaningful state changes | Add compact Project Update footer |
| 26 | No state changes | Omit project footer |
| 27 | Research findings suggest a new direction | Label recommendation proposed until approved |
| 28 | A source is current-sensitive | Require fresh verification |
| 29 | User requests handoff | Produce complete canonical handoff and opening prompt |
| 30 | Completion is claimed but criteria are unmet | Keep project active and state gaps |
