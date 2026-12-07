---
name: security-audit
description: Audit a diff (a release tag range or a PR branch) for anything malicious or a serious security regression before shipping or merging. Use when asked to "check this release", "make sure nothing malicious slipped in", "security review this PR", or to vet upstream or contributor changes. Covers supply chain, egress and exfiltration, auth, injection and traversal, CI and infra, and commit provenance, with a fast direct pass plus a fanned-out deep review. Trigger on any "is this change safe?" request over a diff.
---

# Security audit of a diff

Goal: decide whether a set of changes contains anything **malicious** (backdoor,
exfiltration, injection, obfuscated payload, supply-chain tamper) or a serious
security **regression** (a removed auth or ownership check). Assume most of it is
legitimate work. Your job is to find the needle if there is one and give an
**honest verdict**, not a vibe.

**Repo overlay.** Before starting, read the repo's `AGENTS.md` (or `CLAUDE.md`)
and the architecture docs it links, for its auth model: the decorator, helper
or middleware every route must go through, and how it hides resources from
users who can't see them. If the repo has its own `security-audit` skill under
`.claude/skills/`, read it too. Where the two disagree, the repo's wins.

Two speeds, both required for anything non-trivial:

1. **Direct pass** (you, fast): cheap high-signal sweeps that catch the obvious
   and scope the surface.
2. **Fanned-out deep review** (parallel subagents): one per surface, reading the
   actual files, when the diff is large.

Don't skip the direct pass even when delegating. It tells you where the risk
lives and cross-checks the agents.

---

## 1. Establish the range

- Release: previous tag `..` new tag. Confirm the true predecessor with
  `git tag` and the tag dates rather than assuming.
- PR or branch: the merge base with the default branch `..` `HEAD`, not a raw
  `<default>..HEAD`.
- A remote PR you don't have locally: fetch the ref first
  (`git fetch origin pull/<n>/head`) and set `$RANGE` from `FETCH_HEAD`, so
  every sweep runs against it. A bare `gh pr diff <n>` prints the diff but
  leaves `$RANGE` unset, and the `git diff $RANGE` sweeps then fall back to the
  working tree.

```bash
set -eu
DEFAULT="$(git remote show origin | sed -n 's/.*HEAD branch: //p')"
git fetch origin "$DEFAULT"
RANGE="$(git merge-base "origin/$DEFAULT" HEAD)..HEAD"   # or v1.2.0..v1.3.0
git rev-list --count $RANGE           # how many commits
git diff --stat $RANGE | tail -30     # size, and which areas moved
```

Also read the human context (release notes, PR description). New env vars, new
endpoints, new permissions and new dependencies named there tell you what to
scrutinize.

---

## 2. Direct pass: high-signal sweeps

Run these yourself. The single most important signal for "malicious" is
**unexpected outbound destinations**.

**Egress: every new host, IP or domain in added lines.** Exclude lockfiles,
tests and generated code to cut noise:

```bash
git diff $RANGE -- . ':(exclude)*.lock' ':(exclude)*lock.json' ':(exclude)*.sum' \
  ':(exclude)**/test*/**' ':(exclude)**/__generated__/**' \
  | grep -E '^\+' | grep -vE '^\+\+\+' \
  | grep -oiE 'https?://[a-z0-9.:/_-]+' | sed -E 's#https?://##; s#/.*##' \
  | sort | uniq -c | sort -rn
```

Every hostname must resolve to a known provider, the app's own origin, or a
config-example placeholder. An unrecognized domain or a raw IP is the finding,
so chase it.

**Code execution and obfuscation in added lines** (ignore test files):

```bash
git diff $RANGE | grep -E '^\+' | grep -vE '^\+\+\+' \
  | grep -iE 'eval\(|new Function|exec\(|os\.system|subprocess|shell=True|child_process|Runtime\.getRuntime|ProcessBuilder|exec\.Command|Process\.Start|DexClassLoader|atob\(|fromCharCode|base64|pickle\.loads|yaml\.unsafe|innerHTML|v-html|dangerouslySetInnerHTML|document\.write|createElement\(.script'
```

Base64 or hex blobs, `eval(atob(...))` and hand-obfuscated strings mean stop and
dig. For each process-spawning hit, confirm the arguments are a list rather than
a shell string, and that no user-controlled value reaches the command.

**Dependencies and supply chain:**

```bash
git diff $RANGE -- '**/package.json' '**/package-lock.json' '**/pnpm-lock.yaml' '**/yarn.lock' \
  '**/pyproject.toml' '**/uv.lock' '**/poetry.lock' '**/requirements*.txt' \
  '**/go.mod' '**/go.sum' '**/Cargo.toml' '**/Cargo.lock' \
  '**/*.gradle' '**/*.gradle.kts' '**/libs.versions.toml' '**/gradle-wrapper.properties' \
  '**/*.csproj' '**/packages.lock.json' '**/Gemfile.lock'
```

- New dependencies come from the official registry. In lockfile diffs, look for
  `git+` sources, alternate index or registry URLs, and repositories added to a
  Gradle `repositories {}` block. Any of those is a red flag.
- Watch for typosquats (a name one character off a popular package) and
  unexpected new transitive sources.
