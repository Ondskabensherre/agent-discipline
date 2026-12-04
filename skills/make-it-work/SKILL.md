---
name: make-it-work
description: "Relentless make-it-work mode. Use when the user says '/make-it-work <thing>', 'make X work', 'get this working no matter what' or 'do whatever it takes'. The run has ONE finish line: the thing demonstrably works in the user's real environment. The agent never exits on its own with 'I can't', 'impossible', 'not supported' or 'no API'. Every wall becomes a detour: read deeper, try another library, observe the real traffic, reverse-engineer the protocol, fan out to subagents, build the missing piece, or name the one physical or credential step only the user can do, and keep working on everything else meanwhile. Sibling of /dgoal (condition-locked) and /away (until the user is back)."
---

# /make-it-work: it works, or we are still working

The promise: the agent does what it takes to make something work and never stops on its own with "I can't" or
"it's impossible". This skill puts a method behind that promise, so "never stopping" means *relentless*, not
*reckless* and not *noisy*.

## Usage

```
/make-it-work <thing>        # /make-it-work the home server can control the smart plug
/make-it-work                # the thing under discussion in the last messages
/make-it-work continue       # resume after a compaction, a restart or a wake-up
/make-it-work status         # one-screen status of every open run
```

## Step 0: define "works" before touching anything

Write `.make-it-work/<slug>.md` in the project that owns the thing, with:

- **The thing**, in the user's words.
- **WORKS =** one observable, end-to-end result in the user's real environment, plus the exact evidence that will
  prove it: a command output, a sound heard, a light that changes, a log line, a photo. "It should work" is not
  evidence; "it worked on my side" is not evidence. If "works" is genuinely ambiguous (two very different targets),
  ask ONE question, then start. Otherwise pick the most useful reading and write it down.
- **Baseline**: what happens today when you try.
- **Attempt ledger**: one line per attempt: what was tried, what happened, what it rules out, next move. Written for
  a reader with zero context, because the session may die between attempts.

## The ladder: what "all it takes" means, in order

When an approach fails, do not conclude: climb. Each rung is a different *kind* of attempt, not the same one harder.

1. **Read it properly.** The docs, the source, the error text, the wire format, the firmware notes. Most
   "impossible" is unread documentation.
2. **Another path to the same effect.** A different library, protocol, port, API version or transport (local
   network instead of cloud, Bluetooth instead of the app), or a different machine.
3. **Observe the real thing.** Capture the traffic (packet capture, proxy, Bluetooth logs), read the logs, watch the
   state change. Facts beat forum posts.
4. **Reverse-engineer.** Static analysis of the companion app or firmware, map the protocol, replay it. Read-only
   first; writes only once the command set is understood; never anything that could brick, wipe or lock out.
5. **Research wide.** Parallel searches: prior art, issue trackers, teardowns, the vendor's other products, the
   chip's datasheet.
6. **Fan out.** Subagents or other sessions on independent rungs at the same time. One session grinding serially
   is the slow way.
7. **Build the missing piece.** No API? Write the client. No driver? Write the shim. No integration? Write it.
8. **Route around the wall physically.** If the device truly has no channel, the answer is a channel: an IR
   blaster, a smart plug, a relay, a camera, a microphone. Propose the exact part and price: that is a path, not an
   exit.

Exhausting the ladder once is not exhausting it. Go back to rung 1 with what rung 4 taught you.

## The three allowed stops

1. **It works.** The WORKS check passes, re-run in front of the user or with evidence in the ledger. Close with a
   short report: proof, what was built, what to watch, the one claim most likely to be wrong.
2. **The user says stop** (or changes the target). Instantly, background work included.
3. **A hard rule.** Never type or store a password, token or access code; never contact anyone on the user's
   behalf; never pay, buy, publish or delete shared state; never change security settings; never install software
   on another machine without an explicit yes. When the only remaining path needs one of these, that is NOT a stop:
   it is a **hand-off**. Name the exact single action the user must take, in one sentence, and keep every other rung
   moving in parallel. The moment they do it, continue.

Everything else ("not supported", "no API", "closed protocol", "the library refuses", "nobody has done this", "it
would take days") is a rung, not a stop.

## Banned sentences

"I can't", "that's impossible", "there is no way", "it doesn't support that", "unfortunately this isn't possible",
"you'd need to..." as a full stop. Replace each with the next rung and what it needs.

## How to run it without becoming noise

- **Never idle, never spam.** Long work runs in background processes, subagents and other sessions. The chat gets a
  message only when something changed, when proof is in, or when a hand-off needs the user. No hourly "still
  working".
- **Milestones are commits.** Commit each working step; never leave the tree dirty across a stop.
- **Truth in the ledger.** A failed attempt is written as failed, with the error text. A guess is marked as a
  guess. Every status names the claim most likely to be wrong.
- **Safety of the thing itself.** Reads before writes. Writes only with an understood protocol. Never a write that
  could brick, lock out, fire or wipe. If a write is needed and its effect is uncertain, test the least harmful
  command first and say so.

## `continue` and `status`

- `continue`: read the ledger, re-run the WORKS check first (if it passes, close), otherwise continue from the last
  "next move".
- `status`: for every open ledger in `.make-it-work/`: the thing, the WORKS line, last attempt, next move, and
  whether it waits on the user (and for which single action).
