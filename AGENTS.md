# Repository agent contract

Follow the multi-agent architecture in `PLAN.md`; the `IMPROVE` section is not active.

## Standard return contract

Every subagent must end with exactly:

```text
STATUS: PASS | FAIL | BLOCKED
TICKET: tasks/<id>_<name>.md
ARTIFACT: <path to trace, diff, or updated ticket>
SUMMARY: <max 2 lines explaining outcome or exact blocker>
```

## Guardrails

- Subagents never ask the user a question. Return `STATUS: BLOCKED` with the exact blocker/question.
- Pass paths, not file contents.
- Store test traces only in `.opencode/traces/<task_id>_attempt_<n>.log`.
- The architect stops after 3 consecutive `FAIL` attempts for one ticket.
- Never run `git push`. Commits are local Conventional Commits.
- Architect and subagents may not use tools outside their configured permissions.
