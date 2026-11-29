# Evidence Standard

## Evidence hierarchy
1. Reproducible command/test output from the target environment.
2. Actual source diff and repository state at a named commit.
3. Official documentation or directly observed tool output.
4. Static code inspection with exact file/line references.
5. Agent reasoning or summary (useful, but not proof of execution).

## Required record
For every check, record task ID and commit SHA, environment and relevant versions, exact command or inspection action, expected and actual result, exit code where applicable, verdict, and what the result does and does not establish.

## Verdicts
- PASS: executed and met expectation.
- FAIL: executed and did not meet expectation.
- BLOCKED: prerequisite prevented execution.
- NOT RUN: not attempted.

Do not say "verified", "tested", "working", or "complete" when the corresponding behavior was not actually checked. A successful build does not prove runtime correctness.
