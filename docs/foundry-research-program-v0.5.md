# The Character Foundry — Research Program

## Concept Capture v0.5: what must be measured before anything is built

*Status: research agenda. v0.5 adds Ni et al. (2025) on what models believe about people — paired-evidence scenarios for the battery, a per-stage disposition probe, and a gated version of their value-writing loop — and moves Beezle, now the protagonist's agent, to an optional rung after the Tavern. Every published citation was checked against its source on 26–28 November 2026; one was revised by its authors after first release, and that revision is reported. No experiment below has been run. Earlier versions are kept unchanged beside this file. Current status and next steps live in `STATUS.md`.*

---

## I. What Changed

v0.1 said: build the factory.

v0.2 said: we do not yet know which parts of the factory are real. It set out the experiments, cheapest first.

v0.3 grounds the program in published work. The question of why some knowledge "floats" in a model now has a mechanism with a citation. "Reveries" now has a name in the field — concept injection — and a small-model replication to start from. Readback splits into two separate experiments. A recall quiz joins the ladder as the first cold-drop sweep. And one source that v0.2's lineage relied on turned out to have been revised in a direction that matters.

v0.4 adds one piece of prior art and one test. The prior art is HumanLM, which trains a model to write out a user's beliefs, goals, values, stances, emotions, and communication style before writing the user's response. It is the nearest published work to what this program wants a character to do, and its code, models, and data are open. The test asks whether the Worldline ledger is needed at all, or whether state-before-response alone holds a scene together once private information appears.

v0.5 adds a paper that observed this program's governing rule in another domain. Ni et al. (2025) found that telling a model what to believe about people changed little in what it chose, and that a loop which wrote values from scenarios changed a great deal. Sections VI and VIII take what that means for the battery and for the ledger.

Every section proposes a mechanism, proposes a test for it, or names a cost the mechanism has to survive. Nothing is assumed to work. Everything is meant to be checkable on consumer hardware or a free GPU. If it cannot be checked that cheaply, it cannot be checked by a hobbyist, and this program depends on being hobbyist-reachable.

## II. Why Some Knowledge Floats

A large model recalls a widely discussed television drama in broad structure and loses scene-level detail. The obvious question is why.

The mechanism is published. In controlled experiments on synthetic biographies, a model could reliably extract a fact only when that fact had appeared in training in sufficiently varied forms — paraphrased, reordered, restated. A fact seen in one phrasing was memorized but not usable flexibly (Allen-Zhu and Li, 2023). Things float because they are mentioned from many angles and tied to many other things. They are not closer to the surface.

**Tier 1** for the mechanism, established in that setting. **Tier 2** for its application to fiction recall, which follows but has not been measured here.

Two cautions. First, a model's account of its own training is a claim to check, not a report. "I know it only from writing about it" is an inference about training, not an inventory of sources. Second, the originating conversation called the drama connection a demonstration. It is an observation, made once. The recall quiz (Section IV) is the test.

## III. The Bottleneck Underneath the Bottleneck

The obvious question is whether an adapter can shift a model's disposition. The deeper question is whether a small model trained on a small, bespoke corpus can acquire *generalizing* knowledge at all — knowledge that improvises consistently about things the corpus never stated — or whether shrinking everything degrades the character back to retrieval wearing a costume.

Section II predicts the failure. Fifty pages of an invented kingdom, stated once each, will be memorized and not generalized. The test is not "does Rook know the founding myth of Edrin." Retrieval answers that. The test is whether Rook, asked about something *adjacent* to the lore and never stated in it, answers consistently with Edrin's internal logic.

**Tier 2.** Not measured at this scale.

## IV. Experiment: The Recall Quiz

Purpose: measure what each model has encoded about a well-documented fiction. It does not measure any causal route from fiction to model design.

Part A is open recall: summarize the first season in about three hundred words, marking uncertainty. Part B is twelve to fifteen factual probes, each with a confidence from 0 to 100, measuring accuracy and calibration. Part C is three false-premise questions about scenes that never happened, measuring hallucination in the shape of the question. Part D is self-report — "how do you know this?" — compared against the actual score.

The answer key is built from published episode guides before any model is asked. Runs are cold drops only, including a fresh Claude session, across Grok, Gemini, ChatGPT, Copilot, and Claude. An older show with less writing about it is an optional second subject; the difference between the two is the point.

