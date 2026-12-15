---
name: trial-data-disclosure
description: >-
  Keep participant-level trial or linked health data out of a session and its repository, showing
  only aggregates that pass the small-number rule in the project's disclosure file. Use before
  computing, printing, reviewing or committing anything derived from such data; refuses where the
  project has no such file. How to analyse the data is for the other biostatistics and hta skills.
---

# Trial-data disclosure

## Overview

Participant-level data never reach a Claude session or the repository. Aggregates do, once a rule
applied in code has controlled the cells that rest on too few participants, and before anyone
looks at them.

This skill holds the rules that are the same in every project. What differs between projects is
read from the project's own **disclosure file**: who holds the data, the small-number threshold,
which folders a session never opens, and who gives the go. The skill does not supply any of these
itself, and it never guesses them.

**Violating the letter of these rules is violating their spirit.**

## Step 1: find the disclosure file, or stop

Do this before the first trial-derived number is computed, shown or written, and again whenever
the work moves to another stream or repository.

1. If the repository has a project-owned skill of the same name (under `.claude/skills/`), that
   skill governs this repository. Follow it instead of this one.
2. Look for a file named `DISCLOSURE.md`. Start in the folder of the analysis or stream being
   worked on and walk up to the repository root; the nearest one governs. A pointer to it in the
   project's `CLAUDE.md` or `AGENTS.md` settles the question if one exists. A disclosure file of
   another stream or another repository never stands in for a missing one.
3. Check that it states every required field in the table below, each with a value and the
   person or document that ruled it. A field that says "TBD", "pending", or names no holder is
   missing.

**If there is no file, or a required field is missing: stop.** Do not open, compute, print or
write anything derived from participant data. Tell the person which file or field is missing and
that the project's lead must write it; [references/disclosure-file.md](references/disclosure-file.md)
is the template to offer. Work that touches no participant data goes on as usual: code and tests
on made-up data, documents with no trial-derived values. A request to "just this once" go ahead
without the file is not a go: the go comes through the file.

| Required field | What it settles |
|---|---|
| Data holder | Who controls the data and whose disclosure or output-checking rules apply (a trial sponsor, NHS England, a secure data environment). |
| Small-number threshold | The smallest number of participants a shown cell may rest on, and what replaces a cell below it (suppressed, banded, or count only). |
| Restricted folders | Every path a session never opens: raw extracts, derived participant-level files, caches of fitted objects holding participant rows, render logs, the internal output folder. |
| Who gives the go | The named person who starts real-data runs, releases trial-derived output for commit, and rules exceptions. |

The file may also say where shareable and internal outputs go, which shared function applies the
threshold, whether model output and secondary suppression are controlled, and the exceptions
already ruled. Where the file is silent on a question, take the stricter reading and ask the
person who gives the go.

## What is protected

