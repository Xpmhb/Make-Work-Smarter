# Data and Data Science Audit Reference

## SQL and BigQuery context gate

Confirm:

- project, dataset, table, region, and permissions
- table schema and row grain
- primary or logical keys
- join cardinality and expected row counts
- date field, timezone, inclusive and exclusive date rules
- null behavior and duplicate rules
- aggregation grain
- metric definitions and source of truth
- expected control total or known sample

Do not generate production-ready SQL when schemas, grain, or join keys are assumed.

## SQL and BigQuery validation

Check:

- join multiplication
- filters and date boundaries
- null handling
- aggregation grain
- distinct usage and whether it hides bad joins
- partition and clustering behavior
- query cost and scanned data
- source freshness and late-arriving records
- business definitions for every metric

Independent checks:

- source row counts before and after joins
- distinct business-key counts
- duplicate-key query
- null-rate query
- control total from the base table
- small known sample traced by hand
- reconciliation against an authoritative report
- BigQuery dry run or query plan

## Math and calculations

Recompute using a genuinely separate method. Check:

- formulas and order of operations
- numerator and denominator definitions
- units and conversions
- percentages versus percentage points
- rounding and precision
- weighted versus unweighted averages
- date duration and timezone
- signs, inflow versus outflow, and category inclusion

Show intermediate values sufficient for reproduction. Do not reuse the exact same formula and call that verification.

## Analytics and reporting

Confirm:

- decision the metric supports
- source of truth
- attribution window and model
- cohort and comparison period
- seasonality
- denominator consistency
- benchmark relevance
- lagging versus leading indicators
- missing or delayed data
- whether correlation is being presented as causation

## Data science and machine learning

Confirm:

- precise problem and target
- prediction unit and time horizon
- data provenance and sampling
- train, validation, and test split appropriate to time or groups
- leakage prevention
- simple baseline model
- metric aligned with business cost
- class imbalance handling
- feature preprocessing fitted only on training data
- hyperparameter tuning separated from final test evaluation
- uncertainty, confidence intervals, or variance where relevant
- reproducibility: seeds, versions, data snapshot, and code
- fairness, privacy, security, and model monitoring

Do not accept model accuracy alone. Compare against a simple baseline and inspect failure cases.

## Experiments and causal claims

Confirm:

- hypothesis and primary outcome defined before analysis
- randomization unit
- control group
- sample-size or power rationale
- treatment contamination
- multiple-comparison risk
- stopping rule
- practical significance, not only statistical significance
- confidence interval and assumptions

When randomized evidence is absent, label causal claims as unverified.

## Attempt limits for data work

After two failed query or model revisions, pause and reassess schemas, grain, definitions, and expected outputs.

After three revisions without new evidence, stop changing the query or model. Require a control total, known sample, schema review, or human data-owner confirmation.