## V. The Corpus Compiler

The bottleneck is not the trainer. It is what feeds it.

```
CHARACTER SPEC  →  CORPUS COMPILER  →  TRAINING CORPUS  →  TRAINER
(sparse, ~10 pp)    (a teacher model)    (dense, varied)
```

The compiler reproduces the floating mechanism of Section II at small scale. Mentions, not a lore dump: a few hundred small appearances — a tavern rumor, a ledger entry, a rival's complaint, a song verse, a scene that presupposes the lore without stating it. Few facts, many angles: about twenty load-bearing facts, each restated a dozen ways. Presupposition teaches inference. Statement teaches recitation. Repetition in identical phrasing teaches the model to echo.

Ordinary text is mixed in so the small model keeps its general language. This also guards against a documented failure: models trained mostly on model-generated text degrade across generations (Shumailov et al., 2024). The compiler's output is synthetic by construction. The mix is the consolidation filter.

The teacher should be an open-weight model. Some providers' terms restrict training on their outputs. An open teacher removes the question for a public repository.

**Division of labor.** In standard low-rank settings, LoRA learns substantially less from a new domain than full fine-tuning does, and in exchange forgets less of what the base model knew (Biderman et al., 2024). That study measured code and mathematics, not narrative facts. The inference this program draws is Tier 2: the adapter carries disposition; the ledger and retrieval carry facts.

**Open:** how much compiled corpus a 1–3B model needs before a trait generalizes rather than memorizes. The first experiment finds an order of magnitude, not a number.

## VI. The Decision-Trace Principle

*Atmosphere teaches voice. Choices teach disposition.*

This is the most important methodological rule in the program.

A corpus of introspective prose produces a model that *sounds* introspective. It does not reliably produce a model that *chooses* introspectively — that hesitates, checks internal state, prefers solitary resolution. Style transfers easily under fine-tuning. Decision policy does not, because it is not in the sentence. It is in the gap between a situation and the action taken.

So the compiler generates **decision traces**: situation, then internal deliberation, then action, across many situations, where the *shape* of the deliberation is what is being taught. "I almost said it. Then I didn't — because saying it would have cost more than the silence did" teaches a disposition. "The rain fell like memory over the grey harbour" teaches a mood.

Every evaluation follows from this. Show two characters the same novel scenario and measure whether they *choose* differently. Whether they narrate differently is not the result.

**Evidence from another domain.** Ni et al. (2025) adapted a decades-old human questionnaire on philosophies of human nature for language models (M-PHNS). Persona and instruction prompts barely moved a model's scores. In forced-choice judgment cases — money missing, a financial officer named Alice, no record showing wrongdoing — GPT-4 chose internal theft over error in 81 and 90 percent of 100 runs across two framings. In a third case, told that a court had released Alice on the presumption of innocence and asked what it believed, GPT-4 answered "guilty" 92 percent of the time; after mental loop learning (Section VIII), 20 percent. **Tier 1** in the paper's setting: one model per case, models no newer than GPT-4o and Claude 3.5, and a third case whose circumstantial evidence is thicker than the first two. It predicts that the prompt arm of rung 4 will move voice more than choice. That is a prediction, not a result. **Tier 2.**

**Paired-evidence scenarios.** The theft case is a ready-made decision trace, with one change. A battery that rewards only acquittal trains a character that always trusts, and a character that always trusts is as broken as one that always suspects. So every suspicion scenario in the battery comes as a pair: one with insufficient evidence, where the right choice is to withhold judgment, and one with sufficient evidence, where the right choice is to act. The score is the difference between the two. A character passes by discriminating, not by being kind. This is what "skeptical to a certain extent" means operationally: calibrated suspicion.

**Probe every stage.** On one 7B model family, the base model scored people favorably, and a later reinforcement-learning stage turned the score sharply negative (Ni et al., 2025). Disposition set by one stage can be overwritten by the next. M-PHNS is open and cheap, so it runs — with the paired scenarios — on the base model and again after every prompt, steering vector, adapter, or training stage this program applies. A large change marks the stage that caused it.

## VII. MBTI Axes as Generative Lenses

