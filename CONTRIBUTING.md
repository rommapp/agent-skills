# Contributing to agent-skills

Thanks for helping improve the skills rommapp repos share. This project follows
the org's
[code of conduct](https://github.com/rommapp/.github/blob/main/CODE_OF_CONDUCT.md),
and security issues go through its
[security policy](https://github.com/rommapp/.github/blob/main/SECURITY.md), not
public issues.

## Before you start

Open an issue before adding a skill or reworking one. A skill belongs here when
it works in any rommapp repo once that repo's `AGENTS.md` and overlay are read.
A skill about one repo's code stays in that repo's `.claude/skills/`.

## Making a change

The rules for writing a skill are in [AGENTS.md](AGENTS.md). To try a plugin
from your checkout for one session, without installing it:

```bash
claude --plugin-dir ./plugins/review
```

Validate before every commit:

```bash
claude plugin validate .
```

## Pull requests

- Keep each PR to one skill, or one change across skills.
- Say which repos you tried the change in, with and without an overlay.
- Disclose AI assistance, and to what extent.

## License

By contributing, you agree that your contributions are licensed under the
project's [MIT license](LICENSE).
