# Add-On Blueprint: Hybrid Delegation + Adversarial Senior Review (`hc-review-loop`)

> **給人類的使用方式**：如果你**已經有自己建好的 Home Repo**，只想裝上「雙層自動派工（Subagent + Herdr `hc`）」與「獨立資深 Reviewer 對抗式審查迴圈（直到 `VERDICT: LGTM`）」，直接把**這整份檔案**丟給你在 Home Repo 裡的 AI Agent（OpenCode / Claude Code / Antigravity），跟它說：**「請讀取並套用這份 `addon-hybrid-review.md`」**即可。

---

## Instructions for the AI Agent Applying This Blueprint

Apply this add-on **non-destructively** to the user's existing Home Repo in two phases. **Never** overwrite or delete the user's existing `AGENTS.md` repository list, existing `opencode.json` keys, or existing skills.

### Phase 1: Read-Only Check & Confirmation

1. Verify `hc` (`herdr-core`) is installed (`which hc` or `~/.local/bin/hc`) and check available CLI agents (`claude`, `opencode`). If `hc` is missing, stop and tell the user to install Herdr (`https://herdr.dev`) first.
2. Inspect the current repo's `.gitignore`, `opencode.json` (if any), `personal/AGENTS.local.md` (or `CLAUDE.local.md`), and `~/.agents/skills/` + `~/.claude/skills/`.
3. Ask the user to confirm:
   - Which CLI to set as `HC_AGENT_CLI` (`claude` recommended default; `opencode` if Claude Code quota is limited).
   - The list of files to create/merge below. **Wait for user confirmation before writing any files.**

---

### Phase 2: Non-Destructive Installation (After Confirmation)

#### 1. Export `hc` Skill Globally
Run `hc --skill` (or `~/.local/bin/hc --skill`), prepend the YAML frontmatter below, write to `~/.agents/skills/hc/SKILL.md`, and symlink `~/.claude/skills/hc -> ../../.agents/skills/hc`:

```yaml
---
name: hc
description: Persistent terminal and cross-agent orchestration via herdr-core (hc). Use when $HC_TERMINAL_ID is set and delegating multi-repo or feature-scale implementation to background agents, replying to <hc from=...> parent tasks via hc send, or running slow builds/tests/servers without blocking.
---
```

#### 2. Install `hc-review-loop` Skill (Level 4: Protocol + Skill)
Create `.agents/skills/hc-review-loop/REVIEWER-PROTOCOL.md` with this exact content:

````markdown
# Independent Staff Code Reviewer Protocol

You are an independent, fresh-context Staff Reviewer auditing changes in the current repository.

## Hard Constraints

1. **Read-Only on Repo**: Never edit, format, stage, or commit any repository file. Write output **only** to `/tmp/hc-review-<slug>-r<N>.md`.
2. **Direct Inspection Only**: Do **not** spawn subagents (`@explorer`, `@fixer`, `@oracle`), nested `hc` terminals, or `hc-review-loop`.
3. **Full Diff & Untracked Coverage**:
   - Inspect `git status --short` and `git diff HEAD` (plus `git diff <base>...HEAD` when on a feature branch).
   - Read every newly created untracked (`??`) file in full.
   - Read surrounding callers, types, and sibling modules outside the diff to catch blast-radius regressions.
4. **Independent Verification**: Run the repo's relevant verification commands (tests, typecheck, lint/build) yourself rather than trusting prior claims.

## Review Axes & Severity Discipline

Evaluate changes against the stated **Goal / Spec** and documented repo standards across four axes:
- **Correctness & invariants**: failure modes, boundary inputs, concurrency/async races, state lifecycles, and error handling.
- **Blast radius & contracts**: broken callers, API/schema/type drift, config or environment assumptions.
- **Test honesty**: whether tests fail when production logic breaks, and whether critical negative/boundary paths are covered.
- **Security & data safety**: authz/authn, untrusted input handling, secret/PII exposure, and architectural code smells that obscure defects.

Classify every finding strictly into one of two tiers:
- **`[BLOCKER]`**: Confirmed bug, unhandled failure mode, contract break, security flaw, or missing/tautological critical test. Cite exact `file:line` and concrete failure scenario. **Blocks `LGTM`.**
- **`[NIT]`**: Style or naming preference that violates no documented repo standard. **Never blocks `LGTM` on its own.**