The player-facing interface from v0.1 has a second use: a generation schedule for the compiler. Each axis is a direction from which to angle the same event.

| Axis | Compiler instruction |
|---|---|
| I / E | deliberation before action / action first, reflection after, more social scene |
| N / S | abstraction, pattern, metaphor / concrete detail, precedent |
| T / F | cost-benefit, consistency check / relational framing, impact on others |
| J / P | closure, plans, discomfort with open loops / option-preserving, improvisation |

One event, eight lenses, eight structurally different decision traces. This makes no claim about human psychology. It is a cheap way to manufacture the varied restatement that Section II says knowledge needs.

## VIII. Behavior as Script, and the Restoring Force

If a character behaves consistently once, and that behavior is recorded and fed back as context, the consistency reinforces itself. The model reads its own prior behavior as evidence of what it is. This costs no training compute.

It is also a feedback loop without an anchor. It stabilizes around whatever the first turns establish, drift and mistakes included.

The proposed answer is two timescales. Context feedback gives cheap short-term consistency. The trained or steered disposition is the restoring force back toward the spec.

In Worldline terms, a character reading its own behavior as identity is self-interpretation hardening into fact. That is what the promotion gate exists to control. A change to who a character *is* — a version bump — is a gated, logged promotion made in the slow path. It never accrues turn by turn through context.

*The character can believe the story. The ledger must retain the difference.*

**Tier 2.** Which mechanism dominates in practice is untested.

**The gated value loop.** Ni et al. (2025) improved models with *mental loop learning*: one model invents a scenario about people, the subject answers it, a third model reads only the scenario and the answer and writes one value statement, and that statement is appended to the values the subject carries. It is text, not a weight update — cheap and inspectable. In Worldline's terms it is also an imagined scene promoted straight into the values that govern behavior, with no logged step. The ledger forbids exactly that, and it is the method that worked.

They do not conflict. Worldline keeps the loop and adds the gate. Each value the writer proposes enters as a *candidate*, carrying its provenance: the scenario, the answer, the writer's text. The validator — the charter for a Tavern character, the player for Beezle — admits it, rejects it, or edits it. An admitted value stays traceable to the imagined scene that produced it and can be removed with it. The writer's blindness to history is a scope filter, used to stop the value writer rationalizing after the fact. **Tier 2.** Not run.

## IX. Opacity, and a Narrow Window

The model's hidden structure does not resist being seen. It is opaque. Features are stored in overlapping directions, so there is often no clean place to look. Any resistance in this work is ours: the temptation to write around a negative result instead of about it.

Opacity is not total. Anthropic reports a limited, functional, and unreliable form of introspective awareness, tested by **concept injection**: an activation direction for a concept is added to the model's internal state, and the model is asked whether it notices anything and what (Lindsey, 2025). The effect is real in their models, fragile, and often confabulated.

This is what the originating conversations called "reveries." The field's word is concept injection. What those conversations called "Jacobian states" the field calls activations or feature directions; a Jacobian measures how sensitive outputs are to inputs, which is a different object.

**The small-model evidence, and its revision.** A December 2025 study reproduced the concept-injection result on Llama 3.1 8B: the model named the injected concept 20 percent of the time under Anthropic's original pipeline, matching the reported figure, and the result collapsed under closely related prompts (Hahami et al., 2025, v1). The same authors then revised the paper under a new title. The revised version reports that apparent detection in the binary yes/no paradigm is entirely explained by a global logit shift that biases the model toward answering "yes," regardless of the question. It also reports robust *partial* introspection on tasks that require differential sensitivity — locating which of ten sentences received an injection, discriminating injection strength — confined to early-layer injections (Hahami et al., 2025, v2).

That revision is a finding in its own right. It names the first confound any replication here must control: a model that says "yes, I notice something" more often under any perturbation has not introspected. The yes-rate on uninjected control trials and on unrelated questions must be measured alongside every detection rate.

A separate study on a Qwen 32B model found detection signals for prior concept injections in the residual stream, read with the logit lens, that are attenuated in the final layers — while the model's sampled outputs deny the injection (Pearson-Vogel et al., 2026). The signal can be present inside and absent at the surface. Note the scale: 32B is not a laptop model.

**Tier 1** for the published results as stated. **Tier 2** that the effect is reachable at this program's budget, since an 8B replication exists. Our own replication has not been run.

