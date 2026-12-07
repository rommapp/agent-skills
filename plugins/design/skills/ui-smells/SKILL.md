---
name: ui-smells
description: Audit a UI (a screen, component, mockup, screenshot or diff) for the generic patterns machine-made interfaces fall into - decorative monospace eyebrows, copy that leaks the build or the prompt, fake status telemetry, default purple gradients, boxes inside boxes, emoji decoration, marketing copy, and the overcorrected "tasteful" look. Use when building or reviewing UI, especially UI an agent wrote, and as the critique step of design-direction.
---

# UI smells

Every visual element has to earn its place. Borrowing a rule from film, where a
camera move should follow something that matters to the story, an element is
**motivated** when it helps the user see where they are, what state things are
in, or what to do next. Anything that does none of those is noise, however
polished it looks.

Generated UI fails this test in recognizable ways, because a model reaches for
the most common template, gets rewarded for output that looks impressive at a
glance, and can't always tell what it was told apart from what the user needs
to read. The smells below are those failures.

The idea and the catalogue come from birep's
[LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb);
this is a restatement for audits, not a copy.

**Repo overlay.** The repo's design system wins. A gradient, badge or monospace
label that the tokens and the design skill define on purpose is motivated by
definition. Flag only what the system doesn't call for.

## How to run it

1. Look at the real thing: screenshots of the screen in its states, or the
   rendered component. Reading markup alone misses most of these.
2. Walk the eight smells below, then the checklist.
3. Report each hit as smell, element (`file:line` or the place on screen), and
   the fix. Group by smell, most visible first. Say "none found" for a smell you
   checked and cleared, so the reader sees coverage.
4. When asked to fix, apply the fixes within the repo's tokens and copy rules,
   then screenshot again.

## The eight smells

### 1. Monospace eyebrows

Tiny uppercase, letter-spaced monospace labels with numbers, slashes or dots
above headings and cards: a `// STATUS` line, `01 · OVERVIEW` over an H2. They
dress a plain container up as "technical" and say nothing the heading doesn't.

**Instead:** delete the label when the heading already says what the section is.
Keep monospace for real terminal output, code, hashes and serial numbers.

### 2. Context leakage

The interface talks to the user about its own stack, build or brief: "Built
with ...", "processed locally in your browser" on an internal tool, the client's
brief turned into a tagline, a database field name on a button, the server's
state ("not processed yet") presented as if it were the user's.

**Instead:** read every string as the user. If they don't care about the build
tool, the architecture or the prompt, delete it. Name things by what the user
controls.

### 3. Fake telemetry

Pulsing dots and "Live", "Active", "Verified", "Synced" or "System ready" pills
on things that are always in that state: a signed-in profile, a static page, the
app's own logo. A badge exists to signal change, so a constant one carries no
information.

**Instead:** show a badge only for an exceptional or non-default state
(disconnected, error, "Syncing, 12 left"). Animate only work that is actually in
progress.

### 4. The default purple

An unrequested indigo or violet primary color, 135-degree gradients, and large
blurred color blobs behind the content. It's the most common scheme in template
libraries, which is why it shows up when nobody chose one.

**Instead:** high-contrast neutrals plus one deliberate accent from the brand.
Prefer a flat color wherever it works as well as a gradient.

### 5. Boxes inside boxes

Every item wrapped in a bordered, rounded, padded, shadowed card; cards nested in
cards; a decorative notch or colored tab on the card's top edge; a dozen
identical cards on a rigid grid. Boxes are standing in for hierarchy.

**Instead:** build structure with whitespace, dividers and type weight. Make the
main workspace large and the secondary details compact, rather than giving
everything the same box.

### 6. Emoji decoration

An emoji before every heading, nav item and bullet: rockets, sparkles,
lightbulbs. They stand in for icons at no cost and add nothing.

**Instead:** no emoji in headings or controls. Where an action needs an icon,
use the app's one icon set, at one weight, and only where the icon makes the
action clearer.

### 7. Marketing copy in a tool

Screens that read like a landing page: "elevate", "supercharge", "unleash",
"seamless", "empower", "it's not just X, it's Y", a login page with three
slogans, a hint that repeats its button, a disabled button labelled with an
instruction. It fills the gap left by not knowing what the screen is for.

**Instead:** literal copy. A slogan becomes the screen's name ("Open tasks") or a
plain statement of what it does ("Track bugs and who owns them").
A hint that restates its button goes, and the button names the value it adds.

### 8. The overcorrected "tasteful" look

Avoiding purple, the model lands on the next average: cream or oatmeal
backgrounds, a high-contrast editorial serif for headings over monospace body
text, terracotta, clay or sage accents, double slashes on technical headings.
The counter-trend is a template too.

**Instead:** match the visual language to the medium and the domain. An
inventory tool shouldn't look like an antique catalogue, and a game launcher
shouldn't look like a SaaS dashboard.

## Checklist

| Check       | Passes when                                                               | Red flag                                              |
| ----------- | ------------------------------------------------------------------------- | ----------------------------------------------------- |
| Motivation  | Every animation, gradient and border communicates state or hierarchy      | "It looked too plain without it"                      |
| Eyebrows    | Monospace tags and numbers appear only on real terminal output or serials | A `// OVERVIEW · ACTIVE` tag above a heading          |
| Telemetry   | Badges and status pills appear only for dynamic or non-default states     | A pulsing dot on something static                     |
| Leakage     | Copy is about the user's task, not the stack, the build or the brief      | "Processed client-side", "built with modern hooks"    |
| Copy voice  | Direct, plain, functional nouns and verbs                                 | "Seamless", "intuitive", "elevate", "empower"         |
| Containers  | Whitespace and type contrast create the structure                         | A grid of identical rounded, bordered, shadowed cards |
| Iconography | One icon set, one weight, each icon with a clear function                 | Emoji on headings and buttons                         |

## The rule

If a design choice exists only to show that whoever made it knew how, delete it.
A tool should stay out of the way of the work it's for.
