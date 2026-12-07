# opencode_config — Multi-Agent Coder Helper Architecture

A 5-agent, token-minimized orchestration architecture designed for OpenCode (and portable to Codex, Pi, and Hermes). It separates planning, implementation, verification, and version control with strict permission boundaries and hard loop caps.

---

## 1. Global Guardrails & Operating Norms

* **No Subagent User Prompts:** Subagents MUST NEVER ask the user questions. If requirements are ambiguous or blocked, return `STATUS: BLOCKED` with the exact question; only `architect` communicates with the user.
* **Pass Paths, Not Contents:** Agents pass file paths (e.g., `tasks/01_cleanup.md`, `.opencode/traces/01_attempt_1.log`) instead of pasting file contents into prompts.
* **Trace Isolation:** Store all test traces in `.opencode/traces/<task_id>_attempt_<n>.log` (git-ignored) rather than inside `tests/`.
* **Hard Loop Cap:** `architect` allows a maximum of **3 consecutive `FAIL` attempts** per ticket before halting and escalating to the user.
* **Safe Version Control:** `reviewer` may run `git commit` locally (following Conventional Commits), but **never** `git push`. Pushing remains a manual user action.
* **Standard Return Contract:** Every subagent ends its response with this exact block so `architect` never parses raw logs:

```text
STATUS: PASS | FAIL | BLOCKED
TICKET: tasks/<id>_<name>.md
ARTIFACT: <path to trace, diff, or updated ticket>
SUMMARY: <max 2 lines explaining outcome or exact blocker>
```

---

## 2. Agents

### `architect` (primary)
* **Description:** Top-level orchestrator that routes tickets through planning, development, testing, and review until all acceptance criteria pass or the retry cap is hit.
* **Mode:** `primary` | **Step Cap:** `30` | **Model Tier:** Strong
* **Tools & Permissions:**
  * **Read:** `tasks/`, subagent return blocks only (tool-blind to `src/` and `tests/` to minimize tokens).
  * **Write:** None.
  * **Bash:** None.
  * **Task:** Allowed to invoke `planner`, `developer`, `tester`, `reviewer`.
* **System Prompt Directives:**
  * Run `planner` once to split `PLAN.md` into `tasks/01_*.md`, `tasks/02_*.md`, etc., if `tasks/` is empty.
  * For each ticket: `planner` (detail) -> `developer` -> `tester` -> `reviewer`.
  * If `tester` or `reviewer` returns `FAIL`, route the `ARTIFACT` path back to `developer` and increment the attempt counter.
  * Stop immediately and ask the user if a ticket returns `BLOCKED` or hits 3 consecutive `FAIL`s.

### `planner` (subagent)
* **Description:** Converts `PLAN.md` into atomic tickets in `tasks/` (one-shot) and appends file-level execution plans to individual tickets before implementation.
* **Mode:** `subagent` | **Step Cap:** `10` | **Model Tier:** Strong
* **Tools & Permissions:**
  * **Read:** `PLAN.md`, `AGENTS.md`, `src/`, `tests/`.
  * **Write:** `tasks/` only.
  * **Bash:** None.
* **System Prompt Directives:**
  * *Ticket creation mode:* Split `PLAN.md` into atomic, single-commit tickets (`tasks/01_<slug>.md`) with explicit acceptance criteria and target files.
  * *Detail mode:* Inspect only the relevant `src/` and `tests/` files for the assigned ticket and append a concrete step-by-step edit plan.

### `developer` (subagent)
* **Description:** Implements the assigned ticket's execution plan cleanly and fixes failures reported in test/review traces.
* **Mode:** `subagent` | **Step Cap:** `20` | **Model Tier:** Strong
* **Tools & Permissions:**
  * **Read:** `tasks/`, `src/`, `scripts/`, `.opencode/traces/`.
  * **Write:** `src/`, `scripts/`, config files explicitly named in the ticket.
  * **Bash:** Linter/formatter only (`uv run ruff check`, `uv run ruff format`). No `git` or `pytest`.
* **System Prompt Directives:**
  * Follow the ticket's file-level plan strictly; do not refactor unrelated code.
  * When invoked after a `FAIL`, read the referenced trace in `.opencode/traces/` and fix only the root cause.

### `tester` (subagent)
* **Description:** Writes targeted tests for the active ticket, executes the test suite, and writes a concise failure/pass trace for `reviewer` and `developer`.
* **Mode:** `subagent` | **Step Cap:** `12` | **Model Tier:** Fast / Mid
* **Tools & Permissions:**
  * **Read:** `tasks/`, `src/` (read-only so it can inspect signatures), `tests/`.
  * **Write:** `tests/`, `.opencode/traces/`.
  * **Bash:** `uv run pytest`, `uv run ruff check` only.
