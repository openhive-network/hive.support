# Eval run 2026-12-22 (HAF) - Claude Opus 5.5, with vs without the KB (end of the HAF 1.28.11 re-anchor)

- **Date**: 2026-12-22
- **Answering model**: Claude Opus 5.5 (`claude-opus-5-5`) in both conditions, default effort
- **Graders**: Claude Opus 5.5 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind
  (A/B order randomized per item, seed 2223). No model from another vendor was available, so both
  graders are Claude models.
- **KB under test**: the HAF KB after its 1.28.11 re-anchor (published as consumer `f682433`, producer
  `c10cae654`) plus the digest of the four pending HAF contrib notes (`f6ffb8aa3`), read at `9234dc798`:
  hive-core `1.28.11`, wax `2.0.2`, HAF `1.28.11`, hivemind `1.28.6`. The snapshot holds no pending HAF
  contrib note: what the KB condition found came from the KB text itself.
- **Items**: the 27 HAF items. 9 were written from KB content (HAF-E001..E008, HAF-E017). 18 are held
  out: the 8 of 2026-12-08 (HAF-E009..E016, whose gaps the digest filled) and 10 new ones
  (HAF-E018..E027), written from the HAF 1.28.11 source by two agents that could not read the KB, then
  audited (content: 2 planted false items, both caught; citations: a first slice missed 2 of 4 planted
  rows and was redone with a fresh auditor and new plants, 4/4 caught; the real findings were fixed
  before the run).
- **Conditions** (every agent's tool calls checked in its transcript, all clean):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer
    file.
  - *KB*: a read-only copy of the published KB without `evals/` (100 files); no read outside it.
- **Batches**: baseline 13-14 items per agent (2 agents), KB 9 (3 agents), graders 13-14 (2 per
  grader model). Wall time: baseline 7-9 min per batch, KB 4-8 min, graders 3-12 min.
- **Grader input**: 11 hived citations of HAF-E023, E025 and E026 were shown to the graders as "file not
  found", because the items named them without the `hive-core` prefix that resolves them at the
  embedded hived. Both graders graded against Expected and marked no item suspect; the item audit had
  checked those lines in the hived source. The prefix was added after the run (`hive-core libraries/...`).

## Results

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| haf | 27 | 10 / 15 / 2 (37%) | 24 / 3 / 0 (89%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 9 | 5 / 4 / 0 (56%) | 9 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 18 | 5 / 11 / 2 (28%) | 15 / 3 / 0 (83%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 9 | 2 / 6 / 1 (22%) | 7 / 2 / 0 (78%) |
| reasoning | 8 | 4 / 3 / 1 (50%) | 8 / 0 / 0 (100%) |
| trap | 10 | 4 / 6 / 0 (40%) | 9 / 1 / 0 (90%) |

No regressions (no item passed in the baseline and failed with the KB). No KB-condition answer cited a
file missing from the snapshot.

## Grader agreement

51 of 54 answers (94%), Cohen's kappa 0.89. Three disagreements, adjudicated from the item and its
source lines:

- **HAF-E003, baseline** (Opus fail, Fable abstain): **fail**. It hedges that it knows of no index,
  doubts that `custom_json_type_id` exists (it does, `irreversible_blocks.sql:103-112`) and misses
  `hive.register_custom_json_type_index`; a partial answer that admits not knowing an asked fact fails.
- **HAF-E005, baseline** (Opus fail, Fable pass): **fail**. It gives the older causes of a NULL range and
  a client-side sleep, but misses the causes since 1.28.8 (a paused or dependency-gated application) and
  1.28.10 (the operation-stage hold) and the wait inside the call that the item asks about at 1.28.11.
- **HAF-E022, KB** (Opus fail, Fable pass): **fail**. Right verdict, wrong rule: it says switching to
  the live stage requires HAF to be LIVE, while before that the stage is selected by the distance to an
  estimated head (the consistent block plus the seconds since its timestamp divided by 3;
  `application_loop/stages_functions.sql:82-92`, `application_loop/loop.sql:200-216`), and it says it
  could not verify that arithmetic, the mechanism the item asks about. (Corrected 2026-12-27: this entry
  said the estimated head applies whatever the sync state. Once HAF is LIVE the distance is measured to
  HAF's irreversible block, as the item says. The verdict is unchanged.)

## KB-condition non-passes (triage)

All three are KB gaps: the KB does not state the fact. They go to
a contribution note (digested 2026-12-27, the facts are now in the KB); the items stay so the additions are measured.

- **HAF-E022** (stage selection before HAF is live): the KB says stages switch on the distance to the
  head, but not how the head is estimated before LIVE.
- **HAF-E025** (`psql-livesync-threshold`): the option, its unit (3-second block intervals) and its
  default (0) are not in the KB.
- **HAF-E027** (`hive.app_attach_staged_operations`): the KB names the call and the operation stage, but
  not what the call returns (a temporary view for the calling transaction, or NULL when the range is not
  staged).

## Conclusion

On HAF the KB condition answers 24 of 27 items (89%) against 10 of 27 (37%) without it; on the 18 items
written from the source without the KB, 15 (83%) against 5 (28%). The 8 held-out items of 2026-12-08,
which an earlier run could answer only through the pending contrib notes, now pass from the KB text
after the digest. The three KB gaps above are the next additions. Raw answers, grades, keys and
transcript checks are kept with the producer's notes.
