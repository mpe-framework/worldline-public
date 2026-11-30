# Status

## Where the bench stands, and what comes next

*Updated 28 November 2026. This file is the map. Update it at the end of every working session: what changed, what is next, what is waiting on a decision. When the documents disagree with this file, this file is stale — fix it.*

---

## I. Where We Are

Nothing has been run. Everything in the repository is architecture, research design, and reading. That is the correct state for now. The next step is the first measurements.

**Current documents** — read these, not the older versions beside them:

| Document | Version | What it holds |
|---|---|---|
| `docs/foundry-research-program-v0.5.md` | v0.5 | The research program: every mechanism, every test, the experiment ladder, the citations |
| `docs/architecture-v0.2.md` | v0.2 | The core: three tiers, the promotion gate, scope, the action bus |
| `docs/beezle-protagonist-agent-v0.3.md` | v0.3 | Beezle as the player's agent; collapse and expand; optional for the first Tavern |
| `docs/minecraft-bridge-v0.1.md` | v0.1 | Best guess at how Minecraft feeds the ledger and how characters act back; after the text Tavern |
| `docs/cold-drop/PROTOCOL.md` | v0.1 | How to run a review that measures reading, not agreement |
| `reviews/README.md` | v0.1 | Policy for what other models said: kept, never counted |

Older versions stay for lineage. Every version is a new file; nothing is overwritten.

## II. The Next Step: Rungs 1 to 4

The ladder has thirteen rungs. Only the first four matter until they have results. None of them needs training, the core library, or the Tavern.

| Rung | What | Needs | Produces | Done when |
|---|---|---|---|---|
| 1. Structure check | Prompt one small open model, untrained, into a three-character tavern scene | One model; a free Colab GPU or a laptop with ~8 GB free for a 4-bit 8B model | Transcripts in `notes/`, a one-page essay: does scene structure hold? | Ten scenes run; turn-taking and speaker identity scored by hand |
| 2. Recall quiz | Cold-drop sweep: what do models encode about a well-documented fiction? | Answer key from published episode guides, built first; five chat services | A scored table per model: accuracy, calibration, false-premise hallucination, self-report vs score | Key frozen; all five models run cold; scored against the key |
| 3. Decision-trace battery | 8–12 scenarios that force distinct choices, including paired-evidence suspicion pairs; M-PHNS baseline on the base model | Writing time; the M-PHNS code (`kodenii/M-PHNS`) | `foundry/eval/` scenarios with scoring rules; a baseline score | Scenarios frozen before any arm is run |
| 4. Cheap arms | One trait, four arms: prompt, prompt-with-states, steering vector, LoRA; HumanLM model as reference; M-PHNS after each | The battery; the same base model as rung 1 | A table: which arm moved *choices*, not just voice | All arms scored on the frozen battery |

Rungs 1 and 2 can run in parallel. Rung 3 must be frozen before rung 4 starts — a battery written after seeing results is not a test.

## III. Decisions Waiting on You

| Decision | Options | Recommendation |
|---|---|---|
| Base model for rungs 1, 4, 5 | Llama 3.1 8B Instruct; Qwen3 8B; a 1–3B model | **Llama 3.1 8B Instruct.** The concept-injection replication (rung 5) used it, so one model serves three rungs. A 1–3B model can be added after, as the small-model test. |
| Fiction for the recall quiz | One well-documented show; a second, older one for contrast | Pick one now. The second is optional. |
| Trait for rung 4 | Any single trait the battery can force a choice on | Calibrated suspicion — the paired-evidence scenarios already define it. |
| When the repository goes public | After cold drops; after rung 1; after rung 4 | After the first cold-drop sweep, with `reviews/` removed or kept private. |

## IV. Kept Outside the Repository

The cold-drop packets and answer keys live in Drive, in the Character Foundry folder, so that a reviewer with web access cannot find them. The current set is v0.2 (28 November 2026), revised for Beezle as the protagonist's agent. Do not run v0.1; it describes the sensor version.

The sensor-and-biofeedback Beezle is a separate project. Its documents are in Drive under *BEEZLE — Personal World Engine*.

Conversation captures and warm reviews not reproduced in `reviews/` stay in Drive.

## V. Known Loose Ends

The research program v0.4 and earlier describe Beezle with a sensor loop; v0.5 does not. Older versions are left as they were.

Commits before 27 November carry the GitHub noreply address. One commit (`e96f7e9`) carries a personal address. Decide before going public whether that matters.

The Shumailov et al. (2024) Nature citation and Lambek (1999) were not checked against their sources; every other citation was.

---

*The map is not the work. It keeps the work pointed.*

Troy Teno | November 2026