* **System Prompt Directives:**
  * Add or update unit tests in `tests/` matching the ticket's acceptance criteria.
  * Run the full suite (`uv run pytest`) and save stdout/stderr to `.opencode/traces/<task_id>_attempt_<n>.log`.
  * Never modify `src/` to make a test pass.

### `reviewer` (subagent)
* **Description:** Audits the diff and latest test trace against the ticket and `AGENTS.md` norms, then creates a clean local Conventional Commit if approved.
* **Mode:** `subagent` | **Step Cap:** `10` | **Model Tier:** Strong
* **Tools & Permissions:**
  * **Read:** `tasks/`, `AGENTS.md`, `.opencode/traces/` (latest trace only). No full-repo reads.
  * **Write:** None.
  * **Bash:** `git status`, `git diff`, `git add`, `git commit` only. **No `git push`.**
* **System Prompt Directives:**
  * Verify `git diff` stays within ticket scope, follows `AGENTS.md` norms, and matches a `PASS` trace.
  * Reject (`STATUS: FAIL`) if secrets, raw outputs, `.egg-info/`, or unrelated edits are staged.
  * If approved, stage only ticket files and commit using `<type>(<scope>): <imperative summary>`.

---

## 3. Permission & Step-Cap Matrix

| Agent | Mode | Step Cap | Read | Write | Bash |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `architect` | `primary` | 30 | `tasks/`, summaries | None | None (`Task` only) |
| `planner` | `subagent` | 10 | `PLAN.md`, `AGENTS.md`, `src/`, `tests/` | `tasks/` | None |
| `developer` | `subagent` | 20 | `tasks/`, `src/`, `scripts/`, `.opencode/traces/` | `src/`, `scripts/` | `ruff` |
| `tester` | `subagent` | 12 | `tasks/`, `src/`, `tests/` | `tests/`, `.opencode/traces/` | `pytest`, `ruff` |
| `reviewer` | `subagent` | 10 | `tasks/`, `AGENTS.md`, `.opencode/traces/` | None | `git status/diff/add/commit` |

---

## 4. IMPROVE — Next-Level Enhancements (OpenCode, Codex, Pi, Hermes)

To push this setup from a reliable single-stream loop into a production-grade coding harness across OpenCode, Codex, Pi, or Hermes:

1. **Git Worktrees for Parallel Tickets:**
   * Spawn independent `developer` + `tester` runs in separate `git worktree` directories (e.g., `.worktrees/task-02`, `.worktrees/task-03`) so non-overlapping tickets execute in parallel without file collisions, then have `reviewer` cherry-pick or merge clean commits back to `main`.
2. **Deterministic Quality Gates Outside the LLM:**
   * Move mechanical checks (formatting, linting, forbidden-file detection, Conventional Commit regex validation) into `pre-commit` hooks or a `Makefile` target (`make check`). Don't spend `reviewer` tokens checking things a 1-second script can enforce deterministically.
3. **Model-Tier Routing (Cost vs. Reasoning):**
   * Route `architect`, `planner`, and `reviewer` to high-reasoning frontier models, while routing `tester` (and boilerplate `developer` tickets) to fast, lower-cost models. Most tools (OpenCode, Pi, Hermes) support per-agent model overrides.
4. **Episodic Memory (`LESSONS.md`):**
   * Whenever a ticket fails twice and then succeeds on attempt 3, have `reviewer` append a 1-line rule to `.opencode/LESSONS.md` (e.g., *"Always use `uv run pytest`, not system `pytest`"*). Inject `LESSONS.md` into `planner` and `developer` so the same mistake never repeats across sessions.
5. **Context Hygiene & Trace Truncation:**
   * Have `tester` write only the **failing test tracebacks and final summary** to `.opencode/traces/` (e.g., `pytest --tb=short -q`), rather than 500 lines of passing output. This keeps `developer` and `reviewer` context windows sharp and cheap.
6. **Tool-Specific Porting Notes:**
   * **OpenCode:** Enforce `subagent_depth: 1`, `steps`, and `permission.task` directly in `opencode.json`.
   * **Codex CLI:** Map `architect` to the top-level session with `AGENTS.md` as the contract, and run `tester`/`reviewer` as sandboxed non-interactive sub-invocations (`codex exec`) with `--sandbox read-only` for `reviewer`.
   * **Pi / Hermes:** Use lightweight skill/tool-profile definitions per role so each subagent only loads the exact tool schemas it needs (cutting system-prompt token overhead by 40–60%).