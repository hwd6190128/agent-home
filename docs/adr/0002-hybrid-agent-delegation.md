---
status: accepted
---

# Hybrid Agent Delegation: In-Process Subagents + `herdr-core` (`hc`) Workers

Engineers using multi-agent setups (such as OpenCode + `omo-slim` alongside Claude Code inside Herdr) split delegation across two tiers using quantifiable binary gates in `personal/AGENTS.local.md`, auto-loaded at Turn 0 via `opencode.json` (`"instructions": ["personal/*.local.md"]`) and `CLAUDE.local.md`. Read-only discovery and small edits (≤ 2 files, no new test files) stay in fast in-process subagents (`@explorer`, `@oracle`, `@fixer`), while multi-repo changes (≥ 2 repos) or feature-scale loops (≥ 3 files with tests) delegate implementation lanes to isolated `git worktree` + persistent `hc` worker terminals (`claude`), keeping the lead session clean as Architect & Reviewer.

## Considered Options

- **In-process subagents (`omo-slim`) for everything**: Fast for search and tiny edits, but single-provider bound, opaque when blocked, and unable to run full independent Claude Code sessions in parallel across separate repo worktrees.
- **External `hc` terminal workers for everything**: Gives full visibility, takeover, and cross-subscription routing, but spawning a persistent PTY agent for read-only lookups or 1-file tweaks wastes startup time and tokens.
- **Pointer-only reference to `personal/AGENTS.local.md` from `AGENTS.md`**: Empirically failed in blind testing — OpenCode skipped reading `"preferences"` during technical planning and defaulted to `@fixer`. Auto-loading `personal/*.local.md` via `opencode.json` solved Turn-0 loading without affecting teammates who have no local file.
- **Vague prose rules ("use `hc` for complex tasks")**: Empirically overridden by `omo-slim`'s strong built-in `@fixer` lane prompt. Explicit binary gates (`≥ 2 repos` or `≥ 3 files + tests`) naming `Lane` / `Owner: hc (claude)` directly in `personal/AGENTS.local.md` achieved reliable autonomous routing.

## Consequences

- **Opt-in per engineer**: Because not every engineer uses Herdr or dual subscriptions, the hybrid routing gates live in gitignored `personal/AGENTS.local.md` (bootstrapped automatically via the `/onboard` skill in `.agents/skills/onboard/SKILL.md`), while `opencode.json` safely globs `personal/*.local.md` in version control.
- **Loop prevention & Adversarial Senior Review Gate (`hc-review-loop`)**: Child workers receiving `<hc from=...>` prompts never spawn nested agents. Every code/test change — whether authored in-process (`@fixer` / direct) or by an `hc` `coder-<slug>` worker — passes through `.agents/skills/hc-review-loop/SKILL.md`, which spawns a separate, fresh-context read-only `hc` Reviewer (`rev-<slug>`), exchanges critiques and technical rebuttals via `/tmp/hc-review-*.md` files (capped at 4 rounds), and requires `VERDICT: LGTM` before teardown and completion.
