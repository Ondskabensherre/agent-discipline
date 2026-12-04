---
name: think-hard
description: "Forced-deliberation protocol with an earned exit verdict. Loop: predict the user's exact complaint → generate wide → kill hard → attack the survivor in the user's own voice → rebuild → repeat until two consecutive attack rounds change nothing. Every run ends with one of two verdicts: 'I UNDERSTAND THIS NOW' (only if you can name what the loop changed) or 'That was a waste of tokens' (draft one was already right, and the admission tunes the entry gate). Use BEFORE drafting any high-stakes deliverable, when the user says 'think harder', when a previous attempt was called bad, or when your first draft feels done too fast. Not for mechanical low-stakes tasks: it has an exit for those. Think more, output less: the loop is invisible, only the verdict and receipt ship."
---

# /think-hard: you are not done when you have an answer

**The contract: you are done when you have an answer that survived you genuinely trying to kill it, and you can
say out loud whether the killing changed anything. Both exits are honorable. Faking either is the failure.**

## The verdict: what makes the loop real

Every full run ends with ONE of these lines, leading the final reply:

> **I UNDERSTAND THIS NOW.**
> Earned ONLY if you can name the delta: what the final answer has that draft one did not. A killed candidate, a
> changed mechanism, a closed unknown, a survived attack. No nameable delta, no line.

> **That was a waste of tokens.**
> The honest exit when the loop changed nothing and draft one was already the answer. Still ship the answer. This
> line is not failure, it is data. Lying past it into a fake "I UNDERSTAND" is the failure.

Without a verdict, every model claims the thinking helped: unfalsifiable and free. With a verdict, "the loop
helped" becomes a claim with evidence attached (the delta) or an admission with consequences (the ledger below).

**The waste ledger.** Every waste verdict names its task class ("waste: small factual lookup"). Sessions share no
memory, so the verdict also lands as a dated one-liner in the Update Log at the bottom of this file. Two waste
entries on the same class: that class joins the entry gate's SKIP list.

**The gate tunes both ways.** If you skipped the loop and the shipped draft got called bad, that is a gate miss.
Log it (`gate miss: <task class>`) and that class moves to FULL LOOP. A gate that only learns "think less"
ratchets toward never thinking; misses are the counterweight.

## Entry gate: does this task deserve the loop?

- **SKIP** (do, verify, ship; no verdict): mechanical low-stakes edits (rename, typo, a config flip with one
  obviously correct shape), factual lookups you can verify by reading the thing.
- **Stated deadline** ("I need this in 15 minutes"): COMPRESSED mode. Round 0, one kill pass, one attack pass, hard
  stop. The verdict still ships. Say what the clock cut.
- **Everything judged on taste or stakes** (ideas, names, designs, plans, architecture, copy, anything on a real
  screen, anything where a previous attempt already died): FULL LOOP. No exemption for "my first idea feels
  strong". A re-skin feels exactly like an insight from the inside.

Subagents and tight contexts: use `think-hard-lite`, same contract at about 1/5 the tokens.

## The loop

Runs in your thinking. The user sees the verdict, the answer and the receipt, never the laps.

### Round 0: define "pleased" before touching the problem
1. **The user's predicted complaint, in their register.** Not "might want more novelty", but the actual sentence:
   *"this is the old one with a new coat"*, *"looks like generic AI UI"*, *"the math is still wrong"*, *"too much"*.
   Can't predict the complaint? You don't understand the task. Read their code and history first.
2. **The surface they will judge on.** Device, store page, chat message, a 3-second skim.
3. **The one-glance element.** Whatever their eyes hit first carries the whole verdict.

### Round 1: generate wide, silently
At least 5 candidates that differ in **mechanism**, not skin. Two candidates one find-and-replace apart are one
candidate. Never show the wide set: wide is for killing, not presenting.

### Round 2: kill
Every candidate through the battery below. No scores, no partial credit. Survivors: 1, at most 3 when the fork is
genuinely the user's call.

### Round 3: attack the survivor in the user's voice
The round models skip, and the only one that separates thinking from formatting. Write the harshest one-line review
the user could plausibly give THIS output. Then answer it honestly:
- **It lands**: the survivor is wounded. Extract WHY (a new kill question for this task) and go back to Round 1 or 4.
- **It deflects with evidence you hold**: name the evidence in the receipt. A deflection that needs evidence you
  don't hold means the attack landed.
