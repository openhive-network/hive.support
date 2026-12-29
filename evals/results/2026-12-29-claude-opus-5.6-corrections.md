# Eval run 2026-12-29 (corrections) - Claude Opus 5.6, the protocol questions touched by the 2026-12-29 corrections

- **Date**: 2026-12-29
- **Purpose**: check the hive-core pages after 18 reported statements that disagreed with the code were corrected.
- **Answering model**: Claude Opus 5.6 (`claude-opus-5-6`) in both conditions.
- **Graders**: Claude Opus 5.6 and Claude Fable 5.2, blind, A/B order randomized (seed 2912).
- **KB under test**: the branch at `1c8f8c1c0` (98 files), no pending contribution note on hive-core.
- **Items**: the 29 hive-core items `evals.py select --diff origin/master` picks. The 8 wax items it also picks were left to the
  wax 2.1.0 pass. The expected answer of HC-E005 was corrected with the pages (it lacked the `expired` check).
- Every agent's tool calls were checked in its transcript, all clean.

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hive-core | 29 | 25 / 4 / 0 (86%) | 29 / 0 / 0 (100%) |

The graders agree on 58 of 58 answers and marked no item suspect; no regressions. Baseline misses: HC-E003 (RC mana below zero),
HC-E005 (does not check `expired`, takes the response as proof of inclusion), HC-E011 (65,536 bytes as the transaction size
limit) and HC-E026 (says a plain number for a witness property is rejected).
