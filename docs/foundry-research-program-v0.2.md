# The Character Foundry — Research Program

## Concept Capture v0.2: what must be measured before anything is built

*Status: research agenda. v0.1 proposed a product. v0.2 proposes the experiments that decide whether the product is buildable, and on what budget. Consolidated from a working conversation with a Claude Sonnet model (November 2026), with corrections and one addition. No experiment below has been run.*

---

## I. What Changed From v0.1

v0.1 said: build the factory.

v0.2 says: we do not yet know which parts of the factory are real. Every section below proposes a mechanism, proposes a test for it, or names a cost the mechanism has to survive. Nothing is assumed to work. Everything is meant to be checkable in a weekend or two on consumer hardware. If it cannot be checked that cheaply, it cannot be checked by a hobbyist, and this program depends on being hobbyist-reachable.

## II. The Bottleneck Underneath the Bottleneck

The obvious question is whether a LoRA can shift a model's disposition. The deeper question is whether a small model trained on a small, bespoke corpus can acquire *generalizing* knowledge at all — knowledge that improvises consistently about things the corpus never stated — or whether shrinking everything degrades the character back to retrieval wearing a costume.

A large model knows a well-documented fiction because that fiction appears across its training data restated in many forms. The relations, not just the facts, end up in the weights. A lore adapter trained on fifty pages of an invented kingdom has none of that redundancy. The likely failure is shallow memorization: the character recites the lore and cannot reason inside it.

The test is not "does Rook know the founding myth of Edrin." Retrieval answers that. The test is whether Rook, asked about something *adjacent* to the lore and never stated in it, answers in a way consistent with Edrin's internal logic.

**Tier 2.** Follows from how parametric knowledge forms. Not measured at this scale.

A note on evidence. In the originating conversation, the Sonnet model connected a television drama to the v0.1 document unprompted, and the conversation treated this as an existence proof. It is an illustration, not a demonstration. It shows that a large model generalizes from knowledge in its weights, which is already established. It says nothing about small models with small corpora, which is the open question. A model also cannot know what its training data did or did not contain.

## III. The Corpus Compiler

The bottleneck is not the LoRA trainer. It is what feeds it.

```
CHARACTER SPEC  →  CORPUS COMPILER  →  TRAINING CORPUS  →  TRAINER
(sparse, ~10 pp)    (a teacher model)    (dense, varied)
```

The compiler does not write more lore. It restates the same facts and dispositions across many situations, registers, and narrators — a tavern rumor, a scholar's account, a skeptic's account — and generates scenes that *presuppose* the lore without stating it. Presupposition teaches inference. Statement teaches recitation.

Quality is angle diversity, not volume. A thousand paraphrases of one scene teach nothing after the first twenty. Repetition in identical phrasing teaches the model to echo.

**Established practice:** using a strong model to generate training data for a smaller one (synthetic data, distillation). **Open:** how much compiled corpus a 1–3B model needs before a trait generalizes rather than memorizes. The first experiment should find an order of magnitude, not a number.

The teacher should be an open-weight model. Some providers' terms restrict training on their outputs. An open teacher removes the question for a public repository.

## IV. The Decision-Trace Principle

*Atmosphere teaches voice. Choices teach disposition.*

This is the most important methodological rule in the program.

A corpus of introspective prose produces a model that *sounds* introspective. It does not reliably produce a model that *chooses* introspectively — that hesitates, checks internal state, prefers solitary resolution. Style transfers easily under fine-tuning. Decision policy does not, because it is not in the sentence. It is in the gap between a situation and the action taken.

So the compiler generates **decision traces**: situation, then internal deliberation, then action, across many situations, where the *shape* of the deliberation is what is being taught. "I almost said it. Then I didn't — because saying it would have cost more than the silence did" teaches a disposition. "The rain fell like memory over the grey harbour" teaches a mood.

Every evaluation in this program follows from this. Show two characters the same novel scenario and measure whether they *choose* differently. Whether they narrate differently is not the result.

## V. MBTI Axes as Generative Lenses

v0.1 used MBTI as a player-facing interface. v0.2 adds a second use: a generation schedule for the compiler. Each axis is a direction from which to angle the same event.

| Axis | Compiler instruction |
|---|---|
| I / E | deliberation before action / action first, reflection after, more social scene |
| N / S | abstraction, pattern, metaphor / concrete detail, precedent |
| T / F | cost-benefit, consistency check / relational framing, impact on others |
| J / P | closure, plans, discomfort with open loops / option-preserving, improvisation |

One event, eight lenses, eight structurally different decision traces. This makes no claim about human psychology. It is a cheap way to manufacture the angle diversity that Section III requires.

## VI. Behavior as Script, and the Restoring Force

If a character behaves consistently once, and that behavior is recorded and fed back as context, the consistency reinforces itself. The model reads its own prior behavior as evidence of what it is and continues the pattern. This costs no training compute.

It is also a feedback loop without an anchor. It stabilizes around whatever the first turns establish, drift and mistakes included. A character that wandered off-spec in session one now has textual precedent to keep wandering.

The proposed answer is two timescales. Context feedback gives cheap short-term consistency. The trained disposition — adapter or steering vector — is the restoring force back toward the spec.

