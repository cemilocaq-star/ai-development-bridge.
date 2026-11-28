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

### DEC-001: GitHub as shared handoff record
- **Date:** 2026-11-28
- **Status:** Accepted
- **Context:** Claude Web and Codex Free do not provide a guaranteed shared live conversation channel in this setup.
- **Decision:** Use this repository as the canonical record and manually transfer structured handoffs between interfaces.
- **Alternatives:** Paid API orchestration, hosted queue, direct provider integrations.
- **Consequences:** Zero hosting/API cost; human-mediated transfer; no background agent-to-agent messaging.
- **Evidence:** Repository setup and documented account constraints.
