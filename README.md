# Frontier Design Skill

A design skill for AI coding agents — Claude Code, Codex, Cursor, or anything that can read a file — for building and reviewing web pages, app screens, and components that don't read as AI-made.

It joins two things that are usually kept apart:

- **What reliably fails.** Contra Labs' [Frontier Design Benchmark](https://contralabs.com/frontierdesign/rubric) grades model output against 35 design rubrics. Re-aggregating the published per-model grade counts gives 23,131 aspect grades over 23 models — and six aspects absorb most of the misses. They are not the aspects people usually worry about.
- **How to decide what to build.** Gestalt — the first model to outrank human designer outputs on that same benchmark — is built around the opposite of "prompt and hope": settle the design direction first, then direct the coding. The benchmark's human golden designs were made the same way: three moodboard directions, review, build, feedback, iterate.

The skill turns both into a loop an agent can run: **three directions → score them against the highest-failure aspects → pick one → implement → self-critique with a decoy → verify with evidence.**

## The numbers that shaped it

Failure rates below are pass rates across all 23 models, from the benchmark's own published grade counts (pass / minor / major per aspect).

| Aspect | Pass rate | In practice |
|---|---|---|
| D6.3 Restraint & purposefulness of elements | **3%** | Containers, dividers, pills, decorations and labels that have no reason to exist |
| D11.2 Readable text size | **10%** | 9–12 px secondary text, "fine print" that a person over 50 cannot read |
| D9.2 Message clarity & information sufficiency | **11%** | A reader cannot tell in seconds what this is and what to do next |
| D9.4 Content credibility & factual coherence | **16%** | The copy describes something the screen does not show |
| D6.6 Craft finish & refinement | **16%** | Placeholder boxes, half-finished sections shipped as final |
| D9.1 Copy quality, tone & correctness | **22%** | The same slogan formula repeated in every heading |

Meanwhile the aspects everyone tunes first are close to solved: typeface choice **82%**, colour discipline **80%**, touch target size **79%**, palette **77%**, shadows and decoration **75%**. Changing a palette rarely fixes an AI-looking page. Removing the boxes does.

A useful counterweight from the same data: on expert blind preference Gestalt sits first (Elo 1941, 90% win rate over 453 votes), but on the 35-rubric score it sits fifth — 83.3, behind GPT-6.2 Astra at 87.1 and three Claude models. Taste wins votes; execution wins rubrics. A good design needs both, so this skill keeps exploration for the first and measurement for the second.

## What's inside

| File | What it is |
|---|---|
| `SKILL.md` | The skill itself. Core loop, decision rules, prompt templates, verification protocol. This is the file an agent reads. |
| `references/rubric-35.md` | All 35 rubrics: area, dimension, name, the ten principles Contra publishes verbatim, and pass rates recomputed from the published grade counts. |
| `references/slop-checklist.md` | The AI-tell checklist with the benchmark's published statistics, the emoji-as-icon audit, plus grep-able and measurable self-review steps. |
| `references/exploration-first.md` | The three-direction workflow in detail: direction card, comparison matrix, decoy critique, evidence table. |

## Use it with Claude Code

Project-level (recommended — the skill travels with the repo):

```bash
mkdir -p .claude/skills
git clone --depth 1 https://github.com/caramelpopcornKHU/frontier-design-skill.git .claude/skills/frontier-design
```

Claude Code discovers skills as `.claude/skills/frontier-design/SKILL.md`, so this lands as `frontier-design`. For every project, clone into `~/.claude/skills/frontier-design` instead.

Then just talk about design work; the skill's description makes it load on UI tasks. Or invoke it explicitly:

```
Use the frontier-design skill. Before writing any code for the pricing page,
give me three directions, score them against the six highest-failure aspects,
and wait for my pick.
```

**With other agents** (Codex, Cursor, Aider, custom scripts): point them at `SKILL.md` and `references/`. There is nothing Claude-specific in the content. If your agent takes a single instruction file, add one line to `AGENTS.md` or `CLAUDE.md`:

```
@.claude/skills/frontier-design/SKILL.md
```

**For a review-only pass**, ask for the audit without the build:

```
Read references/slop-checklist.md and audit the current implementation.
Report pass / minor / major for each checklist section, quote the evidence
(file:line or selector), and propose the smallest fix per issue. Do not edit.
```

## What it is opinionated about

