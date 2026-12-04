---
name: never-say-fixed
description: "Stops the most common agent failure: saying 'fixed', 'done' or 'works now' and getting 'still broken' back. Load BEFORE writing any message that claims a fix, a working feature or a finished task, and AGAIN the moment the user replies 'still', 'it doesn't work', 'same', or sends a screenshot of the old bug. Enforces: name the surface first, no fix-words without a receipt from that surface, and the STILL protocol (a repeated correction is a new symptom, never a retry)."
---

# /never-say-fixed: "fixed" is a receipt, not a feeling

## Why this skill exists

This skill was built by mining one developer's full history of Claude Code transcripts (101 sessions, 1,555 user
messages) and counting what they corrected most. One family won by a factor of two:

| What the user typed | Share of corrections |
|---|---|
| **"still ..." after the agent said it was fixed** | most common, about 2x the next |
| "you forgot" after a context compaction | |
| "ugly" / "generic" | |
| "too long" | |
| "STOP" | |
| "what now?" (turn ended with no next step) | |
| an instruction was ignored | |

It is also the only one that compounds: the second "still" costs more trust than the original bug.

## What the mistake actually is

Not lying and not laziness. It is **reporting from the wrong surface**. A green build, a passing test, a log line,
"the code now does X": all true, none of them the thing the user looks at. The user looks at the app on their
phone, the browser tab, the bot's reply, the game viewport. "Works locally" and "should work now" are the same
sentence to them, and both end in "still".

## The three rules

### 1. Name the surface before touching the bug
First line of any fix task, written down:
`Surface: <what the user will look at> · Repro: <the exact action that shows the bug>`
Example: `Surface: iPhone simulator, Today tab, demo profile · Repro: tap the Coach bubble → crash`.
If you cannot name the repro, you cannot claim a fix later. Say so now and ask for the one step that reproduces it.

### 2. Fix-words need a receipt from THAT surface
These words are banned unless the same sentence or the line under it carries a receipt:
**fixed · works now · done · resolved · should work · no longer · verified**

Receipt, one line:
`[verified on: <surface> · <what you observed, concretely> · <how: screenshot path / command + exit code / recording>]`

No receipt possible? Then write:
`Changed, not verified on <surface>. You test: <one step>. Most likely still wrong: <one thing>.`
That sentence is not a failure. It is the honest version, and users do not punish it.

- Compiles ≠ works. Tests green ≠ works. A log line that says "started" ≠ works.
- Simulator ≠ device for anything touching push, Bluetooth, camera, health data, audio routing, app stores.
- Re-reading your own code ≠ running it.
- A screenshot of the right screen in the right state is the best receipt. A screenshot of the launch screen is not.

### 3. The STILL protocol
When the user replies "still", "doesn't work", "same", or sends a screenshot of the old bug:
1. **Do not re-apply the last fix.** The same fix twice is the most expensive move there is. The correction is
   evidence that the diagnosis was wrong, not the patch.
2. **Treat it as a new symptom.** Re-read what the user actually sees, not what you changed. Ask: what single wrong
   assumption makes the old behavior correct? Stale build installed? Wrong device? Cached state? Feature flag?
   Wrong branch? Rank them and check the cheap ones first.
3. **Ask for exactly one discriminating observation** if you need one. "Does the toast show, or nothing at all?"
   beats five questions.
4. **State your confidence** in the new diagnosis (0-100). Under 60: say it is a guess before spending their time.
5. **Never write "fixed" in the reply to a "still".** Write what changed, what you verified on the surface (rule 2),
   and what they should see differently this time.

## Pre-send gate: three questions for every fix message
- Did I write a fix-word? Is the receipt from the screen they will look at?
- Was the thing I verified the same thing they reported, in the same state?
- If this replies to a "still": did I change the diagnosis, or only the patch?

## Worked example
An app built with exit code 0 and 328/328 tests green. The onboarding page "Step 1 of 3" was **blank**: an index
left over from an older ten-page flow read a slot nothing wrote. Green build, green tests, blank screen. It was
caught only because someone took a screenshot of that exact page and looked at it before typing "done". That is
the whole skill in one paragraph.

## Optional: enforce it with a hook
A Stop hook can grep the final assistant message for `\b(fixed|works now|done|resolved)\b` and block unless
`[verified on:` appears. Not installed by this skill: hooks fire in every session, so that is your call.
