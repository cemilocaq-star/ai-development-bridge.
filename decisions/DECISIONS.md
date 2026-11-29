# Architecture & Workflow Decisions

Record durable decisions newest first. Do not silently rewrite history; supersede decisions with a new entry.

## Decision template

### DEC-[NNN]: [Title]
- **Date:** [YYYY-MM-DD]
- **Status:** [Proposed / Accepted / Superseded]
- **Context:** [Why a decision is needed]
- **Decision:** [What was chosen]
- **Alternatives:** [Other options]
- **Consequences:** [Trade-offs, costs, risks]
- **Evidence:** [Links]

---

### DEC-002: Claude + ChatGPT collaboration
- **Date:** 2026-11-29
- **Status:** Accepted
- **Context:** The initial bridge documented a Claude Web + Codex Free workflow. The desired pair is Claude + ChatGPT.
- **Decision:** Claude acts as Lead Architect and Independent Reviewer. ChatGPT acts as Engineering & Execution Agent for repository inspection, implementation, debugging, and testing. Specialist roles may be activated as task sub-roles. GitHub remains the canonical handoff record.
- **Alternatives:** Keep Codex as implementation agent; build a provider API orchestrator; use a hosted queue.
- **Consequences:** Existing manual workflow remains zero-cost and requires no provider API. A connected GitHub integration may allow ChatGPT to read/write repository files in an authorized session. Claude does not automatically receive ChatGPT's session or observe GitHub changes; the human-mediated handoff remains the default. No automatic polling or background execution is implied.
- **Evidence:** README.md; protocols/HANDOFF.md; integrations/chatgpt.md.

### DEC-001: GitHub as shared handoff record
- **Date:** 2026-11-28
- **Status:** Accepted
- **Context:** The original Claude Web and Codex Free setup did not provide a guaranteed shared live conversation channel.
- **Decision:** Use this repository as the canonical record and transfer structured handoffs between interfaces.
- **Alternatives:** Paid API orchestration, hosted queue, direct provider integrations.
- **Consequences:** Zero hosting/API cost; human-mediated transfer; no background agent-to-agent messaging.
- **Evidence:** Initial repository setup and documented account constraints.
