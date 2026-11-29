# Handoff Protocol

## Required handoff packet
Every agent-to-agent transfer must include:
1. Task ID and selected mode.
2. Goal and acceptance criteria.
3. Repository, branch, and exact base/result commit.
4. Files inspected or changed.
5. Decisions and assumptions.
6. Exact commands and test results.
7. Open questions, risks, and blockers.
8. The next agent's requested action.

## Sequence
1. Human defines goal and constraints.
2. Claude clarifies and prepares the plan.
3. ChatGPT inspects, implements, and records evidence.
4. Claude reviews the actual diff.
5. ChatGPT addresses findings where requested.
6. Claude re-reviews material fixes.
7. Human accepts and decides on merge/deploy.

## Incomplete handoffs
If a required item is missing, the receiving agent must ask for it or mark the task BLOCKED. Do not infer a commit SHA, test result, permission, or approval.