- **One primary action per screen.** If two controls read as primary, neither does.
- **A type scale you can count on one hand.** Six sizes on the web, seven in an app. Two sizes one pixel apart do not create hierarchy; they erase it.
- **No decoration without a job.** No arrows on every card, no "01 02 03" section numbers, no pill around a single word because it looked empty.
- **One icon set, and no emoji in the chrome.** Icons come from a single [Iconify](https://iconify.design) set — Lucide, Phosphor, Tabler or Material Symbols — at one stroke weight and two optical sizes, chosen during exploration. Emoji render differently per OS, carry uneven weight next to a line icon, and read as filler to screen readers; they belong in user content, or in chrome as a deliberate, limited exception.
- **Numbers come with a method.** "Looks cleaner now" is not a result. A count of font sizes, corner radii, containers, and a before/after screenshot is.

## What it will not do

- It will not make a design good on its own. The rubric catches mistakes, not taste — the benchmark says so explicitly when human golden designs score 73.6 on the rubric yet win 74% of blind votes.
- A low slop score is not a win. DeepSeek V4 Pro reads 1.2 on the slop detector, the same as the best model, because its pages are unfinished. Unfinished is not human.

## Sources and date

Facts and figures here were read from these pages on **2026-12-04**. The benchmark is updated over time; re-check the numbers after a few months.

- Rubric, slop detector and the per-aspect grade data: <https://contralabs.com/frontierdesign/rubric> and the page's data file `https://contralabs.com/frontierdesign/js/rubric.js`
- Method, tasks, votes: <https://contralabs.com/frontierdesign/methodology>
- Leaderboard / Elo: <https://contralabs.com/frontierdesign/leaderboard>
- Slop pattern statistics and the human-golden process: <https://contralabs.com/frontierdesign/blog>
- Gestalt: <https://gestalt.stream/> ("Great design comes from exploration…"); its design-first / directs-coding-models split is described in press coverage of its 2026-12-02 reveal, <https://rohtext.de/ki/gestalt-enttarnt-ben-south-enthullt-design-ki>
- Icon sets, counts and per-platform usage: <https://iconify.design> and <https://iconify.design/docs/icons/> (stated there as over 300,000 icons from more than 200 open-source sets), read 2026-12-04.

Attribution: the 35 rubrics, their names, the ten published principles, the grade counts and the slop statistics belong to Contra Labs. Gestalt is by The Creativity Company. This repository is an independent summary for agent use; it is not affiliated with or endorsed by either, and the detailed scoring criteria for each rubric (beyond the ten published principles) are not public.

## 한국어 요약

AI 코딩 에이전트가 화면을 만들 때 "AI 티 나는" 결과를 줄이기 위한 디자인 스킬입니다.

- **기준**: Contra Labs의 Frontier Design Benchmark(35개 루브릭, 모델 23개, 항목별 채점 23,131건)와 Gestalt의 "디자인을 먼저 정하고 코딩은 그다음" 방식.
- **핵심 수치**: 가장 많이 떨어지는 항목은 요소의 절제 3%, 읽을 수 있는 글자 크기 10%, 메시지 명확성 11%, 마감 16%, 화면·카피 일치 16%, 카피 품질 22%입니다. 반대로 팔레트(77%)와 서체 선택(82%)은 이미 잘합니다. 색을 바꾸는 일보다 상자와 장식을 덜어내는 일이 효과적입니다.
- **쓰는 법**: `SKILL.md`를 클로드 코드의 `.claude/skills/frontier-design/SKILL.md`로 두면 디자인 작업에서 자동으로 읽힙니다. 다른 에이전트는 `SKILL.md`와 `references/`를 직접 읽게 하면 됩니다.
- **작업 순서**: 코드 전에 방향 3개 → 실패율 상위 6개 항목으로 비교 → 하나 선택 → 구현 → 가짜 비평 1개를 섞은 자체 비평 → 수치와 스크린샷으로 검증.
- **아이콘**: UI 아이콘은 이모지로 대신하지 않고, 탐색 단계에서 Iconify(`lucide`·`ph`·`tabler`·`material-symbols` 등)에서 한 세트를 골라 굵기·크기를 통일합니다. 이모지는 사용자 콘텐츠나 의도한 예외에만 쓰고, 기본값으로 쓰지 않습니다. 같은 이유로 아이콘 세트를 두 개 섞는 것도 서체를 두 개 쓰는 것과 같은 결함으로 봅니다.
