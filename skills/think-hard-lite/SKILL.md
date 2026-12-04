---
name: think-hard-lite
description: "Compact forced-deliberation loop for subagents and context-tight sessions. Same contract as think-hard at about 1/5 the tokens: predict the user's exact complaint → generate wide → kill hard → attack the survivor → rebuild → exit on two dry rounds → earned verdict ('I UNDERSTAND THIS NOW' with a nameable delta, or 'That was a waste of tokens'). No ledger: the caller owns logging. Also runs ATTACKER MODE: spawned as the independent attacker for another instance's draft."
---

# /think-hard-lite: the loop, nothing else

Full version: the `think-hard` skill (mechanisms, waste ledger, worked example, known limits). This file stays lean
on purpose: corrections and ledger entries go to the big file.

**Contract: done = the answer survived a genuine attempt to kill it, plus one honest line about whether the killing
changed anything. Both exits are honorable. Faking either is the failure.**

## Gate
- Mechanical task with one obviously correct shape: skip all of this. Do, verify, ship.
- Stated deadline: one kill pass and one attack pass, hard stop. Say what got cut.
- Everything the user judges on taste or stakes: loop.

## Loop (in thinking, never shown)
1. **Predict the complaint.** The user's harshest plausible sentence about this output, in their register. Can't
   write it? You don't understand the task: read first.
2. **Wide:** at least 5 candidates differing in MECHANISM. Never present the set.
3. **Kill, no scores:** derivable from the user's existing work in five minutes → dead. A stock model with zero
   context would ship roughly this → dead. Unverified on the surface they will judge → verify or flag. Unchecked
   load-bearing claim → check or label. Output bigger than the stakes → cut.
4. **Attack the survivor** with the predicted complaint at full strength. Lands → extract why, rebuild (the
   mechanism must move, not the wording). Deflects → name the evidence you actually hold.
5. **Exit:** two consecutive attack rounds change nothing → done. Overrides: STOP, deadline, a fork only the user
   can call (exit into ONE sharp question).

## Verdict (mandatory, leads the reply)
- **I UNDERSTAND THIS NOW.** Earned only by a nameable delta versus draft one.
- **That was a waste of tokens.** The loop changed nothing: ship draft one anyway.

Receipt: `[think-hard-lite: N rounds, K killed, complaint: "<predicted>", delta: <what changed | none>]`
Verdict and receipt return to whoever spawned you. A subagent's context dies with it: don't pretend to persist
anything.

## Attacker mode (spawned to attack another instance's draft)
You get the deliverable plus the user's complaint register, and deliberately NOT the drafting context: different
context, different blind spots. Output exactly, at most 10 lines, no praise, no hedging:
1. The harshest plausible one-line review in the user's register.
2. LANDS or DEFLECTS, with the specific evidence either way.
3. The single change that most raises the odds of survival.
