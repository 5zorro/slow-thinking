# slow-thinking

Skill for a LLM to distinguish between fast thinking errors and fast thinking efficiency & expertise.
The LLM will pause and make a prediction before doing a test, if it "MISS"es twice, then it engages
"slow thinking". The human reviewer can then see the areas of genius of the LLM and the areas where
additional guidance needs a human to judge.

Instructions that stop a coding or research agent from working by guess and check.

Left alone, an agent like Claude Code tries a fix, runs it, and tries another: fast
thinking, applied over and over. These rules make it do five things it doesn't do by
default:

1. **Predict before every test that matters**, in one line that names the result, the
   reason, where the belief comes from, and what would prove it wrong.
2. **Keep score** in a `predictions.md` log, so a streak of misses is visible across
   turns and context compactions.
3. **Switch to slow thinking after two misses** on the same question: list the
   assumptions, find what each miss contradicts, check the scale, build a MECE map of
   the explanations, and pick the cheapest check that tells them apart.
4. **Carry on with those checks itself**, lookups before new runs. It stops for the
   user only when a check is costly or irreversible, when the goal or the measuring
   stick would change, or when a miss survives slow thinking. Before that last stop it
   searches for a proxy: an earlier case with the same mechanism and a known outcome,
   found through an association web whose words come from calls that aren't told the
   question.
5. **Keep going when no one is there.** In scheduled tasks or relays of sessions, it
   never stops the run. After a miss that survives slow thinking and a proxy search, a
   fresh subagent lists the load-bearing assumptions behind every attempt so far, and the next
   attempts test them one by one. Decisions only the user can make become written cards
   for later. Say in the prompt that the run is unattended; otherwise the agent assumes
   you are there.

It also ranks evidence (only measured or primary-source results count as a test) and
flags fields where the agent's knowledge is too generic to trust.

The rules are in [`slow-thinking.md`](slow-thinking.md). What a week of real use showed,
and why the last point changed, is in [`EVIDENCE.md`](EVIDENCE.md). In short: fewer than
a third of the agent's predictions came out clean; slow thinking never made things
worse; and the step that waited for the user cost round trips without deciding anything.

## Is this for you?

Decide this when you set it up. Throwing attempts at a problem until one passes works,
and many people are happy with it: when a check takes seconds and the tests can see
the right answer, guess and check is often the fastest way through.

These rules trade some of that speed for a different result. Each attempt becomes a
test of a stated hypothesis, so the agent moves from a stand-in guess that happens to
pass toward a model of what is actually going on. The log also shows where the agent's
knowledge is thin: in the [evidence](EVIDENCE.md), fewer than a third of its predictions came
out clean.

- **Everywhere** (global instructions): research, long investigations, checks that
  are slow or costly, or work where you need to know *why* a fix works.
- **One project** (that project's `CLAUDE.md`): the investigation that keeps going in
  circles, while everything else runs as usual.
- **Not at all**: short tasks with fast, trustworthy tests, where you're happy to let
  the agent iterate.

## Install

The rules are plain instructions, not code. For Claude Code, put them in your global
instructions, `~/.claude/CLAUDE.md`, so they apply in every project:

```bash
git clone https://github.com/5zorro/slow-thinking.git
echo >> ~/.claude/CLAUDE.md && cat slow-thinking/slow-thinking.md >> ~/.claude/CLAUDE.md
```

Run that once: running it again adds a second copy.

Or keep the clone as the source and import it from `CLAUDE.md` with a line like
`@/path/to/slow-thinking/slow-thinking.md`, so `git pull` updates it
(not yet tested with a path that contains spaces). To use the rules
in one project only, put them in that project's `CLAUDE.md` instead.

Other agents that read an instructions file (`AGENTS.md` and similar) can use the same
text.

## Works with

- [mece-alien-brainstorm](https://github.com/5zorro/mece-alien-brainstorm): when no
  explanation on the slow-thinking map survives its check and the question has a
  research literature, the rules point there to look across fields.
- [joke-web](https://github.com/5zorro/joke-web): the home of the blinded association
  web the proxy search builds, used there to produce raw material for comedy, content,
  or a stuck problem.
- [precompact-review](https://github.com/5zorro/precompact-review): a two-reviewer check
  before a long session compacts; it writes the predictions for runs still in progress
  into the same predictions log.

## What this is not

- Not a benchmark. The evidence comes from one user, one model and two projects over one
  week. It says the rules helped there and where they got in the way. It does not say
  how much they help in general.
- Not a replacement for tests. The predictions decide *which* test to run and what its
  result means.

## License

Copyright (C) 2026 5zorro

This work is free software: you can redistribute it and/or modify it under the terms
of the GNU Affero General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version
(`AGPL-3.0-or-later`). See [LICENSE](LICENSE).

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
PURPOSE. See the GNU Affero General Public License for more details.
