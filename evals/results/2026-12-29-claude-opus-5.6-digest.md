# Eval run 2026-12-29 (digest) - Claude Opus 5.6, the questions touched by the digest of four review notes

- **Date**: 2026-12-29
- **Purpose**: check the pages of all four topics after the digest of four contribution notes (hive-core, wax, HAF, hivemind)
  changed 41 KB files.
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions, default effort.
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind (A/B order
  randomized per item, seed 1229). Both graders are Claude models; no model from another vendor was available.
- **KB under test**: the branch at `0bb86ec7f` (95 files, without `evals/`), after the audit fixes: hive-core `1.28.11`, wax
  `2.1.0`, HAF `1.28.12`, hivemind `1.28.12`.
- **Items**: the 63 items that `evals.py select --diff origin/master` picks, because a KB file they rest on changed. 13 of them
  are held out (written from the source without the KB).
- **Conditions** (every agent's tool calls checked in its transcript, all clean):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer file. Subagents have
    this repository's `CLAUDE.md` in their context.
  - *KB*: a read-only copy of the snapshot; no read outside it.
- **Batches**: baseline 7 to 15 items per agent (5 agents), KB 6 to 10 (8 agents), graders 7 to 15 (5 per grader model).

## Results

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hive-core | 28 | 23 / 5 / 0 (82%) | 28 / 0 / 0 (100%) |
| wax | 7 | 3 / 4 / 0 (43%) | 7 / 0 / 0 (100%) |
| haf | 13 | 5 / 6 / 2 (38%) | 13 / 0 / 0 (100%) |
| hivemind | 15 | 11 / 4 / 0 (73%) | 15 / 0 / 0 (100%) |
| **all** | 63 | 42 / 19 / 2 (67%) | 63 / 0 / 0 (100%) |
| all without `leak_risk` items | 62 | 42 / 18 / 2 (68%) | 62 / 0 / 0 (100%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 50 | 38 / 11 / 1 (76%) | 50 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 13 | 4 / 8 / 1 (31%) | 13 / 0 / 0 (100%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 22 | 13 / 8 / 1 (59%) | 22 / 0 / 0 (100%) |
| reasoning | 13 | 9 / 3 / 1 (69%) | 13 / 0 / 0 (100%) |
| trap | 28 | 20 / 8 / 0 (71%) | 28 / 0 / 0 (100%) |

No item passes without the KB and fails with it, and no KB-condition answer cites a file missing from its snapshot.

This is a check that the changed pages still answer their questions, not a new measurement: all 63 items have been answered from
the KB in earlier runs, and the pages were improved after those runs.

## Grader agreement

122 of 126 answers (97%), Cohen's kappa 0.88; no item marked suspect. The four disagreements are baseline answers; all four
decided as **fail** from the cited source:

- **HC-E025** (Opus fail, Fable pass): names the two right keys but says it does not know whether a key of a higher role may
  stand in. The question asks which keys must sign; same decision as on 2026-12-22.
- **WAX-E019** (Opus fail, Fable pass): one second and `'+24h'` are right, but it says that the time counts from the chain's head
  block time. On mainnet wax counts from the local clock (`ts/wasm/lib/detailed/transaction.ts:66-70`), which is why a `'+24h'`
  transaction that is sent at once can be refused.
- **HAF-E016** (Opus fail, Fable pass): knows that the pruned rows are gone but not whether hived refuses to start, which is the
  question; same decision as on 2026-12-08.
- **HM-E015** (Opus fail, Fable abstain): gives the page size and the exclusive start, but not whether the rows are capped. A
  partial answer is a fail by the grading rule.

## What the baseline gets wrong

- hive-core: HC-E003 (RC mana below zero), HC-E011 (65,536 bytes as the transaction size limit), HC-E025 (above), HC-E026
  (effect of a plain number for a witness property), HC-E032 (what happens without `limit`).
- wax: WAX-E007 (operation counts of 2.0.2 given for 2.1.0), WAX-E008 (four of six signer packages), WAX-E019 (above),
  WAX-E023 (no known way to detect an installed wallet extension).
- HAF: HAF-E005, E014, E016, E017, E022, E028 (fail), E027, E029 (does not know).
- hivemind: HM-E006 (wrong JSON-RPC error code), HM-E008 (20 posts per call as a fixed maximum), HM-E015 (above), HM-E022
  (start block 0 for communities).

## Conclusion

With the KB the model answers all 63 questions; without it, 42. The run finds no gap and no regression in the pages the digest
changed. Raw answers, grades, keys and transcript checks are kept with the producer's notes.
