# Repository agent contract

Follow the multi-agent architecture in `PLAN.md`

## Standard return contract

Every subagent must end with exactly:

```text
STATUS: PASS | FAIL | BLOCKED
TICKET: tasks/<id>_<name>.md
ARTIFACT: <path to test trace, reviewer findings report, diff, or updated ticket>
SUMMARY: <max 2 lines explaining outcome or exact blocker>
```

## Guardrails

- Subagents never ask the user a question. Return `STATUS: BLOCKED` with the exact blocker/question.
- Pass paths, not file contents.
- Store test traces only in `.opencode/traces/<task_id>_attempt_<n>.log`.
- Store reviewer findings only in `.opencode/reviews/<task_id>_attempt_<n>.md` so the developer can act on a persistent artifact.
