---
name: hc-review-loop
description: Mandatory adversarial senior code review loop via herdr-core (hc). Invoke after ANY source code or test modification (whether done directly, by @fixer/subagent, or by an hc worker) when $HC_TERMINAL_ID is set: spawns an independent read-only hc Reviewer, runs Coder-Reviewer debate and fix rounds until VERDICT: LGTM, then cleans up.
---

# Adversarial Senior Review Loop (`hc-review-loop`)

No source code, config logic, or test modification is complete until an **independent, fresh-context Senior Reviewer** running in its own `hc` terminal inspects the changes on disk and returns **`VERDICT: LGTM`**.

Skip this gate **only** for pure documentation/markdown edits (`*.md` prose with zero code/config impact) or when `$HC_TERMINAL_ID` is empty (outside Herdr, fall back to an in-process review subagent and note that `hc` was unavailable).

---

## Roles & Invariants

1. **CLI Selection (`<HC_AGENT_CLI>`)**: Use the `HC_AGENT_CLI` configured in `personal/AGENTS.local.md` (e.g., `opencode` or `claude`; default `claude` if unspecified).
2. **Independence**: The Reviewer (`rev-<slug>`) is always a **separate `hc` session** from the Coder. Never ask the same session that wrote the code to grade its own work.
3. **Read-Only Reviewer**: `rev-<slug>` must **never** edit, stage, or commit project files, and must **never** spawn subagents (`@explorer`/`@fixer`) or nested `hc` terminals. It reads code directly, inspects `git status` / `git diff` (including untracked files), runs non-mutating verification commands (tests, typecheck, lint), and writes review artifacts only to `/tmp/hc-review-<slug>-r<N>.md`.
4. **File-Backed Briefs & Signals (TUI-Safe)**: Because TUI agents (`opencode`, `claude`) treat newlines in pasted text as `Enter` presses, **always write multi-line instructions, critiques, and rebuttals to `/tmp/hc-*.md` files**, and pass only a **single-line** message via `hc send`.
5. **Severity Discipline (No Endless Bikeshedding)**:
   - `[BLOCKER]`: Bugs, broken edge cases, race conditions, security flaws, broken callers/contracts, unhandled errors, or missing/tautological tests. **Blocks `LGTM`.**
   - `[NIT]`: Naming/style preferences that violate no documented repo standard. **Never blocks `LGTM` on its own.**
6. **Genuine Debate (No Blind Obedience)**: The Coder evaluates every `[BLOCKER]` critically — fixing real defects + adding regression tests, while pushing back with concrete file/line/spec evidence if a finding is a false positive.
7. **Circuit Breaker**: Cap the loop at **4 rounds**. If `[BLOCKER]` items remain disputed after Round 4, stop and present both positions to the user.

---

## Execution Protocol

Ensure the `hc` skill conventions are followed (`--bg`, `hc wait`, never `sleep`). Let `<LEAD_ID>` be your `$HC_TERMINAL_ID`, `<HC_AGENT_CLI>` be the configured CLI (`opencode` or `claude`), and `<slug>` be a short task/repo identifier.

### Step 1: Write Review Brief & Launch Independent Senior Reviewer (Round 1)

1. Once the Coder (you, `@fixer`, or `hc` worker `coder-<slug>`) finishes initial edits in `<cwd>` (keep `coder-<slug>` alive if one exists!), write `/tmp/hc-brief-rev-<slug>.md`:

