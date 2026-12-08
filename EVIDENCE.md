# Evidence: what a week of use showed

These rules ran as global instructions for Claude Code (Claude Opus, high effort)
from 2026-11-26 to 2026-12-02, on two projects: an artificial-life simulation
([tesseract-folk](https://github.com/5zorro/tesseract-folk)), much of it run by
unattended hourly sessions, and a desktop business app. Everything below is counted
from the two projects' prediction logs and from a tally kept by a review step. It is
one user, one model, one week: read it as a case study, not a benchmark.

The version used then ended slow thinking with "show me the steps before testing
again". The version in this repository removes that gate. The evidence for that
change is section 3.

## 1. Predictions mostly missed

| Project | Entries | HIT | MISS | Mixed (several claims, some missed) | Open |
|---|---|---|---|---|---|
| Simulation | 45 | 13 | 10 | 19 | 3 |
| Business app | 19 | 3 | 7 | 4 | 5 |

Fewer than a third of the predictions came out clean. That is the expected result,
not a failure: a prediction that is never wrong tests nothing. But it does show how
much of the agent's default work rests on guesses. Without the log, each of those
misses would have been followed by a quick next try.

The most common outcome was **Mixed**: a prediction with several clauses, some right,
some wrong. A mixed result is hard to score, so it rarely counted toward the
"two MISSes" trigger, and the trigger fired later than it should have. Hence the new
rule: one claim per prediction, and a partial result counts as a MISS.

The belief labels didn't separate good guesses from bad ones. In the simulation log,
entries citing measured facts hit 8 of their 14 decided cases, and entries citing the
model's own reasoning hit 9 of 14 (an entry citing both counts in both, and an entry
is "decided" when it came out a clean HIT or MISS). The numbers are small, but a "measured" label on
the premise doesn't make the extrapolation from it any safer.

## 2. Slow thinking worked when it ran

Slow thinking appears in 14 log entries (12 in the simulation, 2 in the app); 10 of
them are full seven-step passes (8 and 2), and the other 4 mention it in passing. Of
the 8 full passes in the simulation:

- **2 found the explanation with their first check.** A population ladder that
  refused to fit one story split into two clean answers once its map separated
  "can't reach food" from "can't find mates", and both checks were answered from runs
  already on disk. Another pass predicted that starting a training ladder where weak
  agents actually die would let selection work; the run beat its target by a wide
  margin (0.82 against at least 0.59).
- **3 reframed the question.** Slow thinking concluded the prediction was trivial, or
  used the wrong measuring stick, and named the relationship that mattered instead.
  No run was spent.
- **1 needed one more round.** Its map listed the right explanation (a network reading
  memory that another network wrote), but the prediction picked a more familiar story
  (the body's hunger) and missed. A plain read of the code then showed the shared
  memory. After a consult with an expert persona, the last attempt hit.
- **2 named a check that was never run.** It was left for the user, and the work moved
  on.

None led to more flailing. In the one second round, the answer was already on the map,
and a lookup would have found it before the run. Hence the new step 6: order checks by
cost, lookups first, and don't favour the branch that makes the best story.

## 3. The hand-off was the bottleneck

In 4 of the 8 full passes, the check that slow thinking had chosen waited for the user.
Two were never run. The user approved the other two, and both settled their question
(the two first-check explanations above). In the clearest case, the user simply saw no reason not to run
them, and both tests were answered from data already saved, in minutes. The gate added a round trip and decided nothing.

The gate made sense as a safety brake while the rules were new. The data says the
brake was in the wrong place: slow thinking itself was reliable, and the expensive
mistakes come from skipping it, not from following it. So in this version the agent
carries on through its own checks, cheapest first. It stops for the user only when a
check is costly or irreversible, when the goal or measuring stick would change, or
after a miss that survives slow thinking.

## 4. A side result: a fresh reviewer runs the code

A review step at the end of each long session had the session's author and a fresh
subagent each review the changes, blind to the other's findings. Over 13 reviews:

| Found by | Real defects |
|---|---|
| Both | 43 |
| Fresh reviewer only | 135 |
| Author only | 46 |
| Author's intent check (code against the user's decisions) | 4 |

False alarms: fresh reviewer 4, author 13. In no review did the author alone find more
than the fresh reviewer alone. The fresh reviewer's notes often say it *ran* or
*reproduced* the problem, while the author mostly reasoned about code it remembered
writing. That is the same pattern as above. Checking beats recalling, and an agent deep
in its own work is the one most likely to guess.

## Changes from the version measured

Besides removing the hand-off gate (section 3) and adding the unattended escalation:
one claim per prediction and partial = MISS (section 1); checks ordered by cost, lookups
first (section 2); "model-generated" added to the belief labels, to match the evidence
ranks; and coding misses now start a log entry, so a streak can be read in coding too.

## What is not shown

- The unattended escalation (a fresh subagent lists the load-bearing assumptions so
  the run can go on) is untested. It was added after this week, on two grounds: the
  stops described in section 3, and the fresh reviewer's record in section 4.
- Preferring a small local model at high temperature over subagents for the web was
  chosen on reasoning (no per-call cost, fresh by construction, temperature control).
  One comparison since, for jokes rather than proxies (joke-web's
  [evidence](https://github.com/5zorro/joke-web/blob/main/evidence/README.md), test 2):
  webs from Haiku subagents at low effort gave as much variety as `gemma4:12b` webs (45
  and 43 distinct premises per 60 jokes), but about 1 Haiku reply in 4 repeated the
  word it was given, so its webs came out smaller (113-114 words against 128), and the
  94 subagents had to be started one by one from the main session. Not yet compared for
  proxy search.
- The "Assumes:" line in each log entry is untested. It was added on reasoning alone:
  it gives the assumption list in the unattended escalation something to read.
- The proxy search has two uses so far (2026-12-06, both inside unattended runs, gemma4 on local Ollama, about 20 s per web). Each search kept
  2 of its 8 starting words after the screen and backtest; the kept proxies' new
  predictions went 4 HIT, 1 MISS, and both searches ended in a decision card. The
  method worked twice, but the credit goes mostly to the agent: **every proxy that
  survived was one of the 8 starting words the agent wrote while knowing the target**,
  and none of about 240 blind words became one. The blind second layer helped by
  naming the mechanism (the agent's labels for both survivors in one search were
  layer-2 words); the third layer drifted into mood words. Open assumption: blinding
  adds little to proxy search. The test that would settle it: on a later search, blind
  the first layer too (or drop layer 3) and compare what survives.

- Whether triggering slow thinking after the *first* miss would do better. Two misses
  is what was measured.
- Whether the rules transfer to other models, other users, or short tasks. Every count
  here comes from long investigations by one user.
- The cost in tokens or time of writing the steps. In these logs a written pass is
  short next to the runs it replaced (minutes against runs of 10 minutes to hours),
  but nobody timed it.