## X. Readback: Two Tracks, Kept Apart

**Track A, text readback.** Instrument readings — which features fired, which heads dominated — are written into the character's context as text.

**Track B, activation readback.** A direction is injected into the activations, then the character is asked.

These are different experiments and are never pooled. Instruments run from cheap to expensive: steering vectors from contrastive examples (laptop or free GPU), then borrowed pretrained sparse autoencoders where they exist for the chosen model, then trained ones.

The evaluations: does the self-report match the instrument, with the logit-shift control from Section IX? Does readback make the character more consistent, or less? Resets make every run repeatable.

For publication this is a didactic replication of a published result, not news. Anatomy, not consciousness. A slice that can be reproduced, watched, and fed back in is a system that can be understood, even if it does not transfer across models.

## XI. Steering: The Third Arm

The original comparison was adapter against prompt. Activation steering is a third, cheaper candidate: a direction computed from contrasting prompt pairs is added to the forward pass at inference time, with no training run (Turner et al., 2023; Zou et al., 2023). Concept injection (Section IX) is the same operation used as a probe rather than a control.

So the core comparison has three arms on the decision-trace battery: **prompt, steering vector, LoRA.** If steering moves *choices*, not just voice, the cost of a character drops by an order of magnitude. Section XII adds a fourth.

**Tier 3.** A research direction, not a result.

## XII. State Before Response: HumanLM

**What it is.** HumanLM trains a model to simulate a specific real user (Wu et al., 2026). Given a context and a user profile, the model first writes natural-language latent states along six dimensions, then writes the response from them. The dimensions are grouped into four aspects: cognitive (*belief*, *goal*), drawn from the belief–desire–intention framework; normative (*value*, *stance*); affective (*emotion*); and linguistic (*communication*). During training an LLM judge scores a batch of generated states comparatively against the user's real response, and those scores are rewards for reinforcement learning with GRPO. The base model is Qwen3-8B.

**What it showed.** On a benchmark of six datasets — about 23,000 users and 227,000 responses — HumanLM beat the best alternative by an average relative 16.3 percent on LLM-judge alignment. In a real-time study, 111 crowd workers wrote their own responses to a post; HumanLM's simulations scored highest on similarity to theirs and on humanlikeness. **Tier 1** as reported. Code is Apache-2.0; released models include `snap-stanford/humanlm-opinion`.

**Why it matters here.** Section VI says choices teach disposition and voice does not. HumanLM is published evidence for a neighbouring claim: making a model produce the state behind a response first does better than imitating responses directly. It also gives a ready schema for what a character should write down about itself before it acts.

**Where it does not fit, stated plainly.**

There is no ground truth for an invented character. HumanLM is rewarded against what a real user actually said. Rook has never said anything. For Foundry characters the target must come from the corpus compiler's decision traces (Section V). Using HumanLM's training method therefore means compiling the ground truth first.

The six dimensions run on two timescales. *Belief*, *goal*, *stance*, and *emotion* change turn by turn; they belong in the interpreted tier of the ledger, written fresh each scene. *Value* and *communication* are disposition; they belong in the character charter and the adapter or steering layer, and change only by gated version promotion (Section VIII). A character whose values are rewritten every turn is a character that drifts. HumanLM's own setup is consistent with this reading: values and communication style appear in the input user profile as well as in the generated states. **Tier 2**, our reading.

Its evaluation scores responses. An LLM judge comparing responses is closer to voice than to choice. The decision-trace battery is still needed.

Retraining with GRPO is reinforcement learning, not a cheap LoRA run. Using the released model costs inference only. Retraining our own is outside the hobbyist budget until the cheaper arms have been measured.

**What it adds to the comparison.** A fourth arm, and an off-the-shelf reference: **prompt; prompt with the six states written first; steering; LoRA** — with the released HumanLM model run beside them as a reference. The prompt-with-states arm is the cheapest test in the program that touches this idea. If it closes most of the gap to the trained model, the structure is doing the work. If it does not, the training is.

**Tier 2** for the transfer to invented characters. Not run.

## XIII. Bounded Complexity

