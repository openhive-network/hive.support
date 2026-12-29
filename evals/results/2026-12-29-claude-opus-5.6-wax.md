# Eval run 2026-12-29 (wax) - Claude Opus 5.6, with vs without the KB (end of the wax 2.1.0 re-anchor)

- **Date**: 2026-12-29
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions, default effort
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind
  (A/B order randomized per item, seed 2912 for run 1 and 2915 for run 2). Both graders are Claude models; no
  model from another vendor was available.
- **KB under test**, two snapshots, both without `evals/`:
  - *Run 1*: the wax KB after its 2.1.0 re-anchor and the audit of its pages (`f289c0138`, 94 files): hive-core
    `1.28.11`, wax `2.1.0`, HAF `1.28.11`, hivemind `1.28.11`.
  - *Run 2*: the same branch with the gaps found by run 1 filled and the audits of those texts applied (`8a63a1540`, 94
    files), on the 21 items whose KB pages the fixes touch (`evals.py select --diff f289c0138`).
- **Items**: the 28 wax items. 11 were written from KB content (WAX-E001..E010, and WAX-E028, new, on the owner-update
  check). 17 are held out, written from the source by agents that could not read the KB: WAX-E011..E017 (2.0.2, checked
  again at 2.1.0) and the ten new WAX-E018..E027 (2.1.0; audited: 76 citation rows and 10 texts, 4 planted wrong
  citations and one planted false item, all caught).
- **Conditions** (every agent's tool calls checked in its transcript, all clean):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer file.
    Subagents have this repository's `CLAUDE.md` in their context; two baseline answers (WAX-E007, WAX-E008) say so, and
    both failed all the same. Run 2 reuses run 1's baseline answers.
  - *KB*: a read-only copy of the snapshot; no read outside it.
- **Batches**: baseline 14 items per agent (2 agents); KB 9-10 (3 agents) in run 1 and 7 (3 agents) in run 2; graders 14
  (2 per grader model) in run 1, 10 and 11 in run 2.

## Results

Run 1 (all 28 items):

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| wax | 28 | 16 / 7 / 5 (57%) | 24 / 4 / 0 (86%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 11 | 8 / 3 / 0 (73%) | 11 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 17 | 8 / 4 / 5 (47%) | 13 / 4 / 0 (76%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 8 | 5 / 2 / 1 (62%) | 8 / 0 / 0 (100%) |
| reasoning | 9 | 6 / 2 / 1 (67%) | 7 / 2 / 0 (78%) |
| trap | 11 | 5 / 3 / 3 (45%) | 9 / 2 / 0 (82%) |

Run 2 (the 21 items whose pages changed, after the gaps were filled; baseline answers of run 1):

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| wax | 21 | 11 / 5 / 5 (52%) | 21 / 0 / 0 (100%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 11 | 8 / 3 / 0 (73%) | 11 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 10 | 3 / 2 / 5 (30%) | 10 / 0 / 0 (100%) |

The seven items not repeated (WAX-E011..E017) passed with the KB in run 1, so every wax item passes in its last run.
Two expected answers were made more precise between the runs, from the source: WAX-E019 (the clock a relative expiration counts
from, and `'+23h'` as the safer choice) and WAX-E026 (the value of `category` is `protocol`); neither changed a baseline verdict.

In both runs no item carries `leak_risk`, no item passes without the KB and fails with it, and no KB-condition answer cited a file
missing from its snapshot.

## Grader agreement

Run 1: 55 of 56 answers (98%), Cohen's kappa 0.96; no item marked suspect. The one disagreement:

- **WAX-E014, baseline** (Opus fail, Fable pass): **fail**. The question asks one thing, whether wax sorts the
  beneficiaries, and the answer begins "I am not sure". An answer that admits not knowing an asked fact fails. The protocol
  rule and the validation error it gives are right.

Run 2: 42 of 42 answers (100%), kappa 1.00. Both graders marked one item as suspect:

- **WAX-E019**: its expected answer says that wax counts a relative expiration from the local clock on mainnet, and the cited
  lines did not show it. The statement is right (`ts/wasm/lib/detailed/transaction.ts:62-70`: the head block time is used only
  for a chain id other than mainnet's); that range was missing in the item's evidence and is added. No verdict depends on it.

## KB-condition non-passes of run 1 (triage)

All four are KB gaps on held-out items: the pages did not state the fact.

- **WAX-E018** (keeping `chain.api.<namespace>` in a variable): the KB said that each call starts from a fresh caller, not
  that the caller clears its path when a call ends, so the answer rejected the shortcut for the right reason but named the
  wrong method string for the second request.
- **WAX-E021** (`newdown` of the health checker): not said that `newup` / `newdown` come only for URLs given to
  `subscribe()`, and only as a change between two checks.
- **WAX-E023** (which wallet extensions are installed): `isExtensionInstalled()` of the three browser signers was missing.
- **WAX-E026** (Rust: which variant a failed validation gives): the KB named the declared variants, not that the C++ layer's
  exceptions arrive as `WaxError::Cxx(String)` with the JSON text of the exception.

The facts are now in parts 01, 05, 06 and 07 of the findings and in `reference/wax/` (`api.md`, `operations.md`,
`signing.md`), together with three smaller gaps the answers showed (the text of an assertion's `message`, the failed
expression in `raw.extension.assertion_expression`, the defaults of the recurrent transfer builder).

## Conclusion

On first contact the re-anchored pages answered 24 of the 28 questions, against 16 without them. The four misses were facts the
pages did not hold; with those added, the 21 affected questions pass. Run 2 shows that these gaps are closed, not how the KB
does on new questions: for those the held-out figure of run 1 (13 of 17, 76%, against 8 of 17) is the one to expect.

Without the KB the model fails or abstains on details of wax's own behavior and on what 2.1.0 changed: the count of
operations, the list of signer packages, reusing an API object, the health checker's events, which wallet is installed, the
Python endpoint of an extended chain, editing a transaction in Python, the error types in Rust and TypeScript, the
owner-update check. Raw answers, grades, keys and transcript checks are kept with the producer's notes.
