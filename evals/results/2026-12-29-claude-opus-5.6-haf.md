# Eval run 2026-12-29 (HAF) - Claude Opus 5.6, with vs without the KB (end of the HAF 1.28.12 re-anchor)

- **Date**: 2026-12-29
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions, default effort.
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind (A/B order
  randomized per item, seed 2913). Both graders are Claude models; no model from another vendor was available.
- **KB under test**: the branch at `792323669` (93 files, without `evals/`): hive-core `1.28.11`, wax `2.1.0`,
  HAF `1.28.12`, hivemind `1.28.11`.
- **Items**: the 29 HAF items. 11 were written from KB content (HAF-E001..E008, HAF-E017 and the two new ones on this
  release: HAF-E028, the views after a switch of the forking mode, and HAF-E029, hived's exit codes). 18 are held out, written
  from the source by agents that could not read the KB (eight on 2026-12-08, ten on 2026-12-22), checked again at 1.28.12.
- **Conditions**:
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer file.
  - *KB*: a read-only copy of the snapshot. Every tool call was checked in the transcripts. One deviation: an agent listed the
    folder it was to write to; the output, cut to three lines, showed no file name and nothing was opened.
- **Batches**: baseline 14 and 15 items (2 agents); KB 9, 10 and 10 (3 agents); graders 14 and 15 (2 per grader model).

## Results

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| haf | 29 | 14 / 12 / 3 (48%) | 29 / 0 / 0 (100%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 11 | 7 / 3 / 1 (64%) | 11 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 18 | 7 / 9 / 2 (39%) | 18 / 0 / 0 (100%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 9 | 4 / 4 / 1 (44%) | 9 / 0 / 0 (100%) |
| reasoning | 9 | 4 / 3 / 2 (44%) | 9 / 0 / 0 (100%) |
| trap | 11 | 6 / 5 / 0 (55%) | 11 / 0 / 0 (100%) |

The graders agree on 58 of 58 answers and marked no item suspect; nothing had to be adjudicated. No item carries
`leak_risk`, no item passes without the KB and fails with it, and no KB-condition answer cited a missing file.

The three KB gaps of the run of 2026-12-22 (HAF-E022, E025, E027, filled on 2026-12-27) pass now.

After the run one forbidden statement of HAF-E028 was reworded, because an audit found it half true (the views built for a
forking context do read the flag when they are queried). No answer had made that statement, so no verdict changes.

## What the baseline gets wrong

- Values and layouts of older releases given for this one: the operation type in the low bits of an operation id
  (HAF-E006), 1,000,000 as the default of `psql-index-threshold` (HAF-E009), the binary body column (HAF-E015), KEYAUTH as a
  provider that can be imported (HAF-E018).
- Wrong statements about behavior: that a client-side `BEGIN` around the `CALL` does not work (HAF-E021), that
  `dhf_interval_ledger` is a real value per block (HAF-E023).
- Functions and facts it does not know: HAF-E010, E011, E014, E017, E020, E026, E027, E028, E029.

## Conclusion

With the KB the model answers every HAF question, the two about the new release included; without it, 14 of 29. Held-out
items carry most of the difference (7 against 18 of 18). The run finds no gap in the HAF pages. Raw answers, grades,
keys and transcript checks are kept with the producer's notes.
