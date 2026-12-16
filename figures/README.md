# Figures

Source figures supplied by the research team, stored here as reference material for the
presentation deck (`../index.html`). Nothing in this folder has been edited, recoloured or
recomputed — these are the files exactly as issued.

| File | Panels | Size | Format |
|---|---|---|---|
| `figure-1-style-vectors.webp` | **a** Each AI's pattern as one arrow · **b** Angle between arrows | 2000 × 1138 | WebP |
| `figure-2-answer-graph.webp` | **c** The 78 answers as a graph · **d** Who is in each group | 2000 × 1228 | WebP |

Both exceed the deck's 1920 px stage width, so they remain sharp at full-bleed on a 1080p canvas.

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

## Study scope — resolved

The team confirmed **one prompt only**. The 78 answers are therefore repeated trials of that single
prompt across the six systems, and the figures' "each question" wording is generic pipeline
language rather than evidence of several prompts. Slide 05's "Identical prompt" stands unchanged.

The **number of repetitions per system is still open**: the figures state 78 answers in total but
give no per-system breakdown, so slide 05's *Number of repetitions* remains an editable placeholder
rather than an assumed 13.

Both figures are now shown on slides 07 and 08, embedded as base64 `data:` URIs so the deck stays
self-contained. The files here remain the unmodified originals.

---

## Superseded note — the multi-prompt reading

Kept for the record. **The figures appeared to cover more than one prompt.** Figure 1 is centred on
"what each question demands", and one of its style measures is labelled "what the question itself
calls for" — wording that reads as several questions. The team has since confirmed a single prompt,
so this reading is withdrawn; the phrasing reflects an analysis pipeline written to generalise over
questions and applied here to one.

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