## Output & Callback Format

1. Write the structured report to `/tmp/hc-review-<slug>-r<N>.md` (on Round `N > 1`, also evaluate `/tmp/hc-reply-<slug>-r<N-1>.md` fairly on technical merit and check new diffs for regressions).
2. Send **one single-line** callback to `<LEAD_ID>`:
   - When `0` `[BLOCKER]` items remain:
     `hc send <LEAD_ID> "VERDICT: LGTM (r<N>) | /tmp/hc-review-<slug>-r<N>.md"`
   - When `≥ 1` `[BLOCKER]` items remain:
     `hc send <LEAD_ID> "VERDICT: CHANGES_REQUESTED (<K> blockers, r<N>) | /tmp/hc-review-<slug>-r<N>.md"`
````

Create `.agents/skills/hc-review-loop/SKILL.md` with this exact content:

````markdown
---
name: hc-review-loop
description: Mandatory adversarial senior code review loop via herdr-core (hc). Invoke after ANY source code, config logic, or test modification (whether done directly, by @fixer/subagent, or by an hc worker) when $HC_TERMINAL_ID is set: spawns an independent read-only hc Reviewer, runs Coder-Reviewer debate and fix rounds until VERDICT: LGTM, then cleans up.
---

# Adversarial Senior Review Loop (`hc-review-loop`)

No source code, config logic, or test modification is complete until an independent `hc` Reviewer session inspects the repo on disk under [`REVIEWER-PROTOCOL.md`](REVIEWER-PROTOCOL.md) and returns **`VERDICT: LGTM`**.

Skip **only** for pure prose/markdown edits (`*.md` with zero code/config impact) or when `$HC_TERMINAL_ID` is empty (outside Herdr, fall back to an in-process review subagent and note `hc` was unavailable).

## Configuration & Invariants

- **`<HC_AGENT_CLI>`**: Read `HC_AGENT_CLI` from `personal/AGENTS.local.md` (`claude` by default, or `opencode`). When `<HC_AGENT_CLI>` is `claude`, launch the Reviewer with `claude --disallowedTools "Edit,NotebookEdit"` to enforce read-only repo access at the CLI layer.
- **TUI-Safe File Exchange**: Never paste multi-line text via `hc send`. Put briefs, critiques, and rebuttals in `/tmp/hc-*.md` and send single-line triggers via `hc send`.
- **Circuit Breaker**: Cap at **4 rounds**; if `[BLOCKER]` disputes remain after Round 4, surface both positions to the user.

## Execution Steps

Let `<LEAD_ID>` = `$HC_TERMINAL_ID`, `<PROTOCOL>` = `~/.agents/skills/hc-review-loop/REVIEWER-PROTOCOL.md`, and `<slug>` = short repo/task id.

### 1. Launch Independent Reviewer (Round 1)

1. Write a minimal task context file `/tmp/hc-brief-rev-<slug>.md` (do **not** duplicate `REVIEWER-PROTOCOL.md`):
   ```markdown
   Slug: <slug>
   Target Repo (cwd): <cwd>
   Base Ref: <main or base branch, if applicable>
   Lead Terminal ID: <LEAD_ID>
   Goal / Spec: <concise user requirements and acceptance criteria>
   ```
2. Start `rev-<slug>` (`keep coder-<slug>` alive if an `hc` coder was used):
   ```sh
   # For claude: claude --disallowedTools "Edit,NotebookEdit" | For opencode: opencode
   hc run --bg --name rev-<slug> --cwd <cwd> <HC_REVIEWER_CMD>
   hc wait rev-<slug>
   hc send rev-<slug> "Read <PROTOCOL> and /tmp/hc-brief-rev-<slug>.md, run Round 1 review on this repo, and report via hc send <LEAD_ID>."
   hc wait rev-<slug>
   ```

### 2. Debate & Fix Loop (`r = 1..4`)

Read `/tmp/hc-review-<slug>-r<r>.md`:

