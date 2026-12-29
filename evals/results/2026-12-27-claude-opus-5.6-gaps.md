# Eval run 2026-12-27 (gap check) - Claude Opus 5.6, the eight questions the KB failed on 2026-12-22

- **Date**: 2026-12-27
- **Purpose**: check that the facts added for the eight KB gaps of the 2026-12-22 runs (HC-E032, HC-E033, HAF-E022,
  HAF-E025, HAF-E027, HM-E013, HM-E015, HM-E022) can be found and used. It is a fix check, not a new measurement: the
  text was written to answer these questions.
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions, one agent each. The 2026-12-22 runs used
  Claude Opus 5.5, so the two runs are not directly comparable.
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2, blind, A/B order randomized (seed 2712).
- **KB under test**: the branch at `fd6b36f66` (98 files), with no pending contribution note on hive-core, HAF or hivemind.
- **Scope**: only these eight items. `evals.py select --diff origin/master` picks 26, because the edited files are cited
  as evidence by many items; the rest were not re-run.
- Every agent's tool calls were checked in its transcript, all clean.

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hive-core | 2 | 2 / 0 / 0 | 2 / 0 / 0 |
| haf | 3 | 2 / 0 / 1 | 3 / 0 / 0 |
| hivemind | 3 | 1 / 2 / 0 | 3 / 0 / 0 |
| **all** | 8 | 5 / 2 / 1 (62%) | 8 / 0 / 0 (100%) |

The graders agree on 16 of 16 answers and marked no item suspect. On 2026-12-22 the KB condition failed all eight. The
baseline misses are HAF-E027 (does not know the function), HM-E015 (says `get_followers` is capped like
`get_following`) and HM-E022 (says any start block below the account's block works, 0 included).