- **Participant-level data:** a row, an identifier or participant label, a date, free text, or a
  single imputed value (predictive mean matching imputes a donor's observed value).
- **Not a disclosure matter:** seeing an estimate before the decision that depends on it is
  fixed. That is pre-specification, governed by the analysis plan, not by this skill.

## The rules

1. **Participant-level data stay out.** Out of a session (a console, a message, a file tool) and
   out of every commit, issue and pull request. A private repository is still a third party:
   hold it to the standard of a public artefact.
2. **Aggregates follow the file's threshold, and the unit is the participant, not the row.**
   - A cell rests on the participants who contribute to it. Count participants, not rows,
     episodes or days.
   - A statistic also rests on the contributors with a non-zero value: a mean cost over ten
     participants of whom one has a non-zero cost gives that cost back when multiplied by the
     count. A cell where fewer participants than the threshold have non-zero values is below the
     threshold.
   - Sums, means, medians, quantiles, minima, maxima, shares and counts of events are all cells.
     A minimum or maximum is one participant's value.
   - An aggregate over imputed values follows the same rule.
   - Model output (coefficients, intervals, diagnostics, PSA summaries, ICERs) and secondary
     suppression against differencing are controlled as the file says. If it says nothing, ask.
   - Inside a secure data environment, its output checking governs what leaves it. This skill
     governs what a session sees; neither replaces the other, and the stricter applies.
3. **Applied in code before eyes.** A session opens a trial-derived table only if the script that
   wrote it applied the rule, through the shared function the file names where there is one.
   Output from a script that does not is not opened, however aggregate it looks.
4. **Two copies.** The table with the rule applied goes to a shareable folder. The full table
   goes, under the same name, to an internal folder that only the person who gives the go opens.
   It is never committed and never pasted into a chat. If it changes what a session should do,
   that person says the decision, not the value.
5. **One rule for the session and the repository.** What may be committed is what a session may
   see. A published cell below the threshold needs a ruling by the person who gives the go,
   recorded as an exception in the disclosure file.
6. **Stop before committing trial-derived output.** Give the person who gives the go the folder
   and files, what each holds in one line, what to look for (a row, an identifier, a date, a cell
   below the threshold that shows more than the file allows), and the exact reply that releases
   the commit. Code, tests and documents with no trial-derived values are committed as usual.
7. **What stops for the person who gives the go.** A real-data run starts only on their go.
   Under that go an ordinary failure (a crash, a code bug, a malformed output) is the session's to
   fix and re-run. It stops for them when:
   - a participant-level value reached a session or the repository;
   - the fix would change a pre-specified rule or an analysis choice;
   - a result has been seen and a decision still depends on it;
   - the read was ruled one-off.
8. **Consoles.** A session may read the stdout and status files of runners that print fixed
   lines and no participant rows. Render logs of notebooks that read participant data, and the
   internal folder, stay closed. A row in a console is a leak (rule 10).
9. **Scratch hygiene.** Objects holding participant rows live only outside the checkout (and
   outside any cloud-synced folder, which copies ignored files too), and are deleted when the run
   ends, with the deletion recorded.
10. **Say what leaked.** If participant-level data, or a cell the rule controls, reached a
    console, a transcript, a draft or a commit, record where, plainly, in the run's evidence
    document and to the person who gives the go. Do not repeat the value.

## Deny rules are a backstop, not the control

A project may deny Claude Code's file tools its restricted folders in its settings. Those rules
stop a Read, Grep or Glob aimed at a protected path and shell commands that name one. They do
**not** reliably stop:

- a recursive search of a parent folder;
- a shell glob that expands to a protected file;
- input redirection, or copying a file out;
- an interpreter subprocess (`Rscript`, `python`) that reads the file;
- another checkout or worktree, which has no rules;
- another assistant reading the same folders.

So the procedure governs, not the rules: aim file tools at the shareable folder and at a runner's
stdout only, never search a parent of a restricted folder, and never copy or list a restricted
file. Read a log's exit status or size with a one-line script that prints only that.

## Red flags: stop

- "There's no disclosure file yet, but these are only aggregates."
- "The other stream's file says 10, so 10 will do here."
- "I'll look at the table first, then suppress it."
- "The script doesn't use the shared function, but it only prints aggregates."
- "It's in the internal folder, and I only need one number."
- "Only one participant has a cost here, but the mean is over ten, so it's an aggregate."
- "The fix changes what is estimated, but the run had already failed."

| Excuse | Reality |
|---|---|
| "Aggregate-only means safe" | The rule is applied by the code that writes the table, not by the reader's judgement of it. |
| "No file, so no rule applies" | No file means nothing derived from participant data is shown at all. |
| "Imputed values are not data" | Predictive mean matching imputes donors' observed values. |
| "The run failed, so I need a new go" | An ordinary failure is yours to fix. Only the four stops in rule 7 are theirs. |
| "I was told the unsuppressed value" | Then it is in the transcript: say so (rule 10), and do not repeat it. |
