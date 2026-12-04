---
name: frontier-design
description: Design and review UI/UX that does not read as AI-generated. Use when building or changing any web page, landing page, app screen, dashboard, form, or component; when something "looks AI-made" or "looks generic"; and when reviewing a UI diff. Enforces an exploration-first workflow (three directions before code), the Frontier Design Benchmark's 35 design rubrics weighted by their real failure rates, and an AI-slop audit with measurable self-checks.
---

# Frontier Design

Two things decide whether a screen reads as machine-made: **restraint** (does every element earn its place) and **decision** (was there a design direction, or was the first plausible layout shipped). This skill enforces both, in that order, and makes the result countable.

Read before you start:

- `references/rubric-35.md` — the 35 aspects with pass rates from 23 models. Skim the six at the top of the failure list; they are what you will be graded on in practice.
- `references/slop-checklist.md` — the tells, with statistics, plus the commands that measure them.
- `references/exploration-first.md` — the direction card, comparison matrix, decoy critique and evidence table in full.

Sources and their dates are listed in `README.md`. The benchmark is a snapshot, not a law: when a rule here conflicts with the project's existing design system, the project wins — except for the accessibility and finish items (D11, D6.5, D6.6), which are never negotiable.

## The loop

Run these in order. Do not skip from 1 to 4; that is the failure mode this skill exists to prevent.

| # | Step | Output you must show |
|---|---|---|
| 1 | **Inventory** | Current tokens: type sizes, radii, colours, spacing steps, container patterns, primary action, icon source (how many icon packages, which stroke weight). Counted, not estimated. |
| 2 | **Three directions** | Three cards, one page, in the chat. No files, no code. |
| 3 | **Score and choose** | A 3×6 matrix. One pick, one sentence of reasoning. |
| 4 | **Build one** | Code for the chosen direction only. |
| 5 | **Self-critique** | Three critiques, one of them deliberately wrong. Fix only the genuine ones. |
| 6 | **Verify** | Before/after counts and a screenshot. "Not checked" is a valid entry; a guess is not. |
| 7 | **Record** | One paragraph: direction chosen, what was rejected and why, numbers before and after. |

### 1. Inventory

Before proposing anything, measure what exists. Count font sizes, corner radii, distinct card/container patterns, number of elements that read as primary actions. Most "AI-looking" products are not badly coloured — they are unaudited: a dozen type sizes, a dozen radii, twenty boxes on one page.

Count the icon libraries the same way. Two icon packages in the manifest and three stroke widths in the source is the same unaudited state as fourteen type sizes, and it shows up on screen as glyphs that do not belong to each other.

If there is no design system, say so and propose the smallest one (a type scale, a radius scale, a spacing scale) as part of the work — not as a parallel project.

### 2. Three directions

Each card is a paragraph, not a moodboard. Template:

```
Direction A — "one box fewer"
  One sentence: what changes, concretely
  Palette:   exact tokens used (new colours: N — aim for 0)
  Type:      which sizes from the scale, and only those
  Icons:     one icon set and its stroke weight (never "emoji for now")
  Layout:    the structural move, in one line
  Gain:      which rubric aspects this buys (use IDs: D6.3, D11.2 …)
  Cost:      what gets worse or riskier
  Risk:      files touched, reversibility
```

The three directions must differ **structurally**, not by accent colour. Three shades of the same layout is one direction with three paint jobs, and it wastes the exploration.

The icon set is part of the direction, not a build detail. Naming it on the card costs one line and fixes the optics for everything that follows; leaving it out is how a screen ends up with three stroke weights and a 🚀. Take the set from Iconify (see "Icons" below) so the whole library is available before the first component is written.

If the user asked for exactly one direction, still write three lines saying what the other two would have been. It takes thirty seconds and it is the difference between choosing and settling.

### 3. Score and choose

Score every direction against the six aspects with the lowest pass rates in the benchmark. These are stable and they punish the mistakes that actually get made:

| Aspect | Pass rate | The question it asks |
|---|---|---|
| **D6.3** Restraint & purposefulness | 3% | Does every container, divider, pill, badge and label have a job? |
| **D11.2** Readable text size | 10% | Can the smallest text be read without zooming? |
| **D9.2** Message clarity | 11% | Can a stranger tell in seconds what this is and what to do? |
| **D9.4** Content credibility | 16% | Does the screen show what the copy claims? |
| **D6.6** Craft finish | 16% | Is anything a placeholder, cut off, or half-built? |
| **D9.1** Copy quality | 22% | Is the same formula repeated in every heading? |

Use high / medium / low per cell, then pick. If two directions tie, the one that removes something wins. If the screen is data-heavy or form-heavy, add D4.4 (density, 41%) and D8.2 (interactive cues, 48%).

Write down why the winner won. A choice with no stated reason becomes an accident by the next commit.

### 4. Build one

Implement the chosen direction. When a better idea arrives mid-build, write it on the direction card and leave it for the next round — do not pivot in place. Mid-build pivots produce two half-designs, which is strictly worse than one finished one.

