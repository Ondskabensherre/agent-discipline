# agent-discipline

**Six Claude Code skills that fix the ways AI coding agents actually fail.**

These came from real use: hundreds of sessions, and one developer counting what they had to correct most. The top
of that list was not "the code was wrong". It was "you said it was fixed, and it wasn't".

| Skill | The failure it stops | What it does |
|---|---|---|
| [`never-say-fixed`](skills/never-say-fixed/SKILL.md) | "Fixed!" → "still broken" | No "fixed", "done" or "works" without a receipt from the screen the user looks at. A repeated "still" is a new symptom, never a retry. |
| [`think-hard`](skills/think-hard/SKILL.md) | The first idea ships because it felt good | Predict the user's complaint, generate wide, kill hard, attack the survivor. Ends with an honest verdict: *I understand this now* (with what changed) or *that was a waste of tokens*. |
| [`think-hard-lite`](skills/think-hard-lite/SKILL.md) | Same, in subagents | The same loop at 1/5 the tokens, plus an attacker mode that reviews another agent's draft without its context. |
| [`dgoal`](skills/dgoal/SKILL.md) | "Done" means whatever the agent felt like | Locks a checkable finish line, works in committed milestones, and only exits when the check passes or you say stop. |
| [`away`](skills/away/SKILL.md) | You leave and the agent stops after 5 minutes | Keeps working while you're gone, survives session limits, and leaves a hand-off report that leads with what is still broken. |
| [`make-it-work`](skills/make-it-work/SKILL.md) | "Unfortunately this isn't possible" | Bans giving up. Every wall is a rung on a ladder: read deeper, another path, observe, reverse-engineer, fan out, build it. Credentials and payments become a one-line hand-off, never an exit. |

## Install

As a plugin, inside Claude Code:

```
/plugin marketplace add Ondskabensherre/agent-discipline
/plugin install agent-discipline@ondskabensherre
```

Or copy single skills by hand:

```bash
git clone https://github.com/Ondskabensherre/agent-discipline
cp -r agent-discipline/skills/never-say-fixed ~/.claude/skills/
```

## What they have in common

- **Proof over confidence.** A claim needs evidence from the surface the user will judge on. A green build is not
  that surface.
- **Honest exits.** Every skill has a way to say "this did not work" or "this was a waste" that costs nothing to
  admit, so the agent has no reason to fake success.
- **Guardrails when you're not watching.** The autonomous skills never push, publish, pay, delete shared state or
  touch credentials on their own. They queue it with a rollback and wait for you.
- **Written for the next session.** Runs keep their state in small files (`.dgoal/`, `.away/`, `.make-it-work/`), so
  a compaction or a crash does not lose the thread.

## Make them yours

`think-hard` has a Calibration section. Paste 3-5 real complaints from your own history there, verbatim. The
attacker round then speaks your language instead of a polite generic critic's, and that is where most of the value
comes from.

## License

MIT
