# Worldline

## A ledger core for persistent characters, and a Tavern to test it in

*Status: v0.2 scaffold. Architecture, research program, and documents only. No runnable code yet. Every claim below is labeled by tier, and none is above Tier 2. **New to this? Read [`START-HERE.md`](START-HERE.md) first.** Then `STATUS.md` — where the bench stands and what comes next.*

---

## I. What This Is

Worldline is a small runtime for characters that persist, and a research program for finding out how cheaply they can be made.

The **Tavern** is the first build of the Character Foundry. One room. One player. Three characters, each with private knowledge. A deterministic engine decides what happens.

**Beezle** is the protagonist's agent inside the Tavern, named after Orlando Gardiner's agent in Tad Williams' *Otherland*. He differs from the other characters in one way: he knows he is an agent, and he knows the Tavern is a game. He serves the player, keeps continuity across campaigns, and carries the player's charter above the world's. Inside a world he collapses to what that world admits; outside, he expands to hold every world he has been in. He does not see more of any world than his place in it allows. He is optional for the first Tavern — an added arm for data collection.

## II. The Core Is the Ledger, Not the Model

The foundation is not a language model. It is a tiered ledger and the rules for moving entries through it.

| Component | Tavern characters | Beezle |
|---|---|---|
| Tiered ledger: observed / interpreted / imagined | What happened; what a character believes; lore | What the player said and did; Beezle's beliefs about the world and the player; the player's plans and theories |
| Logged promotion | Engine validation | Engine validation, and the player's confirmation for anything done on the player's behalf |
| Scope filters | Who knows what is in Chest 04 | No character reads Beezle's ledger; Beezle does not read the engine's |
| Propose → validate → commit | "Open the eastern gate" | The same, checked first against the home charter |
| Charter | The world charter | The world charter for physics; the home charter for allegiance and disclosure |

The single load-bearing rule: **nothing moves to a more authoritative tier except through an explicit, logged step.** An interpretation never silently becomes an observation. An imagined thing never silently becomes evidence.

This is Tier 2. It follows from the structure of the proposals. It has not been run.

## III. The Research Question

Can a small open model, shaped cheaply, carry a character that *chooses* like itself — not merely sounds like itself? The Foundry research program (`docs/foundry-research-program-v0.5.md`; earlier versions kept for lineage) sets out the experiments, cheapest first. The governing rule: atmosphere teaches voice; choices teach disposition. Every evaluation measures choices.

Beezle adds a second question: does an agent that knows it is an agent behave measurably differently from one born inside the world — and can it hold its disclosure rule when the characters around it press?

## IV. Layout

```
core/        tiered ledger, promotion gate, scope filters, action bus
foundry/
  eval/        decision-trace scenario battery — built first
  compiler/    character spec → training corpus; MBTI lenses; grammar stencils
  adapters/    prompt, steering-vector, and LoRA configs per experiment
tavern/      the integration demo: world charter, engine, GM, characters
beezle/      the protagonist's agent: home charter, player-facing ledger
docs/        architecture, research program, Beezle design note, cold-drop protocol
notes/       one essay per experimental result, nulls included
reviews/     what other models and people said — kept apart, never cited as evidence
```

## V. Milestones

The first milestone is the structure check, the recall quiz, and the evaluation battery. The second is the core library with tests. The third is the comparison of cheap arms — prompt, prompt with states, steering, adapter — on the battery. The fourth is the Tavern with three characters on the core. The fifth, optional, is Beezle in the Tavern as the player's agent, carried into a second world built on the same core.

## VI. What This Does Not Establish

This scaffold does not establish that the core works. It does not establish that trained or steered characters outperform prompted ones. It does not establish that a meta-aware agent improves a game rather than breaks it. It does not establish a product.

It establishes a repository in which those questions can be answered.

## VII. Sources

The founding documents are *BUILD THIS, BROTHER — The Character Foundry Challenge v0.1* (October 2026) and *BEEZLE — Personal World Engine, Working Vision v0.1* (September 2026), both by Troy Teno. Beezle's charter comes from the second. Its sensor and biofeedback design is a separate project and is not part of this repository. See `docs/` for the architecture and research program.

## VIII. License and Attribution

Code is licensed under Apache-2.0 (`LICENSE`). Documents in `docs/` and `notes/` are licensed under CC BY 4.0 (`LICENSE-docs`). Attribution: Troy Teno. If you build on this, cite it. If you are building a serious implementation, open an issue — collaboration is welcome. If it is wrong, show me where.

---

*The game ends. The character does not have to. The worldline is worth keeping track of.*

Troy Teno | November 2026
*Open Access — All work to GitHub*
