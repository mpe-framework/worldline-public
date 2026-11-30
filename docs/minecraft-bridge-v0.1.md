# The Minecraft Bridge

## How a game world becomes a record a text model can read

*Status: design v0.1. A best guess, written before any of it is built. Nothing here has been run. It assumes the text Tavern works first; the bridge comes after.*

---

## I. The Question

Worldline's characters are text models. They read text and write text. Minecraft is a world of blocks, positions, and ticks. How does one become the input of the other — and how do the characters act back?

The answer this document proposes: **the model never sees the game.** A small program, the bridge, sits between them. It turns what happens in the world into plain, logged facts, and it turns a character's chosen action back into moves in the world. The model stays a text model. Minecraft becomes a source of events and a place where actions land.

## II. The Shape

Four parts, each replaceable:

| Part | What it is | Job |
|---|---|---|
| Server | A local Minecraft Java server with a fixed Tavern map | The world. The source of truth for what physically happened. |
| Bridge | One Mineflayer bot per character (Node.js), plus a recorder | Listens for events; carries out validated actions |
| Core | The Worldline ledger, gate, scope, and action bus (`core/`) | Keeps the record; decides who knows what; validates proposals |
| Model | Any language model behind one adapter | Reads a character's view; proposes what the character does |

Two directions. **Events in**: server → bridge → observed tier. **Actions out**: model → action bus → validator → bridge → server.

## III. Events In: The Classical Record

The bridge writes only what the server reports. These are the facts the architecture calls *observed*: deterministic, timestamped, and replayable. Nothing is inferred at this layer.

| Event | Example |
|---|---|
| Speech | The player says "Has anyone seen Mara?" at the bar |
| Arrival and departure | Rook enters the Tavern through the eastern gate |
| Movement, coarse | Elias moves from the hearth to the bar — recorded as a change of named place, not every step |
| Objects | The player takes a key from Chest 04 |
| Blocks | A door opens; a torch is placed |
| Time | Night falls (game time, if the day cycle is on) |

Each becomes one line in an append-only log:

```json
{"tick": 18240, "type": "take_item", "actor": "player", "item": "iron_key",
 "from": "chest_04", "place": "back_room", "pos": [12, 64, -3], "source": "server"}
```

The log is the classical record. Replaying it from the start rebuilds the observed tier exactly. That is what makes a run reproducible: the same log can be fed to a different model, or the same model twice, and the inputs are identical.

Movement is the one place to be careful. A position changes twenty times a second. Recording every change floods the ledger and teaches nothing. The bridge records a move only when an agent crosses from one named place to another. The places are drawn on the map in advance: bar, hearth, back room, eastern gate.

## IV. Scope: Who Could Have Perceived It

An event in the world is not an event in every character's head. When the bridge writes an entry, it also computes its scope — which characters could have perceived it:

- **Sight**: within a set distance and with a clear line of sight (a raycast from the character's eyes).
- **Hearing**: speech within a set radius, walls ignored or counted, by rule.
- **Self**: an agent always perceives its own actions.

The scope is written with the entry. The core enforces it at read time, as `docs/architecture-v0.2.md` requires. If Rook was in the back room with the door shut, he does not know the player took the key. That gap is where scenes come from.

## V. From Record to Prompt

When a character's turn comes, the core assembles its view:

1. The character's charter.
2. Its scoped observed entries, newest first, trimmed to fit.
3. Its interpreted beliefs, each with its confidence.
4. A short description of where it stands and who it can see.
5. The list of actions it may take.

These are filled into a fixed template, saved in the repository. The template is part of the experiment. Change it, and the run is a different run.

## VI. Actions Out

The model answers with one action from a small, fixed vocabulary:

| Action | Example |
|---|---|
| `say` | `{"action": "say", "text": "Mara left before dawn."}` |
| `move_to` | `{"action": "move_to", "place": "eastern_gate"}` |
| `look_at` | `{"action": "look_at", "target": "player"}` |
| `give`, `take` | `{"action": "give", "item": "iron_key", "to": "player"}` |
| `open`, `close` | `{"action": "open", "target": "chest_04"}` |
| `wait` | `{"action": "wait"}` — silence is a valid proposal |

The proposal goes to the action bus. The validator checks it against the server's state: is the place reachable, is the item held, is the chest locked. Only then does the character's bot carry it out, using Mineflayer's pathfinding for movement. The result comes back as a new observed event, like any other.

A smaller vocabulary than the model could use is a deliberate choice. Prior systems let a model write its own game code. That is powerful, but it cannot be validated in advance, and it makes models hard to compare: one model's cleverness at code hides its choices as a character. Here every model gets the same verbs, so the difference between runs is the difference between characters.

## VII. The Tavern Map

One small building, saved as a world file in the repository so anyone can load the same room. Named places marked. Settings fixed for repeatability: a fixed seed, hostile mobs off, weather off, and the day cycle off unless a test needs it.

To join as the player, a person needs Minecraft Java Edition. The character bots do not; they connect to the local server directly.

## VIII. Swapping Characters and Models

A **character** is a folder: its charter, its starting ledger, and the model it uses. A **model** sits behind one adapter with one job — take the assembled view, return one action. The same adapter can call a local model (through Ollama or llama.cpp) or a hosted one.

Swapping is then a one-line change. And because the event log replays exactly, two models can be compared on the same scene: record a session once, replay it to each model, score the choices each would have made at the same moments. That is the main payoff of keeping the record classical.

## IX. Time

Minecraft runs at twenty ticks a second. A small model on a laptop takes seconds to answer. So characters do not think every tick. A character takes a turn only when something in its scope changes that matters: it is spoken to, someone enters or leaves its sight, or an object it cares about moves. Between turns, its bot idles. If a turn is still being computed when the next trigger arrives, the trigger waits.

## X. Prior Art

- **Mineflayer** (PrismarineJS): the Node.js library for writing Minecraft bots. It handles connection, events, inventory, and, with its pathfinder plugin, movement.
- **Voyager** (Wang et al., 2023, arXiv:2305.16291): a language-model agent that plays Minecraft through Mineflayer by writing and reusing its own code. The closest prior system. Worldline differs by fixing the verbs and keeping a scoped ledger.
- **Mindcraft** (`kolbytn/mindcraft`): an open project connecting language models to Minecraft bots through Mineflayer, with a set of commands for the model to call. A practical starting point to read before writing the bridge.

## XI. Build Order

Cheapest and most useful first:

1. **Recorder only.** One bot that joins the server and writes the event log. No model. Walk around the Tavern, talk, move things, then check the log reads true. This can be built before anything else in this document.
2. **Scope.** Add sight and hearing to the recorder. Check by hand that each character's view is right.
3. **One character, `say` only.** One bot, one model, one verb. It hears the player and answers.
4. **The full vocabulary.** Movement, objects, the validator.
5. **Three characters.** The Tavern as `tavern/README.md` describes it, now in Minecraft.
6. **Replay.** Record a session, replay it to two models, compare their choices.

## XII. What This Does Not Establish

This document does not establish that the bridge is fast enough to feel like play. It does not establish that line-of-sight scope is the right model of what a character perceives. It does not establish that a fixed vocabulary is rich enough for scenes worth playing. It does not establish that what works in the text Tavern carries over. It proposes a way to build it so each of those can be tested.

---

*The game reports. The ledger remembers. The model only reads what its character could know.*

Troy Teno | November 2026
*Design — Not Implemented*
