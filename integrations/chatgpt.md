# ChatGPT Environment Notes

Use ChatGPT as Engineering & Execution Agent.

## Setup
- Connect the GitHub app/integration to the relevant repository if available and authorize only the access needed for the task.
- Open this repository in ChatGPT or provide the relevant task and analysis files.
- Read `handoff/CURRENT_TASK.md` and `handoff/CLAUDE_ANALYSIS.md` before implementation.
- Work on a dedicated feature branch in the target application repository.
- Record implementation and evidence in `handoff/CHATGPT_RESULT.md`.
- If GitHub write access is unavailable, provide a patch/diff and exact commands for the user to apply; do not claim changes were pushed.

## Access caveat
A connected GitHub integration may allow repository inspection and supported write operations in the current ChatGPT session. Availability and permissions depend on the user's account and connection. This does not create a shared live Claude session or background polling.
