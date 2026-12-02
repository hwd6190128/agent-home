---
name: hc-review-loop
description: Mandatory adversarial senior code review loop via herdr-core (hc). Invoke after ANY source code or test modification (whether done directly, by @fixer/subagent, or by an hc worker) when $HC_TERMINAL_ID is set: spawns an independent read-only hc Reviewer, runs Coder-Reviewer debate and fix rounds until VERDICT: LGTM, then cleans up.
---

# Adversarial Senior Review Loop (`hc-review-loop`)

No source code, config logic, or test modification is complete until an **independent, fresh-context Senior Reviewer** running in its own `hc` terminal inspects the changes on disk and returns **`VERDICT: LGTM`**.

Skip this gate **only** for pure documentation/markdown edits (`*.md` prose with zero code/config impact) or when `$HC_TERMINAL_ID` is empty (outside Herdr, fall back to an in-process review subagent and note that `hc` was unavailable).

---

## Roles & Invariants

1. **Independence**: The Reviewer (`rev-<slug>`) is always a **separate `hc` `claude` session** from the Coder. Never ask the same session that wrote the code to grade its own work.
2. **Read-Only Reviewer**: `rev-<slug>` must **never** edit, stage, or commit project files. It reads code, inspects `git status` / `git diff` (including untracked files), runs non-mutating verification commands (tests, typecheck, lint), and writes review artifacts only to `/tmp/hc-review-<slug>-r<N>.md`.
3. **File-Backed Debate, Short Signals**: Long critiques and rebuttals go into `/tmp/hc-review-<slug>-r<N>.md` and `/tmp/hc-reply-<slug>-r<N>.md` to avoid shell-escaping breakage; `hc send` carries only the one-line verdict + file path.
4. **Severity Discipline (No Endless Bikeshedding)**:
   - `[BLOCKER]`: Bugs, broken edge cases, race conditions, security flaws, broken callers/contracts, unhandled errors, or missing/tautological tests. **Blocks `LGTM`.**
   - `[NIT]`: Naming/style preferences that violate no documented repo standard. **Never blocks `LGTM` on its own.**
5. **Genuine Debate (No Blind Obedience)**: The Coder evaluates every `[BLOCKER]` critically — fixing real defects + adding regression tests, while pushing back with concrete file/line/spec evidence if a finding is a false positive.
6. **Circuit Breaker**: Cap the loop at **4 rounds**. If `[BLOCKER]` items remain disputed after Round 4, stop and present both positions to the user.

---

## Execution Protocol

Ensure the `hc` skill conventions are followed (`--bg`, `hc wait`, never `sleep`). Let `<LEAD_ID>` be your `$HC_TERMINAL_ID` and `<slug>` be a short task/repo identifier (for multi-repo tasks, run one `rev-<repo>` per modified repo in parallel).

### Step 1: Launch the Independent Senior Reviewer (Round 1)

Once the Coder (you, `@fixer`, or `hc` worker `coder-<slug>`) finishes initial implementation and passing tests in `<cwd>` (keep `coder-<slug>` alive if one exists!), launch `rev-<slug>`:

```sh
hc run --bg --name rev-<slug> --cwd <cwd> claude "You are an independent Staff/Principal Code Reviewer auditing changes in <cwd> for goal: <concise user goal/spec>.

STRICT RULES:
1. READ-ONLY on project files: NEVER edit, write, stage, or commit anything in the repo. Do NOT spawn subagents or hc terminals.
2. Inspect EVERYTHING changed: run 'git status --short', 'git diff HEAD' (and 'git diff <base>...HEAD' if on a feature branch), and READ every newly created untracked ('??') file in full. Read surrounding callers, types, and sibling modules outside the diff to catch blast-radius blind spots.
3. Run verification commands (test suite, typecheck, build/lint) yourself to confirm green state.
4. Hunt relentlessly across 4 axes:
   - Correctness & edge cases (null/empty/boundary inputs, async races, error paths, state leaks, off-by-one)
   - Blast radius & hidden couplings (broken callers, API/type drift, missing config/env handling)
   - Test honesty (would tests actually fail if logic broke? missing negative/edge cases?)
   - Security & data safety (injection, authz, secret/PII exposure, unsafe defaults)
5. Write your structured report to /tmp/hc-review-<slug>-r1.md classifying findings strictly as [BLOCKER] or [NIT] with exact file:line citations and failure scenarios.
6. If 0 [BLOCKER] findings exist, report:
   hc send <LEAD_ID> 'VERDICT: LGTM (r1) | /tmp/hc-review-<slug>-r1.md'
   Otherwise report:
   hc send <LEAD_ID> 'VERDICT: CHANGES_REQUESTED (<K> blockers, r1) | /tmp/hc-review-<slug>-r1.md'"
```

