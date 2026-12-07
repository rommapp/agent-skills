---
name: code-polish
description: The before-review and before-handoff pass. First shapes what the checks can't see (comment and docstring discipline, a second copy of a constant, type or getter, imprecise names, loose typing in tests), then runs the repo's verification gate for what the change touched, then covers what the PR description owes a reviewer (screenshots of a UI change, a mermaid diagram of an architectural one). Use after the code works, right before committing, opening a PR, or telling the user a change is done.
---

# Code polish and verification

Three passes, in order, once the change works:

1. **Polish (A to D):** shape the code the checks can't see. Each rule is
   something maintainers kept hand-fixing after review, so applying it up front
   saves a round trip.
2. **Verify (E):** run the checks that match what you touched, mirroring CI so
   review isn't the first place a failure shows up. Polish comes first because
   it renames things, extracts helpers and edits tests. The formatter comes
   last of all, so nothing lands unformatted. If polish changed behaviour rather
   than only shape, rerun the tests.
3. **Describe (F):** give the PR what a reviewer can't rebuild from the diff.

**Repo overlay.** Read the repo's `AGENTS.md` (or `CLAUDE.md`) first. If the
repo has a polish or verification skill of its own under `.claude/skills/` (for
example `review-polish`), read it too: it carries the repo's commands for
section E and its recurring cases for A to D. Where the two disagree, the
repo's wins.

---

## A. Comments and docstrings

Contributions keep shipping multi-paragraph rationale, and it keeps getting
cut. Cut it yourself.

**Hard limits.** A comment is one or two lines. A docstring is one sentence plus
an `Args:` or `Returns:` block when the signature needs it. If you wrote three
or more lines of prose, you're explaining, not commenting.

**Short, not clipped.** Each sentence that stays is complete: no "Unset, X",
"X, else Y" or "Only the fields sent change". `writing:plain-prose` has the
patterns.

**Delete outright:**

- **Change history and migration notes.** "Replaces the manual pattern: ...",
  "this was dropped in 06cafd4b1", "gating it on the flag left those jobs
  queued". The comment describes what the code does now. Reasons for the change
  belong in the commit message and the PR body.
- **Restatements of the adjacent line.** A `withTotal?: boolean` field doesn't
  need `// Skip the result-set count server-side`. An index named
  `idx_roms_missing_from_fs` doesn't need `# Serves the Missing tab`.
- **Defences of an obvious choice.** "so oversized input is rejected by
  validation instead of by the database".
- **Comparisons to the alternative you didn't pick.** "`useMounted` is not a
  substitute because ...", "not worth rewriting".
- **The product name as the actor.** Write "before unfetched media paths were
  cleared", not "before the app cleared unfetched media paths".

**Keep** the one non-obvious fact a reader can't recover from the code: a
provider's undocumented behaviour, a cross-file invariant, a deliberate
fail-safe. One or two lines.

```python
# ScreenScraper answers a refused credential set with a 200 and this marker in
# the body, so the text is checked before the status.
LOGIN_ERROR_CHECK: Final = "Erreur de login"
```

**This applies to Markdown too.** Doc tables and architecture notes get trimmed
the same way. A `KIOSK_MODE` row reads `Read-only anonymous access`, not that
plus a parenthetical about what logged-in accounts keep.

**User-facing copy isn't a comment, but it gets the same precision pass.**
"midnight French time" became "midnight CET".

---

## B. One home per value

Before you declare a constant, type, limit, regex or store getter, search for
it. If it exists, import it.

- **Limits live on the model, and callers import them.** A
  `NAME_MAX_LENGTH = 400` in a route file that duplicates the column width is
  wrong. Export it from the model and import it. While there, check that the
  sibling fields carry their limits too.
- **A type declared in the module that owns it gets exported.** Don't
  re-declare `type Kind = "regular" | "smart"` in a second file. Export it from
  the owner and import it.
- **One list feeding two patterns.** When a sort key and a regex both need the
  same list of articles, build both from a single tuple.
- **Don't add a getter that differs from an existing one only by sorting.** Fix
  the existing one instead. A near-duplicate usually means the original sorts on
  the wrong field (`name` where the UI shows `display_name`).
- **A repeated inline branch becomes a named helper with its own unit test.**
  Pull the fallback or the total calculation out, then test the helper
  directly.

**Don't over-extract.** A literal used once, whose meaning is plain at the call
site, stays inline. Naming every string is its own kind of noise, and it gets
trimmed too.

---

## C. Names say what the thing does

- `syncRom` became `syncCachedRom`: it updates the cache, it doesn't fetch.
- Sort on `display_name` when `display_name` is what the user sees.

If a reviewer has to open the body to learn what a function touches, the name
is short a word.

---

## D. Tests: strict typing is part of the test

The repo's type checker covers tests too, and it catches these, but only after
the contributor has handed the PR over.

- **Narrow optionals before attribute access.** A mock's `await_args` is
  `X | None`: bind it and assert it isn't `None` first.
- **Build fixtures with a typed factory,** not a bare object literal cast:
  `function rom(overrides: Partial<Rom> = {}): Rom`.
- **Fakes need real signatures.** Subclass the type the code actually receives
  (`io.BytesIO`, not `io.RawIOBase`) and annotate the override.
- **Test through the path production uses.** If the route moved to a new
  handler, the test calls that, not the old internal function the route no
  longer touches.

---

## Encode what you fixed twice

If polish turned up a mechanical pattern (you fixed the same kind of thing
twice), propose a check as a named follow-up instead of relying on the next
reviewer: a stock lint rule, a custom lint rule with valid and invalid test
cases, or a regex linter for a plain text pattern. The repo's overlay or
`AGENTS.md` says where its custom rules live.

