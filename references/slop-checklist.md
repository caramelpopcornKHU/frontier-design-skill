# AI slop checklist

A page that "looks AI-made" usually fails the same way: too much chrome, too little decision. The patterns below are the ones Contra Labs measured on real model output and named publicly, plus the structural failures the 35-rubric data ranks lowest. Each entry says what it looks like, how often models do it, and what to do instead.

Statistics are from <https://contralabs.com/frontierdesign/blog> and <https://contralabs.com/frontierdesign/rubric>, read 2026-12-04. Percentage pairs compare model pages against human pages in the slop detector's training set unless stated otherwise.

## How the slop score works (and how it lies)

The Slop Detector reads a few hundred features in 18 dimensions and returns 0–100: how close the page is to AI-made pages. Lower is more human. Human golden designs read **0.9**; models range **1.2 to 66**; the benchmark average is about 36.

Two traps:

- **Low is not good.** DeepSeek V4 Pro scores 1.2 — identical to the best model — because many of its pages are unfinished, and unfinished pages do not look like typical AI pages. Every model at the bottom of the preference ranking can score well on slop by shipping less.
- **The score is a smell, not a diagnosis.** Use the patterns below to find what to remove; do not optimize a number.

The four visual dimensions where slop patterns live, with feature counts: **Shapes, cards and decoration (28)**, **Typography (24)**, **Labels, numbering and emphasis (24)**, **Repeated components (23)**. In content: Navigation (33), Calls to action (31), Opening (30), Explanation (29).

## A. Named patterns

### A1. A small caps label above every heading

A short, letter-spaced line in capitals above each section title that repeats what the title already says.

- **Rate:** 93% of AI pages do this on at least half their sections, against 11% of human pages. Gemini 4 Argon: every page. GPT-6.1 Sol: 96%.
- **Why it reads generated:** it is decoration dressed as information. The eye reads two labels for one idea.
- **Fix:** keep it only when it carries a fact the heading does not — category, price band, status, locale. Otherwise delete it. Deleting it is not a loss of polish; it is one less thing to read.

### A2. An italic word in the headline

One word or line of the main headline set in italics for emphasis.

- **Rate:** Kimi K3.1 Pro 60% of pages, GPT-6 Astra 53%. One of the 19 human golden designs does it.
- **Fix:** use weight or size for emphasis, or rewrite the sentence so it lands without a costume.

### A3. Numbered sections (01 / 02 / 03)

Main sections carry an index: 01, 02, 03.

- **Rate:** 0% of human pages in the training set, and no human golden design. 17% of AI pages. Gemini 4 Argon 42%, Kimi K3.1 Pro and Gemini 4 Carbon 40%.
- **Why it reads generated:** numbers imply a sequence the content does not have. On a marketing page, sections are parallel, not steps.
- **Fix:** start each label with a verb, or name the section plainly. If the content really is a sequence (a setup flow, a tutorial), numbers are correct — and then number the steps, not the marketing sections.

### A4. Everything in a card

Most content sits in its own bordered or filled box.

- **Rate:** Gemini 4 Argon and Gemini 4 Carbon 92% of pages, Muse Spark 1.3 88%. Muse Spark puts nearly every content group in a bordered card on 88% of pages, against 60% elsewhere.
- **Why it reads generated:** a box is a claim that these things belong together and are worth isolating. Twenty boxes make twenty equal claims, so nothing is emphasised and the page turns into a grid of similar rectangles.
- **Fix:** give the page one or two surfaces that matter (the primary object, the main call to action). Everything else becomes type on the page background, separated by space, with a hairline only where a real boundary exists. Aim to be able to list the page's containers from memory.

### A5. An arrow on every link and card

→ on every row, ↗ on every external link, › on every list item.

- **Rate:** Claude models put a horizontal arrow on 80–90% of their pages (Fable 5.2 88%, Opus 5.5 80%, Sonnet 5.5 90%) against 49% elsewhere. GPT models use a diagonal arrow on 84–92% (GPT-6 Astra 84%, GPT-6.1 Sol 92%) against 15% elsewhere.
- **Why it reads generated:** a repeated affordance adds no information. The row was already clickable; the arrow just makes the repetition visible.
- **Fix:** put the instruction once, in text, above the list ("Pick one to start"). Keep an arrow only where direction itself is the information: a next/previous pair, an external-link marker, a single forward call to action.

