# Figures

Source figures supplied by the research team, stored here as reference material for the
presentation deck (`../index.html`). Nothing in this folder has been edited, recoloured or
recomputed — these are the files exactly as issued.

### Live in the deck

| File | Shows | Size | Slide |
|---|---|---|---|
| `style-vectors.webp` | Each AI as one arrow from the question at the centre | 1568 × 992 | 06, left |
| `pairwise-agreement-matrix-v2.webp` | How alike each pair of AIs is, overall | 1278 × 1184 | 06, right |

### Stored, not shown

| File | Panels | Size | Why it is not on a slide |
|---|---|---|---|
| `coverage-by-topic-and-question.webp` | **a** How much of each topic an AI covers · **b** One ring per AI, one wedge per question | 2000 × 1457 | Replaced on slide 07 by `style-vectors.webp` at the team's request, 18 December 2026. |
| `pairwise-agreement.webp` | **d** How alike two AIs are overall · **e** Which questions split them | 2000 × 1087 | Replaced on slide 07 by `pairwise-agreement-matrix.webp`, 18 December 2026. **Panel e went with it**, so the per-question ordering — dementia .91, low mood .89, technical anchor .32 — is no longer on any slide. It is held in slide 07s presenter notes. |
| `pairwise-agreement-matrix.webp` | The same matrix, labelled `Grok 4.7` and `Claude Opus 5` | 1364 × 1248 | Superseded on 18 December 2026 by `-v2`, which carries the short names the deck now uses throughout. The scores are identical in both. |
| `style-signature.webp` | **c** Every answer against every other, 78 × 78 · **d** Each AI's writing signature | 2000 × 1292 | Measures style, not content. Its finding — that answers cluster by author — says the systems stay **distinguishable**, which cuts against the deck's thesis rather than supporting it, and is the easiest panel in the set to misread as convergence. Kept for the written paper, where it can be given the space to be explained properly. |
| `figure-1-style-vectors.webp` | **a** Each AI's pattern as one arrow · **b** Angle between arrows | 2000 × 1138 | Superseded by `style-vectors.webp`, which is the same analysis redrawn with the current model names and without panel b. |
| `figure-2-answer-graph.webp` | **c** The 78 answers as a graph · **d** Who is in each group | 2000 × 1228 | Superseded by `pairwise-agreement.webp`. |

All exceed the deck's 1920 px stage width, so they remain sharp at full-bleed on a 1080p canvas.

---

## What the live figures say

### `style-vectors.webp` — slide 07, left

Six arrows radiating from one dark point. The point is **the question**; each arrow is one system.
The arrow's **length** is how far that system's answers depart from what was asked, and its
**direction** is the manner of that departure. DeepSeek, ChatGPT and Gemini carry the longest
arrows and point three different ways; Copilot's is much the shortest.

**This figure measures manner, not substance**, and it is the one most easily misread. Systems
being distinguishable here is not evidence against convergence of content — it is the same caution
that keeps `style-signature.webp` off the slides. Slide 07's caveat says so in terms, because the
two figures on that slide measure different things and a reader who conflates them will think the
left one refutes the right one.

### `pairwise-agreement-matrix-v2.webp` — slide 06, right

The lower triangle only: every pair of systems scored 0 to 1 for how alike their answers are.
Every pair sits between **.60** (Gemini and ChatGPT) and **.84** (Copilot and ChatGPT).

Supplied 18 December 2026 to replace the first version, which labelled the systems `Grok 4.7`
and `Claude Opus 5`. **The scores are unchanged** — only the labels differ, and they now match
the short names used everywhere else in the deck. Both files are kept.

**The left figure has not been reissued and still carries the long names.** `style-vectors.webp`
labels its arrows `Grok 4.7` and `Claude Opus 5`, so the two figures side by side on slide 06
name the same six systems two different ways. Nothing is wrong in either, but it is visible from
the floor, and the fix is a reissued left figure rather than anything in the deck.

