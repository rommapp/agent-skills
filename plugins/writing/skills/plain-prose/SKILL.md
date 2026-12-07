---
name: plain-prose
description: Make every sentence a reader sees read on the first pass, without the code open. Catches compression rather than AI tells - clipped conditionals ("Unset, keeps the value"), "X, else Y" chains, dropped subjects ("Only the fields sent change"), label fragments where a sentence belongs ("Exact artist."), slash lists, internal slang, crammed clauses, choppy runs, restated context and history words. Covers API descriptions, docstrings, comments, UI strings, error messages and docs pages. Use before opening a PR, when reviewing reader-facing text, or when asked to clean up wording across an area.
---

# Plain prose

Short is good. Clipped is not. A sentence is clipped when the writer dropped the
words a reader needs to parse it: the subject, the verb, the "if", the "or". The
writer still has the code in their head and doesn't notice. The reader has only
the sentence.

The test for every sentence: **would someone reading the API docs, the UI, the
docs page or the file cold understand it on the first pass?** If they'd have to
reread it or open the code, rewrite it.

`writing:humanizer` looks for AI tells. This skill looks for compression. A string can
pass one and fail the other, so run both: this one first, then `humanizer`.

**Repo overlay.** If the repo has its own `plain-prose` skill under
`.claude/skills/`, or a house style skill for its docs (such as `docs-style`),
read it too. It carries the house rules this file
can't: product terms, a tool that extracts the prose, which surfaces are
sentences and which are labels. Where the two disagree, the repo's wins.

Every rule has the same limit: never drop or add a fact, and never change code,
inline code, paths, env vars, link targets, anchors or table values. Each edit
should read better _and_ say the same thing.

## Where it applies

| Surface                                                 | Sentence or label?                                                                                                                                                                                              |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Route and schema docstrings, parameter descriptions     | Sentences. They're the public API docs.                                                                                                                                                                         |
| Raised error messages, HTTP error details, log messages | Sentences.                                                                                                                                                                                                      |
| Docstrings and comments                                 | Sentences, kept to one or two lines. Fix clipping with whole words, then cut content if it no longer fits.                                                                                                      |
| Docs pages and READMEs                                  | Sentences, except in table cells, glossary entries, colon-introduced lists and tight numbered steps.                                                                                                            |
| UI strings in the source locale                         | Labels are fragments by design: buttons, titles, menu items, column headers, chips. Text that ends in a period, and descriptions, hints, help, tooltips, empty states, errors and confirmations, are sentences. |

Leave alone: identifiers and code in backticks, lint and type directives,
commented-out code, provider text quoted verbatim, test fixtures, translated
locales (the source locale is the one to edit), and generated files, which you
regenerate instead.

## What to fix

**1. Clipped conditionals.** A state word, a comma, then the result.

- "Unset keeps the current value." becomes "Leave it out to keep the current value."
- "Left out, the push expects..." becomes "If left out, the server uses..."
- "Off, the chevron only keeps its..." becomes "When it is off, the chevron..."

**2. "X, else Y" chains.**

- "The device to clear, else the client token's." becomes "The device to clear. Defaults to the client token's device."
- "the latest save's screenshot, else the title screen, else the first gameplay screenshot" becomes "the screenshot of the latest save, or else the title screen, or else the first gameplay screenshot"

**3. A missing subject, object or verb.**

- "Update a device. Only the fields sent change." becomes "Update a device. Fields left out of the request keep their current values."
- "No hash returns 400" becomes "Returns 400 if no hash is given"
- "Needs `device_id`." becomes "Requires `device_id`."

**4. A label where a sentence belongs.** Mostly field and parameter descriptions.

- "Exact artist." becomes "Only tracks by this artist, matched exactly."
- "Page size limit" becomes "The maximum number of items per page."
- "asc or desc." becomes "The sort direction, `asc` or `desc`."
- "Rom internal id." becomes "The ID of the rom."

**5. Slash lists in prose.** "title/artist/album/duration" becomes "`title`,
`artist`, `album` or `duration`" for values, or "title, artist or album" for
words. Use "or" when the reader picks one. Paths, MIME types, `and/or` and table
headers stay.

