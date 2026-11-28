# AI Development Bridge

A zero-cost, human-mediated handoff workspace for collaborating between Claude Web and ChatGPT Codex Free.

> **Operating model:** GitHub is the shared record. The user manually transfers task/result text between Claude and Codex. This repository does not create a live model-to-model connection, invoke either provider, or bypass plan limits.

## Quick start

1. Fill in `handoff/CURRENT_TASK.md`.
2. Give the task and `handoff/CLAUDE_ANALYSIS.md` instructions to Claude Web.
3. Transfer Claude's Codex-ready brief to Codex.
4. Paste Codex's response, changed-file list, commands, and test output into `handoff/CODEX_RESULT.md`.
5. Give the actual diff and result to Claude for independent review; record it in `handoff/REVIEW.md`.
6. Complete `handoff/FINAL_REPORT.md`.
7. Record durable decisions in `decisions/DECISIONS.md` and executed checks in `evidence/TEST_RESULTS.md`.

## Modes

- `/lean`: smallest safe change and focused checks.
- `/balanced`: default; plan, implementation, and relevant tests.
- `/deep`: broader alternatives, edge cases, and regression analysis.
- `/critical`: strict acceptance criteria, independent review, explicit uncertainty, and no PASS without evidence.

Modes change the process, not model intelligence, account entitlements, or available compute.

## Handoff rules

- Every task needs a unique Task ID and stated mode.
- Never commit API keys, passwords, tokens, private keys, or production secrets.
- Keep project code changes in the project's own repository and branch; this repository stores coordination artifacts.
- Include exact commit SHA / PR URL when reviewing code.
- Distinguish **PASS**, **FAIL**, **BLOCKED**, and **NOT RUN**.
- A claim is not evidence. Record command, environment, result, and relevant logs.
- Challenge assumptions; neither agent's output is automatically trusted.
- Do not merge or deploy without the user's approval.

## Status vocabulary

`DRAFT → ANALYSIS_READY → IMPLEMENTATION_READY → IMPLEMENTED → REVIEWED → ACCEPTED`

A task can instead become `BLOCKED` or `REJECTED`. Never skip a stage silently.

## Layout

- `handoff/`: task, analysis, implementation result, review, final report.
- `decisions/`: durable architecture and workflow decisions.
- `evidence/`: test and verification evidence.

## Limitations

This is a manual bridge for Claude Web + Codex Free. It requires no paid hosting or API. It does not provide automatic polling, background execution, direct provider-to-provider messaging, or unattended agent orchestration.
