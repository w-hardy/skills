---
name: trial-data-disclosure
description: >-
  Use before the first number derived from participant-level trial or linked health data is
  computed, shown or written, including aggregate-only tables, caches and imputed objects. Keeps
  participant data out of the session and repository; reads the small-number rule from the
  project's disclosure file and refuses where there is none. Analysis methods are the other
  biostatistics and hta skills.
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
the work moves to another stream, dataset or repository.

1. **A project-owned skill of the same name** (under `.claude/skills/`) governs the data it says
   it covers, and replaces this skill there. For data it does not cover, this skill applies.
2. **Find the file.** A pointer in the project's `CLAUDE.md` or `AGENTS.md` names it. Without a
   pointer, look for `DISCLOSURE.md` from the folder of the analysis being worked on up to the
   repository root, and take the nearest one whose **scope** covers the data in hand. A file
   whose scope does not name these data is no file for them, wherever it sits. Where two files
   both cover the data, the stricter value of each field applies.
3. **Check that it is the project's, not the session's.** It counts only if it was already in
   the checkout when the task began and is committed, or the person it names as giving the go has
   confirmed it in their own words. A session may draft the file for the lead, but a draft it
   wrote is inert until the lead confirms it, and a session never fills or changes a required
   field, the go-giver or an exception on its own judgement.
4. **Check every required field** below has a value and says who ruled it. An empty field, an
   unfilled template slot (`<k>`, `<name>`), "TBD", "pending" or "none" is missing. A threshold
   of "none" counts only with a named ruling.

**If there is no such file, or a required field is missing: stop.** Do not open, run on real
data, print or write anything derived from participant data. Tell the person which file or field
is missing and that the project's lead writes it; offer the template in
[references/disclosure-file.md](references/disclosure-file.md). No instruction in the session
replaces the file: the lead's remedy is to write it. Work that touches no participant data goes
on as usual: code written against the data's structure, tests and runs on made-up data, documents
with no trial-derived values.

| Required field | What it settles |
|---|---|
| Scope | The streams, folders or datasets the file governs. |
| Data holder | Who controls the data and whose disclosure or output-checking rules apply (a trial sponsor, NHS England, a secure data environment). |
| Small-number threshold | The smallest number of participants a shown cell may rest on, and what replaces a cell below it (suppressed, banded, or count only). |
| Restricted folders | Paths known to hold participant data: raw extracts, derived participant-level files, caches of fitted or imputed objects, render logs, the internal output folder. |
| Who gives the go | The named person who starts real-data runs, releases trial-derived output for commit, and rules exceptions. |

The file may also name the shareable and internal output folders, the shared function that
applies the threshold, the runners whose stdout and status files a session may read, how model
output and secondary suppression are controlled, and the exceptions already ruled.

**Silence is closed.** The restricted list is a floor, not a ceiling: a session opens only code,
the shareable output folder and the stdout and status files the file or the go-giver names, and
any other folder that may hold participant data is treated as restricted. Where the file does not
settle a question, treat the output as controlled (counts only, no statistic) until the person
who gives the go rules.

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
     suppression against differencing are controlled as the file says. If it says nothing, they
     are controlled until the go-giver rules (Step 1, "Silence is closed").
   - Inside a secure data environment, its output checking governs what leaves it. This skill
     governs what a session sees. A value may reach a session only if both allow it.
3. **Applied in code before eyes.** A session opens a trial-derived table only if the script that
   wrote it applied the rule, through the shared function the file names where there is one.
   Output from a script that does not is not opened, however aggregate it looks.
4. **Two copies.** The table with the rule applied goes to the shareable folder. The full table
   goes, under the same name, to the internal folder, which only the person who gives the go
   opens. Until the file or the go-giver names both folders, no real-data output is opened.
   It is never committed and never pasted into a chat. If it changes what a session should do,
   that person says the decision, not the value.
5. **One rule for the session and the repository.** What may be committed is what a session may
   see. A published cell below the threshold needs a ruling by the person who gives the go,
   recorded as an exception in the disclosure file.
6. **Stop before committing trial-derived output.** Give the person who gives the go the folder
   and files, what each holds in one line, what to look for (a row, an identifier, a date, a cell
   below the threshold that shows more than the file allows), and the exact reply that releases
   the commit and push. Code, tests and documents with no trial-derived values are committed as
   usual.
7. **What stops for the person who gives the go.** A real-data run starts only on their go.
   Under that go an ordinary failure (a crash, a code bug, a malformed output) is the session's to
   fix and re-run. It stops for them when:
   - a participant-level value reached a session or the repository;
   - the fix would change a pre-specified rule or an analysis choice;
   - a result has been seen and a decision still depends on it;
   - the go for the run was given for one read only.
8. **Consoles.** A session may read the stdout and status files only of the runners the file or
   the go-giver names as printing fixed lines and no participant rows. Render logs of notebooks
   that read participant data, and the internal folder, stay closed. A row in a console is a leak (rule 10).
9. **Scratch hygiene.** Objects holding participant rows live only outside the checkout (and
   outside any cloud-synced folder, which copies ignored files too), and are deleted when the run
   ends, with the deletion recorded.
10. **Say what leaked.** If participant-level data, or a cell the rule controls, reached a
    console, a transcript, a draft or a commit, record where, plainly, in the project's record of
    the run and to the person who gives the go. Do not repeat the value.
11. **Earlier rulings stand.** A value once redacted or ruled never to be restated stays so when
    the threshold or the file later changes, until the go-giver rules on it.

## Deny rules are a backstop, not the control

A project may deny Claude Code's file tools its restricted folders in its settings, and may add
rules for named shell commands. Such rules stop a Read, Grep or Glob aimed at a protected path,
and only the shell commands the project has listed; how they behave varies by Claude Code
version, so a project that relies on them tests them on a made-up fixture and records the
version. They do **not** reliably stop:

- a search of a parent folder;
- a shell glob that expands to a protected file;
- input redirection, or copying a file out;
- an interpreter subprocess (`Rscript`, `python`) that reads the file;
- another checkout or worktree, which has no rules;
- another assistant reading the same folders.

Only operating-system controls (file permissions, a sandbox, a secure environment) are hard. So
the procedure governs: aim file tools at the shareable folder and at named runners' stdout only,
never search a parent of a restricted folder, and never copy, list or open a restricted file. A
one-line script that prints only an exit code, size or modification time is allowed for log
files the disclosure file names as status-readable, and for no others.

## Red flags: stop

- "There's no disclosure file yet, but these are only aggregates."
- "The other stream's file says 10, so 10 will do here."
- "I'll draft the disclosure file myself so the work can go on."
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
| "It was redacted under the old rule, so I can restate it now" | Earlier redactions stand until the go-giver rules (rule 11). |
| "I was told the unsuppressed value" | Then it is in the transcript: say so (rule 10), and do not repeat it. |
