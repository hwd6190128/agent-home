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