```markdown
# Independent Staff Code Review — <slug>

Goal / Spec: <concise user goal and requirements>
Target Repo (`cwd`): <cwd>
Lead Terminal ID: <LEAD_ID>

## Strict Rules
1. READ-ONLY on repository files: NEVER edit, write, stage, or commit any file in the repo.
2. NO DELEGATION: Do NOT spawn `@explorer`, `@fixer`, `@oracle`, subagents, or `hc` terminals, and do NOT invoke `hc-review-loop`. Perform all inspection directly in this session.
3. Inspect EVERYTHING changed:
   - Run `git status --short` and `git diff HEAD` (plus `git diff <base>...HEAD` if on a feature branch).
   - Read every newly created untracked (`??`) file in full.
   - Read surrounding callers, types, and configs outside the diff to catch blast-radius blind spots.
4. Run non-mutating verification commands (typecheck, lint, tests if present) to verify green state.
5. Audit relentlessly across 4 axes:
   - Correctness & edge cases (empty/whitespace/NaN/Infinity/-0/null/boundary inputs, async races, error paths, off-by-one)
   - Blast radius & hidden couplings (broken callers, API/type drift)
   - Test honesty (missing critical cases or tautological assertions, if tests are in scope)
   - Security & data safety
6. Write your structured report to `/tmp/hc-review-<slug>-r1.md`, tagging each item strictly as `[BLOCKER]` or `[NIT]` with `file:line` citations and concrete failure inputs.
7. Report back to Lead with ONE single-line shell command:
   - If 0 `[BLOCKER]` items exist:
     `hc send <LEAD_ID> "VERDICT: LGTM (r1) | /tmp/hc-review-<slug>-r1.md"`
   - Otherwise:
     `hc send <LEAD_ID> "VERDICT: CHANGES_REQUESTED (<K> blockers, r1) | /tmp/hc-review-<slug>-r1.md"`
```

2. Launch `<HC_AGENT_CLI>` interactively, wait for TUI readiness, and send the single-line trigger:

```sh
hc run --bg --name rev-<slug> --cwd <cwd> <HC_AGENT_CLI>
hc wait rev-<slug>
hc send rev-<slug> "Read /tmp/hc-brief-rev-<slug>.md and execute every step directly without subagents. Report via hc send <LEAD_ID>."
```

3. Wait for the Reviewer's callback (`hc wait rev-<slug>` or `hc wait --children any`).

### Step 2: Handle Verdict & Run Debate / Fix Rounds (`r = 1..4`)

Read `/tmp/hc-review-<slug>-r<r>.md`:

- **If `VERDICT: LGTM`**: Proceed to **Step 3 (Teardown & Report)**.
- **If `VERDICT: CHANGES_REQUESTED`**:
  - **Case A — Coder was in-process (you or `@fixer`)**:
    1. Address every `[BLOCKER]` in `<cwd>`: fix valid bugs/blind spots, or document concrete technical rebuttal (citing exact repo lines/spec) where the Reviewer is mistaken.
    2. Re-run typecheck/lint/tests to confirm green.
    3. Write your changelog and point-by-point response to `/tmp/hc-reply-<slug>-r<r>.md`.
  - **Case B — Coder is an active `hc` worker (`coder-<slug>`)**:
    1. Send a single-line instruction to `coder-<slug>`:
       ```sh
       hc send coder-<slug> "Read /tmp/hc-review-<slug>-r<r>.md: for each [BLOCKER], fix code/tests or write evidence-backed pushback in /tmp/hc-reply-<slug>-r<r>.md (no subagents), then run hc send <LEAD_ID> 'CODER_UPDATED (r<r>) | /tmp/hc-reply-<slug>-r<r>.md'"
       ```
    2. Wait for `coder-<slug>` (`hc wait coder-<slug>`).
  - **Send Re-Review Request (`r + 1`) to the SAME `rev-<slug>`**:
    ```sh
    hc send rev-<slug> "Round <r+1>: Read /tmp/hc-reply-<slug>-r<r>.md, re-inspect git status/diff and re-run checks, write /tmp/hc-review-<slug>-r<r+1>.md, and send VERDICT: LGTM or VERDICT: CHANGES_REQUESTED via hc send <LEAD_ID>."
    ```
  - Wait for `rev-<slug>` and repeat until `VERDICT: LGTM` or `r == 4`.

### Step 3: Teardown & Completion Summary

Once `VERDICT: LGTM` is received:
1. Terminate and remove the `hc` sessions and temp files:
   ```sh
   hc kill rev-<slug>; hc rm rev-<slug>
   # If an hc coder-<slug> worker was used:
   hc kill coder-<slug>; hc rm coder-<slug>
   rm -f /tmp/hc-brief-*-<slug>.md /tmp/hc-review-<slug>-*.md /tmp/hc-reply-<slug>-*.md
   ```
2. In your final response to the user, include a concise **Review Summary**: number of rounds, real `[BLOCKER]` edge cases/bugs caught and fixed (plus any rebuttals accepted), and verification status.
