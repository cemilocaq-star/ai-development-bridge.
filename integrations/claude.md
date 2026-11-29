# Claude Environment Notes

Use Claude as Lead Architect and Independent Reviewer.

## Setup
- Open the bridge repository in a Claude environment with repository access, or provide the relevant files/diff manually.
- Start from `handoff/CURRENT_TASK.md`.
- Write architecture analysis and a self-contained ChatGPT brief to `handoff/CLAUDE_ANALYSIS.md`.
- For review, inspect the actual PR diff and evidence; record findings in `handoff/REVIEW.md`.

## Access caveat
Repository access depends on the connected GitHub integration and granted permissions in the user's Claude environment. If unavailable, request the required files or mark the step BLOCKED. Never claim automatic access.