Wait for the Reviewer (`hc wait rev-<slug>` or `hc wait --children any`). Verify delivery if needed via `hc get rev-<slug>` / `hc read rev-<slug>`.

### Step 2: Handle Verdict & Run Debate / Fix Rounds (`r = 1..4`)

Read `/tmp/hc-review-<slug>-r<r>.md`:

- **If `VERDICT: LGTM`**: Proceed to **Step 3 (Teardown & Report)**.
- **If `VERDICT: CHANGES_REQUESTED`**:
  - **Case A — Coder was in-process (you or `@fixer`)**:
    1. Address every `[BLOCKER]` in `<cwd>`: fix valid bugs/blind spots + add tests, or document concrete technical rebuttal (citing exact repo lines/contracts) where the Reviewer is mistaken.
    2. Re-run tests/typecheck/lint to confirm green.
    3. Write a concise summary of fixes + any rebuttals to `/tmp/hc-reply-<slug>-r<r>.md`.
  - **Case B — Coder is an active `hc` worker (`coder-<slug>`)**:
    1. Send the critique to `coder-<slug>`:
       ```sh
       hc send coder-<slug> "Senior Reviewer returned CHANGES_REQUESTED in /tmp/hc-review-<slug>-r<r>.md. For each [BLOCKER]: either fix the code + add/run tests, OR write an evidence-backed rebuttal citing exact code/spec if the Reviewer is mistaken. Do NOT edit unrelated files. Write your changelog and point-by-point response to /tmp/hc-reply-<slug>-r<r>.md, then run: hc send <LEAD_ID> 'CODER_UPDATED (r<r>) | /tmp/hc-reply-<slug>-r<r>.md'"
       ```
    2. Wait for `coder-<slug>` (`hc wait coder-<slug>`).
  - **Send Re-Review Request (`r + 1`) to the SAME `rev-<slug>`**:
    ```sh
    hc send rev-<slug> "Round <r+1>: Coder updated the code and replied in /tmp/hc-reply-<slug>-r<r>.md. Re-inspect 'git status --short' and 'git diff', evaluate any rebuttals fairly on technical merit, check for regressions introduced by the fixes, re-run tests, write /tmp/hc-review-<slug>-r<r+1>.md, and send 'VERDICT: LGTM (r<r+1>)' or 'VERDICT: CHANGES_REQUESTED (<K> blockers, r<r+1>)' with the file path via hc send <LEAD_ID>."
    ```
  - Wait for `rev-<slug>` and repeat until `VERDICT: LGTM` or `r == 4`.

### Step 3: Teardown & Completion Summary

Once `VERDICT: LGTM` is received:
1. Terminate and remove the `hc` sessions:
   ```sh
   hc kill rev-<slug>; hc rm rev-<slug>
   # If an hc coder-<slug> worker was used:
   hc kill coder-<slug>; hc rm coder-<slug>
   rm -f /tmp/hc-review-<slug>-*.md /tmp/hc-reply-<slug>-*.md
   ```
2. In your final response to the user, briefly include the **Review Summary**: how many rounds ran, key bugs/blind spots caught and resolved (or `r1 LGTM`), and final test status.
