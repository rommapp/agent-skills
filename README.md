# agent-skills

Shared [Claude Code](https://code.claude.com) skills for rommapp repositories,
published as the `rommapp-skills` plugin marketplace. Each repo keeps the skills
that are about its own code, and pulls the ones that work anywhere from here.

## Plugins

| Plugin     | Skill                 | What it does                                                                                                                                                                   |
| ---------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `review`   | `security-audit`      | Audits a diff or a release range for malicious changes and security regressions, with a direct pass and a fanned-out deep review.                                              |
|            | `pr-ready`            | Runs the pre-submit gauntlet (security audit, code review, simplify, polish, prose) in parallel over one range. Run by the user.                                               |
|            | `code-polish`         | The before-handoff pass: comment discipline, one home per value, names, typed tests, the verification gate, and what the PR description owes a reviewer.                       |
|            | `address-bot-reviews` | Triages review-bot threads on a PR, fixes what holds up, replies on every thread and resolves it. Run by the user.                                                             |
| `writing`  | `plain-prose`         | Catches compressed prose: clipped conditionals, "else" chains, dropped subjects, slash lists, crammed clauses, history words.                                                  |
|            | `humanizer`           | Removes AI writing tells. Vendored unmodified from [blader/humanizer](https://github.com/blader/humanizer).                                                                    |
| `design`   | `design-direction`    | Design judgment inside an existing design system: two modes, the constraints, and an audit, plan, critique, build, verify loop.                                                |
|            | `ui-smells`           | Audits a UI for the generic patterns machine-made interfaces fall into. Restated from birep's [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb). |
| `planning` | `investigate`         | Interview-first scoping of wide changes through the repo's coupling map, ending in a handoff brief with proof obligations.                                                     |
|            | `knowledge-base`      | Reads Greptile's knowledge base for the current repo, and treats it as a lead to verify.                                                                                       |

Plugin skills are namespaced: `/review:security-audit`, `/writing:plain-prose`.

## Use it in a repo

Add the marketplace and the plugins the repo wants to its
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "rommapp-skills": {
      "source": { "source": "github", "repo": "rommapp/agent-skills" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "review@rommapp-skills": true,
    "writing@rommapp-skills": true
  }
}
```

Claude Code registers the marketplace once a contributor trusts the folder.
Trust doesn't install anything, so each contributor runs this once per plugin
the repo enables:

```bash
claude plugin install review@rommapp-skills --scope project
```

To use the skills everywhere on your own machine instead:

```bash
claude plugin marketplace add rommapp/agent-skills
```

```bash
claude plugin install review@rommapp-skills
```

## Repo overlays

The skills here are generic. Each one starts by reading the repo's `AGENTS.md`
(or `CLAUDE.md`), and, when the repo has a local skill with the same short name
under `.claude/skills/`, that skill too. The local skill is the **overlay**: it
carries what a generic skill can't know (commands, paths, product terms,
examples) and wins where the two disagree.

Write an overlay only when the repo has something to add. It opens by pointing
at the org skill, then lists only what's different:

```markdown
---
name: plain-prose
description: <the repo's trigger, which can stay as it was>
---

# Plain prose: RomM overlay

Apply `writing:plain-prose` first. This file adds RomM's surfaces, tooling and
phrasing, and wins where the two disagree.
```

## Updates

Plugins carry no `version`, so every commit to `main` is a new version, and
repos with `autoUpdate` pick it up in the background. Contributors without it
run `/plugin marketplace update rommapp-skills`.

## License

[MIT](LICENSE). `humanizer` keeps its upstream MIT license in its own folder.

## Contributing

See [AGENTS.md](AGENTS.md). Validate before every commit:

```bash
claude plugin validate .
```