Respect the budgets in "Hard rules" below while building; do not fix them afterwards as a cleanup pass. Cleanup passes are where placeholders survive.

### 5. Self-critique, with one decoy

After building, write three critiques of your own output. **Make one of them deliberately wrong** — a plausible-sounding criticism that is not actually a defect (for example, telling yourself the palette is too warm when the brief asked for warm).

Then judge each: fix the real ones, and write one line dismissing the decoy and why. This is not a ritual. Reviewers who are handed a list of criticisms without a decoy fix all of them and overshoot; the decoy forces a judgement instead of obedience. It is also how the benchmark's designers were calibrated — their rubric reviews came with decoy critiques mixed in.

Cap the fixes at what the three critiques justify. Do not use the critique as a licence to redesign.

### 6. Verify with evidence

Every claim needs a measurement. The table below is the minimum; adapt the commands to the stack.

| Claim | How to check | Report |
|---|---|---|
| Type scale is N steps | `grep -rho "font-size: [0-9]*px" src \| sort -u` | count before → after |
| Smallest text is readable | compute at 100% zoom, smallest size on screen | px value, and what it is used for |
| Radii are one scale | `grep -rho "border-radius: [0-9]*px" src \| sort -u` | count before → after |
| Containers are countable | `document.querySelectorAll('.card,.tile,.panel').length` | count before → after |
| Primary action is single | screenshot, cover everything but colour blocks | 1 or more |
| Nothing clipped | screenshot at 360 px and at 1440 px width | pass / "not checked" |
| Contrast | computed ratio for body, secondary, disabled | ratio, AA pass/fail |
| Large text survives | OS text size 200%, narrowest supported width | clipped lines: count |
| Icons come from one set | imports of icon packages, or distinct Iconify prefixes in use | 1 set, 1 stroke weight |
| No emoji in the chrome | the emoji sweep in `references/slop-checklist.md` §D | count before → after, and what was left as user content |

Rules of reporting:

- A screenshot is evidence only if it shows the state you claim. Take it after the change, from the running build.
- If the environment cannot run the app (no emulator, no browser), write **"not checked"**. Never write "verified" from reading code alone.
- Report what got worse. One honest regression beats a clean-looking summary that hides it.

### 7. Record

```
Direction: B — "one box fewer"
Rejected: A (kept 3 nested cards), C (needed a new accent colour)
Chosen because: removes 4 of 6 result-screen containers; D6.3 and D1.1 both improve
Type sizes: 17 → 7      Radii: 14 → 4      Containers on screen: 5 → 2
Not checked: real-device rendering (no emulator available)
```

## Hard rules

1. **One primary action per screen.** Every other action is secondary or tertiary in weight. If two controls read as primary, both fail D1.2.
2. **A type scale you can count on one hand.** Six steps on the web, seven in an app. Adjacent steps at least ~15% apart. Two sizes one pixel apart do not create hierarchy; they erase it.
3. **Nothing below 12 px, ever; body text 16 px or more.** Secondary text may be one step below body, never three. This single rule covers the second-worst aspect in the benchmark.
4. **Four corner radii, maximum.** Chips, controls, cards, sheets. If a radius is not on the scale, it is a bug.
5. **No container without a job.** No box around a list item, no pill around one word, no divider that separates nothing. Ask of each: what breaks if I delete it? If nothing, delete it.
6. **No arrow on every card.** Arrows on repeated rows are the most recognisable generated-UI tell and they add no information: the row was clickable anyway. Put the instruction once above the list.
7. **No numbered section labels (01 / 02 / 03) on marketing pages.** No human page in the benchmark's training set does this. Use verbs and ordering instead.
8. **One icon set, chosen with the palette and the type scale.** Pick one family — Lucide, Phosphor, Tabler, Material Symbols — and take every glyph in the product from it, at that set's own stroke weight and corner rounding. A second icon family is the same defect as a second typeface.
9. **No system emoji as icon, status, or button label.** 🚀 💡 📌 are not a default value. They render per OS, carry far more optical weight than a line icon at the same nominal size, sit in colours the palette never approved, and are announced to screen readers as a picture rather than an action. Emoji belong in user content, and in chrome only as a deliberate, limited exception.
10. **No placeholder shipped.** "Lorem", "TBD", "coming soon" boxes, dashed "to be confirmed" cards — finish or remove.
11. **Do not strip information to reduce clutter.** Removing the box is the goal; removing the fact is not. Trust signals, prices, limits and warnings stay, in plainer clothing.

## Budgets (starting points, adjust once per project and then hold)

- **Type**: 16 / 18 / 20 / 24 / 32 / 48 px (web) or 13 / 15 / 17 / 20 / 24 / 28 / 34 sp (app). Body ≥16 px, secondary ≥14 px, captions ≥12 px only for metadata.
- **Radii**: 4 / 8 / 12 / 16 px (web), 12 / 16 / 20 / 24 dp (app), plus a full pill token if pills exist.
- **Spacing**: 4 px base; a scale like 4 / 8 / 12 / 16 / 24 / 32 / 48; nothing off-scale.
- **Colour**: one accent, one warn, one danger, a neutral ramp. A new colour must carry meaning, or it is decoration.
- **Elevation**: one shadow level. Two levels only if something genuinely floats over content.
- **Contrast**: 4.5:1 for body, 3:1 for large text, icons and control boundaries (WCAG AA).
- **Tap targets**: 44×44 pt (iOS) / 48×48 dp (Android), including the gap.
- **Line length**: 45–75 characters. Body leading 1.5–1.7 on the web, 1.4–1.6 in apps.

