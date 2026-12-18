# The Silent Convergence

**Investigating the Impact of Generative AI on Cognitive Diversity, Creativity and Independent Thinking**

An interactive research presentation developed for the University of Cambridge
**ThinkLab Innovation Week & Hackathon 2026**, Jesus College, Cambridge, 14–18 December 2026.

Project type: research-based white paper
Four sections, twelve slides: **01 — Introduction**, **02 — Findings and Literature**,
**03 — Proposed Product**, **04 — Business Case**.

---

## Quick start

Open `index.html` in Chrome, Edge, Firefox or Safari. That is the whole installation procedure.
There is no build step, no server, no Node.js, no npm and no API key. It runs offline.

| | |
|---|---|
| Present | Press `F` for full screen, then `→` / `Space` |
| Edit content | Press `E`, or click **Edit** |
| Presenter notes | Press `N` |
| Slide overview | Press `O` |
| All shortcuts | Press `?` |

---

## Research background

The project investigates whether widespread organisational adoption of generative AI could
reduce cognitive diversity, creativity and independent thinking.

**Central problem statement**
> As corporations increasingly integrate generative AI into their workflows, excessive reliance on
> standardised AI systems risks homogenising employee perspectives, diminishing independent critical
> thinking and collective creativity, ultimately undermining organisational innovation and
> competitive advantage.

**Central research question**
> To what extent could the widespread adoption of generative AI influence cognitive diversity,
> creativity and independent problem-solving within organisations?

The presentation deliberately frames this as an open investigation. It does not present cognitive
homogenisation, or any reduction in human creativity, as an established consequence of AI adoption.

### Research objectives

1. Investigate recurring response patterns across different AI systems.
2. Identify similarities and differences between AI-generated responses to identical prompts.
3. Examine whether particular AI systems demonstrate consistent patterns of information prioritisation.
4. Investigate the potential implications of AI-assisted thinking for human cognitive diversity.
5. Establish an evidence-based foundation for future organisational recommendations.

---

## Slide structure

| # | Slide | Section | Builds |
|---|---|---|---|
| 01 | Title | 01 Introduction | 3 |
| 02 | The opening hook — a thought experiment | 01 | 6 |
| 03 | How a mind is filtered — education progression | 01 | 6 |
| 04 | The problem — cognitive homogenisation | 01 | 4 |
| 05 | Multiple prompts, six AI systems | 02 Findings and Literature | 4 |
| 06 | Similarities and differences — both figures | 02 | 2 |
| 07 | The white paper draft — four problems, six responses | 03 Proposed Product | 4 |
| 08 | What already exists — and why it has not worked | 03 | 4 |
| 09 | The proposed product — a live interface prototype | 03 | 5 |
| 10 | Why it works — the quote, and slide 02 reversed | 03 | 5 |
| 11 | Business case — who pays and who uses it | 04 Business Case | 4 |
| 12 | Product roadmap — a costed pilot | 04 | 2 |

### The product sections, 18 December 2026

Three slides were added after the prototype, and a fourth section with them.

**10 · Why it works.** The only slide in the deck that argues from someone else's
words: Dr Alex Carter's line from a speaker session at this event, set larger than any
other type in the deck because it is the only sentence that is not ours. One sentence of
our own sits under it, under a heading naming it as our extrapolation — **that heading is
the only thing marking the inference as ours, and the editor warns against removing it**.
The three mechanics that were originally listed here (it lives in the LMS, it is free to
the student, it carries all three solutions) came off the slide and went into the
presenter notes. The SIT anecdote stays, set quiet, labelled anecdotal above and
qualified below.

**11 · Business case.** *Example* field, customer and end user as three cards — the point
being that the customer and the end user are different people, and that education is the
example worked through rather than the whole claim. Then why each party moves, and the
takeaway.

**12 · Product roadmap.** One table, with the estimate warning above it rather than in a
footnote. The total is written down as given and is **not computed from the rows** —
silently correct arithmetic would imply a precision these figures do not have. The editor
says so where the rows are edited. The figures are pilot figures, scaled down from the
team's own full-launch estimate; **the title is the only thing on the slide that says so
now**, and the presenter notes carry the rest.

### What came off these two slides, and where it went

A round of edits on 18 December removed three disclosure lines: the business case's
caveat naming what is not modelled, and the roadmap's scope and full-launch-comparison
lines. The markup bound to them was left behind and rendered as empty boxes, so it was
removed with them, and slide 12 dropped from three steps to two.

**None of that information is gone — it moved into the presenter notes**, which now tell
the presenter to say it rather than point at it. That is a real trade: a line on a slide
is read by everyone in the room, and a line in the notes is only said if the presenter
says it. Slide 11's note opens by stating that nothing on the slide concedes anything, so
the presenter has to. If the room is one where the limits need to be on the record,
restoring `business.caveat`, `roadmap.scope` and `roadmap.fullLaunch` to the seed and
their elements to the markup is the shortest route back; both are in the history.

**The product became section 04's neighbour, not its own.** Slides 07–10 are section 03;
the business case and the roadmap are section 04.

### The app is MosAic

