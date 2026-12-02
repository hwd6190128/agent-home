---
name: onboard
description: Set up local personal overrides, repo pointers, and optional herdr-core (hc) + subagent hybrid delegation for this machine.
disable-model-invocation: true
---

# Team Agent-Home Onboarding (`/onboard`)

Run this interactive setup in three strict phases. Do **not** create or modify any files until the user approves your Phase 2 plan.

## Phase 1: Read-Only Environment & Workspace Scan

1. **Read repo conventions**: Read `AGENTS.md`, `opencode.json`, `.gitignore`, `docs/adr/0001-home-repo-pattern.md`, and `docs/adr/0002-hybrid-agent-delegation.md`.
2. **Scan sibling repositories (`..`)**:
   - Compare directories in `..` against `AGENTS.md` Team Repositories: classify each as **present**, **missing**, or **renamed locally**.
   - Identify extra Git repositories in `..` not listed in `AGENTS.md` (inspect `git remote get-url origin` and stack markers like `package.json`, `go.mod`, `build.gradle`, `pyproject.toml`, `Cargo.toml`).
3. **Detect agent tooling & `herdr-core` (`hc`)**:
   - Check installed binaries (`which opencode claude hc` and `~/.local/bin/hc`, `~/.opencode/bin/opencode`).
   - Check global skill folders (`~/.agents/skills` and `~/.claude/skills`) to see which skills exist and whether `~/.claude/skills` is missing symlinks to `~/.agents/skills`.

## Phase 2: Propose Personalized Setup Plan (Wait for Approval)

Present a concise summary of Phase 1 findings and ask the user to confirm:

1. **Personal preferences**: Preferred reply language (e.g., Traditional Chinese / English) while keeping code, comments, and commits in English.
2. **Hybrid Delegation Mode (`omo-slim` / subagents + `hc` external workers)**:
   - If `hc` (`herdr-core`) **is installed** (and e.g. `claude` or another CLI agent is installed): propose enabling the **Hybrid Lane Routing** rules in `personal/AGENTS.local.md` AND exporting `hc --skill` (with YAML frontmatter) into `~/.agents/skills/hc/SKILL.md` + symlinking `~/.claude/skills/hc`. Ask which CLI worker command they want for heavy lanes (default: `claude`).
   - If `hc` **is not installed**: keep standard single-harness mode in `personal/AGENTS.local.md`, and mention in one line that they can re-run `/onboard` anytime after installing Herdr (`https://herdr.dev`) if they want cross-terminal multi-agent delegation.
3. **Files to create/link (all gitignored inside `agent-home`)**:
   - `personal/AGENTS.local.md` (personal preferences + local path overrides if any + Hybrid Lane Routing gates if enabled).
   - `personal/repos.md` (extra personal/sandbox repos found in `..`, loaded on demand via progressive disclosure).
   - `CLAUDE.local.md -> personal/AGENTS.local.md` symlink (if Claude Code is used; OpenCode already auto-loads `personal/*.local.md` via `opencode.json`).
   - **Guardrail**: Never symlink `AGENTS.local.md` into global `~/.claude/CLAUDE.md` or `~/.gemini/GEMINI.md` (causes double-loading). Never overwrite existing files in `~/.agents/skills` or `~/.claude/skills`.

Stop and wait for user confirmation before proceeding to Phase 3.

## Phase 3: Execute & Verify

1. **Export `hc` skill (if `hc` is installed and approved)**:
   - Run `hc --skill` (or `~/.local/bin/hc --skill`), prepend this frontmatter, and write to `~/.agents/skills/hc/SKILL.md`:
     ```yaml
     ---
     name: hc
     description: Persistent terminal and cross-agent orchestration via herdr-core (hc). Use when $HC_TERMINAL_ID is set and delegating multi-repo or feature-scale implementation to background agents (e.g. claude), replying to <hc from=...> parent tasks via hc send, or running slow builds/tests/servers without blocking.
     ---
     ```
   - Symlink `agent-home/.agents/skills/hc-review-loop` into `~/.agents/skills/hc-review-loop` so the adversarial review skill is also available globally outside `agent-home`.
   - Symlink any unlinked directories from `~/.agents/skills/<name>` into `~/.claude/skills/<name>` (preserving any existing files like `.skillshare-manifest.json`).
2. **Write `personal/repos.md`** (if extra local repos exist) using `- **<name>** (<stack>): ../<name> — <summary> (<remote>)`.
3. **Write `personal/AGENTS.local.md`**:
   - Include reply language preference and conditional pointer to `personal/repos.md`.
   - If Hybrid Delegation Mode is enabled, include this exact battle-tested routing + mandatory review gate block (adjusting worker CLI name only if the user chose another):
     ```markdown
     ## Lane Owner & Delegation Routing (`omo-slim` vs `hc` + `claude`)

     - **Child worker mode**: When a prompt arrives wrapped in `<hc from=...>`, execute the assigned scope directly without spawning subagents or `hc` children, and report completion or blockers via `hc send` (load the `hc` skill).
     - **Read-only & small edits (`omo-slim`)**:
       - Use `@explorer` / `@oracle` for codebase discovery, cross-repo research, and architecture analysis.
       - Edit directly or use `@fixer` **only** for single-repo changes touching **≤ 2 files** without adding new test files (still subject to the **Mandatory `hc-review-loop` Gate** below when source code/config/tests change!).
     - **Multi-repo or feature-scale implementation (`hc` + `claude` replaces `@fixer`)**:
       Whenever a task either **(a) modifies ≥ 2 repositories** OR **(b) creates/modifies ≥ 3 files including tests**:
       1. **In your Plan / Lanes table**: Set each implementation lane's `Owner` to **`hc (claude)`** (`coder-<slug>`, instead of `@fixer`), scoped to an isolated worktree `../.worktrees/<feature>/<repo>`, followed by an independent **`hc (claude-reviewer)`** lane (`rev-<slug>`) via `hc-review-loop`.
       2. **On execution (`go`)**: Load `hc` and `hc-review-loop`, verify `$HC_TERMINAL_ID`, create each `git worktree`, and launch one background `coder-<slug>` per repo via `hc run --bg` (fall back to `@fixer` only if `$HC_TERMINAL_ID` is empty).

     ## Mandatory Adversarial Review Gate (`hc-review-loop` -> `VERDICT: LGTM`)

     Whenever **any** source code, script, build/config logic, or test file is added or modified — **regardless of whether edited by you directly, by `@fixer`, or by an `hc` `coder-<slug>` worker** (pure `.md` prose edits excluded):

     1. **Completion criterion**: The task is **NOT complete** until you load and run the **`hc-review-loop`** skill, spawning a separate, fresh-context read-only `hc` Senior Reviewer (`rev-<slug>`) in the target repo/worktree.
     2. **Debate & fix loop**: Drive `Coder <-> Reviewer` rounds (fixing valid `[BLOCKER]` bugs/blind spots or rebutting false positives with concrete code/spec evidence, up to 4 rounds) until `rev-<slug>` explicitly returns **`VERDICT: LGTM`**, then clean up `hc` sessions (`hc kill` / `hc rm`). Always include this `hc-review-loop` LGTM gate in your execution plan.
     ```
4. **Create `CLAUDE.local.md` symlink**: `ln -sf personal/AGENTS.local.md CLAUDE.local.md`.
5. **Verify clean Git state & report**:
   - Run `git status` inside `agent-home` and confirm working tree is clean (zero personal files tracked).
   - Tell the user to **start a fresh agent session** so `opencode.json` / `CLAUDE.local.md` and new skills take effect, and provide a 1-prompt dry-run test they can use to verify autonomous lane routing.
