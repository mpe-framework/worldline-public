# Start Here

## For readers who are new to all of this

*This page is for someone who has never trained a model, run a notebook, or read a research program. It explains what the repository is, what you need, and what you can do today. Everything is written so that anyone can repeat it.*

---

## I. What This Is, in Plain Words

Worldline is a plan for game characters that remember, keep secrets, and make choices that fit who they are. Think of it as a dungeon master that runs underneath a game. The game sends it what happened. Worldline keeps the record, decides what each character knows, and lets a language model speak and act for each one. Characters and models can be swapped out and compared.

The first test world is a **Tavern**: one room, one player, three characters. Later the same characters are meant to move into other games, starting with Minecraft.

## II. What Exists Today

Only documents. There is no code to run yet. This is on purpose: the experiments are designed and written down before any results exist, so the results cannot quietly reshape the questions.

## III. What to Read, in Order

1. `README.md`: the one-page overview.
2. `STATUS.md`: where the work stands and what is next.
3. `docs/architecture-v0.2.md`: the record-keeping core, the "ledger".
4. `docs/foundry-research-program-v0.5.md`: every experiment, cheapest first. Read section XIV and the ladder near the end; skip the rest on a first pass.

Older versions of each document sit beside the current ones. They are kept to show how the ideas changed. You do not need them.

## IV. Words You Will Meet

| Word | Meaning |
|---|---|
| Language model (LLM) | A program that continues text. It plays the characters. |
| Open model | A model whose files you can download and run yourself, for free. |
| Ledger | The record of what happened, what each character believes, and what is only imagined. |
| Tier | Which part of the ledger an entry is in: observed, interpreted, or imagined. |
| Promotion | Moving an entry to a more trusted tier. It only happens through a logged step. |
| Charter | The rules of a world, or of an agent's loyalties. |
| Rung | One experiment on the ladder. Rung 1 is the cheapest. |
| Colab | Google's free website for running Python notebooks on a borrowed GPU. |
| LoRA, steering vector | Two cheap ways to change how a model behaves without retraining all of it. |

## V. What You Need to Run the First Experiment

Rung 1, the structure check, needs no training. When its notebook is added, you will need:

- A free Google account, to open the notebook in Colab, **or** a computer with about 8 GB of free memory.
- A free Hugging Face account, to download the open model (Llama 3.1 8B Instruct is the current recommendation).
- About half a day.

The notebook will live in `foundry/eval/` and will be linked here. Its results go in `notes/`, one short essay per run, failures included.

## VI. How Every Result Is Made Repeatable

- The exact model name and version are written down.
- Prompts and scenarios are saved as files before the run, not after.
- Random seeds are fixed where the tools allow it.
- Raw transcripts are kept beside the essay that discusses them.

If you repeat a run and get something different, that is a result too. Open an issue and say what you saw.

---

*Read first. Run second. Write down what happened, especially when it did not work.*