- **`VERDICT: LGTM`** → Go to **Step 3**.
- **`VERDICT: CHANGES_REQUESTED`**:
  - **In-process Coder (you or `@fixer`)**: Fix valid `[BLOCKER]` defects + tests in `<cwd>`, or write evidence-backed technical pushback (`file:line` / spec citations) where the Reviewer is mistaken; verify tests/typecheck green; save response to `/tmp/hc-reply-<slug>-r<r>.md`.
  - **External `hc` Coder (`coder-<slug>`)**:
    ```sh
    hc send coder-<slug> "Read /tmp/hc-review-<slug>-r<r>.md: fix valid [BLOCKER] items + run tests or write evidence-backed pushback in /tmp/hc-reply-<slug>-r<r>.md (no subagents), then run hc send <LEAD_ID> 'CODER_UPDATED (r<r>) | /tmp/hc-reply-<slug>-r<r>.md'"
    hc wait coder-<slug>
    ```
  - **Re-review (`r + 1`)** on the same `rev-<slug>`:
    ```sh
    hc send rev-<slug> "Round <r+1>: Read /tmp/hc-reply-<slug>-r<r>.md, re-inspect git status/diff and re-run checks per <PROTOCOL>, write /tmp/hc-review-<slug>-r<r+1>.md, and send VERDICT via hc send <LEAD_ID>."
    hc wait rev-<slug>
    ```

### 3. Teardown & Summary

```sh
hc kill rev-<slug>; hc rm rev-<slug>
# If coder-<slug> exists: hc kill coder-<slug>; hc rm coder-<slug>
rm -f /tmp/hc-brief-*-<slug>.md /tmp/hc-review-<slug>-*.md /tmp/hc-reply-<slug>-*.md
```

Report the round count, key `[BLOCKER]` defects/blind spots resolved (or rebuttals accepted), and final test status to the user.
````

Symlink `<this-repo>/.agents/skills/hc-review-loop` into `~/.agents/skills/hc-review-loop` and `~/.claude/skills/hc-review-loop` (also ensure `.claude/skills -> ../.agents/skills` exists in the Home Repo if Claude Code is used).

#### 3. Wire Turn-0 Local Loader & Routing Gates (Without Touching `AGENTS.md`)
1. Ensure `.gitignore` ignores `personal/`, `*.local.md`, and `.worktrees/`.
2. Create or merge `opencode.json` at the Home Repo root so `"instructions"` includes `"personal/*.local.md"`:
   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "instructions": ["personal/*.local.md"]
   }
   ```
3. Append the following two sections to `personal/AGENTS.local.md` (creating it if missing, substituting `<HC_AGENT_CLI>` with the user's choice), and create symlink `ln -sf personal/AGENTS.local.md CLAUDE.local.md`:

```markdown
## Lane Owner & Delegation Routing (`omo-slim` vs `hc`)

- **`HC_AGENT_CLI`**: `<HC_AGENT_CLI>` *(switch between `claude` and `opencode` anytime quota changes)*.
- **Child worker / reviewer guard**: When launched by a parent agent (prompt references `/tmp/hc-brief-*.md`, `/tmp/hc-review-*.md`, or `<hc from=...>`), execute the assigned scope **directly** — never spawn `@explorer`/`@fixer`/`@oracle` subagents, nested `hc` terminals, or `hc-review-loop`; report back via `hc send`.
- **Read-only & small edits**: Use `@explorer` / `@oracle` for read-only discovery, and edit directly (or via `@fixer`) **only** for single-repo changes touching **≤ 2 files** without new test files.
- **Multi-repo or feature-scale lanes (`hc` replaces `@fixer`)**: Whenever a task **(a) modifies ≥ 2 repositories** OR **(b) creates/modifies ≥ 3 files including tests**, set each implementation lane's `Owner` in your Plan/Lanes table to **`hc (<HC_AGENT_CLI>)`** (`coder-<slug>` in `../.worktrees/<feature>/<repo>`) instead of `@fixer` (falling back to `@fixer` on execution only if `$HC_TERMINAL_ID` is empty).

## Mandatory Adversarial Review Gate (`hc-review-loop`)

- Whenever **any** source code, script, build/config logic, or test file is added or modified (regardless of who wrote it; pure `.md` prose excluded), the task is **NOT complete** until you invoke the **`hc-review-loop`** skill and obtain **`VERDICT: LGTM`** from an independent `hc` Reviewer. Always include this `hc-review-loop` lane in execution plans.
```

#### 4. Verify & Finish
Run `git status` to confirm `personal/` and `CLAUDE.local.md` are ignored by Git, and remind the user to start a fresh agent session inside Herdr (`$HC_TERMINAL_ID` set) so the new rules and skills take effect.