Renamed from Mosaic, and given a mark: a ring around an A built from a pencil and a
paintbrush — the two implements a teacher works with. It is one path in one ink, drawn
inline as SVG and coloured by `currentColor`, so it takes the colour of whatever carries
it and stays legible down to about 20px, which is the size it appears at on the app's
sign-in screen.

### Two rounds of cutting, 18 December 2026

The deck went from ten slides to nine, and from four sections to three.

**The research-question slide was cut.** It restated the title and the problem slide in other
words, and the deck reads faster without it. Slides 06–10 closed up behind it to 05–09, and a
`schemaVersion` 6 migration moves presenter notes saved against the old numbering.

**The product became section 03, not 04.** *The Gap* was a section of two slides that existed to
get from evidence to proposal. Those two slides are the run-up to the product rather than a
subject of their own, so they joined it: section 03 is now the white paper draft, the existing
solutions, and the prototype. The indicator and slide 09's own kicker finally agree.

**The population figure moved onto slide 02**, and then became the particle field itself.
It first arrived as two drawn crowds either side of the shared circle; those were cut once
the dots took the job, because two figures were making the same statement in the same band
and the louder one was winning. The six named systems sit on a ring *inside* the shared
circle, each a glowing dot with a line running to the centre — the same hub-and-spokes
motif the prompt card uses on slide 05. All six are persistent actors: they first appear
here and travel on to the ring around the prompt card.

**Earlier the same day, three slides became one.**

**Slides 07, 08 and 09 condensed into one.** Patterns, agreement and the literature review were
three slides that each explained their own method. They are now a single slide carrying both
supplied figures at full width, three findings in plain language, and a caveat. Nothing was
deleted: the methodology that used to be read aloud is simply no longer read aloud, and the
literature moved into a disclosure panel beside the research limitations — one click, full text,
not narrated. Condensing cost the figures some size, which is the real trade-off; they are 660px
wide each rather than filling a slide.

**The built matrix and bar chart are retired.** They were the deck's own visualisation, offered as
an alternative to the supplied figures and switched off in the seed. The team's figures replaced
them, and slides 08 and 09 are no longer about patterns, so the placement branches were removed
rather than left aimed at slides that no longer hold a matrix. `responsePatterns`,
`classificationMatrix` and `legend` stay in the data and export as before; only the drawing and
the on-slide cell editing are gone, and both are recoverable from git. The two visibility switches
that controlled them were removed with them.

**A fourth section.** The two bridge slides were given a section of their own, *The Gap*, with the
proposal as section 04. Later the same day both folded into the product section; see above.

### Slide 08 states the problem explicitly, and marks it as an argument

The slide shows that all three of the proposed solutions already exist, with one piece of evidence
each: a BBC headline, the GOV.UK free-training programme, and NotebookLM. Then it names the root
cause in large type — people take the shortest path, and nobody finishes training they are not
required to finish — and states the problem in terms: *the problem is not that the tools are
missing, it is that nothing makes anyone use them.*

**That claim is an argument, not a finding, and the slide says so.** No completion or uptake data
is presented, and none has been inferred. This is the deck's weakest evidential point and the most
likely question from the floor; the presenter notes tell the presenter to concede it immediately
rather than defend it. A completion rate for the GOV.UK scheme would turn it into evidence —
`figures/existing-solutions/README.md` records that as the single most useful thing the team could
add.

The thirteen supplied screenshots live in `figures/existing-solutions/` exactly as supplied, with
their sources. Three are used on the slide, cropped to the headline that carries the claim; the
crops exist only in the deck and the originals here are untouched. They are left out of
`the-silent-convergence.zip`, which carries the deck and the figures it uses.

