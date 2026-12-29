# Eval run 2026-12-29 (hivemind) - Claude Opus 5.6, with vs without the KB (end of the hivemind 1.28.12 re-anchor)

- **Date**: 2026-12-29
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions, default effort.
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind (A/B order
  randomized per item, seed 2914). Both graders are Claude models; no model from another vendor was available.
- **KB under test**: the branch at `68ddd5f18` (93 files, without `evals/`): hive-core `1.28.11`, wax `2.1.0`,
  HAF `1.28.12`, hivemind `1.28.12`.
- **Items**: the 23 hivemind items. 13 were written from KB content (HM-E001..E012 and the new HM-E023, the connection of the
  rewriter to PostgREST). 10 are held out (HM-E013..E022), written from the 1.28.11 source on 2026-12-22 by agents that could
  not read the KB, checked again at 1.28.12.
- **Conditions**:
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer file.
  - *KB*: a read-only copy of the snapshot; no read outside it. Every tool call was checked in the transcripts. One
    deviation: an agent checked a number of HM-E012 with a one-line calculation, which opened no file.
- **Batches**: baseline 11 and 12 items (2 agents); KB 7, 8 and 8 (3 agents); graders 11 and 12 (2 per grader model).

## Results

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hivemind | 23 | 17 / 6 / 0 (74%) | 23 / 0 / 0 (100%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 13 | 11 / 2 / 0 (85%) | 13 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 10 | 6 / 4 / 0 (60%) | 10 / 0 / 0 (100%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 6 | 3 / 3 / 0 (50%) | 6 / 0 / 0 (100%) |
| reasoning | 7 | 4 / 3 / 0 (57%) | 7 / 0 / 0 (100%) |
| trap | 10 | 10 / 0 / 0 (100%) | 10 / 0 / 0 (100%) |

No item is marked suspect, none carries `leak_risk`, none passes without the KB and fails with it, and no KB-condition
answer cited a missing file. The three KB gaps of the run of 2026-12-22 (HM-E013, E015, E022, filled on 2026-12-27) pass now.

## Grader agreement

45 of 46 answers (98%), Cohen's kappa 0.91. The one disagreement:

- **HM-E022, baseline** (Opus fail, Fable pass): **pass**. The question asks whether to set `--community-start-block=0`. The answer
  decides rightly: 1 (any value below 12,000) and not 0, before a new sync, with the right default. It hedges only on the
  reason, suspecting that 0 counts as "not set"; the source skips the registration at 0
  (`massive_sync.sql:1159-1163`).

## What the baseline gets wrong

An error code of a JSON-RPC reply (HM-E006), who sets the limit of a post list (HM-E008), the cap of a discussion (HM-E014),
the call that returns one entry per requested pair (HM-E016), the behavior of a REST endpoint for a comment (HM-E017)
and the sync mode of a catch-up (HM-E019).

## Conclusion

With the KB the model answers every hivemind question; without it, 17 of 23. The difference is in lookups and in reasoning over
the implementation; all ten traps are now answered rightly without the KB too. The run finds no gap in the hivemind
pages. Raw answers, grades, keys and transcript checks are kept with the producer's notes.