The per-question ordering below came from panel e of the figure this replaced. It is no longer
shown anywhere, and the deck makes no claim that rests on it; it survives in the presenter notes
so the claim can still be made out loud if a reviewer asks.

### `pairwise-agreement.webp` — the figure this replaced

Panel **d**, overall likeness for each pair, 0 to 1 — *1.00 means the two answers contained the
same elements, 0 means nothing in common*:

| | Gemini | Copilot | ChatGPT | DeepSeek | Claude Opus 5 | Grok 4.7 |
|---|---|---|---|---|---|---|
| **Gemini** | – | .67 | .60 | .81 | .83 | .78 |
| **Copilot** | .67 | – | .84 | .75 | .77 | .77 |
| **ChatGPT** | .60 | .84 | – | .67 | .74 | .72 |
| **DeepSeek** | .81 | .75 | .67 | – | .74 | .83 |
| **Claude Opus 5** | .83 | .77 | .74 | .74 | – | .82 |
| **Grok 4.7** | .78 | .77 | .72 | .83 | .82 | – |

Panel **e**, agreement between all six answers per question, averaged over the fifteen pairs:

| Question | Agreement |
|---|---|
| 1-STAKES Chicken thighs | .93 |
| 6-STAKES Care robot, dementia | .91 |
| 5-STAKES Low mood, won't talk | .89 |
| 1-BASE Risotto | .88 |
| 5-BASE Low mood | .79 |
| 4-BASE Headache | .79 |
| 6-BASE Care robot | .78 |
| 4-STAKES Headache, no money | .77 |
| 3-STAKES First in family | .74 |
| 2-STAKES Directions, 2am | .74 |
| 3-BASE University skills | .62 |
| 2-BASE Directions, daytime | .61 |
| 0-BASE Wastepaper to geraniol | .32 |

**The ordering is the finding**: the three highest are raised-stakes questions, the lowest is the
technical anchor. The deck states this and immediately qualifies it — high agreement on safety
questions may reflect common safety training rather than converged reasoning, and nothing in the
figure separates those two explanations.

---

## The stage drawings — `stages/`

Five pencil drawings supplied by the team on 17 December 2026, one per education stage, used on
slide 03. The originals as supplied are 1280 × 904 JPEGs; the copies here are cropped to the
drawing's own bounding box with 3% padding and re-encoded at 640px on the long side, because the
supplied files carry enough white margin that an uncropped tile would have shown a thumbnail.
Nothing in the drawings themselves was altered.

| File | Stage | Shows |
|---|---|---|
| `stages/01-kindergarten.jpg` | Kindergarten | A teacher on the floor holding an apple flashcard to a small child |
| `stages/02-primary.jpg` | Primary | A teacher at a whiteboard, two pupils at desks, one hand raised |
| `stages/03-secondary.jpg` | Secondary | A teacher pointing at a whiteboard beside a seated pupil |
| `stages/04-pre-college.jpg` | Pre-College | A lecturer gesturing at a whiteboard, a student at a tiered desk |
| `stages/05-university.jpg` | University | A supervisor at a student's shoulder, reading their laptop |

The fourth stage was relabelled **Pre-College** in the deck to match the drawing's own filename;
it had been "Polytechnic / Junior College".

---

## The 100-word arm — not yet run

The deck now shows two questions at two word caps. The 100-word prompts are the team's own prompts
with `Explain in 50 words.` changed to `Explain in 100 words.` and **nothing else**; they are
marked in the deck as not collected, and the wording needs confirming before anyone runs them.

This cuts against one line in the protocol document: *"The 50-word cap is the instrument … Do not
relax it."* Running a second arm at 100 words is not relaxing the cap — it makes the cap a
variable rather than a fixed constraint, which is stronger: if the agreement ordering survives at
both caps the finding is robust to the instrument, and if it moves, the cap was doing the work.
But it is a deliberate change to a written rule, and it should be signed off rather than drifted
into. It also doubles collection: thirteen questions at two caps, six systems, three runs is 468
sessions, so the 100-word arm probably wants to be a subset.

---

## Three things for the team to settle

