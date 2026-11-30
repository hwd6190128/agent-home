---
status: accepted
---

# Adopt the Home Repo Pattern for Multi-Repo Agent Workflows

We manage shared AI agent steering files (`AGENTS.md`), cross-repo architecture docs, and team skills in this dedicated `agent-home` repository rather than duplicating agent configs across individual service repositories or forcing a code monorepo migration. Engineers launch their coding agents (OpenCode, Claude Code, Antigravity) from `agent-home`, which resolves sibling repositories via relative pointers (`../<repo>`) and isolates personal preferences in a gitignored `personal/` layer.

## Considered Options

- **Duplicate `AGENTS.md` / `CLAUDE.md` and skills in every repository**: Rejected because instructions drift rapidly across services, and an agent launched inside one repo remains blind to sibling APIs and frontends.
- **Migrate all repositories into a single code monorepo**: Rejected because repositories span separate lifecycles, tech stacks (`Go`, `React`, `Python`, `Android`), and permission boundaries.
- **Global dotfiles symlinking (`~/.claude/CLAUDE.md` / `~/.gemini/GEMINI.md`) for workspace maps**: Rejected because auto-loading personal and project maps globally causes double-loading when running inside `agent-home` and wastes context window budget on unrelated repositories.
- **Home Repo with Progressive Disclosure and Gitignored `personal/` Layer (Chosen)**: Keeps one shared launchpad in Git while letting each engineer attach local preferences and private repo maps without polluting team version control.

## Consequences

- **Sibling directory convention**: Every engineer clones `agent-home` alongside their working repositories (e.g., `<workspace>/agent-home` next to `<workspace>/FST-Auth`) so `../<repo>` pointers work identically across machines.
- **Progressive disclosure discipline**: `AGENTS.md` stays short and always-loaded; detailed specs, ADRs, and personal repo indexes stay behind explicit context pointers and load only when triggered.
- **Worktree isolation**: Cross-repo or parallel agent sessions check out branches via `git worktree` under `../.worktrees/<feature>/<repo>` rather than mutating main branches in place.
- **Tool compatibility**: `CLAUDE.md` symlinks to `AGENTS.md` and `.claude/skills` symlinks to `.agents/skills` in Git; `personal/` and `*.local.md` stay gitignored for personal overrides.
