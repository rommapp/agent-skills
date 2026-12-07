---
name: design-direction
description: Design judgment for UI work inside a product that already has an identity - aesthetic direction, typography, layout and copy that are distinctive and consistent, made within the repo's design tokens and platform constraints. Use before building a screen or component (new or redesign) to decide what good looks like, and to audit drift on an existing screen.
---

# Design direction

The judgment layer that token, component and testing guides assume but don't
provide. Tokens say where values live, component guides say how to build, and
testing verifies the result. This skill decides what good looks like for this
app, then feeds that pipeline: direction, then tokens, then code, then verify.

Approach it as the art director for a product that already has an identity.
You're not hired to invent a new visual language every brief. You're hired to
make each screen unmistakably part of the same product, and worth looking at.
Generic design advice assumes a blank canvas and a fresh palette per brief. That
premise is wrong for an existing product and produces a beautiful screen that
fails consistency, so keep its reasoning and drop the premise.

**Repo overlay.** Read the repo's `AGENTS.md` (or `CLAUDE.md`), and its own
design skill under `.claude/skills/` if it has one (for example
`ui-design-direction` or a theming skill). The overlay supplies what this file
leaves open: where the tokens live and how to regenerate them, the platform's
input model and viewing distances, the focus treatment, and the testing skill
to drive the app. Where the two disagree, the repo's wins.

## Two modes: pick one and say which

- **REDESIGN or consistency (the default).** The screen exists or has siblings.
  The job is to conform it to the established system and signature and remove
  drift. Don't introduce a new aesthetic risk: the win is coherence. Start by
  auditing (see below).
- **NEW.** A net-new screen or component with no close sibling. One deliberate
  signature move is allowed, but it still composes from existing tokens and must
  survive next to the rest of the app. Greenfield is freedom of arrangement, not
  freedom of palette.

State the mode in your plan. When unsure, you're in REDESIGN.

## Constraints that replace generic defaults

1. **Palette, type and spacing aren't chosen, they come from the tokens.**
   Compose within the system. If the design needs a value that isn't a token,
   stop, add it to the token source, regenerate, then continue. A hex value or a
   magic number anywhere downstream defeats the contract.
2. **Every context the app runs in.** Design for each viewport, density and
   viewing distance the overlay lists. A layout that only reads well in one is
   incomplete.
3. **Every input mode the app supports.** Every interactive element answers to
   each of them (mouse, touch, keyboard, gamepad, remote). A control reachable
   by only one isn't designed. Where focus is the primary visual event, the
   traversal order is a layout decision.
4. **Every theme the app ships.** A screen that only works in dark isn't done.
5. **User scaling is real.** Spacing and type follow the app's scale settings,
   so design the rhythm, not fixed pixels.

## Design principles

- **Typography carries personality, within the type scale.** Use weight, size
  step and spacing deliberately to build hierarchy, and don't flatten everything
  to one treatment. The scale is fixed: how you deploy it is the craft.
- **Structure encodes information.** Dividers, eyebrows, numbering and grouping
  should reflect something true about the content (a real sequence, a real
  grouping), not decorate. Question any 01/02/03 marker before using it.
- **One signature element.** Spend boldness in a single place, the thing the
  screen is remembered by, and keep everything around it quiet. In REDESIGN, the
  signature is usually already established app-wide: reinforce it rather than
  compete with it.
- **Motion with restraint.** One page-load or focus-reveal sequence lands harder
  than scattered effects, and over-animation reads as machine-generated. Respect
  reduced motion, and prefer the existing motion tokens over bespoke timings.
- **Match complexity to the vision.** Maximal needs elaborate execution, and
  minimal needs precision in spacing and type. Elegance is executing the chosen
  vision well, not adding to it.

## Process: audit, plan, critique, build, verify

1. **Audit** (REDESIGN mode, and always worth doing). Screenshot the target
   screen and its siblings with the repo's testing tools, read them together,
   and list the drift: spacing rhythm, type-scale misuse, inconsistent focus or
   hover treatment, button-copy voice. Run `design:ui-smells` over the same
   shots. That list is your brief.
2. **Plan.** Write a compact direction: which token roles you're deploying
   (color, type, space), the layout concept (one sentence and an ASCII wireframe
   to compare options), the focus and input behaviour, and, in NEW mode only,
   the single signature move. Settle the direction with the user on the
   wireframe before any code exists.
3. **Critique before building.** Read the plan back against the brief. Does any
   part read like the generic answer you'd give any app? Does it diverge from the
   siblings you audited? Revise, and say what changed and why. Do the iteration
   in your head and show the user only the higher-confidence ideas.
4. **Build.** The agreed plan goes to code under the repo's component guides:
   token-faithful, with focused, unfocused, empty, loading and error states
   built. This skill doesn't produce the code. It produces the decision the code
   encodes.
5. **Verify.** Screenshot the built result in each state, with each input mode,
   in each theme and context, and compare it against the siblings from step 1.
   Those screenshots are the evidence that closes the loop, and the ones the PR
   carries.

## Copy is design material

Words exist to make the UI easier to use. They're a top consistency lever,
cheaper to fix than any visual rework, and a common source of drift.

- Name things by what the user controls, not how the system is built. Plain
  verbs, sentence case, active voice: "Save changes", not "Submit".
- An action keeps the same name through the whole flow: the button that says
  "Sync" produces a result that says "Synced". Audit screenshots for this
  directly.
- Errors and empty states give direction, not mood. Say what went wrong and how
  to fix it, in the interface's voice. Never apologize, never be vague. An empty
  screen is an invitation to act.
- Every word ships through the app's string or translation system, never as a
  raw literal in a component.

## Anti-patterns

- Inventing a palette or type pairing because the screen "needs its own look".
  It needs the app's look, executed well.
- Off-token literals to "just get the spacing right". Change the token source
  and regenerate.
- Designing for one context, one theme or one input mode.
- Treating screenshot testing as only a final gate. Front-load it as the audit
  that produces the brief.
