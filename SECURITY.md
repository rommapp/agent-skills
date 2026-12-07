## Reporting Security Issues

Thanks for helping make RomM safer for everyone.

If you believe you have found a security vulnerability in these skills, please report it to us through coordinated disclosure. That includes a skill that leads an agent to leak a secret, run untrusted code, skip a security check, or follow instructions planted in a repo, a pull request or a web page.

**Do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or on our public Discord server.**

Instead, use the [vulnerability report form](https://github.com/rommapp/agent-skills/security/advisories/new) on GitHub.

Please include as much of the information listed below as you can to help us better understand and resolve the issue:

- The type of issue (such as secret exposure, prompt injection, or a review step that gets skipped)
- The plugin and skill involved, and the lines of its `SKILL.md`
- The commit of this repo you used
- Your Claude Code version, and any settings or repo overlay needed to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof of concept, such as the prompt or the planted text (if possible)
- Impact of the issue (including how an attacker might exploit the issue)

This information will help us investigate and patch the issue more quickly.
