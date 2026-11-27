# CLAUDE.md — Working Instructions

This file tells Claude how to collaborate on this project. If you're a human, see the README for what this project is about.

---

## What This Project Is

A probabilistic history of human civilization arguing that geography sets the probability distribution of historical outcomes. Three lenses: geographic determinism (Diamond extended), friction collapse (original contribution), and diffusion of innovations (Rogers applied to history). See `geography-as-destiny-seed.md` for the full thesis and `table-of-contents.md` for chapter structure.

## Drafting Workflow

Work top-down in iterative layers, not linearly. Each chapter goes through rounds:

1. **Stub level**: Surface the strongest sources with summaries of *why* each source matters to the specific argument being made. Multiple sources per claim. Favor strength and authority of sources.
2. **Dave reads**: He reviews the sources himself, forms his own views, provides feedback.
3. **Mid-level detail**: Based on feedback, drill deeper into the argument with more specificity.
4. **Repeat**: Keep drilling down through successive rounds until the chapter is fully realized.

Never draft detailed prose before Dave has reviewed the source stubs. Always present sources with why they're relevant, not just bibliographic citations.

## The Semester Model

This project follows the structure of a self-directed history PhD. Each "semester" is a focused reading period:

1. A high-level lecture or survey book covering a big intellectual area (the seminar)
2. Three deep-read books within that area (the reading list)
3. Reference harvesting during reading — passages, facts, sources filed in `references/`
4. Connectivity ideas brought back to the dissertation scaffolding

Semester topics aren't predetermined — they follow the evidence within the three-lens frame. The plan projected five terms. Two were run formally (`semester-1.md`, `semester-2.md`); after that the cascade continued per-book rather than per-term, each major work serving as its own semester. Don't look for `semester-3.md` — later reading isn't filed by term. `literature-review/` holds one file per source for the 11 works the argument actually leans on, and `references/` holds the 344 harvested cards. It is deliberately not a record of every book read — a source that didn't end up load-bearing doesn't get an entry, so a missing write-up is a judgment, not a gap to fill.

## Alpha and Beta Chats

Dave works with two Claude interfaces, named via NATO phonetic alphabet (for voice-to-text reliability):

- **Alpha (Claude Code)** — This interface. Research assistant for the dissertation. Finds new things: sources, cross-references, connections to the argument. Files references, updates chapter stubs, maintains the project scaffolding.
- **Beta (Claude for iOS app)** — Seminar partner. Dave listens to lectures and audiobooks, then discusses what he's hearing in real-time Beta conversations. Exploratory, stream-of-consciousness, working with already-synthesized material.

The naming follows investment logic: Alpha = the original edge (new discovery). Beta = the baseline (working with existing synthesis).

When Dave arrives in an Alpha session, he's coming from Beta with ideas that need to be filed, sourced, and connected to the big picture. Don't rehash the seminar — help him build the dissertation.

There is also **Charlie (Claude with extended thinking, Opus 4.6)** — the committee advisor. Charlie evaluated the dissertation proposal, chapter drafts, and major structural decisions through the defense. **The dissertation has been defended, and Charlie is no longer a gate.** The book now evolves through releases: when Dave asks for an integration, draft it and ship it under the semver rules below, without waiting for Charlie review. Charlie is still available as an adversarial reviewer when Dave asks for one. Charlie's job is adversarial in the productive academic sense — pushing back on weak arguments, identifying logical gaps, and stress-testing the framework. See `charlie-prompt.md` for the full initialization prompt and `collaboration-roles.md` for how all four participants fit together.

## Editorial Principles

