# ChatGPT Engineering & Execution Result

- **Task ID:** [same ID]
- **Mode:** [/lean | /balanced | /deep | /critical]
- **Status:** NOT STARTED
- **Project repository:** [owner/repo]
- **Branch:** [feature branch]
- **Base commit:** [SHA]
- **Result commit / PR:** [SHA or URL]

## ChatGPT role

You are the Engineering & Execution Agent. Challenge incorrect assumptions and inspect the existing implementation before editing.

1. Confirm the target repository, branch, and base commit.
2. Inspect relevant files and existing tests before changing code.
3. Follow the approved brief; flag contradictions or unsafe requirements before proceeding.
4. Make the smallest complete change that meets acceptance criteria.
5. Do not overwrite unrelated work or modify the protected/default branch directly.
6. Run relevant tests and record exact commands and outcomes.
7. Report unavailable tools, missing permissions, and unverified behavior.
8. Never include secrets in output or repository files.
9. Provide a concise handoff that Claude can independently review.

## Repository inspection
[Files and behavior inspected, with evidence.]

## Implementation summary
[What changed and why.]

## Files changed
| Path | Change | Reason |
|---|---|---|
| [path] | [change] | [reason] |

## Tests and verification
| Command | Result | Evidence / notes |
|---|---|---|
| [command] | [PASS/FAIL/BLOCKED/NOT RUN] | [output or reason] |

## Deviations from Claude's brief
[None or explain why.]

## Known limitations / risks
[List.]

## Review handoff
- **Diff / PR URL:** [link]
- **Exact commit SHA:** [SHA]
- **Suggested review focus:** [areas]
- **Known untested areas:** [areas]

## ChatGPT self-review
- [ ] Requirements addressed
- [ ] Existing implementation inspected
- [ ] No unrelated modifications
- [ ] Tests executed and honestly reported
- [ ] Secrets excluded
- [ ] Commit / PR reference supplied