### A6. Slogan headings — two or three short parallel fragments

"Less paperwork. More possibility." Every heading built from the same balanced fragment pattern.

- **Rate:** 48% of GPT-6.1 Sol's pages against 2% for other labs. Its small labels are slogans too (60% against 4%), and its body copy stops at the benefit without saying how the product works (68% against 11%).
- **Fix:** one slogan is a headline; five is a template. Make section headings say what the section contains. Put the mechanism (how it works) in the body — the rubric treats missing mechanism as a clarity failure (D9.2), not a style choice.

### A7. Spec-sheet cosplay

Ordinary marketing sections dressed as technical readouts: status labels, figure references, three or more tiers of small labels under a heading.

- **Rate:** Gemini 4 Argon 92% of pages against 29% elsewhere; 88% against 30% for the dressed-up sections; 92% for three or more tiers of small labels.
- **Fix:** if the product is not technical, do not format it as telemetry. One label level is enough. If it is technical, make the numbers real and keep the label tiers to two.

### A8. Slogans in the labels, benefits without mechanism

Covered in A6, but it fails on its own: labels written as slogans (60% vs 4%) and body copy that names a benefit and stops (68% vs 11%).

### A9. Tilted cards

Cards, phones and stickers set at an angle, usually in a hero collage.

- **Rate:** Kimi K3.1 Pro 64% of pages against 30% elsewhere. The same model has a headline more than four times the body height on every page (68% elsewhere).
- **Fix:** straighten them. If a collage is the concept, one element may be rotated for a reason; eight is a template.

### A10. Every heading centred

- **Rate:** DeepSeek V4 Pro 50% of pages. Across all other labs, 1 page in 322.
- **Fix:** centre the hero if the hero is symmetrical and short. Left-align the rest. Centred long text is hard to read and hard to scan.

## B. Structural failures (from the 35-rubric data)

These are not "AI tells" in the slop sense; they are the defects that cost the most points. Pass rates are across 23 models.

| Failure | Aspect | Pass | What to look for |
|---|---|---|---|
| **Container soup** | D6.3 | 3% | Dividers separating nothing, pills around one word, badges repeating what the row already says, two controls doing one job |
| **Fine print** | D11.2 | 10% | Anything under 12 px; secondary text at 60% opacity on a light background; helper text that carries a required caveat |
| **Unclear what this is** | D9.2 | 11% | The first screen never says what the product does, for whom, or what to do next; labels that need a second read |
| **Copy that contradicts the screen** | D9.4 | 16% | "See your answer" above a screen with no answer; a price in the copy and a different one in the UI; a claim the page does not support |
| **Shipped placeholders** | D6.6 | 16% | "Lorem", "TBD", "coming soon" boxes, dashed "to be confirmed" cards, empty states that look like errors |
| **Repeated copy formula** | D9.1 | 22% | Every heading built from the same two-fragment pattern; the same value proposition three times in three words |
| **Duplicated blocks** | D9.3 / D4.1 / D6.1 | 31% / 50% / 32% | An intro block, card row or CTA that appears twice — the single most common failure in the benchmark's sample critiques |
| **Clipping and overlap** | D6.5 | 58% | Images cropped mid-subject, text cut at a container edge, a phone mockup showing a screen cut in half, tables wider than their column |
| **Two sizes one pixel apart** | D2.4 | 58% | 13/14/15 px all in use; 17 different sizes on one page is a scale that does not exist |
| **Multiple primary actions** | D1.2 | 56% | Two filled buttons of the same weight on one screen; a filled button next to a filled banner |
| **Tiny tap targets** | D11.3 | 79% | Icon buttons under 44 pt with a few pixels between them; a row of four 16 px glyphs |

## C. Emoji instead of icons (Emoji-as-Icon slop)