## Icons: one set, from a catalogue, not from the emoji keyboard

A screen needs six to twelve glyphs. Imports are where it goes wrong: a different stroke weight per icon, a filled glyph beside an outline one, and a 🚀 where a drawing should be. Treat icons as one asset class with one source, the way you treat type.

**Source: Iconify** — <https://iconify.design>. One search interface and one API over 300,000+ icons from 200+ open-source sets, normalised and kept up to date. The four sets worth starting from:

| Prefix | Set | Character |
|---|---|---|
| `lucide` | Lucide | 2 px round stroke, geometric; the current neutral default |
| `ph` | Phosphor | six weights of the same drawing (thin → fill); pick one weight and stay |
| `tabler` | Tabler | 2 px stroke, slightly squarer, very large coverage |
| `material-symbols` | Material Symbols | outlined / rounded / filled variants; the right pick inside Material |

**Use, per platform:**

- **Web, React / Next.js** — `@iconify/react`: `<Icon icon="lucide:search" />`.
- **Web, plain HTML / anything else** — the custom element `<iconify-icon icon="ph:eye"></iconify-icon>`, or fetch the SVG at build time from `https://api.iconify.design/{prefix}/{name}.svg` and inline or sprite it.
- **Native app (Android / iOS)** — download the same set's SVGs and convert them to vector assets. Same drawings and weights as the site, so the product reads as one thing.
- **Design file** — import the same set rather than redrawing glyphs by hand.

**Rules that keep it consistent:**

1. **One set per product.** Adding a second family is adding a typeface: justify it or drop it.
2. **One stroke weight per set.** Lucide ships one; Phosphor ships six, so choose `regular` or `bold`. `ph:house` next to `ph:house-fill` in the same row makes one of them look like a mistake.
3. **Two optical sizes, at most** — 16–20 px inline and in dense rows, 20–24 px for navigation and headers. Snap icon size to the type step it sits beside; an 18 px icon next to 16 px text reads as misalignment, not as hierarchy.
4. **Colour with `currentColor`** so icons inherit text colour and hover/disabled states come for free. No hard-coded fills.
5. **Label what carries meaning.** Icon-only buttons need `aria-label`; decorative icons get `aria-hidden="true"`. An unlabelled SVG is either silent or noisy to a screen reader, never right.
6. **An icon never carries information alone.** Status is a word plus a small shape. If a control has no text, give it a tooltip or a label at the narrowest supported width.

**When emoji are right.** A brand whose voice is warm; a product for older or non-technical users where a familiar pictogram reads faster than a line icon; a celebration state; content the user wrote. The test is whether it is a decision or a default: one or two places, chosen for that audience, at a stated size — not a 🎉 in every empty state because filling one costs an SVG.

## Copy prompts that work

**Start a design task**

```
Before writing any code for {screen}: read references/rubric-35.md and
references/slop-checklist.md, inventory the current type sizes, radii and
container patterns, then give me three directions in the direction-card format
from references/exploration-first.md. Score them 3×6 against D6.3, D11.2, D9.2,
D9.4, D6.6, D9.1 and recommend one. Do not touch files until I pick.
```

**Build the chosen direction**

```
Build direction {X} only. Hold these budgets: {type scale}, {radii}, one primary
action, body ≥16px, no arrow on repeated rows, every icon from {one set} at
{one stroke weight}, no emoji in chrome. If you find a better idea mid-build,
note it and keep going — do not switch directions.
```

**Review an existing screen**

```
Audit {screen} against references/slop-checklist.md and the six highest-failure
aspects. Include the emoji sweep and the icon-set count from §D. For each
finding: aspect ID, severity pass/minor/major, evidence (file:line or selector),
and the smallest fix. Do not edit anything. Rank by severity and stop when the
list is longer than 10 — the rest is noise.
```

**Self-critique**

```
Critique your own change in three points. Make one of the three a plausible but
wrong criticism. Then state which are real, fix only those, and say why the decoy
is not a defect.
```

**Verify**

```
Fill the verification table from SKILL.md section 6. Where you cannot run the
app, write "not checked". Include the counts before and after, and one
screenshot of the final state at 360px width.
```

## When the brief is a redesign of an existing product

Do not restart from zero because the result will look more "designed". The benchmark's own numbers show that a new palette buys little (77% pass) while removing one layer of containers buys a lot (3% pass). Keep the product's identity tokens, remove what does not earn its place, and let the type scale do the work.

The exception is when the design system itself is broken — six radii, fourteen type sizes, three accent colours. Then fixing the scale first is the highest-leverage change on the screen, and every later decision gets cheaper.
