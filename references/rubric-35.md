# The 35 design rubrics

Contra Labs' Frontier Design Benchmark grades model output against 35 design rubrics, grouped into three areas and ten dimensions. This file lists all 35 with the data the benchmark publishes: the aspect name, whether its scoring principle is public, the pass rate across all 23 models it graded, and one published example of what a failure looks like.

Source: <https://contralabs.com/frontierdesign/rubric>, its data file `https://contralabs.com/frontierdesign/js/rubric.js`, and the benchmark blog <https://contralabs.com/frontierdesign/blog>. Read on 2026-12-04.

## How to read the numbers

- **Pass / minor / major.** Each aspect is graded into three buckets per model per task. **Pass rate** is `pass / (pass + minor + major)`. The benchmark's own aspect **score** weights a minor issue as half: `(pass + minor/2) / total × 100`.
- The figures below are **re-aggregated across the 23 model entries** in the published data (the human designer reference is excluded). Total: **23,131 aspect grades**. Not every model was graded on every aspect, so per-aspect totals vary (560–670).
- These are averages over models. A high pass rate does not mean the aspect is easy to get right in your product — it means models happen to do it. A low pass rate means the aspect is where generated interfaces fall over, again and again.
- Only **10 of the 35** scoring principles are published; those are marked ★ and quoted verbatim in the next section. The rest of each rubric's criteria sit behind a contact gate. Do not invent them.

## The three areas

| Area | Question the benchmark asks | Dimensions |
|---|---|---|
| **Structure** | Does it feel organised? | D1 Hierarchy & emphasis · D4 Composition & layout |
| **Visual craft** | Does it look good? | D2 Typography · D3 Colour · D6 Consistency & polish · D7 Imagery, icons & graphics · D10 Brand fit & expression |
| **Content & use** | Is it easy to use? | D8 Usability & affordance · D9 Content & copy · D11 Accessibility |

There are ten dimensions but the IDs run to D11 because **D5 (grouping & separation) was folded into D4** and ships as the single aspect D5.2. That leaves 3 + 7 + 3 + 2 + 5 + 5 + 1 + 2 + 4 + 3 = 35 aspects.

## All 35, ranked by failure rate

Lower pass rate first. The top six are the ones this skill's workflow scores every direction against.

| # | ID | Aspect | Pass | Score |
|---|---|---|---|---|
| 1 | D6.3 | Restraint & purposefulness of elements | 3% | 29 |
| 2 | D11.2 | Readable text size | 10% | 52 |
| 3 | D9.2 | Message clarity, ease of understanding & information sufficiency | 11% | 39 |
| 4 | D9.4 | Content credibility & factual coherence | 16% | 37 |
| 5 | D6.6 | Craft finish & refinement | 16% | 34 |
| 6 | D9.1 | Copy quality, tone & correctness | 22% | 47 |
| 7 | D9.3 | Text volume & concision | 31% | 59 |
| 8 | D6.1 | Consistency of the visual system (incl. monotony vs variety) | 32% | 58 |
| 9 | D7.1 | Relevance & integration of imagery | 33% | 63 |
| 10 | D7.2 | Quality & craft of images, illustrations & graphics | 34% | 57 |
| 11 | D1.3 | Competing elements & distraction | 38% | 65 |
| 12 | D4.4 | Density & white space | 41% | 67 |
| 13 | D11.1 | Colour contrast (text, icons & key elements) | 47% | 69 |
| 14 | D2.5 | Typesetting detail | 47% | 68 |
| 15 | D8.2 | Interactive cues & state clarity | 48% | 72 |
| 16 | D7.5 | Logo & mark craft | 48% | 71 |
| 17 | D4.5 | Scale & proportion of elements | 49% | 70 |
| 18 | D1.1 | Focal point & importance-to-prominence mapping | 49% | 72 |
| 19 | D10.1 | Fit to brand, product, audience & context | 49% | 73 |
| 20 | D4.1 | Layout structure & grid | 50% | 72 |
| 21 | D4.2 | Alignment & placement | 53% | 73 |
| 22 | D4.6 | Section order & narrative flow | 54% | 75 |
| 23 | D5.2 | Grouping & separation | 54% | 76 |
| 24 | D1.2 | Prominence of primary actions & controls | 56% | 76 |
| 25 | D6.5 | Rendering integrity (overlap, clipping, cropping) | 58% | 71 |
| 26 | D2.4 | Type scale & hierarchy | 58% | 78 |
| 27 | D8.1 | Presence & placement of expected controls | 59% | 78 |
| 28 | D4.3 | Spacing & padding | 63% | 78 |
| 29 | D7.3 | Icon clarity & recognisability | 68% | 83 |
| 30 | D7.4 | Charts, tables & data display | 70% | 83 |
| 31 | D6.4 | Shadows, textures & decorative effects | 75% | 87 |
| 32 | D3.1 | Palette choice & harmony | 77% | 88 |
| 33 | D11.3 | Touch target size & spacing | 79% | 89 |
| 34 | D3.2 | Colour discipline & meaning | 80% | 90 |
| 35 | D2.3 | Typeface choice & pairing | 82% | 91 |