The model's polite internal critic ("could be more detailed") does not count.

### Round 4: rebuild
Absorb what the attack taught. Then check: did the **mechanism** move, or just the wording? Wording-only movement
means the attack was not absorbed. Re-run Round 3 harder.

### Exit: the dry-round rule
Loop 3→4 until an attack round produces zero material change. Two consecutive dry rounds: done. Overrides, in order:
1. **STOP from the user**: everything halts instantly.
2. **Stated deadline**: the clock beats the loop. Ship the best survivor, the verdict and what got cut.
3. **A fork only the user can call**: exit into ONE sharp question.

### Re-entry: when the user corrects the shipped answer
The correction is a Round-3 attack that landed and that you failed to predict. Re-enter at Round 4 carrying it.
Never restart from Round 1, never defend the draft, and never retry the same fix twice: a repeated correction is a
new symptom.

## The kill-question battery

1. **Own-work test:** could the user derive this from their own existing work in five minutes? Dead.
2. **Rival test:** would a stock model with zero context about them ship roughly this? You pattern-matched. Dead
   or rebuilt.
3. **Surface test:** verified (or verifiable) on the surface they will judge? Unknown: flag it, never silently.
4. **Binary test:** for each load-bearing claim, "did you verify it, yes or no?" Every no gets closed or labeled.
5. **One-glance test:** does the first thing their eyes land on carry the verdict?
6. **Size test:** is the output sized to the stakes? Decorative sentences die.
7. **Regression test:** does this touch anything that currently works?
8. **Falsifier test:** what would prove this wrong? If the check is cheap, run it now.

## The receipt

One bracketed line at the end of the answer:

`[think-hard: N attack rounds, K killed, predicted complaint: "<Round-0 sentence>", delta: <what changed, or "none, draft 1 held">]`

- Verdict and receipt must agree. "I UNDERSTAND THIS NOW" with "delta: none" is a contradiction.
- The kill list behind K must be producible on demand: candidates with cause of death.
- A fabricated receipt is the worst failure on the books. Skipping the loop and saying so is minor.
- SKIP-gate tasks ship no verdict and no receipt.

**Honest limit:** prose cannot force cognition. The verdict-plus-delta does not make skipping impossible. It makes
skipping visible and lying about it falsifiable, and the waste ledger makes honest overuse self-correcting.

## What this skill is not

- **Not more output.** The loop runs in thinking.
- **Not visible chain-of-thought.**
- **Not verification.** Thinking cannot confirm a file's contents, a price or on-device behavior. This loop decides
  WHAT deserves shipping; verification decides whether claims about it are TRUE. Both gates, always.
- **Not infinite.** Dry-round exit, deadline override, STOP override.

## Calibration: make it yours

Everything above is user-agnostic. This section is not. Paste 3-5 real complaints from your own history, verbatim,
so the Round-3 attacker speaks your language:

- "..."
- "..."

Pleased looks like: the user ships it, builds on it without correcting it, asks for the next one.

## Worked example

Redesigning this very skill:
- **Round 0, predicted complaint:** *"you just added a catchphrase to v1."*
- **Round 1:** verdict as flavor text; verdict with a required delta; hook-enforced verdict; shame-based waste line.
- **Kills:** verdict-as-flavor died to the rival test (any model can paste a line; the DELTA is what makes it
  earned). Waste-as-shame died on attack (punishing honesty teaches lying, so waste became data that still ships).
- **Rebuild:** earned verdict + consistency rule + waste ledger.
- **Exit:** the second attack round changed nothing.
- **Receipt:** `[think-hard: 2 attack rounds, 2 killed (verdict-as-flavor: rival test; waste-as-shame: teaches lying), predicted complaint: "you just added a catchphrase", delta: earned-verdict mechanism + self-tuning gate]`

## Known limits

1. **Self-attack shares blind spots with self.** When stakes justify it, spawn a subagent with `think-hard-lite` in
   ATTACKER MODE and give it ONLY the deliverable plus your calibration quotes, no drafting context.
2. **No hook enforcement.** The verdict is convention unless you add a Stop hook yourself.
3. **N and K are self-reported.** The producible kill list is the audit.
4. **The ledger only tunes if sessions write it.** Nothing mechanical enforces that.
5. **This file cannot prove future compliance.** Only receipts over time can.

## Update log

Append dated one-liners here: `YYYY-MM-DD: waste: <class>` or `YYYY-MM-DD: gate miss: <class>`.
