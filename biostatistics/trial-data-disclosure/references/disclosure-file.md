# Disclosure file template

Offer this when a project has no `DISCLOSURE.md`. The project's lead writes it; a session may draft
it, but every value comes from the lead or the data holder's documents, never from a session's
guess. Place it at the root of the stream or analysis whose data it governs (the repository root
when there is one stream), and point to it from the project's `CLAUDE.md`.

Keep it short. It states the project's rule; the general rules stay in the skill.

```markdown
# Disclosure file

Read by the trial-data-disclosure skill. Nothing derived from participant data is shown, written
or committed while a required field below is empty.

## Required

- **Data holder:** <organisation>; its rules: <document, version, date checked>.
- **Small-number threshold:** cells resting on fewer than <k> participants (or on fewer than <k>
  with a non-zero value) are <suppressed | banded as ... | shown as count only>.
  Ruled by <name>, <date>, <where recorded>.
- **Restricted folders:** (paths a session never opens; repository-relative where they are in the
  checkout, absolute where they are not)
  - <raw extracts>
  - <derived participant-level data>
  - <caches of fitted or imputed objects>
  - <render and runner logs of notebooks that read participant data>
  - <the internal output folder>
- **Who gives the go:** <name, role>. Starts real-data runs, releases trial-derived output for
  commit, rules exceptions.

## Optional

- **Output folders:** shareable <path>; internal <path>.
- **Shared function that applies the threshold:** <file and function names>.
- **Model output:** <controlled as ... | not controlled; counts beside it follow the threshold>.
- **Secondary suppression / differencing:** <rule | none>.
- **Exceptions ruled:** <cell, ruling, date>.
- **Deny rules:** <where the file-tool deny rules live and when they were last checked>.
```