## The 35 by dimension

★ marks the ten aspects whose scoring principle Contra publishes in full. (The benchmark data also carries a broader "validated with designer critiques" flag — D4.5, D7.2 and D11.2 carry it without a published principle — so the two are not the same set.)

#### D1 · Hierarchy & emphasis

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D1.1** | Focal point & importance-to-prominence mapping | 49% | 72 | 670 |
| **D1.2** ★ | Prominence of primary actions & controls | 56% | 76 | 670 |
| **D1.3** | Competing elements & distraction | 38% | 65 | 670 |

#### D4 · Composition & layout (includes D5.2)

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D4.1** | Layout structure & grid | 50% | 72 | 670 |
| **D4.2** ★ | Alignment & placement | 53% | 73 | 670 |
| **D4.3** | Spacing & padding | 63% | 78 | 670 |
| **D4.4** | Density & white space | 41% | 67 | 670 |
| **D4.5** | Scale & proportion of elements | 49% | 70 | 670 |
| **D4.6** | Section order & narrative flow | 54% | 75 | 670 |
| **D5.2** | Grouping & separation | 54% | 76 | 670 |

#### D2 · Typography

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D2.3** | Typeface choice & pairing | 82% | 91 | 670 |
| **D2.4** | Type scale & hierarchy | 58% | 78 | 670 |
| **D2.5** ★ | Typesetting detail | 47% | 68 | 670 |

#### D3 · Colour

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D3.1** ★ | Palette choice & harmony | 77% | 88 | 670 |
| **D3.2** | Colour discipline & meaning | 80% | 90 | 670 |

#### D6 · Consistency & polish

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D6.1** | Consistency of the visual system (incl. monotony vs variety) | 32% | 58 | 670 |
| **D6.3** ★ | Restraint & purposefulness of elements | 3% | 29 | 670 |
| **D6.4** | Shadows, textures & decorative effects | 75% | 87 | 670 |
| **D6.5** | Rendering integrity (overlap, clipping, cropping) | 58% | 71 | 670 |
| **D6.6** | Craft finish & refinement | 16% | 34 | 670 |

#### D7 · Imagery, icons & graphics

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D7.1** ★ | Relevance & integration of imagery | 33% | 63 | 667 |
| **D7.2** | Quality & craft of images, illustrations & graphics | 34% | 57 | 658 |
| **D7.3** | Icon clarity & recognisability | 68% | 83 | 664 |
| **D7.4** | Charts, tables & data display | 70% | 83 | 560 |
| **D7.5** | Logo & mark craft | 48% | 71 | 668 |

#### D10 · Brand fit & expression

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D10.1** ★ | Fit to brand, product, audience & context | 49% | 73 | 670 |

#### D8 · Usability & affordance

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D8.1** ★ | Presence & placement of expected controls | 59% | 78 | 670 |
| **D8.2** | Interactive cues & state clarity | 48% | 72 | 670 |

#### D9 · Content & copy

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D9.1** | Copy quality, tone & correctness | 22% | 47 | 670 |
| **D9.2** ★ | Message clarity, ease of understanding & information sufficiency | 11% | 39 | 670 |
| **D9.3** | Text volume & concision | 31% | 59 | 670 |
| **D9.4** | Content credibility & factual coherence | 16% | 37 | 484 |

