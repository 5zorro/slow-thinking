## Predictions and slow thinking

Left alone, a coding or research agent works by guess and check: try a fix, run it,
try another. These rules make it predict before it tests, keep score, and switch to
slow thinking when its predictions keep missing. It then carries the investigation on
itself instead of handing it back to the user.

### Predict before testing

- Before any test, run, or lookup whose result matters, state a prediction:
  "Predict: <result>, because <reason>. Belief from: <measured | primary source |
  expert notes | general knowledge | model-generated>. Wrong if: <observation>."
- One prediction makes one claim. Split a multi-part claim into separate predictions,
  so each gets a clean HIT or MISS. A partial result counts as a MISS.
- Coding: one line in chat; on a MISS, start a log entry for that question, so the
  streak and any slow thinking have a home. Research or any long investigation:
  append every prediction to the project's predictions log, then one line in chat
  pointing to it.
- The log is `predictions.md` at the project root: one entry per prediction (date,
  question, the prediction line, an "Assumes:" line naming the one or two beliefs that
  would flip the prediction if false, then HIT or MISS), newest at the bottom. Create it
  the first time a project needs it. In a public repository, keep it private
  (gitignore it). If the project also writes predictions into its plans, keep doing
  that, and add the log entry with a link: the log is the one place a streak of
  misses can be read, across turns and context compactions.
- After the result, mark HIT or MISS. On a MISS, name the belief it contradicts.
- Before predicting on a question, read that question's recent log entries, so a MISS
  from an earlier turn still counts toward the streak.
- A MISS that reveals surprising behaviour of an outside system (not just a wrong
  guess) becomes a row in the project's gotchas list (`gotchas.md`), with status,
  "Guarded by" and "Found in". The log entry and the row link to each other.

### Slow thinking

Two MISSes in a row on the same question: stop. No third quick fix. Write these seven
steps into the log entry of the second MISS. A skipped step is named, with the reason;
a partial pass is not slow thinking.

1. List every assumption, including the goal, the measuring stick, and the scale.
2. For each miss, name which assumption it contradicts.
3. Scale check: does a total, average, or conservation argument hide a local effect,
   or does a local effect vanish at the larger scale?
4. State what the evidence actually proves versus what it only seems to prove.
5. Find a simpler analogous case where the answer is known; check the model on it.
6. Map the candidate explanations MECE (mutually exclusive, collectively exhaustive):
   name the dimension of each split (scale is often the useful one) and list the empty
   cells. Pick 2-3 competing explanations from different branches, and for each, the
   cheapest check that tells it from the others. **Order the checks by cost: lookups
   first** (read the code, query data already saved, read the docs), new runs after.
   Don't favour the branch that makes the best story; the cheap checks decide.
7. **Carry on.** Run the checks yourself, cheapest first, each with its own prediction.
   Slow thinking may also conclude that the question is badly posed: the prediction is
   trivial, or it uses the wrong measuring stick. Then reframe it, record the old
   prediction and why, and predict the relationship that matters instead.

Stop and hand the decision to the user only when:

- the next check is costly, slow, or irreversible, or outside the task's scope (say what
  it costs and what it would settle);
