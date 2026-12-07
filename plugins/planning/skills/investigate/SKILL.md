---
name: investigate
description: Turn a rough goal into a fully scoped, edge-case-complete plan that is safe to hand off for execution. Use when the user says /investigate "<goal>" or wants to scope wide-spanning work before building. Interview-first, and routed through the repo's coupling map when it has one, so no location that must change in lockstep is silently missed.
argument-hint: '"<rough goal and context>"'
---

# Investigate

Bridges rough ideation to confident execution. The user brings a goal. This
skill pins down every decision the codebase's coupling forces, then either hands
off to autonomous agents or drops into a guided walkthrough, depending on risk.

**Repo overlay.** Read the repo's `AGENTS.md` (or `CLAUDE.md`) first, and its own
`investigate` skill under `.claude/skills/` if it has one. The overlay names:

- the **coupling map**: per change axis, the files that move in lockstep, the
  decisions only a human can settle, the facts to go find, the proof
  obligations, and the routing flag;
- the **red zones**: areas that need the maintainer before any work starts;
- the **registries** that are the authority for lists of literals (platforms,
  extensions, scopes, setting keys);
- the source root to search.

Where the overlay and this file disagree, the overlay wins. A repo with no
coupling map still works: the scout builds a lightweight one for the axes the
goal touches, and the handoff suggests saving it.

## State machine

```
/investigate "goal"
   |
   v
[0] VET  (inline, no agents yet)
   |   restate and classify the ask; read AGENTS.md and the coupling map FIRST;
   |   take ambiguities and decision forks to the user BEFORE spawning anything;
   |   output: a pointed scout brief (targets, axes, known context)
   v
[1] SCOUT  (read-only agent)
   |   route the goal to the change axes it touches;
   |   pull each axis's lockstep set, grill questions, proof obligations, routing flag
   v
[1b] CONTACT SCOPING  (before any edit)
   |   enumerate every reader of every symbol the plan changes
   v
[2] GRILL  (back to the user)
   |   ask ONLY decisions the codebase can't answer; never ask facts
   v
[3] RESOLVE LOOSE ENDS  (read-only agents)
   |   chase the facts the answers exposed; settle anything code can settle
   v
[4] READINESS GATE
   |-- not ready --------------------------------> back to [2]
   |-- ready + walkthrough-forced or complex -----> guided walkthrough
   `-- ready + bounded ---------------------------> execution agents
```

## [0] Vet, before any agent spends a token

A primitive ask ("I want to add X") gets scrutinized before discovery fans out,
so discovery starts from solid ground and stays cheap:

1. Restate the ask in one sentence and classify it: new feature, enhancement,
   fix, or might-already-exist. If it might already exist, check first.
2. Consult the maps before exploring: `AGENTS.md`, the architecture docs it
   links, and the coupling map. List candidate axes and pointed targets. Broad
   exploration is a last resort for where the maps are silent: the maps exist
   so scouts start from them, not from a tree crawl.
3. A red-zone hit means stop and take it to the user before any work proceeds.
4. Ambiguities and obvious decision forks in the ask itself (not code facts) go
   to the user now, before scouting. A scout brief built on a misreading wastes
   the whole pass.
5. Output a narrowed scout brief: named targets, candidate axes, known context
   (recent commits, earlier decisions), and the specific questions the scout
   must answer. No "map the whole subsystem" briefs when three files are already
   known.

## [1] Scout

Spawn one read-only scout agent with the vet brief, or do it inline for a narrow
goal. Work out which axes the goal touches. A goal usually spans more than one
(for example, "add a setting that changes how saves restore" is settings plus
save sync). Collect the union of lockstep files, grill questions and proof
obligations, and the strictest routing flag.

## [1b] Contact scoping, before any edit

The lockstep list says which files move. This step says who reads what you're
about to change. Both run before the first edit: discovering contact afterwards
is how a change ships with most of its consequences unreported.

For every symbol the plan will change, enumerate its readers first:

```bash
rg -n "symbolName\(" <source root>
```

Four checks:

1. **Widening a predicate isn't a local change.** If a flag, filter or guard
   becomes more permissive, list every consumer and state what each one now
   does. Be exhaustive when any consumer writes or deletes: a permission flag
   flipped for one caller's benefit can widen a delete everywhere else that
   reads it.
2. **Diff a list of literals against its registry before writing it.**
   Extensions, identifiers, slugs, option tokens. A list built from judgement
   instead of the registry is how a valid file type ends up on a delete path.
3. **Establish reachability before building a surface.** Ask who can arrive at
   it. A screen reached only through first-run setup doesn't exist for any
   install that already completed it.
4. **A guard added to one path is unfinished.** Enumerate every other path that
   reaches the same mutation, and say which are covered.

Use ripgrep as the source of truth for usages. Editor "find usages" tools can
duplicate entries and miscount, so treat them as hints and confirm with `rg`.

## [2] Grill, interview-first

Hard rule: ask **decisions**, not **facts**.

- A decision is a fork the code can't resolve: which directory wins, required or
  nullable, what behaviour the setting changes. Ask it.
- A fact is anything discoverable: the current schema version, which handler a
  platform uses, the nearest component to mirror. Go find it. Asking facts is the
  failure mode that makes this skill a chore.

Draw questions from the matched axes' grill lists. Use AskUserQuestion for clean
forks. Don't produce a handoff brief until every coupling decision the goal
touches is resolved.

## [3] Resolve loose ends

The answers expose new facts to verify. Spawn read-only agents to settle them.
If an answer reveals that a new axis is touched, loop back to [2] for that axis's
decisions.

## [4] Readiness gate

Ready means every grill question is answered, every loose end is resolved, and
the proof obligations are concrete. If not, return to [2].

Routing is automatic, and the user may override it in either direction:

- Any matched axis flagged **walkthrough-forced** (typically persistence, sync
  and anything needing live-data proof): a guided walkthrough, where each coupled
  change and its proof is reviewed with the user at a checkpoint.
- Bounded UI, settings or content work: autonomous execution agents.
- Genuinely complex multi-axis work, even when eligible: prefer the walkthrough.

State the routing and the reason, and let the user override before proceeding.

## Handoff brief

Whichever exit, emit a self-contained brief carrying:

1. The goal and the resolved decisions (the grill answers).
2. The lockstep edit list (the union of the matched axes' coupling sets): every
   file that must move.
3. The contact set from [1b]: every reader of every symbol the plan changes, and
   for each, whether the change alters what it does. A consumer that writes or
   deletes is named explicitly, or the brief isn't ready.
4. The proof obligations: the verification the run must pass before claiming
   done, copied from the matched axes. "Done" means proven, not compiled.

On the autonomous exit, execution agents must report each proof obligation as
met or unmet, not just "finished". When the repo has no coupling map, attach the
one the scout built and suggest committing it where the overlay would point.
