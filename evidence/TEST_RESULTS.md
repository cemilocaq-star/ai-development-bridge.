# Test & Verification Evidence

Never convert a planned or inferred check into PASS.

## Evidence record template

### VER-[NNN]: [Check name]
- **Task ID:** [ID]
- **Date/time (UTC):** [timestamp]
- **Commit:** [SHA]
- **Environment:** [OS, runtime, versions]
- **Command:** `[exact command]`
- **Expected:** [expected result]
- **Actual:** [actual result]
- **Verdict:** [PASS / FAIL / BLOCKED / NOT RUN]
- **Evidence:** [log excerpt or link]
- **Limitations:** [what this check does not prove]

## Verdict definitions
- **PASS:** command actually ran and met its expectation.
- **FAIL:** command ran and did not meet its expectation.
- **BLOCKED:** could not run because a prerequisite was unavailable.
- **NOT RUN:** execution was not attempted.

## Evidence log
No project tests have been run by this bridge repository at initialization.
