# Eval run 2026-12-22 (hivemind) - Claude Opus 5.5, with vs without the KB (end of the hivemind 1.28.11 re-anchor)

- **Date**: 2026-12-22
- **Answering model**: Claude Opus 5.5 (`claude-opus-5-5`) in both conditions, default effort
- **Graders**: Claude Opus 5.5 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind
  (A/B order randomized per item, seed 2224 for run 1 and 2225 for run 2). No model from another vendor
  was available, so both graders are Claude models.
- **KB under test**, two snapshots, both without `evals/`:
  - *Run 1*: the hivemind KB after its 1.28.11 re-anchor as merged (producer `d2e0cc18b`, published as
    consumer `3c2ffa4`; 98 files): hive-core `1.28.11`, wax `2.0.2`, HAF `1.28.11`, hivemind `1.28.11`.
    The three hivemind contrib notes still pending at that revision were not in the snapshot: the tool
    took the list of published files from the branch under test, where they had already been digested
    (fixed after the run, `c58834479`: the list is now taken at the measured revision). Run 1 therefore
    measures the re-anchored KB text alone.
  - *Run 2*: the branch with the digest of those three notes (`a2c4dab1a`), read at `c58834479` (98
    files), on the 20 items the branch touches (`evals.py select --diff origin/master`; HM-E005 and
    HM-E009 cite no KB file the branch changed).
- **Items**: the 22 hivemind items. 12 were written from KB content (HM-E001..E012; HM-E011 and HM-E012
  came with the digest, from two reviewer notes). 10 are held out (HM-E013..E022), written from the
  hivemind 1.28.11 source by two agents that could not read the KB, then audited (content: 2 planted
  false items, both caught; citations: a first slice missed 1 of 4 planted rows and was redone with a
  fresh auditor and new plants, 4/4 caught; the real findings were fixed before the run).
- **Conditions** (every agent's tool calls checked in its transcript, all clean):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer
    file. Run 2 reuses run 1's baseline answers for its 20 items (same model and questions; a baseline
    answer does not depend on the KB), so the KB snapshot is the only difference between the runs; they
    were graded again with run 2's KB answers.
  - *KB*: a read-only copy of the snapshot; no read outside it.
- **Batches**: baseline 11 items per agent (2 agents); KB 7-8 (3 agents) in run 1 and 10 (2 agents) in
  run 2; graders 11 (2 per grader model) in run 1 and 20 (1 per grader model) in run 2. Wall time:
  baseline 6-13 min per batch, KB 4-8 min (run 1) and 5-10 min (run 2), graders 2-7 min (run 1) and 4-8
  min (run 2).
- **Grader input**: the cited source lines at the anchors. The two HAF citations of HM-E018 and HM-E019
  were written `haf:src/...`, a form the grader input did not show; before grading they were rewritten
  as `haf src/...` (`evals.py` now resolves any topic's name as a prefix, and the gate rejects a form it
  cannot show), so the graders saw every cited line.

## Results