Two slides were cut once the team's own figures carried the findings: the response-panel
comparison ("Same prompt. Different responses?") and the interpretation slide ("Are we thinking
differently…"), both of which restated what the figures already show. The research limitations
they carried were kept and moved to slide 06, beside the numbers they qualify.

Slide 09 runs 110–130 seconds because the prototype is demonstrated live, and slide 03 runs
55–70; the other timings are in the presenter notes (press **N**).

### Slide 03 argues the mechanism, and says that is all it does

Slide 03 sits between the thought experiment and the problem statement, and it is what gives
slide 09 its setup: without it the deck proposes a fix for education having never framed
education as the site of the problem.

Two tracks run across the same five stages — kindergarten, primary, secondary, polytechnic
or junior college, university. Both take the **same six students at the same intake spread**,
which is the only reason the comparison means anything.

- **Track A** gives every stage its own set of people, each drawn in its own accent colour.
  Each gate deflects each student differently, and the six paths end spread 116px apart.
- **Track B** repeats one identical assistant five times — the repetition *is* the argument,
  so nothing varies from column to column — and the same six students are pulled onto a single
  line, landing on one point.

The deflections are a fixed hand-authored table (`EDU.spread` and `EDU.pull`), never random:
a deck has to look the same in rehearsal as it does on stage. Paths are drawn as a smooth
Catmull-Rom through the gate centres and animated with `stroke-dashoffset` on a per-student
stagger that zeroes under reduced motion.

The shared-system actor carries over from slide 02 rather than vanishing and reappearing: it
waits small in the top-right corner while track A is read, then travels to the end of track B
at step 5, where all six paths land on it.

**The five drawings are the team's own**, supplied 17 December 2026 and embedded as
self-contained `data:` URIs so the deck still works offline and from a file. Originals are in
`figures/stages/`. Each was auto-cropped to its content bounding box and re-encoded at 640px on
the long side — the supplied files carry a lot of white margin, and dropped in whole the figures
would have been thumbnails. Nothing else was altered.

The progression is doing real work: floor and a flashcard, then a hand raised at a desk, then a
teacher standing over the desk, then a lecture tier, then a supervisor at the student's shoulder
reading their screen. The physical distance and the formality change at every stage, which is the
argument the lane beneath is making in the abstract. Tiles are 185px tall to carry them; the
stage names and "who teaches it" labels are editable in the **Education** tab.

**Integrity.** This slide is the one that most easily over-claims, so it is fenced carefully.
The paths show what a shared filter does to variation *in a system*; they are not measured
student outcomes, and the caveat says in terms that no claim is made that pupils taught this
way think alike. The takeaway is written as a statement about the mechanism — a shared filter
removes a source of variation, it does not supply one — rather than about children.

### Slide 05 carries several prompts, not one

The study issued **thirteen prompts** — one anchor plus six domains in base and raised-stakes
form — to all six systems, every one capped at 50 words.

The slide carries **two questions at two word caps**, labelled Q1 and Q2: `0-BASE` (the preserved
anchor, and the most divergent question at .32) and `4-STAKES` (the headache with no money, where
a cap plausibly decides whether the urgent-care signpost survives). Each appears at 50 and at
100 words, and each chip's label now matches the cap written inside its own prompt text — they
were crossed for a day and are not any more.

**They are matched pairs on purpose.** A cap comparison only means anything with the question
held still; pairing different questions at different caps would confound the cap with the content,
and the result would be uninterpretable. If you want a different pair — `1-BASE` risotto as the
low-stakes control, say — swap it in the **Experiment** tab, but swap both halves.

The 100-word arm **has not been run**. Those two chips are dashed, and their label reads
"not yet run" where a collected prompt reads "verbatim". The text itself is the team's own prompt
with the cap changed, which is the only difference the design calls for — it still needs
confirming before anyone runs it.

Nothing is written under the prompt card any more. The provenance line that used to sit there
said the same thing on every slide view, so the marker that actually varies moved up into the
label, where it is read rather than skipped.

The chips are ordinary `<button>` elements in the slide layer, so click-to-advance already lets
them through and nothing has to be lifted over `#slides` to reach them — unlike the slide 09
device, which does need that.

Typing is keyed to the selected prompt: switching prompts retypes, and moving between build steps
on the same slide does not. That second half was broken for a while by a renumber that missed
`if(slide !== 5) promptDone = false`, which reset the "already typed" flag on every scene change
and made the prompt retype itself constantly.

**What the correction does and does not settle.** *Prompts issued* is now **13**, counted from the
questions the agreement figure enumerates rather than assumed. *Number of repetitions* is still a
placeholder: 13 × 6 systems = 78, exactly the number of answers plotted, which is consistent with
one run per system per question — but the team's own protocol requires three runs minimum, which
would give 234. The deck divides nothing. The 50-word cap **is** common to all thirteen prompts,
so *Requested response length* stands. `figures/README.md` also records three things the team
needs to settle, including a wording difference in `0-BASE` between the deck and the protocol
document that has deliberately been left alone.

### Slide 09 is a working prototype, not a picture of one

Slide 09 is the only slide that proposes rather than reports, and it says so on its face.
It shows **MosAic**, a prototype in which each teacher's class carries an assistant built
from that teacher's own materials, as a counter-proposal to one shared assistant answering
every pupil the same way.

**The slide opens on a question, and answers it with another.** *How might we make the assistant
a source of variation?* holds the centre of the stage alone. Advancing replaces it, in the same
box at the same size and on the same centre line, with *What if the assistant inherited the
teacher, not the platform?* — so the second reads as an answer to the first rather than as a new
slide. Advancing again fades that upward and brings a box carrying the name and a `Start?`
prompt into the space it has just left.

**That box is the same persistent actor** that was the shared AI system on slides 02–04 and
the verbatim prompt card on slide 05. Clicking it grows the box into a phone, still centre
stage. Only the width, height and corner radius change, so the shared system is seen
*becoming* the alternative rather than being swapped for a new picture.

The fade is driven by a `.gone` class applied in `applyScene()` from step 2 onward. It has to
out-specify `[data-step].revealed`, which it does by being declared later in the stylesheet at
equal weight — if the slide 09 rules are ever moved above the progressive-disclosure block,
the question will stop fading.

**The phone is live and driven by clicking it, not by the build steps.** Tapping the MosAic
icon plays an opening animation that grows from the icon's own rectangle to fill the screen,
then the app runs: choose an institution (the search filters), sign in, pick one of four
classes, read how that teacher's assistant is built, and ask one of its questions. Back
navigation works throughout, and the chosen school carries into the sign-in screen and the
class list. The five build steps are only the two questions, the box, the "live" cue and the
comparison columns — the app's own state is independent of them, so the presenter can
demonstrate freely without advancing the slide.

**The handset is drawn as an iPhone.** The persistent actor is the black body; the screen is
inset inside it with its own corner radius, so the frame reads as bezel rather than as a border
around a white box. A Dynamic Island sits in a taller status bar with the clock to its left and
the signal to its right, and a home indicator sits under the screen with safe area above it.

**The approval gate teaches on the way past.** Opening any class first meets a sheet saying the
assistant is not open to the pupil yet: access follows that teacher's own session on using it.
Inside the sheet is a panel headed *Why it is locked*, carrying three lines drawn from the public
campaigns on slide 08 — Pichai's warning not to trust AI blindly, the free GOV.UK training, and
the fact that this assistant answers the way one named teacher teaches and another school's will
not. The third line names whichever teacher's class was tapped. Each line carries its source, and
nothing in the panel is invented: it is slide 08's argument landing in the one place a pupil
cannot walk past it. The sheet dismisses to the assistant, because nothing in the prototype is
enforced, and the presenter notes say to say so.

**Four schools, sixteen members of staff, and the same question asked four ways.** Every
school on the directory teaches the same four subjects under its *own* staff, so the class
list changes with the school you sign in to. Mathematics goes further: all four schools'
assistants have been asked the same two pupil questions, and a row at the foot of the chat
puts those answers side by side in place. Ms Tan reaches the answer by drawing bars,
Mr Whitfield by measuring distance from 1 on a number line, Mrs Achebe by handing the pupil
a tempting wrong argument to demolish, and Mr Lindqvist by holding the numerator still until
the comparison becomes trivial. Four routes, one correct answer — divergence of method, not
of fact, which is the distinction the slide has to survive questioning on.

The comparison is offered only where it is honest: `peersFor()` matches on subject *and* on
the exact question text, so the subjects whose starter questions differ from school to school
show no comparison row rather than a misleading one. Choosing a comparison never rewrites who
is signed in — it sets a separate `cmp` field, shows a banner naming the school being read,
and clears on the way back.

**Every tap answers, in three layers.** The control depresses instantly and springs back over
260ms (a transition on the way *in* would never finish — a tap is only 60–150ms, so the press
would never be seen); a ripple opens from the point of contact and fades over 460ms; and the
screen it leads to slides in from the direction of travel while the outgoing one slides away
behind it. A comparison swaps only the thread, cross-fading in place, which is also what keeps
the ripple alive on the button that was tapped. On a projector the audience cannot see a
cursor, so this motion is the only thing telling them a tap landed. All of it is skipped under
reduced motion.

**Everything is centred on the stage midline.** The device stands in the middle; the two
written answers arrive either side of it, in a three-column grid whose empty middle column is
the space the device occupies. The question bar sits above and the caveat below, both
centred. Stepping back to the question restarts the prototype from the closed box.

**The device is 1.3× its original size**, which the slide has to be laid out around. At
424 × 780 the phone is nearly three-quarters of the stage's height (y 150–930), so the
supporting text can no longer sit comfortably both above and below it. The live hint and the
question bar therefore *share* one band above the device — the hint holds it while the
prototype is being driven, then fades as the question arrives in its place — and the caveat
takes a single compact strip in the 930–1011 gap between the device's foot and the deck's own
chrome. The app's own typography was scaled by the same 1.3, not left at its old sizes: a
bigger phone showing the same 10.5px type would only fit more small text, which is the
opposite of what a bigger device is for.

**Making the device reachable by the mouse needs one deliberate layering change.** `#slides`
sits at `z-index:4` and `#morph` at `z-index:3`, so the slide layer paints over the device —
and the comparison grid's empty middle column lies directly across it. Left alone, every
hover and click aimed at the phone is swallowed by the slide. `#hub` cannot simply be raised,
because `#morph` has a `z-index` of its own and therefore forms a stacking context its
children cannot escape. So `#morph` itself is lifted above the slide layer, via a
`body.proto-live` class applied only while slide 09 is showing the device from step 3 onward,
and dropped again on leaving.

That is safe because `#morph` stays `pointer-events:none`: only the device is hit-testable up
there, and everything else falls through to the slide and to click-to-advance as before. The
comparison grid is additionally `pointer-events:none`, and the faded-out question is too —
`opacity:0` alone leaves an element hit-testable, and that one lies across both cards.

The deck's click-to-advance and touch-swipe handlers both ignore anything inside `#hub`, so
tapping a class or scrolling an answer never flips the slide, while clicking anywhere else on
slide 09 still advances it normally.

**Hovering the box gives the same feedback as the standalone mockup**: pointer cursor, a cyan
border, a soft ring, the `Start?` text darkening and the chevron nudging right.

Under reduced motion the box opens instantly, the pan is skipped, neither the opening
animation nor the screen slides nor the ripples play, and no `element.animate` call is made
at all — but every screen, including the cross-school comparison, still works.

**The teacher's approval gate.** Opening a class the first time raises a sheet over the class
list: the assistant is not open to that pupil until they have sat *that teacher's* session on
using it. One tap dismisses it, and the slide's live demonstration carries on — nothing is
enforced, and the sheet says so.

It is deliberately **per teacher, not one platform-wide certificate**, and that distinction is
load-bearing. A single central course delivered to every pupil at every school would be exactly
the one shared filter this paper argues against; the deck would be proposing the disease as the
cure, and it is the first thing a sharp question would find. Access being opened by the same
person whose materials built the assistant is consistent with the rest of MosAic.

The gate is per class per school, so the locks on the other three classes stay shut after one is
opened — which is the point, and worth showing rather than explaining. Dismissing is remembered
for the rest of the run so the presenter is not gated again on the way back; stepping back before
the device resets it. Under reduced motion the sheet appears without the slide-up.

**It is not a free addition, and the presenter notes say so.** Friction in front of help falls
hardest on the pupils with the least support — the deck's own prompt set codes for
*"first in my family to apply, no careers adviser"* and *"I can't afford to see a doctor"*. The
trade-off should be conceded in the room rather than discovered by a reviewer. Whether a gate of
this kind improves anything is, like the rest of MosAic, untested.

**Integrity.** The four schools, their sixteen staff and their pupils are invented for the
prototype. The *teaching approaches* are real and documented — concrete-pictorial-abstract,
number-line and benchmark reasoning, dialogic "convince me" argument, variation theory,
predict-observe-explain, claim-evidence-reasoning, source-before-narrative and the rest — but
the people attributed with them are not, and every reply is written by hand to illustrate a
method. Nothing here is transcribed from a classroom or generated by a model, and the chat
screen says so on every exchange. There is no free text
box, because any answer to a typed question would have to be fabricated. **No claim is made
that this design preserves divergent thinking**: the slide states that this is an untested
proposal, because the study that would test it has not been run.

The prototype's content (`PROTO` in the script) sits in code rather than in the editable seed,
because it is the prototype's structure rather than presentation copy. It is not reachable
from Editing mode; changing a teacher, a school or a reply means editing that constant.

### Slide 06 presents the source figures

The figures were replaced on 17 December 2026 with a newer set, and replaced again on 18 December
with the two the team drew themselves. The slide was stripped to those two and its heading, under
the title **Similarities & Differences**: no numbered findings, no limitations panel, no published
research. Three framed readings had been crowding the evidence they were meant to introduce, and
the figures were small because of them. They are large now, and the presenter reads them aloud.

| Side | Figure | Shows |
|---|---|---|
| Left | `style-vectors.webp` | Each system as one arrow from the question at the centre. Length is how far its answers depart from what was asked; direction is the manner of that departure. |
| Right | `pairwise-agreement-matrix.webp` | How alike each pair of systems is across every question, scored 0 to 1 — from .60 for Gemini and ChatGPT to .84 for Copilot and ChatGPT. |

The headline reading is that **the systems agree most where the stakes are highest**, which the
presenter notes qualify immediately: that may reflect common safety training rather than converged
reasoning, and the figure does not separate the two. The research limitations and the two
published studies are still in the data and still editable; they are simply no longer on the
slide. They are in the presenter notes, so the presenter has them when asked.

A third supplied figure — the 78 × 78 style matrix and writing signatures — is **stored in
`figures/` but not shown**: it measures style rather than content, and its finding is that answers
cluster by author, which says the systems stay distinguishable and cuts against the deck's thesis
rather than supporting it. It is the easiest panel in the set to misread as convergence, so it
belongs in the written paper where it can be explained, not on a slide that goes past in forty
seconds. The same goes for the earlier coverage and answer-graph figures, which are kept in
`figures/` with their provenance in `figures/README.md`.

The figures are embedded as base64 `data:` URIs, so the deck remains a single self-contained file
that works offline and survives **Export HTML**. The originals are kept unmodified in `figures/`.

The deck's own classification matrix and convergence chart were retired when these figures
replaced them. `responsePatterns`, `classificationMatrix` and `legend` stay in the data and
export as before; the drawing code is recoverable from git.

Target speaking duration for these two sections: **3–5 minutes**.
Suggested per-slide durations are in the presenter notes (`N`).

Sections not yet built — proposed solutions, corporate implementation framework, business model,
financial feasibility, recommendations, future development and conclusion — can be added without
rebuilding anything. See **Adding slides** below.

---

## Navigation

| Action | Key |
|---|---|
| Next build / next slide | `→` · `Space` · click anywhere · swipe left |
| Previous build / previous slide | `←` · swipe right |
| Next / previous slide, skipping builds | `Page Down` / `Page Up` (or `↓` / `↑`) |
| First slide | `Home` |
| Last slide | `End` |
| Jump to slide 1–9 / 10 | `1`–`9` / `0` |
| Reveal every build on this slide | `A` |
| Full screen | `F` |
| Exit full screen, collapse a panel, close a drawer | `Esc` |
| Slide overview | `O` |
| Presenter notes | `N` |
| Editing mode | `E` |
| Keyboard help | `?` |

Slides never advance on their own. Every reveal is under the presenter's control, forwards and
backwards. Navigation controls fade out after a few seconds of inactivity while presenting.

---

## Editing mode

Press `E`. The drawer has eight tabs, and every change is applied to the live slides as you type.
No knowledge of the code is required, and presentation shortcuts are suspended while a field has
focus so you can type freely.

| Tab | What you can change |
|---|---|
| **Title & team** | Title lines, subtitle, team name, members, affiliations, event, venue |
| **Experiment** | The verbatim prompt, date, repetitions, model settings, conditions |
| **AI systems** | Model name, confirmed version, original response, keywords, identified pattern, unique observations, colour |
| **Patterns & matrix** | Add/remove response patterns, set each pattern's category, click the matrix to classify, edit the colour-coded legend and its highlight terms |
| **Chart & findings** | Headline figures, matrix observations, the three interpretation findings, limitations list |
| **References** | Authors, year, title, venue, DOI, key figures, points, notes |
| **Notes** | Per-slide speaking duration, talking points and transition notes |
| **Theme & display** | The nine palette colours, show/hide individual elements, reduce motion |

### Saving and exporting

| Button | Effect |
|---|---|
| **Save changes** | Stores your edits in this browser (`localStorage`) so they survive a reload |
| **Export JSON** | Downloads `presentation-data.json` — your content, portable and diff-friendly |
| **Import JSON** | Loads a previously exported data file |
| **Export HTML** | Downloads a complete standalone `index.html` with your changes baked in |
| **Reset** | Returns everything to the original placeholders, after a confirmation |

> If you saved edits in a browser **before** the deck moved to the white palette, that save still
> holds the old dark colours. On load, a save older than the current `schemaVersion` has its stored
> palette discarded so the new one applies; **all of your content edits are kept**.

`Export HTML` is the one to use before publishing: the downloaded file is fully self-contained and
needs no other file to run.

### Classifying the matrix

On slide 07 you can click any matrix cell during the presentation itself to cycle it:

```
unclassified (?)  →  present (✓)  →  absent (–)  →  unclassified
```

The slide 08 bar chart is derived from the matrix automatically — bar lengths, segment colours and
the numeric labels all follow from it. There is no second copy of the data to keep in step.

---

## Data model

All content lives in one JSON object inside `index.html`:

```html
<script type="application/json" id="seed-data"> … </script>
```

`presentation-data.json` is an identical copy you can edit in a text editor and import.

```
meta                 title, subtitle, team, event, venue
experiment           verbatim prompt, date, repetitions, settings, conditions
models[]             id, name, version, response, keywords, pattern, observations, colour
responsePatterns[]   id, label, category, note
classificationMatrix 2-D array  [pattern][model]  →  true | false | null
legend[]             label, colour, terms[]   (terms are highlighted in responses)
observations[]       the three slide-07 observations
stats                the three slide-08 headline figures
findings[]           the three slide-10 interpretation blocks
limitations[]        the research limitations list
references[]         authors, year, title, venue, doi, stats[], points[], note
presenterNotes       per-slide overrides for the built-in notes
theme / visibility   palette and element visibility
```

A console API is also exposed for bulk edits:

```js
SilentConvergence.data                 // read the current data
SilentConvergence.data = {...}         // replace it and re-render
SilentConvergence.exportJSON()
SilentConvergence.go(7, 3)             // slide 7, build 3
```

---

## Data integrity

This deck is built for an academic setting, so the rendering rules are deliberately conservative.

- **Nothing is invented.** Every experimental finding ships as an editable `[PLACEHOLDER]`. No AI
  responses, percentages, counts or observations have been generated.
- **Null is not zero.** An unclassified matrix cell is held as `null`. A pattern with no
  classifications at all reads *"no classification data recorded"* rather than showing a zero bar.
- **Partial rows are flagged, not completed.** A row is only reported as *"n / 6"* once all six
  cells are classified. Until then the bar shows the systems actually observed and carries an
  explicit `n unclassified` badge, so a blank is never silently read as an absence.
- **Prompt-required similarities are separated.** Every response pattern carries a category —
  *required by the prompt*, *independently introduced*, *unique to one system*, or *not yet set* —
  and the slide states that prompt-required similarities are not independent evidence of
  homogenisation.
- **The 10,000 employees on slide 02 are labelled on-slide as a thought experiment**, not a statistic.
- **The experimental prompt is reproduced verbatim**, including its original spelling,
  capitalisation and punctuation. It is displayed as a historical research stimulus and is never
  answered within the presentation.
- **Published literature is visually separated** from the team's own work: slide 09 switches to a
  light editorial surface, is labelled *Published Research*, and states explicitly that these
  studies do not validate the team's specific experimental results.
- **Model names are the labels supplied by the research team.** Versions are left blank for you to
  confirm; none have been inferred or substituted.

British English is used throughout.

---

## Design and technology

Built with plain HTML5, CSS3, JavaScript, SVG and Canvas. **No frameworks and no external
libraries** — nothing is fetched at runtime except an optional Google Fonts stylesheet, which
degrades silently to local fonts when there is no network. The deck is therefore safe to present
offline.

### Colour

The deck is presented **on white**, so that supplied figures and charts — which are themselves on
white — sit flush with the stage rather than floating in a dark panel.

| Token | Value | Role |
| --- | --- | --- |
| `--bg` | `#FFFFFF` | Stage |
| `--bg-2` | `#EDF1F5` | Panels, headers, chips |
| `--ink` | `#0B1A26` | Headings and primary text |
| `--ink-2` | `#4F6274` | Body and secondary text |
| `--ink-3` | `#5E6F80` | Placeholders, captions, integrity notes |
| `--cambridge` | `#2E6B52` | Primary accent |
| `--cyan` | `#0E6E8C` | Secondary accent, "present" classification |
| `--lime` | `#5F7314` | Highlight accent |
| `--paper` | `#F2EFE6` | Published-research surface (slide 09) |

Accents are deliberately darker than a dark-field palette would use: a colour legible against navy
is rarely legible against white. Every text colour in the deck clears **WCAG AA** against the
surface it sits on (4.5:1 for body text, 3:1 for large text) — the build was checked by measuring
the computed colour of every text node on all ten slides.

Two consequences worth knowing if you edit the palette:

- Each token has an **`-rgb` companion** (`--cyan-rgb: 14,110,140`), which every translucent rule,
  border and wash refers to. `applyTheme()` recalculates these from the hex values, so changing a
  colour in **Theme & display** moves all of its tints with it rather than leaving a hundred
  frozen `rgba()` values behind.
- Secondary text uses the solid `--ink-3` rather than a faded `--ink-2`. Fading a dark ink towards
  a white background loses contrast very quickly, which is why the light build needs its own
  tertiary token.

The six AI systems keep distinct identity colours (`#0E6E8C`, `#2E6B52`, `#8A6D10`, `#3B4FA8`,
`#B04A28`, `#7A3F9E`) across the matrix, the bar chart and the legend; these are editable per
system under **AI systems**.

### Morph transitions

The deck does not cross-fade between pictures of things. A single set of persistent objects lives
in the page for its whole duration and is repositioned per slide, which is what produces the
PowerPoint Morph / Keynote Magic Move behaviour:

- **~1,200 canvas particles** — free drift on 01 → a structured workforce → **the stream through
  the shared system on 02** → compression into channels on 04 → **the stream back out through
  four teachers on 10**. The field is now drawn on **four slides only — 01, 02, 04 and 10** —
  the ones where the dots are the argument. Everywhere else its alpha target is 0, which fades
  it out rather than stopping it, so the layouts and modes are all still there and a slide can
  be switched back on by restoring its alpha in `fieldPlan`. Slide 01 additionally sets
  `thin: .15` and so draws 15% fewer dots than the others — it is the slide that holds longest,
  and the full field was too busy under the title. Thinning works off each particle's place in
  one shuffle rather than a per-particle random threshold, so the share is **exact** rather than
  approximate, and the dots held back are still scattered evenly across the field.
- **Six "actor" elements** — one per AI system. They are, in turn: the endpoints of the six
  pathways on slide 04, the hexagonal ring of systems on 05, the response panels on 06, the matrix
  column headers on 07, and the chart's colour key on 08.
- **Thirty-six "cell" elements** — one per pattern × system. They emerge from the response panels,
  form the matrix, then slide sideways and pack into the bar segments on 08, each keeping its
  system colour.
- **The hub** — a circle that zooms, splits and finally morphs into the prompt card.
- **SVG pathways** with numeric path interpolation for the merging and fanning diagrams.

Timing follows the brief: 1100 ms primary transitions, 320–520 ms secondary, 45–90 ms staggers,
with `cubic-bezier(.22,.61,.24,1)` easing and no bounce.

State is a pure function of `{ slide, step }`, which is why reverse navigation animates correctly —
going back simply re-applies the earlier state and every object travels home. Named tweens are
cancelled on re-entry, so rapid navigation cannot leave two timelines fighting over one element.

### Accessibility and performance

- `prefers-reduced-motion` is honoured automatically, and there is a manual toggle in
  **Theme & display**. In reduced-motion mode every slide renders in its final state instantly.
#### The two streams are the argument, not decoration

Slides 02 and 10 drive the field with their own per-frame behaviour rather than a target
layout, and they are mirror images of each other.

On **02** every dot is one of the ten thousand: its own colour, size, speed and wander. Crossing
the shared circle drains all four at once — the colour mixes toward one grey, the energetic bob
is replaced by a much slower float, the forward crawl drops to about a quarter, and **size and
opacity converge on a single shared value** rather than merely fading. What leaves on the right
is not a faded crowd but an indistinguishable one, which is the sentence the slide is making. A
dot reaching the right edge is reborn at the left as a genuinely new person.

On **10** the same engine runs backwards: the grey, identical, barely-moving band arrives, fans
out through four teacher dots, and leaves in four colours with its spread and its movement back.
`drain` is stored as its inverse there, so one draw path serves both figures.

Two things that are easy to get wrong here:

**The circle is opaque on purpose.** It was briefly made translucent so the crossing could be
seen from inside; it reads far better solid, with the dots disappearing at its left edge and
emerging grey on the right.

**Density follows speed.** Dots pile up where they are slow, so slowing the drained half emptied
the colourful half. The fix was to shorten and widen the drained run and raise the population —
not to speed anything up. If you slow the grey dots further, expect the colourful side to thin
out and compensate the same way.

- The particle loop pauses when the tab is hidden, and the particle count drops on machines
  reporting four or fewer cores.
- Matrix cells carry `aria-label` and tooltip text; DOI links are real anchors.
- Every text colour clears WCAG AA contrast against its surface; see **Colour** above.
- Layout is a fixed 1920 × 1080 canvas scaled proportionally, so the 16:9 ratio holds on any display.

---

## Adding slides and sections

The deck is built to be extended. To add a slide:

1. Add a `<section class="slide" id="s11" data-slide="11">` block inside `#slides`, using
   `data-step="n"` on anything that should appear progressively.
2. Add one entry to the `SLIDES` array in the script:
   ```js
   { n:11, section:4, nav:'Implementation', steps:()=>4 }
   ```
3. Add a label for the new section to `SECTIONS`, e.g. `4:'Implementation'`.
4. Optionally add an entry to `DEFAULT_NOTES` for presenter notes.
5. If the new slide should reuse the persistent objects, add a branch for it in `applyScene()`
   and, if needed, a particle layout in `setFieldLayout()`.

Slide numbering, the progress bar, the overview grid and the section indicator all update themselves.

**Inserting** a slide in the middle is a bigger job than appending one: slide numbers are keys
in `fieldPlan`, `hubPlan` and `DEFAULT_NOTES`, they appear in `#sN` selectors and in element ids
like `s9-figure`, and saved presenter notes are keyed by slide number too. Adding slide 03
needed all of those shifted together plus a `schemaVersion` migration, or every saved note would
have silently attached itself to the wrong slide. **Removing** slides 07 and 11 later needed the
same treatment again, plus a rule for what happens to notes written for a slide that no longer
exists — they are dropped rather than slid onto a neighbour. Both migrations run in order, so a
save written before either change steps through both.

---

## Published location

Repository: <https://github.com/Billythebob312/thinklab-innovation-week-hackathon>

Live presentation (once GitHub Pages is enabled):
**<https://billythebob312.github.io/thinklab-innovation-week-hackathon/>**

To enable Pages: **Settings → Pages → Source: Deploy from a branch → `main` → `/ (root)` → Save.**
The first build takes a minute or two. The deck is a single static file, so Pages needs no other
configuration.

### Updating the published version

Browser-stored edits do **not** travel with the repository. After entering your content in editing
mode, use **Export HTML** and replace `index.html` in the repo with the downloaded file. Pages
rebuilds automatically on push.

If the live page looks stale after an update, it is browser cache — reload with `Ctrl`/`Cmd` +
`Shift` + `R`.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete presentation. Runs independently of every other file here. |
| `PRESENTATION.md` | This document. |
| `presentation-data.json` | The editable content, with placeholders, for import. |
| `the-silent-convergence.zip` | All of the above, packaged, for archiving. |

---

## Academic references

Cited on slide 09 as published literature, distinct from this team's own experimental work.

**Jiang et al. (2025).** *Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and
Beyond).* NeurIPS 2025. DOI: <https://doi.org/10.52202/085713-2732>
Dataset of ~26,000 real-world open-ended user queries; 70+ language models investigated. Identifies
intra-model repetition and inter-model homogeneity. The systematic model comparison was conducted on
a selected subset of these queries.

