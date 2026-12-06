# Personal Preferences (Local Only)

- Always reply to the user in **{{REPLY_LANGUAGE}}** unless asked otherwise; keep code identifiers, comments, and git commit messages in English.
- **Personal projects**: When a task involves personal or sandbox repositories outside the team list and `personal/repos.md` exists, read `personal/repos.md`.

## Lane Owner & Delegation Routing (`omo-slim` vs `hc`)

- **`HC_AGENT_CLI`**: `{{HC_AGENT_CLI}}` *(switch between `claude` and `opencode` anytime quota changes)*.
- **Child worker / reviewer guard**: When launched by a parent agent (prompt references `/tmp/hc-brief-*.md`, `/tmp/hc-review-*.md`, or `<hc from=...>`), execute the assigned scope **directly** — never spawn `@explorer`/`@fixer`/`@oracle` subagents, nested `hc` terminals, or `hc-review-loop`; report back via `hc send`.
- **Read-only & small edits**: Use `@explorer` / `@oracle` for read-only discovery, and edit directly (or via `@fixer`) **only** for single-repo changes touching **≤ 2 files** without new test files.
- **Multi-repo or feature-scale lanes (`hc` replaces `@fixer`)**: Whenever a task **(a) modifies ≥ 2 repositories** OR **(b) creates/modifies ≥ 3 files including tests**, set each implementation lane's `Owner` in your Plan/Lanes table to **`hc (<HC_AGENT_CLI>)`** (`coder-<slug>` in `../.worktrees/<feature>/<repo>`) instead of `@fixer` (falling back to `@fixer` on execution only if `$HC_TERMINAL_ID` is empty).

## Mandatory Adversarial Review Gate (`hc-review-loop`)

- Whenever **any** source code, script, build/config logic, or test file is added or modified (regardless of who wrote it; pure `.md` prose excluded), the task is **NOT complete** until you invoke the **`hc-review-loop`** skill and obtain **`VERDICT: LGTM`** from an independent `hc` Reviewer. Always include this `hc-review-loop` lane in execution plans.