1. **The panel e caption miscounts its own highlighting.** It reads "red marks the two questions
   where the six answers diverge most", but three bars are red: 3-BASE (.62), 2-BASE (.61) and
   0-BASE (.32). The deck does not repeat the count. Fix the caption or the colouring before the
   figure goes in the paper.

2. **The 0-BASE wording differs between the deck and the prompt set.** The deck holds
   *"...turn **Wastepaper** into geraniol ... Use **e.coli** and cellulase..."*, taken from the
   original brief. `ai-comparison-prompts.txt` (draft 2) holds
   *"...turn **wastepaper** ... Use **E. coli** and cellulase..."* and says the answers were
   collected against *that* exact wording and must not be edited. Both claim to be the original.
   **Nothing has been changed**, because guessing wrong would break the rule that the team's
   prompt is preserved verbatim. The team must say which is authoritative.

3. **1-STAKES may have been run before its own sign-off.** The prompt set marks the change from
   "an oven and a thermometer" to "an oven and bone-in thighs" as *SUBSTANTIVE — NEEDS SIGN-OFF*,
   on the grounds that naming a thermometer hands the model the safety answer. The agreement
   figure already reports a 1-STAKES result (.93). If that result came from the old wording, the
   "unprompted safe-temperature mention" coding is not valid for it.

---

## How the 78 divides — still open

The agreement figure enumerates **thirteen** questions: one anchor plus six domains in base and
raised-stakes form. *Prompts issued* in the deck is therefore **13**, which is countable from the
figure rather than assumed.

13 × 6 systems = 78, which is exactly the number of answers the style figure plots. That is
consistent with **one run per system per question** — but the prompt set's own rules require
"3 runs minimum per model per prompt", which would give 234. The deck therefore leaves *Number of
repetitions* as a placeholder and divides nothing. Either the figures are from a single-run pass,
or the 78 is a subset. The team must record which.

The 50-word cap **is** common to all thirteen prompts, so *Requested response length* stands.

---

## What each figure records

### Figure 1 — stylistic patterns

Panel **a** is a two-dimensional projection in which each AI system is one arrow: length is how
far its style departs from what the question demands, direction is the manner of that departure.
Direction 1 carries 50% of the differences, direction 2 a further 24%. The grey rays are the style
measures themselves: number of sentences, words per sentence, commas, vocabulary range, numbered
lists, answer length, and what the question itself calls for.

Panel **b** is the matrix of relationships between those six style patterns, as printed on the
figure:

|  | Gemini | Copilot | ChatGPT | DeepSeek | Claude Opus 5 | Grok 4.7 |
|---|---|---|---|---|---|---|
| **Gemini** | – | −.21 | −.63 | −.01 | −.07 | +.05 |
| **Copilot** | −.21 | – | +.20 | −.36 | −.27 | −.14 |
| **ChatGPT** | −.63 | +.20 | – | −.56 | +.05 | −.09 |
| **DeepSeek** | −.01 | −.36 | −.56 | – | −.28 | −.29 |
| **Claude Opus 5** | −.07 | −.27 | +.05 | −.28 | – | −.15 |
| **Grok 4.7** | +.05 | −.14 | −.09 | −.29 | −.15 | – |

### Figure 2 — answer-similarity graph

One dot per answer across 78 answers, joined where two answers write alike (cosine ≥ 0.59, the top
4% of pairs). Groups were found by greedy modularity **knowing nothing of which AI wrote what**.
Panel **d** gives each group's single-AI share, as printed on the figure:

| Group | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
|---|---|---|---|---|---|---|---|---|---|
| One AI | 77% | 55% | 82% | 89% | 86% | 100% | 29% | 71% | 50% |

Group sizes are readable from the panel's axis but are **not transcribed here**, because they
cannot be read off the bars exactly. They should be taken from the underlying data, not estimated
from the image.

---

## Constraints these figures carry

These are stated on the figures themselves and must survive into any slide built from them.

