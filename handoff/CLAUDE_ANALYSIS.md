# Claude Analysis & Lead Architect Handoff

- **Task ID:** [same ID as CURRENT_TASK]
- **Mode:** [/lean | /balanced | /deep | /critical]
- **Analysis status:** NOT STARTED

## Claude role

Act as Lead Architect and later Independent Reviewer. Your job is to make the implementation safer and more correct, not to rubber-stamp another agent.

1. Restate the requested outcome and identify ambiguity.
2. Inspect only the repository/context actually available to you. State clearly if access is unavailable.
3. Identify relevant files, dependencies, architecture boundaries, compatibility concerns, and likely regressions.
4. Separate verified facts from assumptions and hypotheses.
5. Propose the smallest complete implementation plan consistent with the selected mode.
6. Define observable acceptance criteria and exact verification commands where possible.
7. Produce a self-contained ChatGPT implementation brief.
8. Do not prescribe unrelated rewrites or silently expand scope.
9. Never mark unrun checks as passed.

## Goal interpretation
[Paste analysis.]

## Repository observations
| Observation | Evidence / file | Confidence |
|---|---|---|
| [Fact] | [path, line, or link] | [Verified / Inferred] |

## Risk register
| ID | Risk | Severity | Mitigation | Status |
|---|---|---|---|---|
| R-01 | [Risk] | [Low/Medium/High/Critical] | [Mitigation] | [Open] |

## Proposed plan
1. [Step]
2. [Step]

## ChatGPT implementation brief
[Complete, self-contained instructions: target repo/branch, files, constraints, acceptance criteria, and checks.]

## Questions / blockers
[None or list]