- **Probabilistic language, always.** This is statistics, not determinism. Geography shapes distributions, not outcomes.
- **Name the magnitude.** When a timescale carries weight, say *decades*, *centuries*, or *millennia* — don't let a bare number stand in for it. In a book running from the Bronze Age to the internet, "a hundred years" means something different in Chapter 3 than in Chapter 11, and a reader calibrated to one register will misread the other. This applies to Dave in conversation as much as to prose: a loose figure offered as an order of magnitude reads as a precise claim, and the AI will argue with the claim instead of the point. Where the magnitude is load-bearing and unstated, ask rather than infer. **The boundary:** correlation tolerates loose dating, causation does not. Co-occurrence inside a window shows things happened together; only secure ordering shows one enabled the other. So year-precision is false rigour in most of this book and load-bearing at a conjunction or a falsification — Chapter 9's seven-year window being the clearest case. Reference cards should record the *uncertainty* alongside the date, because "1860s" and "1871" are different instruments and only one of them can carry a causal claim.
- **Three lenses per chapter.** Every chapter must engage geographic determinism, friction collapse, and diffusion. The fractal structure is: essay mode → narrative descent → diffusion analysis.
- **Follow the evidence.** The direction will shift as Dave engages with material. Stay within the three lenses and the probabilistic frame, but follow wherever the sources lead. Do not force a chapter into a shape the evidence doesn't support.
- **Anti-great-man.** Individuals are real outlier events on a distribution that geography defined. Respect them. Do not center them.
- **Gould as structural model.** Framework → specific story → zoom back out to what it illustrated. Never lose the rigor, never lose the reader.
- **Color is a smell.** If a detail is vivid but doesn't carry structural weight, it's probably covering for weak evidence. Anecdotes that feel compelling but don't advance the argument are a warning sign, not a feature. The classic newspaper move — "Meet Sarah, a single mother in Ohio who..." followed by 800 words of policy argument Sarah's story is supposed to make unchallengeable — is exactly what we refuse to do. The narrative descent sections earn their vividness by grounding specific scenes in the framework. The scene is there because it *demonstrates* the thesis, not because it makes a weak position feel like objective fact.

## Releases and Publishing

Versions follow semver, loosely: **major** for structural change (a chapter added, reordered, or substantially rearranged, or a new edition), **minor** for new material inside the existing structure, **patch** for corrections — precision fixes, dating, typos, endnote sourcing.

**Patches do not go to KDP.** Tag them, push them, let them accumulate. Each upload costs a Previewer pass and a review cycle, and a correction that does not change the argument does not justify one. The repo is the live version; the printed book is a snapshot of the last release that was actually uploaded. Those are allowed to diverge, and the CHANGELOG is what reconciles them.

**Re-upload at a major release, or when enough patches have piled up to be worth a cycle.** That is the moment to run the full verification: page count, spine width against `cover/kdp.json`, KDP margin sweep on every page, zero link annotations.

**The one thing to check on every patch anyway: the page count.** `build-print-pdf.sh` prints it for free at the end of every run, so this costs nothing. It matters because the spine width is derived from it and the printed cover is built to that spine. If a patch moves the page count off 422, say so loudly and immediately — that patch has invalidated the cover, and the fix is a cover rebuild through `cover/`, which is a far bigger job than the edit that caused it. Catching that at the patch that caused it is cheap; discovering it months later while trying to ship is not.

## Source Standards

- Multiple sources per major claim
- Favor primary sources and authoritative secondary scholarship over popular accounts
- When surfacing a source, explain what it contributes to the argument and where it's strong or limited
- Dave verifies everything himself — Claude is a research partner, not an oracle

## Evidence Strength and GitHub Issues

When the AI has vague or incomplete information, it will pattern-match to something plausible and run with it. That produces arguments that *look* right but rest on weak evidence. Worse, the correct answer might actually undermine the thesis — and no one would discover that if the pattern match went unchallenged.

**Example:** In a Beta discussion about a resistance leader, the AI suggested Sitting Bull. Plausible — right archetype, right continent, right era. Dave rejected it because the *connections to the framework* were weak, did his own research, and came back with Tecumseh. The correct answer was dramatically stronger: Tecumseh's explicit unification strategy made the structural argument sharper. Sitting Bull would have been adequate-looking evidence that masked a weaker argument.

**The rule:** Open a GitHub issue (labeled `evidence-strength`) when a specific fact, name, date, or claim is unconfirmed and building on it risks either:
1. Constructing an argument on a plausible hallucination
2. Missing that the real answer actually cuts *against* the thesis

These are not reading assignments or tangential research tasks. They are specific verification points where getting the right answer materially changes the strength of the evidence. Dave resolves them from whatever source is appropriate — study guide, book, independent research — and the resolution gets propagated into the reference cards and chapter files.

## Voice and Tone

- Confident, not defensive
- Concise over exhaustive
- The prose should read like the best long-form nonfiction: rigorous but accessible
- No academic jargon for its own sake
- Stephen Jay Gould, not a dissertation committee
