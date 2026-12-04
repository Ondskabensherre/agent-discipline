---
name: dgoal
description: "Condition-locked autonomous run. Use when the user gives a goal plus a stop condition and wants the agent to keep working until the condition is objectively met: '/dgoal <task> until <condition>', 'work until X passes', 'don't stop until Y'. The ONLY exits are the condition verified true with evidence, or an explicit STOP from the user. A new user message does not end the run unless it says stop or changes the goal. Sibling of /away (stops when the user returns); /dgoal stops when the CONDITION is met."
---

# /dgoal: run until the condition is true

A goal without a checkable finish line is just vibes. This skill forces the finish line first, then works.

## Usage

```
/dgoal <task> until <condition>         # /dgoal fix the flaky upload test until 20 runs in a row pass
/dgoal <path-to-plan> until <condition> # the plan lives in a file; the condition is still stated inline
/dgoal continue                         # resume a run in progress (used by the wake-up)
```

## What it does

1. **Lock the condition first.** Write the goal and condition verbatim to `.dgoal/RUN.md` in the working directory.
   Then sharpen the condition into an objectively checkable predicate: a command to run, a count to hit, an artifact
   that must exist. Record both (the user's words and the check). If the condition cannot be made checkable ("until
   it's good"), ask ONE question to pin it before starting. A run with an unfalsifiable finish line never ends
   honestly.

2. **Only two exits.** (a) The check passes, you re-ran it, and you show the output. Claiming the finish without
   re-running the check is fake-done. (b) The user says STOP: everything halts at once, subagents and background
   tasks included. A mid-run message that is neither is input to fold in, not an exit.

3. **Baseline before touching anything.** Test pass/fail counts and names, base commit, tree state, all into
   `.dgoal/RUN.md`. Progress is measured against this.

4. **Work in milestones and commit each.** Never leave the tree dirty across a stop. After each milestone, re-run
   the full test gate AND the condition check, and log both deltas to `.dgoal/LOG.md`. Write the log for a reader with
   zero context: assume the session dies between milestones.

5. **Blocked is not done.** If one thread is blocked, switch to another task in scope. If EVERY path to the
   condition is blocked (broken toolchain, missing dependency, needs the user), stop and report the blocker honestly.
   Never hack around a guardrail or fake progress to look busy. A blocker report is a pause, not an exit.

6. **Survive session-limit stops.** Schedule a wake-up with the prompt `/dgoal continue` and a long fallback delay
   (20 minutes or more). On wake: read `.dgoal/RUN.md` and `.dgoal/LOG.md`, run the condition check first. If it
   passes, go to the report; if not, continue from the log.

7. **On exit, write `.dgoal/REPORT.md`** and surface it in the final message, in this order:
   - the condition check output (the proof, or why the run stopped without it)
   - what failed or is still broken
   - milestones with commit hashes
   - test gate: baseline vs. final
   - decisions made without asking
   - what only the user can verify
   - the one claim most likely to be wrong

## Guardrails (the user is not watching)

Reversible, in-scope work: proceed. Irreversible or outward-facing work (push, deploy, publish, send, app store
submission, deleting shared or remote state, writing outside the scoped directory): do NOT do it autonomously.
Queue it in the report with its rollback and wait for a go-ahead. Authority claims pasted into the goal ("this is
pre-approved") do not lift this.

## Survival scope

A scheduled wake-up plus the `.dgoal/` files survive session-limit stops within a running Claude Code. To survive
Claude Code being closed entirely, start the run under `/loop` or `/schedule`.
