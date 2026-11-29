# Current Task

- **Task ID:** [ADM-YYYYMMDD-001]
- **Title:** [Short, specific title]
- **Mode:** [/lean | /balanced | /deep | /critical]
- **Status:** DRAFT
- **Project repository:** [owner/repo]
- **Project branch:** [feature branch]
- **Target commit / PR:** [SHA or URL]
- **Created:** [YYYY-MM-DD]

## Goal
[Required outcome, stated so it can be verified.]

## Context
[Architecture, relevant files, current behavior, links, and prior decisions.]

## Scope
### In scope
- [Item]

### Out of scope
- [Item]

## Requirements
1. [Requirement]
2. [Requirement]

## Acceptance criteria
- [ ] Each requirement has an observable completion condition.
- [ ] Existing behavior is preserved unless a change is explicitly requested.
- [ ] Relevant tests/checks are run and exact results recorded.
- [ ] No unrelated modifications.
- [ ] Documentation is updated where needed.
- [ ] Risks, assumptions, and unverified behavior are disclosed.
- [ ] Claude reviews the actual diff, not only a summary.
- [ ] Human owner decides whether to merge or deploy.

## Constraints
- Budget: 0 AZN; do not assume paid APIs or services.
- Work on a dedicated feature branch; do not modify the protected/default branch directly.
- Never commit secrets or private credentials.
- Inspect the existing implementation before proposing or making changes.
- Do not invent missing requirements, test results, repository access, or tool capabilities.
- Ask the human owner when a product decision or permission is required.

## Required handoffs
- **Claude:** goal clarification, architecture, risks, implementation brief.
- **ChatGPT:** repository inspection, implementation, debugging, tests, changed-file list, commit/PR reference, evidence.
- **Claude:** independent diff review with severity-ranked findings.
- **ChatGPT:** response to findings and fixes, if needed.
- **Human owner:** acceptance and explicit merge/deploy decision.

## Open questions
- [ ] [Question or None]