Not measured by the benchmark — this is a craft call under D7.3 (icon clarity), D6.3 (restraint) and D10.1 (brand fit). It is one of the most recognisable ways a generated interface announces itself, for a mechanical reason: an emoji needs no dependency, no licence decision, no optical measurement, so it is what gets reached for whenever a slot wants a glyph. A designer picks an icon set once; a generator fills the slot.

### C1. Emoji standing in for a UI icon

🚀 beside a primary button, 💡 in a tip box, 📌 as a pin action, ✅ / ⚠️ as status, 🎉 / 📭 in an empty state.

- **Rate:** not graded by the benchmark, so there is no published figure. What can be said without inventing one: it is easy to find in agent-built chrome, and a single sighting is a defect for the reasons below, not a matter of frequency.
- **Why it reads generated — four separate failures:**
  1. **It renders per OS.** 🚀 is Apple colour on an iPhone, Noto on Android, Segoe UI Emoji on Windows, Twemoji on some Linux desktops. One page ships three different pictures, and none of them is in the palette you chose.
  2. **The optical weight is wrong for UI.** Emoji are full-colour and mostly filled, so at the same nominal size they read far heavier than a 1.5 px stroke glyph, and in colours no palette token produced. ✅ next to ⚡ is already two weights before anything is designed; beside 16 px text, both look pasted on.
  3. **Corners, stroke and density come from another system.** The emoji font has its own rounding and its own idea of how much a glyph fills its box, so alignment against text and against other icons drifts — an 18 px emoji and an 18 px SVG do not share a baseline or an optical centre.
  4. **The accessibility name describes a picture, not an action.** A screen reader says "rocket" for a submit button and "white heavy check mark" for a completed order. In a `<button>` the emoji is also the only accessible name, so the control is named after a decoration.
- **Fix:** one icon set from Iconify for every glyph in the chrome — `lucide`, `ph` (Phosphor), `tabler` or `material-symbols` — loaded through `@iconify/react`, the `<iconify-icon>` element, or build-time SVG. Pick the set and its stroke weight during exploration, not during the build. Full rules: `SKILL.md`, section "Icons". Replace the emoji; do not decorate it.

### C2. The half-fix: an icon library plus leftover emoji

A real set is installed and 🎉 is still in the empty state, 🔥 on the "popular" badge, ✨ on the AI feature. This is worse than C1 in one specific way: the inconsistency is now visible side by side, and the emoji reads as the deliberate one.

- **Fix:** sweep the whole UI source, not just the component being worked on. Every hit is either user content or chrome; chrome hits get the set's glyph.

### C3. Two icon sets in one product

The opposite error, and the one that arrives when an agent patches an existing app: `lucide-react` for new work, `react-icons` or `@mui/icons-material` for the old. Stroke weights, corner radii and optical sizes disagree, so the new screen looks bolted on.

- **Fix:** one family for the product, and where a legacy glyph must stay, match its weight and corner to the chosen set or redraw it from that set. Same test as typefaces: a second family needs a reason, not a convenience.

### C4. Icons at the wrong size, or every size

16 px in one row, 20 px in the next row of the same list, 24 px in a header that is 15 px tall. Icons snapping to nothing do not look deliberate at any density.

- **Fix:** two optical sizes, both snapped to type steps (16–20 px inline, 20–24 px in navigation and headers), and the icon box matched to the line height it sits in.

## D. Self-review procedure

Run this against a running build, not against source reading. Report **pass / minor / major** per section with the evidence. Steps 9 and 10 are the exception: emoji and icon-set consistency are read from source on purpose, because a screenshot only shows the emoji of the machine that took it.

1. **Count the chrome.**
   ```bash
   # containers and cards
   document.querySelectorAll('.card, .tile, .panel, .box, [class*="card"]').length
   # arrows in the markup
   grep -rho "[→↗›]" src | wc -l
   # numbered section labels
   grep -rEc "(^|>)\s*0[1-9][./·)]" src
   ```
   Then answer: can I list every container on the screen from memory? If not, that is the finding.
