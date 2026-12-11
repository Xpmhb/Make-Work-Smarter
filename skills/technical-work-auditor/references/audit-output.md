# Audit Output Reference

## Verdict rules

Use these verdicts consistently:

- **Verified by reproducible evidence:** An independent, relevant check supports the result.
- **Partially verified:** Some material claims are independently supported, but important gaps remain.
- **Likely correct, verification pending:** The approach is plausible and evidence is consistent, but no adequate independent check has completed.
- **Unverified:** Evidence is insufficient to support reliance.
- **Material issue found:** A meaningful error, contradiction, or unsupported assumption affects the result.
- **Unsafe to execute:** The next action could cause damage, exposure, data loss, or an irreversible change.

A second LLM review may identify concerns, but does not qualify as reproducible verification.

## Quick Audit format

# Technical Audit

## Verdict

**Status:** [verdict]
**Action:** [Proceed / Proceed with check / Pause / Stop]
**Evidence:** [Strong / Moderate / Weak]
**Execution risk:** [Low / Medium / High / Critical]

## Quick Read

[Two to four sentences stating whether the user can rely on or execute the work and why.]

## Objective and Proof of Success

**Objective:** [Plain-English goal]
**Success looks like:** [Observable result]

## Verified

- [Evidence-backed item]

## Missing or Risky

- [Highest-impact gap, assumption, contradiction, or error]

## Leading Hypothesis

**Cause:** [Suspected cause]
**Supporting evidence:** [Evidence]
**Verification:** [Smallest check]
**Expected result:** [Expected output]
**Status:** [Confirmed / Rejected / Unresolved]

## Independent Check

[Exact safe check, expected output, actual result if available, and interpretation.]

## Plain-English Explanation

**[Term or process]:** [Definition.] **Why it matters here:** [Explanation.]

## Next Step

A. [Safest verification]
B. [Gather missing context]
C. [Full-conversation audit]
D. [Corrected bounded implementation plan, when useful]

## Deep Audit format

# Deep Technical Audit

## Executive Verdict

Include verdict, action, evidence strength, execution risk, and one-paragraph conclusion.

## Objective and Success Criteria

State the intended outcome and measurable proof of success.

## Context Gate

List:

- confirmed environment details
- missing critical context
- contradictory details
- exact questions or commands needed to retrieve the missing context

## Evidence Map

Separate:

- direct evidence
- externally verified facts
- assumptions
- unknowns

## Hypothesis Ledger

| Priority | Hypothesis | Supporting Evidence | Evidence Against | Verification Action | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|---|

Keep the ledger focused on material hypotheses. Test one at a time.

## Technical Findings

Group relevant findings under correctness, data integrity, security, reliability, maintainability, performance, testing, observability, and simplicity.

## Adversarial Review

State the most likely hidden failure, the context that would reverse the conclusion, and what would disprove the current diagnosis.

## Independent Verification

Report:

- verification method
- why it is independent
- expected result
- actual result
- what the result proves
- what it does not prove

## Loop and Rabbit-Hole Assessment

Report:

- number of failed attempts visible in the evidence
- whether new diagnostic evidence was produced
- whether the diagnosis is converging
- whether to continue, reset, or escalate

## Remediation Plan

Use ordered, reversible steps. For every step include the hypothesis, action, expected output, and stop condition.

## Educational Notes

Explain only important terms and architecture.

## Guided Choices

Give A, B, C, and optional D choices.
