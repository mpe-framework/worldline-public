# The Worldline Core

## A tiered ledger, a promotion gate, and the rules that keep them honest

*Status: architecture v0.1. Conjectured, not built. Superseded by `architecture-v0.2.md`; kept for lineage.*

---

## I. The Problem

Two proposals arrived separately. One wants game characters that persist across campaigns. The other wants a personal agent that persists across a life. Both reached the same ledger structure without being designed together: what was observed, what was inferred, and what was imagined, kept apart.

That convergence is the reason for one core.

## II. Three Tiers

The **observed** tier records what happened. A sensor sample. An engine-validated event. Words the owner gave intentionally. No psychology enters here.

The **interpreted** tier records what an agent presently believes. Every entry carries confidence and provenance — what it was inferred from, by which process, at what time. It can be wrong.

The **imagined** tier holds lore, projects, questions, and constructed worlds. Things that matter because they belong to someone. They are not evidence.

## III. The Promotion Gate

Nothing moves to a more authoritative tier except through an explicit, logged step. In the Tavern, the step is engine validation. In Beezle, it is new evidence or the owner's confirmation. Confidence alone never promotes. A belief held at 0.99 is still a belief.

This is the load-bearing rule. Without it the tiers are labels. With it they are a type system.

## IV. Scope

Every entry has a scope: the set of agents or contexts that may read it. Rook does not see what Elias recognizes. A game Beezle visits does not see the physical ledger. Scope is enforced at read time by the core, not requested politely of the model.

## V. The Action Bus

Agents propose. Validators decide. Commits are logged. In the Tavern the validator is the game engine. In Beezle it is a permission charter: what the agent may do to the owner's environment, and when. Silence is a valid proposal.

## VI. Global Sections

The Tavern has a global state — the engine's world ledger — that no character can read whole. Beezle has no global state at all; there are only noisy local measurements and the owner's testimony. This difference is not cosmetic. It is why the Tavern can validate against an engine and Beezle can only estimate and ask. A sheaf-theoretic reading that says "neither has a global section" is wrong for the Tavern and right for Beezle.

## VII. What This Does Not Establish

This document does not establish that the core is sufficient for either application. It does not establish that scope enforcement survives a model that infers hidden facts from visible ones. It does not establish performance or latency. It specifies what will be built and tested.

---

*The tiers are a type system. The gate is the law. Nothing has been run.*

Troy Teno | October 2026
*Architecture — Not Implemented*