Run 1 (the re-anchored KB as merged, all 22 items):

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hivemind | 22 | 13 / 7 / 2 (59%) | 19 / 3 / 0 (86%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 12 | 10 / 2 / 0 (83%) | 12 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 10 | 3 / 5 / 2 (30%) | 7 / 3 / 0 (70%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 6 | 3 / 2 / 1 (50%) | 6 / 0 / 0 (100%) |
| reasoning | 6 | 2 / 3 / 1 (33%) | 6 / 0 / 0 (100%) |
| trap | 10 | 8 / 2 / 0 (80%) | 7 / 3 / 0 (70%) |

Run 2 (the branch with the contrib digest, the 20 items it touches):

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hivemind | 20 | 11 / 7 / 2 (55%) | 17 / 3 / 0 (85%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 10 | 8 / 2 / 0 (80%) | 10 / 0 / 0 (100%) |
| held-out (written from source without the KB) | 10 | 3 / 5 / 2 (30%) | 7 / 3 / 0 (70%) |

No item carries `leak_risk`. Every one of the 20 shared items has the same final verdict in both runs,
in both conditions. The digest's two items pass in both: the re-anchored text already said that
search results are bridge post objects and that the display reputation goes above 100 ("about 115",
from a code comment); with the digest the KB-condition answer to HM-E012 gives the exact extremes.
One regression, the same in both runs: HM-E013 (baseline pass, KB fail; see the triage). No
KB-condition answer cited a file missing from its snapshot.

## Grader agreement

Run 1: 44 of 44 answers (100%), Cohen's kappa 1.00. Run 2: 38 of 40 (95%), kappa 0.89. The two
disagreements of run 2, adjudicated from the item and its source lines:

- **HM-E010, baseline** (Opus fail, Fable pass): **pass**. The question asks where reasons 3 and 4
  come from; the answer commits to the origin (added at read time, not stored: 3 for a low-reputation,
  grayed author, 4 for community role -2) and to the stored bits 0-2. The threshold it says it does not
  know (-464800000000) is not asked for. Its pointer to `hive_accounts` for the reputation is imprecise
  (that table has no reputation column, `schema/create_tables.sql:5-17`; `is_grayed` is computed in
  `hive_accounts_view.sql:16`), a side detail. Both run 1 graders passed the same answer.
- **HM-E013, KB** (Opus fail, Fable pass): **fail**. The answer says it cannot confirm that the
  behaviour is intended at 1.28.11 and to treat the community exclusion as unverified for this
  release, so it declines the first fact the question asks for; a partial answer that admits not
  knowing an asked fact fails. Its advice to use sort=posts and the community parameter is right.

**HM-E012** was flagged as suspect by three of the four grader passes (both run 1 graders, run 2's Opus):
they evaluated the `rep_log10` formula at the bigint limits, where it gives 114.68 and -64.68, against
the item's "reaches -65.00 and 115.00 over the bigint range". Not confirmed: in the cited float8
formula (`postgrest/utilities/rep_log10.sql:9-19`) the digit count of a value just below 10^18 rounds
up to 18 while its first four digits are 999, so 999999999999999900 gives 115.00 and its negative
-65.00 (recomputed in IEEE double arithmetic, which is what PostgreSQL's float8 `log` and division
use). Those are the extremes over the range. Both answers pass under either reading. The item's text
stayed as it was for this run; on 2026-12-27 it was extended to say where the extremes are reached.

## KB-condition non-passes (triage)

All three are KB gaps: the KB does not state the fact, at the merged revision or with the digest
(checked by grepping both snapshots). They go to a contribution note (digested 2026-12-27, the facts are now in the KB);
the items stay so the additions are measured.

- **HM-E013** (bridge `get_account_posts` sort=blog): the KB lists the blog sort but not that the
  bridge drops every community post the account did not reblog
  (`postgrest/utilities/get_account_posts.sql:20-57`; condenser calls the same function without the
  filter). This is the run's regression: without the KB the model gave the right behaviour, with the KB
  it found no such filter described and would not confirm it.
- **HM-E015** (`follow_api.get_following` paging): the KB gives the parameters and the 1000 limit but
  not that each call first takes at most 10,000 follow rows, in no defined order, before it applies
  start and sorts by name (`postgrest/condenser_api/condenser_api_get_following.sql:24-60`), so paging
  cannot be relied on beyond 10,000 follows; `get_followers` has no such cap.
- **HM-E022** (`--community-start-block` on a testnet): the KB says a community is registered when its
  account is created after the start block, but not that a value of 0 skips registration altogether
  (`massive_sync.sql:1159-1163`); both conditions answered that 0 would work.

## Conclusion

On hivemind the KB condition answers 19 of 22 items (86%) against 13 of 22 (59%) without it; on the 10
items written from the source without the KB, 7 (70%) against 3 (30%). Every item written from the
KB passes with it. The three misses are KB gaps in behaviour that predates the re-anchor (the same at
1.28.6 and 1.28.8, per the items' audited scope lines): a bridge sort filter, a legacy follow-list cap
and a sync option's zero value. One of them turned a right answer into a hedge: where the KB is silent
on a filter, the KB condition doubted a correct prior. On trap
items the KB condition is below the baseline (7 against 8 of 10), entirely through these gaps. The
contrib digest changes no verdict (run 2). Raw answers, grades, keys and transcript checks are kept
with the producer's notes.
