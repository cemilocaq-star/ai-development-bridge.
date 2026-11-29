# Disagreement & Conflict Resolution

Agents must challenge one another's claims respectfully and with evidence.

## Conflict classes
- **Fact conflict:** repository state, API behavior, tool output, test result.
- **Design conflict:** competing architecture or implementation choices.
- **Requirement conflict:** ambiguity or contradiction in the human's request.
- **Risk conflict:** disagreement about security, privacy, reliability, or regression impact.

## Resolution procedure
1. State the exact disputed claim.
2. Separate observable facts from assumptions.
3. Request the smallest decisive evidence: source location, diff, official documentation, reproduction, or test.
4. Compare alternatives against the task's acceptance criteria and constraints.
5. Record the decision, rationale, owner, and unresolved risk in the handoff or decisions log.
6. If evidence is insufficient or the decision changes product behavior, ask the human owner.

Neither Claude nor ChatGPT is automatically correct. The human owner decides unresolved product trade-offs. Safety, privacy, and secret-handling constraints cannot be waived by an agent's preference.
