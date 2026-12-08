# Agent conventions

Working rules for anyone changing this repo, human or coding agent.

- The maintainer (5zorro) does all git pushes. Agents may commit locally.
- No Co-Authored-By or other AI attribution lines in commits or PRs.

## What this is

Plain-text instructions for coding and research agents (`slow-thinking.md`), plus the
evidence behind them (`EVIDENCE.md`). There is no code.

## Rules

1. **One home per rule.** The rules live only in `slow-thinking.md`. The README
   summarises them and links there; it never restates them in full. One exception:
   the blinded association web the proxy search uses is defined in joke-web's skill
   (Step 2), and `slow-thinking.md` points there.
2. **Evidence before changes.** A change to a rule says what observation prompted it,
   in `EVIDENCE.md` or the commit message. A rule changed on reasoning alone is marked
   as untested.
3. **Honest scope.** The evidence is a case study (one user, one model, one week). Don't
   write it up as a general result.
4. **No private material.** Counts and short paraphrases from private logs are fine;
   their text, file names, and anything about the maintainer's work or identity are not.