**6. Internal slang.** Words that mean something only inside the code: "the
row" (say what it is), "picks", "comes free" ("is filled in at no extra cost"),
"the named device" ("the device given in `device_id`"), "minus any" ("excluding
any"), "a stale device" ("a device with an outdated copy"), "the watcher" ("the
file watcher").

**7. Verb-free noun stacks.** "Platform-native identity, e.g. SLUS-20152."
becomes "The game's ID on its own platform, such as `SLUS-20152`." Write "such
as" instead of "e.g." in prose.

**8. Pronouns with two candidates.** "It looks up the title when no name is
given." Does "it" mean the barcode or the server? Write "The barcode of a
physical game, used to look up its title when no name is given."

**9. Restated context.** Cut phrases that repeat the page title, the heading, a
list's lead-in, a table header or the sentence just before. Under "A bound token
can:", the bullet "A bound token can read its own device's play sessions"
becomes "It can read its own device's play sessions". When trimming around a
link, keep the link and make its text the noun that's left. Keep a repeat when
cutting it would make the sentence ambiguous.

**10. Crammed clauses.** Put the subject before its verb, and don't leave a long
subject stranded inside a "which" clause. "which an upgrade from a release
before permission groups also uses" becomes "which are also used by an upgrade
from a release before permission groups".

**11. Choppy runs.** When a sentence is followed by one to three short ones that
only qualify it, merge them with a comma, "with", "and", "so" or "which".
"Kept for 90 days by default. A scheduled cleanup runs daily..." becomes "Kept
for 90 days by default, and a scheduled cleanup deletes older ones daily...".
Stranded fragments (". Useful for X.", ". Requires X.") fold into the sentence
before them. Don't merge sentences that make separate points, and keep
sentences under about 40 words.

**12. History words.** Text describes how things work now. "Now", "no longer",
"used to", "before 2.3" and "was renamed from" belong only in changelogs,
release notes and upgrade guides. "An invalid token no longer returns a `500`"
becomes "An invalid token leaves the request unauthenticated".

**13. Em dashes.** Use a period, a comma, a colon, parentheses or a linking word
("and", "but", "so", "because"). This doesn't apply to code, URLs, or an em dash
string literal used as an empty-value glyph.

**14. The product name as a filler subject.** Every page and string is about the
product, so "The app keeps an inbox for each user" just names the obvious actor.
Lead with the thing acted on: "Each user has an inbox". Keep the name when it
tells the product apart from another actor in the same passage (a provider, a
browser, a device app).

Keep a short sentence when it's complete: "Delete a device." is fine. Fixing a
clipped sentence can make it longer, so check it against rule 11 afterwards.

## One phrasing per idea

API and UI text repeat the same ideas. Use the same words each time, and when
the repo has a phrasing table of its own, use that one.

| Idea                  | Phrasing                                                   |
| --------------------- | ---------------------------------------------------------- |
| An ID parameter       | The ID of the rom.                                         |
| An optional parameter | If left out, ... / Leave it out to keep the current value. |
| A partial update      | Fields left out of the request keep their current values.  |
| A default             | Defaults to 50.                                            |
| A filter              | Only tracks from this year or later.                       |
| A request boolean     | Whether to include each rom's `files`.                     |
| A response boolean    | True when at least one provider has matched the rom.       |
| A nullable field      | Null when `with_total` is false.                           |
| An example            | such as `snes` (not "e.g.")                                |

## How to run it

**1. Find the prose.** If the repo's overlay names an extractor or a lint rule
for prose, run it first and fix what it flags. Otherwise sweep the lines the
change adds:

```bash
DEFAULT="$(git remote show origin | sed -n 's/.*HEAD branch: //p')"
BASE="$(git merge-base "origin/$DEFAULT" HEAD)"
added() { git diff "$BASE" -- "$@" | grep '^+[^+]'; }
added . | grep -nE '—'                                     # em dashes (code is exempt)
added . | grep -nE ', else |\be\.g\.'                      # else chains and e.g.
added . | grep -nE ' [a-z]+/[a-z]+(/[a-z]+)* '             # slash lists (paths are fine)
added . | grep -nE '\b([Nn]o longer|used to (be|have|allow|return|send)|now [a-z]+s)\b'   # history words
```

The sweeps only point at lines. Read every comment, docstring, description,
error message, UI string and paragraph the change adds against "What to fix".

**2. Review.** Up to about 150 units, do it yourself. Beyond that, split them
into batches of about 100 by file, and give each batch to a subagent with this
file's rules and the instruction to return only the units that need a change,
as path, line, old text and new text. A subagent proposes, and you apply and
check, because it can't see the other batches and drifts from the phrasing
table.

**3. Apply.** Edit the source, never an extract. Then regenerate anything
derived from the text you changed (API types from docstrings, translations from
the source locale), and run the repo's formatter and linter.

**4. Run `humanizer`** over the same prose.

For a codebase-wide pass, go one area at a time (a router, a component folder, a
locale file, a docs section), one PR each, so a reviewer can read the rewrites.