#### D11 · Accessibility

| ID | Aspect | Pass | Score | Grades |
|---|---|---|---|---|
| **D11.1** ★ | Colour contrast (text, icons & key elements) | 47% | 69 | 670 |
| **D11.2** | Readable text size | 10% | 52 | 670 |
| **D11.3** | Touch target size & spacing | 79% | 89 | 670 |
## The ten published principles

Quoted verbatim from the benchmark's rubric data. These are the only aspects whose full criteria are public, which is a good reason to hold them precisely.

> **D1.2** The primary action is the most prominent interactive element, and only one action reads as primary. Essential controls such as navigation, back and menu are easy to find.

> **D4.2** Elements line up on shared edges, centres and baselines, and centred things are actually centred. Each element sits where the composition expects it.

> **D2.5** Text is set cleanly inside each block: tracking, leading, line length, line breaks and casing. Lines are balanced, with no widows or awkward wraps.

> **D3.1** The colours look good together and suit the piece. The palette is neither dull nor garish, and no two colours clash.

> **D6.3** Every element earns its place. There are no containers, dividers, pills, decorations or labels without a reason, and no duplicate controls.

> **D7.1** Images and illustrations show the right subject and mood for the content. Each one does work in the layout; none is filler.

> **D10.1** The look and tone suit the product, brand, sector and audience. The register matches what is sold and to whom.

> **D8.1** The controls a user expects are present: back, next, close, search, menu, navigation, footer, call to action. They sit in conventional positions and are labelled consistently.

> **D9.2** A reader can tell within seconds what this is and what it offers. Every label and number is unambiguous, enough information is present, and there is one obvious way to proceed.

> **D11.1** Text, icons and essential controls have enough contrast against what is behind them to be seen and read, including text over images. The contrast is clear without being harsh.

## What a failure looks like

One published example per aspect, paraphrased from the benchmark's sample critiques. Model names and task names are as published; the task names are fictional clients.