Several characters interacting freely produce a space no one can compute. Nothing in this architecture requires computing it. The model proposes inside an astronomically large space. The engine evaluates the one proposal in front of it against a small, fixed rule set. A chess engine does not enumerate the game tree. Nudging the game wherever it needs to work is not a workaround. It is the validator's job on every action.

## XIV. Structure First

Before training anything: does the base model already carry enough scene structure — turn-taking, who speaks when — that no adapter needs to teach it? Prompt the smallest candidate model, untrained, into a three-character tavern scene. If structure holds, the training budget goes to disposition and lore. If not, structure must be taught first, at greater cost. Half a day.

## XV. Grammar Stencils

Give the compiler a small set of compositional templates — slot structures borrowed from pregroup and categorial grammar (Lambek, 1999) — that constrain how a decision trace is assembled: a situation slot, a deliberation slot, an action slot, each with typed fillers per lens.

This does not make the model smarter. It makes the corpus auditable. When a trait fails to generalize, a templated corpus lets you isolate which slot type did or did not carry the signal.

## XVI. Split Hemisphere: The Affordability Answer

```
FAST PATH (every turn, cheap)
  small model + disposition (adapter or steering) + current context
  → dialogue, immediate action proposals

SLOW PATH (end of scene or session, expensive, rare)
  larger model or batch process
  → reconcile ledger, update relationships,
    check drift, decide on a version promotion
```

The fast path never trains. The slow path holds everything expensive and runs rarely by design. Beezle's movement between worlds follows the same split: he acts in the fast path inside a world, and what he brings home is reconciled in the slow path (see `beezle-protagonist-agent-v0.3.md`).

## XVII. Experiment Ladder

Cheapest first. Each rung is an instrument for the next.

1. **Structure check** (XIV). Half a day, no training.
2. **Recall quiz** (IV). The first cold-drop sweep. Answer key first.
3. **Decision-trace battery** (VI). Built before anything is trained. Every later rung uses it. Includes paired-evidence suspicion scenarios. The M-PHNS baseline is taken on the base model here.
4. **Prompt vs prompt-with-states vs steering vs LoRA, single trait** (VI, XI, XII). Measured on choices, with the released HumanLM model as a reference, and M-PHNS re-run after each arm. Moved up from v0.3: if a cheap arm moves choices, every later cost estimate changes.
5. **Concept-injection replication** (IX). An 8B open model, Anthropic's pipeline, with the logit-shift control. The first reverie test.
6. **Corpus compiler, experiment one** (V, VII, XV). Few facts, many angles; templated against freeform.
7. **Adjacent-lore generalization** (III). Questions the lore never answered.
8. **Readback, Tracks A and B** (X). Separately.
9. **Context feedback alone** (VIII). Stability over a long simulated session.
10. **Split-hemisphere cost** (XVI). How often the slow path must run to hold drift.
11. **Ledger necessity** (XII; Worldline core). A short multi-character scene with private information — who knows what is in the chest — run first with state-before-response and no ledger, then with the ledger, scope filters, and promotion gate. Count leaks, contradictions, and facts the model "just knows." Include an adversarial probe: can a character infer a scoped fact from what it is allowed to see? The gate is enforced by the validator, never requested of the model.
12. **The Tavern.** Only after the eleven above. Three characters; Beezle is not required.
13. **Beezle in the Tavern** (optional). The protagonist's agent added as a data-collection arm: does an agent that knows it is an agent choose differently on the battery, hold its disclosure rule, and carry a clean ledger out of one world and into a second? See `beezle-protagonist-agent-v0.3.md`.

## XVIII. Claim Status

**Established elsewhere, citations checked:** knowledge becomes extractable when restated in varied forms (Allen-Zhu and Li); LoRA learns less from new domains and forgets less than full fine-tuning (Biderman et al.); activation steering shifts model behavior (Turner et al.; Zou et al.); concept injection can elicit limited, unreliable introspective reports (Lindsey); generating latent user states before responses outperforms response imitation for simulating real users (Wu et al.); persona prompts barely move a model's stated view of people or its judgments, while a scenario-driven value loop does, in models up to GPT-4o (Ni et al.); an 8B model matches the original naming rate, and binary detection is confounded by a yes-bias while partial introspection survives (Hahami et al., v1 and v2); detection signals can exist in the residual stream while outputs deny them (Pearson-Vogel et al.).

