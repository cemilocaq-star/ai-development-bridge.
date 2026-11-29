# Test & Verification Evidence

Never convert a planned or inferred check into PASS.

## Evidence record template

### VER-[NNN]: [Check name]
- **Task ID:** [ID]
- **Date/time (UTC):** [timestamp]
- **Commit:** [SHA]
- **Environment:** [OS, runtime, versions]
- **Command / action:** `[exact command or inspection action]`
- **Expected:** [expected result]
- **Actual:** [actual result]
- **Verdict:** [PASS / FAIL / BLOCKED / NOT RUN]
- **Evidence:** [log excerpt, tool result, or link]
- **Limitations:** [what this check does not prove]

## Verdict definitions
- **PASS:** the check actually ran and met its expectation.
- **FAIL:** the check ran and did not meet its expectation.
- **BLOCKED:** it could not run because a prerequisite was unavailable.
- **NOT RUN:** execution was not attempted.

## Initial bridge conversion evidence
- Repository contents on `setup/free-claude-codex-bridge` were inspected through the authorized GitHub integration.
- A separate conversion branch was created from that branch.
- No application test suite has been run as part of this documentation-only conversion.
- Do not treat successful GitHub file operations as proof that the provider collaboration workflow works end-to-end.
