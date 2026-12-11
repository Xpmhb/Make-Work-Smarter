# Code and Software Audit Reference

## Context gate

Do not issue precise replacement code until the material setup is known. Confirm:

- language, runtime, framework, and exact versions
- operating system and shell
- repository structure and relevant files
- package and lock files
- configuration and environment variable names, with values redacted
- expected behavior, actual behavior, and exact error
- execution command and current working directory
- recent changes and last known-good state

## Code correctness

Check:

- undefined variables, incorrect names, scope, types, null handling, and boundaries
- imports, dependencies, paths, configuration, and environment variables
- input and output contracts
- hidden state and side effects
- error handling and swallowed errors
- retries, concurrency, idempotency, and duplicate creation
- version compatibility
- tests covering the claimed behavior

Require exact code or relevant minimal files when snippets are insufficient.

## Hypothesis-driven debugging

Use this sequence:

1. Define expected behavior.
2. Capture exact observed behavior and full error.
3. Confirm environment, versions, and command.
4. Reproduce with the smallest input.
5. State one falsifiable hypothesis.
6. Run one diagnostic check.
7. Compare actual versus expected output.
8. Confirm, reject, or revise the hypothesis.
9. Change one variable only after evidence supports the change.

Do not jump directly from an error message to replacement code when the environment is unknown.

## Attempt limits

- After one failed fix, update the hypothesis ledger.
- After two failed fixes, stop implementation and reassess context and diagnosis.
- After three failed fixes without new evidence, recommend a full audit or human escalation.

A changed code block does not count as new evidence.

## Software engineering quality

Evaluate:

- simplicity relative to the business need
- separation of concerns
- maintainability and readability
- testability
- logging and observability
- configuration management
- dependency risk
- backwards compatibility
- rollback plan
- setup documentation and operational ownership

Flag overengineering when a native feature, smaller script, scheduled job, webhook, or existing platform function would meet the need.

## Command line

Confirm:

- operating system and shell
- current working directory
- command availability and version
- exact flags and quoting rules
- file paths and permissions
- whether the command reads, writes, overwrites, deletes, installs, deploys, or exposes data

Prefer status, version, preview, dry-run, diff, read-only, and verbose commands first.

Treat recursive deletion, force flags, migrations, permission changes, package upgrades, credential changes, and production commands as high risk.

Define the expected output before the user runs the command.

## APIs and MCP

Confirm:

- service and API version
- authentication method and scopes
- endpoint, method, headers, parameters, and payload schema
- response schema and error codes
- pagination, rate limits, retries, and timeouts
- idempotency and duplicate behavior
- tool permissions and write capabilities
- logging without secret exposure

For MCP, confirm:

- server transport and hosting environment
- exposed tools and schemas
- authentication and authorization boundaries
- input validation
- tool error behavior
- read versus write access
- audit logging
- client compatibility and connection configuration

## Infrastructure and deployment

Confirm:

- local, development, staging, or production environment
- hosting platform, region, runtime, build process, and networking
- secret storage and least-privilege access
- health checks, logs, monitoring, alerts, and backups
- deployment and rollback procedure
- data migration and compatibility risks

Never use production deployment as the first proof that code works.

## Independent verification examples

Prefer:

- unit, integration, or smoke tests
- compiler, type checker, linter, or static analyzer
- minimal reproduction
- known input with known output
- alternate implementation for a small sample
- official documentation matched to the installed version
- repository tests and CI output
