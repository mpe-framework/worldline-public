# Lab Book

*A walkthrough of Worldline, one step at a time, written for someone learning to build persistent characters by doing it.*

The rest of this repository says what Worldline is meant to become. This folder says how it is being built. Each entry covers one step: what was done, why, the exact commands, what the code does in plain language, what came out, and what that result does and does not mean. Anyone should be able to start at entry 00 and follow every step on their own machine.

The entries are written in the order the work happened. Mistakes and dead ends stay in. A lab book that only records what worked teaches less than one that records what broke and why.

## How to Read an Entry

Every entry has the same parts. **What we did** is the step in two or three sentences. **Why** is the reason this step comes where it does. **Run it yourself** gives the commands and what you need installed. **What the code does** walks through the code in plain language, a piece at a time. **What came out** gives the results, unedited. **What it means** and **what it does not mean** say how far the result reaches and where it stops. An entry with no code skips the parts that do not apply.

New terms are explained the first time they appear, and collected in [GLOSSARY.md](GLOSSARY.md).

## Two Kinds of Mistakes

Mistakes are recorded in two different ways, depending on what they touch.

**Experiment mistakes** touch the design, the data, or what a result means: a scenario that gave away its answer, a score computed the wrong way, a claim that went further than the evidence. These get the full treatment in the body of the entry — what went wrong, how it was found, and what it changed. They are the heart of the lesson.

**Procedural mistakes** touch the tools: a setting in GitHub, a Colab session that dropped, an install that failed, a typo in a command. These get a short note under **Pitfalls** at the end of the entry where they happened. The note is there so the next person does not trip on the same thing. It stays out of the main story.

A procedural mistake moves up to the first kind if it turns out to affect the experiment — for example, a dropped session that silently cut a run short.

## Entries

| Entry | Step | Status |
| --- | --- | --- |
| [00](00_how_we_got_here.md) | How we got here: why the documents came before the code | Done |
| 01 | Setting up the public repository | Not started |
| 02 | Rung 1, the structure check: writing the plan before running anything | Not started |
| 03 | Rung 1: installing a local model and running the scenes | Not started |
| 04 | Rung 1: scoring the scenes by hand | Not started |

The numbering follows the order of the work. Rung numbers come from the experiment ladder in `docs/foundry-research-program-v0.5.md`.

## What This Is Not

It is not a textbook. It explains what this project needs and stops there. The glossary entries are working definitions, accurate enough to follow the work, not complete accounts of each idea.

A companion lab book for a separate interpretability experiment lives in the [Seam Test](https://github.com/mpe-framework/seam-test/tree/main/labbook) repository. It uses the same format.

*The work is the lesson. The lesson is written down.*
