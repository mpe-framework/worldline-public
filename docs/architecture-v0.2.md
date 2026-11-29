# The Worldline Core

## A tiered ledger, a promotion gate, and the rules that keep them honest

*Status: architecture v0.2. Conjectured, not built. Supersedes v0.1, which is kept for lineage. v0.1 served two applications, the Tavern and a sensor-driven personal agent. The sensor application has left this repository. One application remains: the Tavern, with Beezle as the protagonist's agent inside it.*

---

## I. The Problem

A character that persists needs more than a prompt. It needs a record of what happened to it, what it believes, and what it imagines, kept apart — and rules for who may read which, and for how anything moves from one to another.

The Character Foundry and the Beezle vision arrived at that same structure separately. That convergence is why the core is a ledger and not a model. The Tavern is where it is tested.

## II. Three Tiers

The **observed** tier records what happened: an engine-validated event, words the player actually typed. No interpretation enters here.

The **interpreted** tier records what an agent presently believes. Every entry carries confidence and provenance — what it was inferred from, by which process, at what time. It can be wrong. Rook's belief that Mara abandoned him lives here.

The **imagined** tier holds lore, plans, theories, and constructed worlds. Things that matter because they belong to someone. They are not evidence.

## III. The Promotion Gate

Nothing moves to a more authoritative tier except through an explicit, logged step. For world facts, the step is engine validation. For anything Beezle does on the player's behalf, it is the player's confirmation. Confidence alone never promotes. A belief held at 0.99 is still a belief.

The gate is enforced by the validator, not requested of the model. Without it the tiers are labels. With it they are a type system.

## IV. Scope

Every entry has a scope: the set of agents that may read it. Rook does not see what Elias recognizes. No character sees Beezle's ledger. Beezle does not see the engine's world state. Scope is enforced at read time by the core.

## V. The Action Bus

Agents propose. Validators decide. Commits are logged. For every agent, Beezle included, the validator is the game engine: does the gate exist, is it locked, is the agent present. For Beezle there is a second check before the engine — the home charter: is this an action the player has authorized, and does it disclose anything the charter withholds. Silence is a valid proposal.

## VI. Global Sections

The Tavern has a global state — the engine's world ledger — that no agent can read whole. Every agent, Beezle included, holds a scoped local view of it. Scenes come from the gaps between those views. A sheaf-theoretic reading fits: there is a global section, and the agents' local sections are restrictions of it that no agent can glue back together from where it stands.

## VII. What This Does Not Establish

This document does not establish that the core is sufficient for a playable Tavern. It does not establish that scope enforcement survives a model that infers hidden facts from visible ones; that needs an adversarial test. It does not establish performance or latency. It specifies what will be built and tested.

---

*The tiers are a type system. The gate is the law. Nothing has been run.*

Troy Teno | November 2026
*Architecture — Not Implemented*
