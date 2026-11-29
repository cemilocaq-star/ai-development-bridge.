# AI Development Bridge — Claude + ChatGPT

A zero-cost, evidence-driven workspace for coordinating Claude and ChatGPT on software projects.

## What this bridge does

GitHub is the canonical shared workspace for task definitions, plans, implementation records, reviews, decisions, and test evidence.

- **Claude — Lead Architect & Independent Reviewer:** clarifies goals, examines architecture and risks, prepares implementation briefs, and independently reviews the actual diff.
- **ChatGPT — Engineering & Execution Agent:** inspects the project, implements approved changes, debugs failures, runs available checks, and records exact evidence.
- **Specialist roles:** architecture, security, testing, documentation, and performance roles can be invoked when the task warrants them. They are role instructions, not separate paid model instances.
- **Human owner:** sets priorities, supplies access when needed, resolves product decisions, and approves merges/deployments.

This repository coordinates work; it is not itself a live model-to-model transport.

## Quick start

1. Copy the task template in `handoff/CURRENT_TASK.md` and assign a unique Task ID.
2. Choose one mode: `/lean`, `/balanced`, `/deep`, or `/critical`.
3. Ask Claude to produce an architecture analysis and a self-contained implementation brief. Record it in `handoff/CLAUDE_ANALYSIS.md`.
4. Give ChatGPT the task, Claude's brief, and the target repository/branch. ChatGPT should inspect the real repository before editing.
5. ChatGPT implements on a dedicated feature branch, runs relevant checks, and records changed files, commit SHA, PR URL, commands, and outputs in `handoff/CHATGPT_RESULT.md`.
6. Give Claude the actual diff/PR and evidence for an independent review. Record findings in `handoff/REVIEW.md`.
7. ChatGPT may then respond to findings with fixes and evidence. Claude re-checks any material revisions.
8. Complete `handoff/FINAL_REPORT.md`; record durable choices in `decisions/DECISIONS.md` and executed checks in `evidence/TEST_RESULTS.md`.
9. The human owner explicitly approves any merge or deployment.

## Modes

- `/lean`: smallest safe complete change; focused tests; minimal documentation.
- `/balanced`: default; plan, implementation, relevant tests, and independent review.
- `/deep`: broader alternatives, architecture impact, edge cases, and regression analysis.
- `/critical`: strict acceptance gates, threat/risk review, independent verification, and no PASS without direct evidence.

Modes control workflow depth and acceptance strictness. They do not unlock extra model compute, change subscription limits, or guarantee a model's reasoning quality.

## Agent workflow

```text
Human goal
   |
   v
Claude: clarify -> architecture -> risks -> implementation brief
   |
   v
ChatGPT: inspect -> plan -> implement -> test -> evidence
   |
   v
Claude: inspect actual diff -> independent review
   |
   +---- findings? ---- yes ----> ChatGPT fixes -> tests -> Claude re-review
   |
   v
Human acceptance -> merge/deploy only with approval
```

## Tool and access rules

- ChatGPT may use a connected GitHub integration when one is available and authorized. Otherwise, use a supplied diff, repository checkout, or user-mediated handoff.
- Claude's repository access depends on the tools and permissions enabled in the user's Claude environment.
- Never claim a repository was inspected, a file was changed, a command ran, or a check passed unless that action actually occurred.
- If either model lacks access, mark the step **BLOCKED** and state exactly what is missing.
- Never paste secrets, access tokens, private keys, passwords, or production credentials into handoff files, prompts, commits, or logs.
- Keep application-code changes in the application's own repository and feature branch. This bridge stores coordination records.
- Do not edit protected/default branches directly.
- Do not merge or deploy without explicit human approval.

## Evidence vocabulary

Use only these verdicts:

- **PASS** — the check actually ran and met its stated expectation.
- **FAIL** — the check ran and did not meet its expectation.
- **BLOCKED** — execution was prevented by a missing prerequisite.
- **NOT RUN** — execution was not attempted.

A model's assertion is not test evidence. Include the exact command, environment, result, and relevant output.

## Status lifecycle

`DRAFT -> ANALYSIS_READY -> IMPLEMENTATION_READY -> IMPLEMENTED -> REVIEWED -> ACCEPTED`

A task may instead become `BLOCKED`, `REJECTED`, or `PARTIAL`. Never skip a state silently.

## Repository layout

- `handoff/` — task, Claude analysis, ChatGPT implementation, review, final report.
- `agents/` — reusable role contracts for architect, engineer, reviewer, and tester.
- `protocols/` — handoff, disagreement, and evidence rules.
- `integrations/` — practical usage notes for Claude and ChatGPT environments.
- `decisions/` — durable architecture and workflow decisions.
- `evidence/` — executed test and verification records.

## Honest limitations

This is a shared, file-based workflow. It does **not** create automatic background polling, direct private messaging between model providers, unattended agent loops, or guaranteed access to either provider's private session. A GitHub connector can let ChatGPT work with repository content in an authorized ChatGPT session, but it does not make Claude automatically observe those changes. Unless a separately configured and authorized automation exists, the user transfers the relevant handoff between the two interfaces.

No paid API, hosting, or external orchestration service is required for the manual workflow.