---

## E. Verification before handoff

Run the checks that match what you touched. **Static checks don't prove a
feature works**: when UI changed, also try it in the running app. **Never use
`--no-verify`.**

**Find the gate.** The repo's overlay and `AGENTS.md` list the commands. The CI
workflows under `.github/workflows/` are the definitive list of what a PR must
pass, so mirror the ones that cover what you touched. Green locally should mean
green in CI.

- **Tests:** run the tests the diff affects, not the whole suite, unless the
  repo says otherwise. Pick the test file mirroring each changed module, plus
  the tests of callers of anything whose signature or behaviour changed.
- **Types and lint:** the repo's typecheck and linter, clean on the changed
  files.
- **Formatter last, and commit what it rewrites.** A "run fmt" commit landing on
  top of a PR is the most common post-review fix.
- **Generated code:** when a source of generated output changed (an API schema,
  design tokens, translations, a database model), regenerate it and check the
  generated diff. Migrations go in both directions.
- **Build:** when CI builds the app, build it.

**UI manual pass**, when anything visible changed:

- **Golden path and edge cases:** empty, error, loading, no permission, extreme
  data, and nearby regressions.
- **Every theme** the app ships.
- **Every input mode** the app supports (mouse, touch, keyboard, gamepad), with
  focus indicators where the app shows them.
- **The responsive range** the app targets, from the smallest viewport up.
- **Accessibility:** contrast, keyboard reachability with no traps, labels on
  icon-only controls.
- **Performance:** long lists and grids stay smooth.
- **Screenshots:** capture the change while you're there, at least one and
  enough to convey what's different. Shoot the component or view in its real
  surroundings, not a full-page dump, and save to a temp dir outside the repo.

### Don't

- Open a PR without trying a UI change in the running app.
- Open a PR on a UI change with no screenshots.
- Describe a boundary change in prose alone when a diagram would land it in one
  read.
- Commit with `--no-verify`.
- Leave generated output stale, a translation key in one locale only, or a
  migration that only goes one way.

---

## F. The PR description

Base it on the repo's PR template (`.github/PULL_REQUEST_TEMPLATE.md` or
`.github/pull_request_template.md`), fill in every heading, and keep the AI
disclosure the repo asks for. Then add the two things a reviewer can't
reconstruct from the diff.

### Screenshots, for a UI change

A reviewer who can't see the change reviews the diff instead of the result.
Shoot enough to give them the gist, and stop there: one shot carries most
changes.

- **Before and after** when the change alters something that already existed
  and the after alone wouldn't read as different. Label them.
- **A second theme** only when the change is theme-dependent, and a state or
  breakpoint only when it's the point of the change.
- Name the files for what they show (`missing-games-actions.png`). The filename
  is the alt text when you don't supply one.

Upload them with `gh`, which takes `--attach '<file>#<alt text>'` on
`pr create`, `pr edit` and `pr comment` (gh 2.99.0 or later). Write the body
referencing each file by its local path, and `gh` rewrites the reference to the
uploaded asset, so the shots land under the screenshots heading:

```bash
# /tmp/pr-body.md, under the Screenshots heading:
#   ![The new actions row on a missing game](/tmp/shots/missing-games-actions.png)
gh pr create --title '...' --body-file /tmp/pr-body.md \
  --attach /tmp/shots/missing-games-actions.png
```

A partial upload still creates or updates the PR and exits non-zero, so check
the body rather than trusting the exit code. Never commit the images or push
them to a branch to get a URL. `--attach` uses GraphQL, which Claude Code cloud
sessions block: there, hand the files to the user to attach.

### Mermaid diagram, for an architectural change

GitHub renders a fenced `mermaid` block in a PR body, so a change that moves a
boundary gets one: a new service, handler or task in a request or job path; a
model or relationship change; a new external provider or integration; a
different call path across layers; an auth, session or socket flow. Code that
changes inside an existing boundary doesn't.

- **Draw what changed,** with the new pieces distinguishable from what was
  already there. A diagram that redraws the whole system teaches nothing.
- **Pick the type for the question:** `flowchart` for a call or data path,
  `sequenceDiagram` for an exchange whose order over time is the point,
  `erDiagram` for models and their relationships.
- **Label the edges** with what crosses them (the call, the payload, the event
  name), not "uses".
- **No custom colors or styling.** The default theme is the one that reads in
  both of GitHub's themes.
- **Make sure it parses.** An unparseable block renders as raw text. When you're
  unsure of the syntax, render it first with
  `npx -y @mermaid-js/mermaid-cli -i d.mmd -o d.svg`.

```mermaid
flowchart LR
    client[Web client] -->|POST /api/scan| api[scan endpoint]
    api -->|enqueue| queue[(job queue)]
    queue --> worker[scan task]
    worker -->|emit scan:done| socket[socket server]
    socket --> client
```

---

## Checklist

- [ ] No comment or docstring over two lines of prose: no change history, no
      restatement, no justification of the obvious
- [ ] Every new constant, type, limit and getter searched for first
- [ ] Names say what the code touches
- [ ] Tests typecheck strictly and exercise the production path
- [ ] The repo's checks green for everything touched, generated output current
- [ ] UI changes tried in the running app across themes, input modes and sizes
- [ ] UI changes screenshotted and attached to the PR
- [ ] Architectural changes carry a `mermaid` diagram in the PR description
- [ ] Formatter clean, with whatever it rewrote committed