**Anderson, Shah and Kreminski (2024).** *Homogenization Effects of Large Language Models on Human
Creative Ideation.* ACM Creativity & Cognition 2024. DOI: <https://doi.org/10.1145/3635636.3656204>
36 participants initially recruited. Participants using ChatGPT produced more, and more detailed,
ideas; however the ideas generated across different ChatGPT users were less semantically distinct
than those produced with an alternative creativity support tool.

> Verify both DOIs and all citation details against the published record before presenting.

---

## Known limitations of this build

- Webfonts (Inter, Playfair Display, IBM Plex Mono) load from Google Fonts when a network is
  available. Offline, the deck falls back to local system fonts; metrics shift slightly but no
  layout breaks. To remove the dependency entirely, delete the `<link>` in `<head>` and self-host
  the font files.
- `localStorage` is unavailable in some sandboxed contexts (for example certain in-app previews, or
  a browser with site data blocked). The deck detects this, says so in **Theme & display**, and
  keeps working — use **Export JSON** to preserve your work in that case.
- No static PDF backup is included. A PDF of a deck still full of placeholders would be of little
  use and would be stale as soon as you enter your findings. Once your data is in, print to PDF from
  the browser one slide at a time (press `A` to reveal every build, then `Ctrl` / `Cmd` + `P`), or
  export HTML and present from the file itself as the backup.
- The repeated-trial grouped chart on slide 08 is present as a visibility switch but stays off until
  repeated-trial data exists; it was not built out, as no trial data has been supplied.