2. **Count the type.** `grep -rho "font-size: [0-9.]*px" src | sort -u`. More than six steps on the web or seven in an app is a major finding. Then find the smallest value on screen and the element it belongs to.
3. **Count the radii.** `grep -rho "border-radius: [0-9.]*px" src | sort -u`. More than four plus a pill is a finding.
4. **Read the first screen as a stranger.** Cover everything except the first viewport. Answer in one sentence: what is this, who is it for, what do I do. If it takes more than one sentence, D9.2 fails.
5. **Hunt placeholders.** `grep -rniE "lorem|ipsum|tbd|to be (confirmed|announced)|coming soon|placeholder" src`. Every hit is either content to write or markup to delete before shipping.
6. **Shoot it at 360 px and at 1440 px.** Look only for clipping, overlap and text that wraps into a widow. Then set the OS or browser text size to 200% and repeat — a supported accessibility state, not an edge case.
7. **Check the primary action.** Screenshot, then blur your eyes: how many things read as the main thing? More than one is D1.2.
8. **Tab through it.** Everything focusable has a visible focus ring; nothing focusable is invisible; the order follows the visual order.
9. **Sweep for emoji.** Source-level, because this is one thing you cannot see in a screenshot reliably — the screenshot shows *your* OS's emoji.
   ```bash
   # any pictograph in UI source (ripgrep; use grep -rnP with GNU grep, and note
   # that macOS's BSD grep has no -P, so install ripgrep or use any PCRE tool)
   rg -n '[\x{1F000}-\x{1FAFF}\x{2600}-\x{27BF}\x{2B00}-\x{2BFF}\x{FE0F}]' \
      src -t ts -t js -t tsx -t jsx -t vue -t html -t kotlin -t swift -t dart
   ```
   Classify every hit: user content (leave it) or chrome (replace with the project's icon set). Target: **0 in chrome**, and write the count down before and after.
10. **Count the icon sets and their weights.**
    ```bash
    # icon packages actually installed (should print exactly one name)
    grep -oE '"[^"]*(iconify|lucide|heroicons|phosphor|tabler|material-symbols|react-icons|icons-material)[^"]*"' package.json | sort -u
    # stroke widths present in the source (should be exactly one)
    grep -rho 'stroke-width="\?[0-9.]\+' src | sort | uniq -c
    # distinct icon sizes in use (should be two)
    grep -rho '\(size\|width\|height\)={"\?[0-9]\+' src/components | sort -u
    ```
    One package, one stroke width, two sizes. More than that is the finding, and it is D6.3, not a taste question.

Paste the results as a table: section, severity, evidence, smallest fix. Stop at ten findings — beyond that you are listing taste, not defects.

## E. False positives — do not "fix" these

- **A small caps label that carries information.** "BETA", "Adults only", "Seoul", "Free". The pattern is slop when it restates the heading, not when it tells you something.
- **Cards when the items are genuinely discrete and comparable** — pricing plans, products, testimonials with different authors. The failure is a card around every paragraph, not cards at all.
- **Arrows where direction is the content** — next/previous, "read the full report ↗", a single primary CTA.
- **A repeated element that is a real list.** A settings row repeated eight times is correct design. The failure is a marketing block repeated three times for emphasis.
- **Gradients, illustration, big type, generous whitespace** — all fine. The rubric is about whether elements earn their place, not about minimalism.
- **Density on a data-heavy screen.** A dashboard that needs 30 numbers should show 30 numbers. D4.4 is about density that hurts scanning, not about sparse-for-its-own-sake.
- **Emoji in user content.** A note title, a chat message, a mission name, a file the user named — that is their text, and it is not chrome. Do not strip it.
- **A deliberate emoji-forward voice.** A brand whose tone is warm, or a product for older and non-technical users where a familiar pictogram is read faster than a line icon. The distinction is decision versus default: one or two chosen places at a stated size is design; a pictogram in every empty state and every heading is a generator filling slots.
- **Brand marks that are emoji.** Some products ship a mascot drawn as emoji. One mark, consistent, is an identity; it does not license the rest of the chrome.
