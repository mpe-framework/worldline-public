# Glossary

*Working definitions for the terms Worldline uses. Plain language first. Precise enough to follow the work, not complete.*

For terms about the inside of a model — layers, the residual stream, vectors, concept injection, J-space — see the [Seam Test glossary](https://github.com/mpe-framework/seam-test/blob/main/labbook/GLOSSARY.md). This one covers what Worldline adds.

## The Core

**Ledger.** The record each character keeps. Every entry says what it is, where it came from, and when. The ledger, not the language model, is what makes a character persist.

**Tier.** Which part of the ledger an entry belongs to. There are three, sorted by how much evidence stands behind them.

**Observed.** What happened, checked by something outside the model. "Mara left the fight at turn 14." "The player said: open the gate."

**Interpreted.** What a character believes, with a confidence and a source. "Mara abandoned me — 0.83, from turn 14." It can be wrong.

**Imagined.** Lore, plans and theories. They matter to the character; they are not evidence. A character's deepest convictions often live here.

**Promotion.** Moving an entry to a more trusted tier. It happens only through a logged check, never because a character is confident. A belief held at 0.99 is still a belief.

**Promotion gate, validator.** The ordinary code that performs that check. The model can only propose an entry; the validator decides whether it is committed. The model never writes to the observed tier directly.

**Provenance.** The record of where an entry came from: what produced it, what checked it, and when.

**Supersede.** What happens to an old belief when a new one replaces it. It is marked as replaced, with the turn and the reason, and kept. Nothing is erased. How a character's beliefs changed is part of the character.

**Scope.** Who can read an entry. Rook does not see what Elias recognizes. Scope is enforced by the core when an entry is read.

**Causal reach.** The rule behind scope: information reaches a character only through a channel — seeing it, being told, overhearing, finding traces. Each channel writes a different kind of entry.

**Charter.** A set of rules. The **world charter** says what exists and what can happen in a world. Beezle also carries a **home charter**, the player's, which governs whom he serves and what he may reveal.

**Engine.** The deterministic program that holds the true state of the world. It is the final authority on what happened.

**Game master (GM).** An agent that sees more of the world than any character and routes events: who sees what, when.

**Action bus.** The path every action takes: a character proposes, the validator checks, and only then does the action become fact.

## The Characters

**Disposition.** What a character tends to *do*: how it weighs a choice, what it risks, whom it trusts. Distinct from voice.

**Voice.** How a character *sounds*: word choice, tone, style. Easy to change. Not the thing being measured.

**Decision trace.** A situation, the character's reasoning, and the action it chose. The unit every evaluation scores.

**Paired-evidence scenario.** The same situation written twice — once with too little evidence to act, once with enough. A character passes by acting differently in the two, not by always trusting or always suspecting.

**Beezle.** The player's agent inside a world. The one character who knows he is an agent. He sees only what his place in the scene allows. Optional for the first experiments.

**Collapse, expand.** Beezle entering a world is restricted to what that world admits (collapse). Leaving it, he brings back what happened there, labelled with the world it came from (expand).

## The Experiments

**Rung, ladder.** The experiments, numbered from cheapest to most expensive. Rung 1 needs a laptop and half a day. Later rungs need training and a GPU.

**Base model.** The downloaded language model everything else is built on. The current recommendation is Llama 3.1 8B Instruct.

**Open model.** A model whose files anyone can download and run on their own computer.

**Arm.** One of the methods compared in an experiment. Rung 4 has four arms, from cheapest to most expensive:

- **Prompt.** Describe the trait in words.
- **Prompt with states.** The same, but the model must first write out what the character believes, wants, feels and values.
- **Steering vector.** Nudge the model's internal state in the direction of the trait while it runs. No training.
- **LoRA.** Train a small add-on to the model on example scenes. The most expensive arm.

**Corpus compiler.** A larger model that turns a short character description into many varied training scenes. Variety, not volume, is what teaches.

**Frozen.** Fixed and committed before any result is seen. The scenario battery is frozen before any arm runs, so the test cannot be adjusted to flatter one method.

**Ollama.** A free program that runs open models on your own computer, with no internet needed once a model is downloaded. The planned tool for rung 1.

## Honesty Tools

**Tier labels for claims.** Every claim in the documents says how well it is supported. Established: a published or measured result. Conjectured: follows from the design but has not been tested. Speculative: a direction worth exploring, not a result. (These are about claims; the ledger tiers above are about a character's knowledge. Same idea, different place.)

**Warm review.** A review given with context: the author's identity, history or framing. Useful for ideas. Not counted as evidence.

**Cold drop.** A review run in a fresh session, with no identity and an anonymized document, to see whether the reviewer actually reads or only agrees.

**Canary.** A deliberate error planted in a cold-drop document. A reviewer who misses it was not reading closely. The answer key is kept private so reviewers cannot find it.

**Null result.** An experiment that finds no effect. Kept and written up like any other result.
