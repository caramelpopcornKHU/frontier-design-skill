# Exploration first, implementation second

The order in which design decisions get made is the largest single difference between output that reads as designed and output that reads as generated. This file covers that order in practice: the direction card, the comparison matrix, the decoy critique, and the evidence that closes a round.

## Where the method comes from

**Verified, from primary sources:**

- Gestalt's own site states the premise in five words: *"Great design comes from exploration…"* (<https://gestalt.stream/>). Gestalt is The Creativity Company's design model and tops the Frontier Design Benchmark's blind preference ranking (Elo 1941, 90% win rate).
- Its working split — settle a visual direction first, then direct coding models to implement it — is described in press coverage of the 2026-12-02 reveal (<https://rohtext.de/ki/gestalt-enttarnt-ben-south-enthullt-design-ki>). The team has not published its architecture, so treat the split as reported practice, not a documented spec.
- Contra Labs made its **human golden designs** the same way, and this part is documented: *"Designers were first asked to create a moodboard of 3 design directions. We reviewed their moodboards and gave feedback. They then built the site based on the moodboard with tools of their choice… our team gave feedback and the designers iterated on the design."* (<https://contralabs.com/frontierdesign/methodology>)
- Rubric reviews were calibrated with **decoy critiques mixed in**, so reviewers had to judge rather than agree (<https://contralabs.com/frontierdesign/rubric>).

**Inferred, and worth knowing it is inferred:** that three directions is the right number, that a structured score beats a gut pick, and that one round of critique is better than two. These come from the practice above, not from a controlled study.

**Why taste and execution are separate problems:** rubric score correlates with designer preference at r = 0.88 — high, but the human golden designs still score only 73.6 on the rubric and win 74% of blind votes. A workflow that only optimizes rubrics produces execution without direction. A workflow that only explores produces direction without finish. Run both halves.

## The direction card

One card per direction, three cards, in the conversation. No files, no code, no mockups. A paragraph each.

```
Direction B — "one surface, three lines"

  One sentence   The booking confirmation keeps one filled surface (the booking
                 itself); date, party size and venue become plain type on the
                 page background under a single hairline.
  Palette        existing tokens only; new colours: 0
  Type           from the scale: 16 body / 20 subhead / 28 total / 48 venue name
  Icons          lucide, 2 px stroke, 16 px inline / 20 px in the header
  Layout         receipt-like left column, actions bottom-aligned to the column
                 edge, no second card
  Gain           D6.3 (6 containers → 1), D1.1 (total price becomes the anchor),
                 D2.4 (4 steps instead of 9)
  Cost           loses the "card per section" scannability for very long bookings;
                 needs a divider rule that holds at 360 px
  Risk           low — one screen, no shared components touched
```

Rules that make the exercise worth doing:

- **Differ structurally, not chromatically.** If two cards share a layout and only the accent colour changes, you have one direction. The structural move is what users feel: what becomes a surface, what becomes type, what disappears, what moves.
- **State the cost.** A direction with no cost is a preference, not a design decision. Writing the cost down is what stops the mid-build pivot: the trade is already acknowledged.
- **Name the aspects it buys.** Use rubric IDs. "Feels cleaner" cannot be reviewed later; "D6.3 and D1.1" can.
- **Name the icon set on the card.** Falling back to emoji is a decision a card can make, but it has to be written as one ("emoji only, warm tone, older audience") — not left as the default the build happens to take. The set, its stroke weight and its two optical sizes cost one line here and save an audit later.
- **No new tokens unless the third direction needs one to be judged fairly.** Default to zero new colours, zero new typefaces, zero new shadows. The evidence says new palettes rarely fix anything: D3.1 passes 77% of the time even for models.

### When there is no time for three directions

Write three one-line alternatives in the same message and pick. Ten minutes. The value is not the artifacts; it is that the first idea stops being the only idea. Skipping this step is how a page ends up with the first plausible layout, which is exactly what makes it generic.

## The comparison matrix

Score each direction on the six lowest-passing aspects, high / medium / low. Then add any aspect that the screen's job makes critical (a form adds D8.2 and D4.4; a data screen adds D7.4 and D1.1; a long-scroll marketing page adds D4.6 and D9.3).

| | D6.3 restraint | D11.2 text size | D9.2 clarity | D9.4 credibility | D6.6 finish | D9.1 copy | total |
|---|---|---|---|---|---|---|---|
| A — keep three cards | med | high | med | high | med | med | 3 strong |
| **B — one surface, three lines** | **high** | **high** | **high** | high | high | high | **6 strong** |
| C — two columns, no card | high | med | low | high | med | med | 2 strong |

Read it like this:

- **A tie on the totals is decided by restraint.** The direction that removes something wins, because D6.3 is the single lowest-passing aspect across 23 models (3%) and because removal is reversible: adding an element back is easy, deciding what to remove is the hard part.
- **A direction that scores low on D9.4 loses outright.** Credibility failures ("the copy promises what the screen does not show") are the ones that make a product look fake rather than amateur.
- **Do not average away a red.** Three highs and three lows is not "medium"; it is a direction with a hole in it, and the hole will be what a reviewer notices.

Then one sentence of reasoning, in the same message:

> Chose B: it removes four of six surfaces on the screen (D6.3), makes the total the visual anchor (D1.1), and needs no new tokens. C was closer visually but the two-column split buries the confirmation time on phone.

## Build the chosen direction — and only it

While building:

- Hold the budgets (type steps, radii, spacing). Fixing a type scale afterwards is a redesign wearing a cleanup's clothes.
- When a better idea appears, append it to the direction card as "next round" and keep going. The failure mode this prevents is concrete: switching direction halfway leaves two half-applied systems, which reads worse than either direction finished.
- Keep the change reviewable. If the direction touches shared components, land the screen first, then the components, then the tokens — in that order, so each step can be judged.

## Critique with one decoy

After the build, write three critiques of your own output:

1. A real defect you can point at (with a screenshot or a file:line).
2. A real defect you are tempted to dismiss.
3. **A decoy**: plausible, specific, and wrong. It should sound like something a reviewer would say — "the palette is too cold for a booking product" — while the brief asked for a cool palette and the screen is consistent with it.

Then judge: fix 1 and 2, dismiss 3 with one line of reasoning.

Two things this buys:

- **Calibration.** The benchmark's designers reviewed rubric critiques with decoys mixed in, precisely so that agreement could be told apart from judgement. If you fix all three, you were not judging.
- **A ceiling on scope.** The critique justifies the fixes; it does not license a redesign. Three critiques, at most three fixes, then stop.

Do not run the critique loop twice in one round. A second loop finds cosmetic issues and introduces new ones.

## Evidence that closes a round

A round ends with a table, not an adjective.

| Check | Method | Before | After |
|---|---|---|---|
| Type steps | count distinct `font-size` values | 9 | 4 |
| Radii | count distinct `border-radius` values | 6 | 3 |
| Surfaces on screen | `querySelectorAll` count | 6 | 1 |
| Smallest text | smallest rendered size + what it is | 11 px (helper) | 15 px |
| Primary actions | blurred screenshot count | 2 | 1 |
| Icon sets / stroke widths | packages in the manifest, `stroke-width` values in source | 2 sets / 3 widths | 1 / 1 |
| Emoji in chrome | source sweep (slop-checklist §D9) | 14 hits | 0 |
| Clipping at 360 px | screenshot | 2 cut rows | 0 |
| Text at 200% | screenshot | 3 clipped lines | 0 |
| Not checked | list what you could not run | — | real-device font metrics |

Two habits worth keeping:

- **Screenshot the built state, at the end, in one shot.** A screenshot from the previous build is not evidence about this one.
- **Write "not checked".** If there is no emulator, no browser or no device, that row says so. A verification table with an honest hole in it is worth more than a complete one that was inferred from source code.

## Cadence

- **One round per screen or per coherent slice.** Not per commit, not per file.
- **Two rounds is normal, three is the ceiling** for a single screen before the returns invert.
- **Stop when the remaining findings are cosmetic and mutually exclusive** — when fixing one introduces the other, the screen is done, and the next move is a different screen.
- **Carry the direction forward.** The next screen in the same product starts from the chosen direction as its baseline, not from zero. Three new directions are for new surfaces, not new files.
