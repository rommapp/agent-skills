# agent-skills: guide for contributors and agents

This repo is the `rommapp-skills` Claude Code plugin marketplace. It holds the
skills that work in any rommapp repository. A skill about one repo's code stays
in that repo.

## Layout

- `.claude-plugin/marketplace.json` lists the plugins.
- `plugins/<plugin>/.claude-plugin/plugin.json` is each plugin's manifest.
- `plugins/<plugin>/skills/<skill>/SKILL.md` is each skill. Skills are
  discovered from that folder, so a new one needs no manifest entry.

## Rules

- **Generic first.** A skill here names no repo, path or command that only one
  repo has, except as a labelled example. Anything repo-specific belongs in
  that repo's overlay (see the README).
- **Every skill reads the overlay.** It opens by reading the repo's `AGENTS.md`
  (or `CLAUDE.md`) and the local skill of the same short name, which wins where
  the two disagree.
- **Name other skills with their plugin prefix** (`review:code-polish`), since
  a bare name resolves only when a repo happens to have an overlay with it.
- **No em dashes** in prose. Use a comma, a colon, parentheses or a new
  sentence. Code and string literals are exempt.
- **`humanizer` stays byte-identical to upstream.** Update it as its `UPSTREAM`
  file says, and keep house rules out of its folder.
- **Credit what you adapt.** A skill restated from outside work links to it.
- **No `version` in manifests.** Every commit is a new version, which is what
  `autoUpdate` follows.
- **Validate before committing:** `claude plugin validate .` must pass.
- **Disclose AI assistance in the PR**, and to what extent.