- slow thinking concludes that the goal or the measuring stick should change (moving
  the goalposts is the user's call: explain the cause first);
- a check after slow thinking also misses. Then run a proxy search (below), and if its
  predictions miss too, consult an expert before one last attempt: the user, or an
  expert persona with researched notes for that field (see "Unknown unknowns"). If the
  last attempt misses too, stop and hand the user a short decision card: the question,
  the options, the measured facts, and what each option would cost.

#### Proxy search (when slow thinking fails)

When a check after slow thinking misses, often nothing in view behaves like the
question. Step 5 looked for an analogous case you already knew; this goes wide to find
one you didn't. Early: two uses so far (see EVIDENCE.md).

Example: in the 1990s, to time a loan for a cell-phone factory, use fax-machine
adoption, an earlier device with the same network effect (each one is worth more as
more people own one) whose adoption curve is on record.

1. **Name the target and its driver:** the quantity or behaviour you can't predict, and
   the mechanism you believe drives it.
2. **Build a blinded association web** around the target. You list about 8 direct
   associations (objects, processes, earlier events, other fields). Each is expanded
   into up to 5 associations, and each of those into up to 2, by **one fresh call per
   word that sees only that word**: not the target, not its siblings (a list of
   siblings gives the topic away), not earlier answers. Blinding keeps the web from
   collapsing back to the obvious. The calls don't need to be smart, only many and
   unprimed: a small local model at high temperature suits them best
   ([joke-web](https://github.com/5zorro/joke-web)'s `scripts/blind_web.py` does this
   with Ollama). Without one, use a fresh subagent per word on the cheapest model at
   low effort (for Claude, Haiku), about 50 of them. The screening below is where the
   thinking goes. In the first two uses, every surviving proxy came from your own 8
   starting words; layer 2 helped name mechanisms and layer 3 mostly drifted (see
   EVIDENCE.md). So screen your starting words as carefully as the web's.
3. **Screen every node.** It is a candidate only if you can name the mechanism it
   shares with the target, its known outcome (in data or a source you can name), and
   where it differs from the target, with the direction each difference should push
   the answer.
4. **Backtest the best 2-3:** would each have predicted a case whose answer is known,
   including the results already logged on this question? Drop those that fail.
5. **Predict from the survivors**, each with its own prediction and log entry, which
   adds: "Proxy: <name>. Shared mechanism: <...>. Known outcome: <source>. Differs:
   <difference → which way it moves the answer>." The shared mechanism goes on the
   "Assumes:" line. When surviving proxies disagree, the spread is the uncertainty: say
   which difference explains it.

If no candidate survives the screen or the backtest, say so in the log and go on to the
next step.

#### When no one is there to ask (unattended runs)

In scheduled or relay work, where sessions run one after another with no user present,
don't stop the run at these points. A run is unattended when its prompt or the
project's instructions say so; without that, assume the user is there. Instead:

- **A miss after slow thinking:** run the proxy search first. If its predictions miss
  too, or no proxy survives, start a fresh general-purpose subagent (never a fork,
  which would inherit your assumptions). Give it the question and the log entries of
  every attempt on it, fast and slow, but not your current favourite explanation. Ask
  it for every load-bearing assumption behind those attempts: what each attempt took
  for granted, which result contradicts it, and which assumptions no attempt has tested
  yet. Write the list into the log. Each later attempt names the assumption it tests,
  so guess and check continues against the list instead of at random. Mark each
  assumption as tested (held or broken) as you go.
- **A costly or irreversible check, or a change of goal or measuring stick:** don't
  take it. Write it up as a decision card for the user, then carry on with the cheaper
  checks or the next work item.
- **The list runs out**, with every assumption tested and the question still open:
  write a decision card and move to the next work item. Only the user stops the run.

If the question has a research literature and no explanation on the map survives its
check, look across fields for one (for example with the `mece-alien-brainstorm` skill,
where installed).

The goal is a model of the key relationships that explains every result so far, not
one passing test. A fix that works without an explanation is reported as unexplained.

### Evidence ranks

- Label each claim: measured (observed in the real world, in data you can name),
  primary source, secondary source, or model-generated (the agent's own reasoning,
  including notes it wrote earlier).
- Only measured and primary-source results count as a test. Model-generated claims stay
  hypotheses until checked, however confident they sound or however often they have
  been repeated.
- A test must be able to come out against the prediction, and its answer must come from
  outside the model.

### Unknown unknowns (practitioner fields)

- Before answering in a practitioner field (farming, hydrology, law, payroll,
  trades...), apply the practitioner test: can you list what a long-time practitioner
  would check first, with a source for each item? If the list is generic, or every
  item rests on general knowledge, say so in one line.
- Also flag it when your reasoning rests on a total, average or conservation law where
  the field talks about local mechanisms; when two or more predictions labelled
  "general knowledge" miss in the same field; or when the user says they don't know
  what they don't know.
- When flagged, suggest in this order: (1) a "what would they ask?" pass: the 10
  questions a practitioner would ask first, each marked answered (with source) or open;
  (2) if several stay open, an expert for that field: a persona plus a notes folder,
  filled once by a research session with mechanisms and relationships and their sources.
  Suggest only; build nothing unasked.