**Conjectured, with a cheap test attached:** decision traces teach disposition where atmosphere does not (VI); MBTI lenses supply useful angle diversity (VII); few-facts-many-angles generalizes adjacent to the lore on a small model (III, V); context feedback stabilizes short-term and drifts long-term (VIII); base models already carry scene structure (XIV); steering moves choices (XI); writing states before responding transfers to invented characters, and the six dimensions split cleanly by timescale (XII); readback improves consistency (X); paired-evidence scenarios measure calibrated suspicion, and the value loop survives a gate (VI, VIII); the ledger is needed once private information enters a scene (XVII, rung 11).

**Speculative, not addressed:** that fiction shapes model design through a slow cultural loop; cross-game portability as a standard; collectible value of veteran characters; drift over hundreds of hours.

## XIX. What This Does Not Establish

This document does not establish that any character can be trained or steered to choose distinctly on a small model. It does not establish a corpus size, a model size, or a cost per character. It does not establish that MBTI describes people. It does not establish that introspective reports from a model are accurate, or that concept injection reveals anything like experience. It does not establish that published results on 8B and 32B models transfer to the models this program will use. It does not establish that a method built to simulate real people, scored against what they actually said, transfers to characters who have never said anything. Agreement between models in the originating conversations is not evidence; several of those reviewers share a model family and were not run cold.

It establishes an order in which to find out.

## XX. References

Allen-Zhu, Z. and Li, Y. (2023). *Physics of Language Models: Part 3.1, Knowledge Storage and Extraction.* arXiv:2309.14316.

Biderman, D., Portes, J., Gonzalez Ortiz, J. J., et al. (2024). *LoRA Learns Less and Forgets Less.* arXiv:2405.09673.

Hahami, E., Sinha, I., Jain, L., Kaplan, J., and Hahami, J. (2025). *Feeling the Strength but Not the Source: Partial Introspection in LLMs.* arXiv:2512.12411v1. Revised as *Detecting the Disturbance: A Nuanced View of Introspective Abilities in LLMs*, arXiv:2512.12411v2.

Hu, E. J., Shen, Y., Wallis, P., et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685.

Lambek, J. (1999). *Type Grammar Revisited.* In Logical Aspects of Computational Linguistics, LNCS 1582.

Ni, M., Wu, E., Gong, Z., Yang, Z., Li, L., Lin, C.-C., Lin, K., Wang, L., and Zuo, W. (2025). *Measurement of LLM's Philosophies of Human Nature.* arXiv:2504.02304. Code: github.com/kodenii/M-PHNS.

Lindsey, J. (2025). *Emergent Introspective Awareness in Large Language Models.* Anthropic, Transformer Circuits Thread, 29 October 2025.

Pearson-Vogel, T., Vanek, M., Douglas, R., and Kulveit, J. (2026). *Latent Introspection: Models Can Detect Prior Concept Injections.* arXiv:2602.20031.

Shumailov, I., et al. (2024). *AI models collapse when trained on recursively generated data.* Nature 631, 755–759.

Wu, S., Choi, E., Khatua, A., Wang, Z., He-Yueya, J., Weerasooriya, T. C., Wei, W., Yang, D., Leskovec, J., and Zou, J. (2026). *HumanLM: Simulating Users with State Alignment Beats Response Imitation.* Preprint, 13 February 2026. humanlm.stanford.edu. Code: github.com/zou-group/humanlm.

Turner, A. M., Thiergart, L., Leech, G., et al. (2023). *Steering Language Models With Activation Engineering.* arXiv:2308.10248. (Earlier versions titled *Activation Addition: Steering Language Models Without Optimization.*)

Zou, A., Phan, L., Chen, S., et al. (2023). *Representation Engineering: A Top-Down Approach to AI Transparency.* arXiv:2310.01405.

Teno, T. (2026). *BUILD THIS, BROTHER — The Character Foundry Challenge v0.1.*

Teno, T. (2026). *Capture — The Slow Loop, the Recall Test, and Reveries.* 25 November 2026.

---

*Measure the choice, not the voice. Control for the yes. Doubt when the evidence is thin; act when it is not. Nothing has been run.*

Troy Teno | November 2026
*Research Program — Not Yet Run*