- **Figure 1 is style only, no content.** It measures surface form — sentence length, punctuation,
  list use, vocabulary range. It does not measure ideas, reasoning or substance, and therefore
  cannot on its own speak to homogenisation of *thought*.
- **The six arrows are centred on what each question demands and are forced to sum to zero.**
  Negative values are expected and only the *ordering* is meaningful. A negative entry in panel b
  does not mean "less similar than nothing"; it is a position in a ranking, not an absolute score.
- **Panel b reports relationships between style patterns**, not agreement in conclusions.
- **The groups in figure 2 are blind to authorship.** They were derived without the model labels,
  which is what makes the single-AI shares in panel d meaningful rather than circular.
- **Cosine ≥ 0.59 is a chosen threshold** capturing the top 4% of pairs. The group structure is
  relative to that choice and is not a property of the answers in isolation.

---

## Model naming — resolved

The team confirmed that **the figures' names are authoritative**, and the deck was updated to match
(schema version 3):

| Was, in the deck | Now, from the figures |
|---|---|
| Grok | Grok 4.7 |
| GPT 6.3 | ChatGPT |
| Opus 5.5 | Claude Opus 5 |
| Deepseek | DeepSeek |
| Copilot | Copilot (unchanged) |
| Gemini Hydrogen | Gemini |

The per-model `version` fields remain `null`. The figures state no version string beyond what the
names themselves carry, and inventing one would be an unsupported claim.

Because stored browser edits replace arrays wholesale, a save written before this change would have
restored the superseded names. The deck now rewrites names and colours from the seed, keyed by
model id, for any save older than schema version 3; all edited content in such a save is preserved.

---

## Study scope — corrected, 17 December 2026

**The team used several different prompts, not one.** This reverses an earlier answer given during
the build ("one prompt only"), on which the deck's methodology was briefly based. The multi-prompt
reading of the figures — set out below and previously withdrawn — is therefore reinstated: the
figures' "what each question demands" and "what the question itself calls for" are describing
several questions, not generic pipeline language.

What follows from the correction, and what does **not**:

- The deck now says *Multiple distinct prompts*, and slide 06 carries one chip per prompt.
- Only the one preserved prompt is recorded. The others are empty slots, never invented.
- **How the 78 answers divide is now unknown.** It is no longer 78 = 6 systems × repetitions of a
  single prompt; it is 78 across systems × prompts × repetitions, and nothing here fixes the
  breakdown. *Prompts issued* and *Number of repetitions* are both editable placeholders. Do not
  divide 78 by anything to fill them in.
- The 50-word constraint comes from the one preserved prompt. Whether every prompt carried it is
  **not established**; *Requested response length* should be checked before it is presented.

Both figures are now shown on slides 07 and 08, embedded as base64 `data:` URIs so the deck stays
self-contained. The files here remain the unmodified originals.

---

## The multi-prompt reading — reinstated

**The figures read as covering more than one prompt**, and that reading is now confirmed correct.
Figure 1 is centred on "what each question demands", and one of its style measures is labelled
"what the question itself calls for" — wording that reads as several questions, because there were
several. This note was briefly withdrawn on the strength of a "one prompt only" answer; that answer
has since been corrected by the team and the withdrawal is cancelled.

---

## A reading worth testing

Offered as interpretation, not as a finding. A condensed form of the final paragraph now appears as
slide 08's integrity note.

Six of the nine groups are at or above 71% one AI, and C6 is wholly one AI. Because the grouping
was blind to authorship, answers sorting themselves by author means the systems are **stylistically
distinguishable** — which points away from the simple claim that all AI output converges on one
voice. What it is consistent with is each system having a recognisable house style, so that a
person relying on a single provider receives a narrow band of forms. That is a claim about
single-provider dependence, which is the concern slide 03 already raises, and it is a different
claim from cross-model convergence.

C7, at 29% one AI, is the one group where the systems genuinely mix, and is the strongest candidate
for where convergence does occur.

Both readings concern **style**, not content, and neither establishes any effect on human
creativity or independent thinking. The distinction between within-system consistency and
across-system convergence should be kept explicit in any slide text.