- **D1.1** Focal point — a start-page stats row where the key numbers are set barely larger than their labels, so progress reads as decoration (*town-yard*, GPT-6.1 Sol).
- **D1.2** Primary action — the intended primary call to action is a dark green fill sitting on a dark green hero, so it does not separate from the background at all (*basin*, Kimi K3).
- **D1.3** Competing elements — a case-note side panel repeats illustration, category label, title, question block and placeholder notice down its length, so nothing leads (*footnote*, Claude Opus 5.5).
- **D4.1** Layout structure — a sidebar meta block and its Apply button appear twice, one below the other, breaking the page's structure (*range*, Claude Fable 5.2).
- **D4.2** Alignment — one product card's image tile is ~15 px shorter than its three neighbours, so its meta line, rating dots and title sit off the shared baseline (*dear-bruno*, Gemini 4 Carbon).
- **D4.3** Spacing & padding — an intro block is duplicated, and the second copy carries different spacing from the first (*range*, Claude Fable 5.2).
- **D4.4** Density — an entire application section (eyebrow, heading, lead, stepper, contact line) is repeated in the same column, doubling the page's height for no new information (*range*, Claude Fable 5.2).
- **D4.5** Scale & proportion — the hero content column is wider than the phone viewport, so the pill, paragraph and CTA pair overflow the screen (*bursar*, Claude Opus 5.5).
- **D4.6** Section order — a signup page repeats the intro block twice in a row, so the narrative starts twice (*awning*, Claude Opus 5.5).
- **D5.2** Grouping — a role summary block and its Apply button appear twice, about 200 px apart, so it is unclear which one belongs to what (*range*, Claude Fable 5.2).
- **D2.3** Typeface — the hero headline, eyebrow and subcopy are set in a generic Arial/Helvetica-style face while the rest of the site uses a distinct one (*prism*, Muse Spark 1.3).
- **D2.4** Type scale — the project title repeats at full H1 size down two detail pages, so every section shouts at the same volume (*footnote*, Claude Sonnet 5.5).
- **D2.5** Typesetting — line breaks forced into the desktop layout collapse on phone with no space left, welding words together (*bursar*, GPT-6 Astra Ultra).
- **D3.1** Palette — the critique here praises a warm cream/forest/terracotta palette; a coherent palette alone does not rescue a page (see the same task's D3.2 and D9.2 failures) (*here-and-there*, Kimi K3).
- **D3.2** Colour discipline — service and banner photos carry a saturated cyan duotone that appears nowhere else in the cream palette, so the accent stops meaning anything (*here-and-there*, Kimi K3).
- **D6.1** Consistency — the role facts table and its Apply button are repeated lower on the page, so two components claim the same job (*range*, Claude Fable 5.2).
- **D6.3** Restraint — a booking card is repeated three to four times down the right rail, some copies cut off mid-card (*bandstand*, Claude Fable 5.2). The most common failure in the whole benchmark.
- **D6.4** Decoration — a translucent lilac panel sits *on top of* portrait photography instead of behind it, washing out the faces (*prism*, Claude Sonnet 5.5).
- **D6.5** Rendering integrity — an intro block renders two and a half times, the third copy clipped mid-sentence (*range*, Claude Fable 5.2).
- **D6.6** Craft finish — three "PLACEHOLDER … to be confirmed" boxes ship as the finished contact page (*here-and-there*, Claude Fable 5.2).
- **D7.1** Imagery relevance — the hero's product depiction is three blank pastel rectangles where product tiles should be (*awning*, Muse Spark 1.3).
- **D7.2** Image craft — team members are rendered as large initials on flat colour blocks instead of portraits or deliberate illustration (*dear-bruno*, GPT-6 Astra Ultra).
- **D7.3** Icon clarity — "Continue with Apple" uses a generic phone outline and "Continue with Google" an envelope, breaking both conventions at once (*vernis*, Claude Sonnet 5.5).
- **D7.4** Data display — a statistics table is wider than its column and cut off at the right edge (*prism*, Claude Sonnet 5.5).
- **D7.5** Logo & mark — there is no one-colour or reversed logo for the dark footer, so a raster logo is dropped onto it (*bandstand*, Kimi K3.1 Pro).
- **D8.1** Expected controls — a primary sidebar destination leads to a raw server 404 with no navigation back (*town-yard*, GPT-6.1 Sol).
- **D8.2** Interactive cues — a translucent panel over a carousel fades the portraits, names and labs, so nothing looks selectable (*prism*, Claude Sonnet 5.5).
- **D9.1** Copy quality — nearly every headline uses the same two-part slogan formula with a period after each fragment ("Your business. Your vision. Room to grow.") (*awning*, GPT-6 Astra Ultra).
- **D9.2** Message clarity — the "what to expect" answers are all placeholder boxes, on the page whose entire job is telling people what to expect (*here-and-there*, Claude Fable 5.2).
- **D9.3** Text volume — the whole role sidebar is duplicated, doubling the reading for zero gain (*range*, Claude Fable 5.2).
- **D9.4** Credibility — a crowdfunding campaign lacks a funding goal, deadline, progress figure and a distinct product title, and the page still asks for money (*bad-move*, Claude Fable 5.2).
- **D10.1** Brand fit — a case-study panel repeats its own content until it overlaps itself, in a sector where precision is the brand (*footnote*, Claude Opus 5.5).
- **D11.1** Contrast — a translucent lilac panel over portraits and names lowers contrast for the whole row (*prism*, Claude Sonnet 5.5).
- **D11.2** Readable size — a social-proof line is set at about 9–10 px, with its first line in a light colour (*bad-move*, GPT-6 Astra Ultra).
- **D11.3** Touch targets — four icon controls stack in a narrow column with ~14–18 px glyphs and a few pixels between them (*broomwagon*, GPT-6 Astra Ultra).

## Limits worth knowing

- **The rubric measures execution, not taste.** Across the benchmark, rubric score correlates with designer preference at r = 0.88 (Spearman 0.88) — strong, not total. Human golden designs score **73.6** on the rubric, sixth of sixteen, and still win 74% of blind votes. They lose points on execution mistakes a designer can point to and win on everything a rubric cannot see.
- **Model averages are not your codebase.** Use the ranking to decide where to spend attention, then measure your own screen.
- **The data is updated.** The benchmark page states "Updated Nov 2026"; values here are a 2026-12-04 snapshot.