- A changed `distributionUrl` in `gradle-wrapper.properties`, or a changed
  `gradle-wrapper.jar`, runs on every build. Check both against the official
  release.

**CI and infra.** These run with secrets, so they're a prime exfiltration
vector:

```bash
git diff $RANGE -- .github/ '**/Dockerfile' '**/*entrypoint*.sh' '**/docker-compose*.yml' 'scripts/'
```

Flag: `pull_request_target` (especially with a checkout of PR code), newly
referenced `secrets.*`, `curl | bash` or `wget | sh` to unknown hosts, actions
repinned to a fork or downgraded to a mutable tag, changed package registries or
mirrors, and new privileged or host mounts. SHA-pinned actions are a _good_
sign.

**New binaries and blobs.** Source repos rarely need them:

```bash
git diff --name-status $RANGE | grep -E '^A' \
  | grep -iE '\.(bin|so|dll|dylib|exe|jar|aar|apk|wasm|node|zip|gz|7z|png|jpg|gif|woff2?)$'
```

**Commit provenance:**

```bash
git log --format='%h A:%ae C:%ce %s' $RANGE | sort   # author vs committer per commit
git shortlog -sne $RANGE                              # distinct authors and counts
```

Every author should be a plausible contributor. An author that differs from the
committer, with `noreply@github.com` as committer, is normal for a squash merge
or a bot. An unknown human committer overriding another author's commit is not.

**Reverted fixes, reach and tests**, for each security-sensitive change (auth,
scopes, ownership, file operations, validation):

```bash
git log --oneline -S'<removed line>' "${RANGE#*..}" -- <file>   # which commit added a line the range deletes
git grep -nw '<changed symbol>' "${RANGE#*..}"                   # where it is referenced
git diff --name-only $RANGE | grep -iE 'test|spec'               # tests the range adds or changes
```

- A deleted check that arrived in a fix, a security commit or an advisory is a
  reintroduced bug until proven otherwise.
- Count callers rather than guessing: read the matches, drop definitions,
  imports and comments, then follow aliases. A weakened helper used by 40 routes
  outranks one used by a single route.
- Changed sensitive code with no test covering it is `needs attention`, not
  proof of malice.

---

## 3. Fan out the deep review

Do this for any non-trivial diff. The direct pass only catches what its patterns
match, so a regression that fits no grep still needs eyes on the actual files.
Scale the effort to the diff: a large or sensitive change wants one subagent per
surface, and a small non-trivial diff still gets a file-level read (by you or a
single agent) beyond the sweeps.

Spawn **parallel subagents** in a single message, one per surface. Each reads
the **actual files**, not just the diff, and returns findings ranked by severity
with an explicit `clean`, `needs attention` or `malicious` verdict. Give each the
exact `$RANGE`, a scoped file glob, and the auth model you read in the repo's
docs.

Typical split, adjusted to the stack:

- **Server and API.** New or changed routes that skip the repo's auth
  decorator or helper, or weaken a scope, role or ownership check. Removed
  visibility checks. Command or SQL injection. Path traversal in new file
  operations (upload, download and delete are prime). SSRF where a request URL
  is user-influenced. Secret handling.
- **Client.** Off-origin `fetch`, `sendBeacon`, `Image().src` or `WebSocket`.
  Token, cookie or storage reads sent anywhere off-origin. `eval`, `Function`,
  raw HTML injection, dynamic `<script>`. External redirects, iframe `src` and
  `postMessage` trust. On mobile: exported components, intent and deep-link
  handlers, WebView JavaScript bridges, and new permissions in the manifest.
- **Supply chain and provenance.** Dependencies, lockfile sources, CI and
  infra, binaries, and commit authorship (section 2, done thoroughly).

Prompt each agent to assume legitimate until proven otherwise, cite
`file:line`, say concretely whether each concern is **exploitable or benign**,
and not pad the report.

---

## 4. Judge, then give the verdict

For each candidate finding, decide reachability before calling it. Is the input
attacker-controlled, or derived from admin config or the database? Is the
endpoint authenticated and scoped? Does the tainted value actually reach a sink?
A scary-looking sink fed only by trusted server-side data is benign, so say so.
Rank real findings by caller count and test coverage too: wide reach with no
test is the most urgent.

Deliver one consolidated verdict:

- **What you checked and cleared**, grouped by surface, so the reader sees
  coverage and not just a green light.
- **Findings**, ranked by severity, each with `file:line`, what it does, and why
  it is or isn't exploitable.
- **Overall:** `clean`, `needs attention` or `malicious`, plus any non-blocking
  follow-ups (for example, "enable `pinact run --check` in CI").

Be honest about coverage limits. If you checked SHA pins by publisher but didn't
resolve them over the network, or sampled rather than read every file, say so.

## Anti-patterns

- Declaring "clean" from grep alone on a large diff. Grep scopes risk, it
  doesn't clear it. Read the files at the sinks.
- Pasting raw diff dumps or agent transcripts back to the user instead of a
  judged summary.
- Treating a subprocess, `urlopen` or iframe as a finding without tracing
  whether user input reaches it.
- Ignoring CI and infra because "it's not app code". It's where secrets leak.
- Skipping the commit-authorship review. A malicious commit can hide among
  legitimate ones.
