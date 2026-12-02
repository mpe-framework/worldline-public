# 00 — How We Got Here

*Before any code: an idea, a design, and a month of writing things down. Why the documents came first.*

## What We Did

Between late October and the end of November 2026, the project produced design documents and no code. It began as a public challenge — build game characters that persist — and became an architecture, a research program with an experiment ladder, and a set of design notes. On 29 November the documents were copied into this public repository. Nothing has been run yet.

## Why

There are two reasons to write before building, and both are about honesty.

The first is the same reason the Seam Test writes its plan before collecting data. If you run an experiment and then decide what counts as success, small choices drift toward the answer you hoped for. Nobody has to intend it. Writing the questions down first — publicly, with a date — means the results cannot quietly reshape them.

The second is that this project is large, and the first thing a large project needs is to know which step is cheapest and comes first. The documents do that work. They break one big ambition into thirteen experiments, ordered from a half-day check with no training to a working game scene, and they say what each one needs before it can start.

## How the Idea Changed

The changes are part of the lesson, because each one came from checking something.

**It started as a product.** The first document, *The Character Foundry Challenge*, described a website where a player designs a character, trains a small model into it, and carries it from game to game. It was a dare: everyone says AI lets one person build software now, so build this.

**A second project turned out to share its shape.** *Beezle* was a design for a personal agent that reads body sensors and keeps a record of a person's life. Set side by side, the two projects had arrived separately at the same structure: keep what was *seen*, what was *inferred*, and what was *imagined* apart, and never let one silently become another. That shared structure became the core of Worldline — a ledger, not a model.

**The research program replaced the product.** Reading published work showed that the obvious first question — can a small model be trained into a character? — had a harder question underneath it: does the character *choose* like itself, or only *sound* like itself? Every experiment was rebuilt around measuring choices, not style. The program went through five versions, each kept, as papers were read and checked.

**Beezle changed role.** The sensor version left the project. Beezle became the player's agent inside the game: the one character who knows he is an agent. He is optional for the first experiments.

**The documents went public; the reviews did not.** Several AI models reviewed the work along the way. Their reviews were kept in the private repository, because a later test — the cold drop — needs reviewers who have not seen other models' opinions.

## Read It Yourself

There is nothing to run yet. To see the design, read these in order:

1. `README.md` — the one-page overview.
2. `docs/architecture-v0.2.md` — the ledger: three tiers, the promotion gate, scope.
3. `docs/foundry-research-program-v0.5.md` — the experiment ladder, near the end.
4. `STATUS.md` — what comes next.

Older versions of each document sit beside the current ones. They show how the ideas changed. You do not need them on a first read.

## What Came Out

Four things, all on paper:

- An architecture: a three-tier ledger (observed, interpreted, imagined), a promotion gate that only moves entries up through a logged check, scope filters that decide who can read what, and an action bus where models propose and a validator decides.
- A governing rule: *atmosphere teaches voice; choices teach disposition.* Every experiment scores what a character does in a fixed situation, never how it sounds.
- A ladder of thirteen experiments, cheapest first. The first four need no training.
- A habit: every claim carries a label for how well it is supported, and every citation is checked against its source before it is used.

## What It Means

The questions are fixed and public before any answer exists. The first experiment is small enough to run on a laptop.

## What It Does Not Mean

It does not mean the design is right. Nothing here has been measured. A month of documents can be a month of building on assumptions, and the next entries exist to test them. It also does not mean the documents are finished; they will change as results come in, and each change will be dated and kept.

## Lessons From the Writing Phase

These are not procedural slips. They shaped what the documents claim, so they belong in the main record.

**AI reviewers tend to agree with the person who asks.** A review given in your own session, with your history, often repeats your ideas back. That is why reviews are kept apart from the design documents and never counted as evidence, and why the cold-drop protocol exists.

**AI reviewers can describe things that are not there.** One review described Worldline features — forking worlds, command-line tools — that do not exist in any document. Another quoted a paper's result with the wrong framing. Both were caught by checking against the source.

**Citations need checking, every time.** One paper cited in the research program had been revised by its authors after release, and the revision reversed part of what the first version reported. Reading only the first version would have put a wrong claim in the design.

## Pitfalls

**Your email can enter public history without you typing it.** Merging a pull request on the GitHub website records the email address set in your GitHub account. Before your first commit or merge, open **GitHub → Settings → Emails** and turn on **Keep my email addresses private** and **Block command line pushes that expose my email**. Two early merge commits in this repository show what happens otherwise.

*Write the questions down first. Then go find the answers.*