This connects directly to the Worldline core. A character reading its own behavior as identity is self-interpretation hardening into fact. That is exactly what the promotion gate exists to control. A change to who a character *is* — a character-version bump — is a gated, logged promotion made in the slow path. It never accrues turn by turn through context.

**Tier 2.** Which mechanism dominates in practice is untested.

## VII. Bounded Complexity

Several characters interacting freely produce a space no one can compute. Nothing in this architecture requires computing it. The model proposes inside an astronomically large space. The engine evaluates the one proposal in front of it against a small, fixed rule set. Intractable in general and tractable in the moment coexist in ordinary software; a chess engine does not enumerate the game tree. Nudging the game wherever it needs to work is not a workaround. It is the validator's job on every action.

## VIII. Structure First

Before training anything, a cheaper question. Does the base model already carry enough scene structure — turn-taking, who speaks when, how a conversation is shaped — that no adapter needs to teach it? Prompt the smallest candidate model, untrained, into a three-character tavern scene. If structure holds, the entire training budget goes to disposition and lore. If it does not, structure must be taught first, at much greater cost.

Half a day. It either removes a risk for free or names the first real cost.

## IX. Grammar Stencils

Instead of letting the compiler free-generate prose, give it a small set of compositional templates — slot structures borrowed from pregroup and categorial grammar — that constrain how a decision trace is assembled: a situation slot, a deliberation slot, an action slot, each with typed fillers per lens.

This does not make the model smarter. It makes the corpus auditable. When a trait fails to generalize, a templated corpus lets you isolate which slot type did or did not carry the signal. It is a data-engineering instrument for the compiler, not a separate model.

## X. Split Hemisphere: The Affordability Answer

Do not run one expensive process per turn. Run two processes at two speeds.

```
FAST PATH (every turn, cheap)
  small model + disposition (adapter or steering) + current context
  → dialogue, immediate action proposals

SLOW PATH (end of scene or session, expensive, rare)
  larger model or batch process
  → reconcile ledger, update relationships,
    check drift, decide on a version promotion
```

The fast path never trains. The slow path holds everything expensive and runs rarely by design. The same split serves Beezle: a fast sensor loop and slow consolidation.

## XI. Steering: A Third Arm

*Addition in v0.2, not from the originating conversation.*

The original comparison was adapter against prompt. There is a third, cheaper candidate: activation steering. A direction in the model's residual stream, extracted from contrasting examples, is added at inference time to shift behavior. There is no training run. It is a known technique — steering vectors, representation engineering — and it sits directly on the interpretability work of the companion Glass Attention repositories.

So the core comparison becomes three arms on the decision-trace battery: **prompt, steering vector, LoRA.** If steering moves *choices*, not just voice, the cost of a character drops by an order of magnitude.

**Tier 3.** A research direction, not a result.

## XII. Experiment Ladder

Cheapest first. Each rung is an instrument for the next.

1. **Structure check** (VIII). Half a day, no training.
2. **Decision-trace battery** (IV). Build the scenario set before training anything. Every later rung uses it.
3. **Prompt vs steering vs LoRA, single trait** (IV, XI). Measured on choices.
4. **Compiler angle diversity** (III, V, IX). One spec, templated corpus against freeform corpus, compared on the battery.
5. **Adjacent-lore generalization** (II). Questions the lore never answered; consistency scored against the lore's internal logic.
6. **Context feedback alone** (VI). No disposition layer. Stability over a long simulated session.
7. **Split-hemisphere cost** (X). How often the slow path must run to hold drift.
8. **The Tavern.** Only after the seven above.

## XIII. Claim Status

**Established elsewhere:** large models generalize from knowledge in their weights; synthetic data from a strong teacher can specialize a small model; activation steering can shift model behavior; parameter-efficient fine-tuning exists and is cheap at small scale.

**Conjectured, with a cheap test attached:** decision traces teach disposition where atmosphere does not (IV); MBTI lenses supply useful angle diversity (V); context feedback stabilizes a character short-term and drifts long-term (VI); base models already carry scene structure (VIII); a small model with a compiled corpus generalizes adjacent to its lore (II); steering moves choices (XI).

**Speculative, not addressed:** cross-game portability as a standard; collectible value of veteran characters; drift over hundreds of hours.

## XIV. What This Does Not Establish

This document does not establish that any character can be trained to choose distinctly on a small model. It does not establish a corpus size, a model size, or a cost per character. It does not establish that MBTI describes people. It does not establish that steering is sufficient for disposition. Agreement between models in the originating conversations is not evidence; several of those reviewers share a model family and were not run cold.

It establishes an order in which to find out.

## XV. References

Hu, E. et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.*
Turner, A. et al. (2023). *Activation Addition: Steering Language Models Without Optimization.*
Zou, A. et al. (2023). *Representation Engineering: A Top-Down Approach to AI Transparency.*
Lambek, J. (1999). *Type Grammar Revisited.* (pregroup grammars)
Teno, T. (2026). *BUILD THIS, BROTHER — The Character Foundry Challenge v0.1.*

---

*Measure the choice, not the voice. Build the battery first. Nothing has been run.*

Troy Teno | November 2026
*Research Program — Not Yet Run*
