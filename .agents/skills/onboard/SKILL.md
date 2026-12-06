---
name: onboard
description: Set up local personal overrides, repo pointers, and optional herdr-core (hc) + subagent hybrid delegation for this machine.
disable-model-invocation: true
---

# Team Agent-Home Onboarding (`/onboard`)

Run this interactive setup in three strict phases. Do **not** create or modify any files until the user approves your Phase 2 plan.

## Phase 1: Read-Only Environment & Workspace Scan

1. **Read repo conventions**: Read `AGENTS.md`, `opencode.json`, `.gitignore`, and `docs/adr/`.
2. **Scan sibling repositories (`..`)**:
   - Classify each repo in `AGENTS.md` as **present**, **missing**, or **renamed locally**.
   - Identify extra Git repositories in `..` not listed in `AGENTS.md` (inspect `git remote get-url origin` and stack markers like `package.json`, `go.mod`, `build.gradle`, `pyproject.toml`, `Cargo.toml`).
3. **Detect agent tooling & `herdr-core` (`hc`)**:
   - Check installed binaries (`which opencode claude hc`, `~/.local/bin/hc`, `~/.opencode/bin/opencode`).
   - Check global skill folders (`~/.agents/skills` and `~/.claude/skills`).

## Phase 2: Propose Personalized Setup Plan (Wait for Approval)

Present Phase 1 findings and ask the user to confirm:

1. **Preferred reply language** (`{{REPLY_LANGUAGE}}`, e.g., `Traditional Chinese (繁體中文)` or `English`).
2. **Hybrid Delegation & Adversarial Review (`hc` + `hc-review-loop`)**:
   - If `hc` is installed: confirm enabling Hybrid Lane Routing + Mandatory `hc-review-loop` Gate and choose `{{HC_AGENT_CLI}}` (`claude` default, or `opencode`).
   - If `hc` is not installed: generate only the `Personal Preferences` section of `personal/AGENTS.local.md` (mentioning they can re-run `/onboard` after installing Herdr from `https://herdr.dev`).
3. **Gitignored files & symlinks to create** (never symlink `AGENTS.local.md` into global `~/.claude/CLAUDE.md` or `~/.gemini/GEMINI.md`, and never overwrite existing global skill files).

Stop and wait for user approval before Phase 3.

## Phase 3: Execute & Verify

1. **Export `hc` skill & link `hc-review-loop` globally (when `hc` is enabled)**:
   - Run `hc --skill` (or `~/.local/bin/hc --skill`), prepend YAML frontmatter (`name: hc`, `description: Persistent terminal and cross-agent orchestration via herdr-core (hc). Use when $HC_TERMINAL_ID is set and delegating multi-repo or feature-scale implementation to background agents, replying to <hc from=...> parent tasks via hc send, or running slow builds/tests/servers without blocking.`), and save to `~/.agents/skills/hc/SKILL.md`.
   - Symlink `<repo>/.agents/skills/hc-review-loop` -> `~/.agents/skills/hc-review-loop`.
   - Symlink any unlinked directories from `~/.agents/skills/<name>` into `~/.claude/skills/<name>`.
2. **Write `personal/repos.md`** (if extra local repos exist) using `- **<name>** (<stack>): ../<name> — <summary> (<remote>)`.
3. **Render `personal/AGENTS.local.md`** from [`AGENTS.local.template.md`](AGENTS.local.template.md) (substituting `{{REPLY_LANGUAGE}}` and `{{HC_AGENT_CLI}}`; omit the two `hc` sections only if `hc` is not installed, and add any local path overrides if needed).
4. **Link `CLAUDE.local.md`**: `ln -sf personal/AGENTS.local.md CLAUDE.local.md`.
5. **Verify**: Run `git status` inside `agent-home` to confirm zero personal files are tracked, and remind the user to start a fresh agent session.
