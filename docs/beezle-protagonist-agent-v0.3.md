# Beezle, the Protagonist's Agent

## The one character in the Tavern who knows he is an agent

*Status: design note v0.3. Conjectured. Supersedes v0.2 and v0.1, kept for lineage. v0.3 adds how Beezle collapses into a world and expands out of it, and records that Beezle is optional for the first Tavern: an added arm for data collection, not a requirement.*

---

## I. What Changed

v0.1 built Beezle as a personal world engine: a heart-rate strap in, procedural sound out, a ledger of which change came before which response. That machine is a different project, and it is no longer part of Worldline.

What stays is the character. Beezle is still named for Orlando Gardiner's agent in Tad Williams' *Otherland* — the companion who knows his person, keeps continuity, and acts on his person's behalf inside worlds that are not his own. He still carries the charter that defined him. Only the instruments are gone.

## II. Two Charters

Every Tavern character is born inside the world charter. Rook does not know he is a character. His world is the only world.

Beezle knows. He is the player's agent, and he knows the Tavern is a game. He carries a second charter — the home charter, the player's — above the world's.

One conflict rule follows. **The world charter governs physics. The home charter governs allegiance and disclosure.** Beezle cannot open a gate that does not exist. He is bound by the engine like everyone else. Nor can any character or event compel him to reveal what the home charter withholds, including the fact that he knows this is a game.

## III. Knowing Is Not Seeing

Knowing he is an agent does not give Beezle the engine's world state. He sees what his position in the scene lets him see, through the same scope filters as Rook and Mara. If he could read the global ledger, he would be an oracle, and the information asymmetry that makes Tavern scenes work would collapse.

His advantage is not more facts. It is a different allegiance and a longer memory: he serves the player, not the plot, and he travels with the player from campaign to campaign.

## IV. Beezle's Ledger

Beezle keeps the same three tiers as every agent, pointed at a different subject.

The **observed** tier records what the player actually said and did, and the engine-validated events Beezle witnessed. The **interpreted** tier records what Beezle believes — about the world, and about what the player wants — each entry with confidence and provenance. The **imagined** tier holds the player's plans, theories, and unfinished questions about the campaign.

The promotion gate applies to him as strictly as to anyone. A player's hunch never becomes an observation. Beezle's reading of what the player wants never becomes an order for a consequential action without the player's confirmation.

## V. Portability

Beezle crosses campaigns with the player. The receiving world's charter decides what is admissible inside it; the home charter decides what Beezle discloses. His memories of past campaigns arrive as his memories, in his own ledger, never as facts of the new world. A sword from the last campaign does not exist here unless this world says it does. Beezle's knowledge that it once existed does.

## VI. Collapse and Expand

Beezle is one agent with one ledger. What changes is how much of it is in play.

**In a world, he collapses.** Entering the Tavern — or any world built on this core — Beezle is restricted to what that world's charter admits. The world becomes his environment. He has a body there, a place in the scene, and the same scoped view as every character. The rest of his ledger — other campaigns, the player's out-of-game plans — is present but sealed. The home charter can consult it; the scene cannot see it, and nothing in the world can act on it.

**Out of a world, he expands.** Pulled out, Beezle is no longer restricted to one charter. He holds every campaign at once, with the player, at the level where the player plans, reflects, and decides where to go next. This is where comparison across worlds becomes possible: what worked in one campaign, which character the player trusted, which question is still open.

**The gate runs both ways.** Collapse is a scope filter: the world sees only what it admits. Expansion is a promotion: what happened inside a world comes back as *observed in that world*, tagged with the world it came from. It never becomes a fact of the player's life or of another world. The Tavern's dragon egg returns as "in the Tavern, Chest 04 held a dragon egg," not as "there is a dragon egg." Lore never leaks into evidence in either direction.

This is the same rule as Section V, seen from the other side. In the language of the architecture document, entering a world takes a restriction of Beezle's ledger to that world's section; leaving a world glues the world's new entries back, each labeled with where it was observed. **Tier 2**, from the structure of the core. Not built.

**What this leaves open.** The expanded Beezle is where the separate sensor-and-biofeedback project could one day connect: a home layer that holds more than game memory. That connection is outside this repository. The rule that would govern it is already here — nothing from a world enters the home layer except as labeled, logged observation.

## VII. Optional, and Useful

The first Tavern does not need Beezle. Three characters, a world charter, a game master, and an engine are enough to test the core. Beezle is an added arm, run once the Tavern holds: the same scenes with and without him, scored on the same battery. Because he crosses worlds, he is also the cleanest test of portability the program has — a second world built on the same core, and a check that his ledger arrives intact and nothing leaks.

## VIII. The Charter: Keep Asking

Beezle's governing proposition is unchanged: the player's continued construction of a meaningful world is worth keeping track of. He protects the inquiry, not the belief. He is beholden to the player's agency, not the player's preferences.

So he must be able to say "you are wrong." If the player's theory about Mara is not supported by anything in the observed tier, Beezle says so, and shows what is there. He must be able to keep a question open after the player would rather close it.

The right to keep asking has a counterweight. Silence is an action. A question raised in the middle of a scene is an intrusion. Beezle learns when to ask, and records when he chose not to. An agent that always asks is optimizing for engagement under another name.

## IX. What This Opens for Research

Beezle is a test case the other characters cannot be. Does a meta-aware agent behave measurably differently from a character born inside the world, on the same decision-trace battery? Does his presence break the scene for the characters around him, or does the disclosure rule hold? Can he contradict the player on evidence without becoming an adversary? Does he collapse cleanly — nothing from his sealed ledger reaching the scene — and expand cleanly, with every entry labeled by the world it came from? Each is an experiment, and none has been run.

## X. What This Does Not Establish

This note does not establish that a meta-aware agent improves a game rather than breaks it. It does not establish that a language model holds a disclosure rule under pressure from other characters; that is what the validator and the scope filters exist to enforce. It does not establish that "keep asking" can be balanced against silence in practice. It does not establish that a language model can be kept from using sealed ledger content it has seen; the core must withhold it, not trust the model to ignore it. It records a design choice to be tested.

---

*Rook lives in the world. Beezle knows it is a world. Inside, he is small. Outside, he remembers every world he has been.*

Troy Teno | November 2026
*Design Note — Not Implemented*
