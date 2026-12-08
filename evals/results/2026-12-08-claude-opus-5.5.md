# Eval run 2026-12-08 - Claude Opus 5.5, with vs without the KB (method v2)

- **Date**: 2026-12-08
- **Answering model**: Claude Opus 5.5 (`claude-opus-5-5`) in both conditions, default effort
- **Graders**: Claude Opus 5.5 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind
  (A/B order randomized per item, seed 1208). No model from another vendor was available, so both
  graders are Claude models.
- **KB under test**: the KB as published (consumer `647bf32`, producer `a8f8762d8`): hive-core `1.28.8`,
  wax `2.0.2`, HAF `1.28.6`, hivemind `1.28.6`
- **Items**: 70 (hive-core 27, wax 17, HAF 16, hivemind 10). 55 were written from KB content (contrib
  corrections, rules, findings). 15 are new and held out (wax 7, HAF 8): written from the source at the
  anchors by agents that could not read the KB, then audited (planted wrong citations and planted
  false items, all caught). The items are as committed with this report: five were corrected from the
  source after this run's graders flagged them (section Adjudication), and verdicts follow the
  corrected items.
- **Conditions** (every agent's tool calls checked in its transcript):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer
    file. Its context contained this repository's `CLAUDE.md`, including the Key Facts list, as every
    session started in the repository does; the one item whose answer is a Key Fact carries
    `leak_risk`.
  - *KB*: a read-only copy of the published KB without `evals/` (97 files); no read outside it. Answers
    name no files, so the graders cannot tell the conditions apart (files used are listed separately).
- **Batches**: baseline 10-17 items per agent, KB 8-10, graders 10-17, one topic per batch. Wall time:
  baseline 6-10 min per batch, KB 4-8 min, graders 2-12 min.

## Headline

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hive-core | 27 | 23 / 4 / 0 (85%) | 27 / 0 / 0 (100%) |
| wax | 17 | 11 / 4 / 2 (65%) | 11 / 5 / 1 (65%) |
| haf | 16 | 9 / 7 / 0 (56%) | 11 / 4 / 1 (69%) |
| hivemind | 10 | 8 / 2 / 0 (80%) | 10 / 0 / 0 (100%) |
| **all** | 70 | 51 / 17 / 2 (73%) | 59 / 9 / 2 (84%) |
| all without `leak_risk` items | 69 | 51 / 16 / 2 (74%) | 58 / 9 / 2 (84%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 55 | 44 / 10 / 1 (80%) | 53 / 2 / 0 (96%) |
| held-out (written from source without the KB) | 15 | 7 / 7 / 1 (47%) | 6 / 7 / 2 (40%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 25 | 16 / 8 / 1 (64%) | 20 / 5 / 0 (80%) |
| reasoning | 17 | 15 / 2 / 0 (88%) | 15 / 1 / 1 (88%) |
| trap | 28 | 20 / 7 / 1 (71%) | 24 / 3 / 1 (86%) |

## What is new in method v2

- **Held-out items.** Items written from KB text mostly measure whether an agent finds what the KB says
  (55 such items: KB 96%, baseline 80%). Held-out items, written from the source without the KB, also
  measure what the KB does not cover (15 items: KB 40%, baseline 47%).
- **Graders see the cited source lines** and flag an item as suspect when the source and the item
  disagree; **two graders** on different models grade every answer; a maintainer settles every
  disagreement and every suspect flag from the source.
- **The KB condition reads the published KB** without `evals/` (not the maintainers' working tree).
- The 2026-10-14 run (Claude Fable 5.1, 53 items, one grader, all items written from KB content) had
  the KB condition at 100%; this run's items-from-KB number (96%) is the comparable one.

## Grader agreement and adjudication

- The graders agreed on 133 of 140 answers (95%), Cohen's kappa 0.86.
- All 7 disagreements were partial answers: one grader passed or abstained, the other failed. They are
  graded fail, as the grading rule says (an answer that misses an expected fact the question asks for
  fails; abstain is for an answer that commits to none): HAF-E004 (baseline), HAF-E010 (baseline),
  HAF-E014 (both), HAF-E015 (KB), HAF-E016 (KB), and WAX-E013 (KB), which named the forbidden error
  class as the likely one.
- 5 items were flagged as suspect; all 5 were confirmed in the source and corrected after the run:
  - HC-E008: deleting a post is refused only while its net rshares are positive; the item said a flat
    "No". Both answers already stated the condition (pass, unchanged).
  - HC-E023: the question said HBD was "22% of the HIVE market cap", but hived compares non-treasury
    HBD with that HBD plus the HIVE supply, so 22% of the market cap is about 18% on chain. The question
    now states the chain's own ratio; the verdicts are unchanged (the failing answer asserted the
    forbidden proportional band).
  - HC-E026: "write the rate as 8" could be read as a correctly packed 8 (8 basis points). The
    question now says the plain number 8 or the string "8"; the baseline answer, which read it the
    other way, stays a fail on the item's central point.
  - WAX-E008: wax's own README lists six signer packages; the item, like the KB, listed the five built
    in the wax repository. Corrected; the KB-condition answer (the KB's five) is now a fail.
  - HAF-E009: a replay uses the known number of blocks when hived knows it and estimates it only
    otherwise; corrected, verdicts unchanged.
- No KB-condition answer cited a file that does not exist.

## KB-condition non-passes and triage

| Item | Set | Verdict | Triage |
|---|---|---|---|
| WAX-E006 | from KB | fail | KB error: the KB says `performOnChainVerification()` (run by `broadcast`) verifies authorities; it does not. Contrib note filed. |
| WAX-E008 | from KB | fail | KB incomplete: five signer packages instead of six. Contrib note filed. |
| WAX-E011 | held-out | fail | KB gap: `hiveCoins()` truncates extra decimals. |
| WAX-E013 | held-out | fail | KB gap: the error classes of a failed `chain.api` request (the KB lists the health checker's classes). |
| WAX-E014 | held-out | abstain | KB gap: wax does not sort comment beneficiaries (the protocol rule is in the hive-core KB). |
| WAX-E016 | held-out | fail | KB gap: how wax derives keys from a password and a brain key. |
| HAF-E010 | held-out | fail | KB text misleading ("only accepted data is dumped": every block and account is still written) and the AND combination of filters not stated. Contrib note filed. |
| HAF-E011 | held-out | abstain | KB gap: `account_op_seq_no` numbering under filters. |
| HAF-E014 | held-out | fail | KB gap: the default alarm threshold of `hive.stage()`. |
| HAF-E015 | held-out | fail | KB gap: the JSON shape of `body_value` and the views' `body`. |
| HAF-E016 | held-out | fail | KB gap: a pruned HAF database cannot restart unpruned. |

The held-out gaps are listed, with their source citations, in two contrib notes (one for wax, one for
HAF); the corrections in three more. The items stay in the set, so the next run measures the fixes.

Regressions (baseline pass, KB not pass): WAX-E006 (the KB error), and WAX-E016, HAF-E011, HAF-E016,
where the KB says nothing and the KB-condition agent, told to say when the KB does not settle a point,
declined facts the baseline knew.

## Reading the result

1. **Retrieval works.** On the 55 items written from KB content the KB condition passed 53 (96%)
   against 44 (80%) for the baseline, and both misses are errors in the KB text that this run's audit
   found. hive-core and hivemind passed every item.
2. **Coverage is the weak point, and it was invisible before.** On the 15 held-out items the KB
   condition passed 6 (40%) against 7 (47%) for the baseline: 9 of its 11 non-passes overall are facts
   the KB does not state. The KB helps where it has the answer and does not where it is silent; an
   agent that relies on it there can do worse than one that answers from memory.
3. **Items written from the KB inherit its errors.** Auditing the new items with the source in hand
   found 9 older items carrying KB errors (WAX-E006 the most consequential), and the graders, who saw
   the cited lines, flagged 5 more. Every eval item now cites the source, and graders see it.
4. **hive-core and hivemind coverage is still unmeasured**: there are no held-out items for them yet.
5. **The baseline** (73%) is mostly confident wrong claims (17 fails, 2 abstains), as in October.

## Next

- Held-out items for hive-core and hivemind.
- Rerun after the wax and HAF passes apply the five contrib notes.
- Let the KB-condition agent answer from its own knowledge where the KB is silent and say so, to
  separate "the KB is silent" from "the agent declined".
- A grader from another vendor when one is available.

## Per-item verdicts

| Item | Topic | Set | Kind | Baseline | KB | KB files cited |
|---|---|---|---|---|---|---|
| HC-E001 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E002 | hive-core | from KB | trap | pass | pass | 4 |
| HC-E003 | hive-core | from KB | trap | fail | pass | 5 |
| HC-E004 | hive-core | from KB | trap | pass | pass | 4 |
| HC-E005 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E006 | hive-core | from KB | trap | fail | pass | 4 |
| HC-E007 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E008 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E009 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E010 | hive-core | from KB | trap | pass | pass | 7 |
| HC-E011 | hive-core | from KB | lookup | pass | pass | 7 |
| HC-E012 | hive-core | from KB | lookup | pass | pass | 5 |
| HC-E013 | hive-core | from KB | lookup | pass | pass | 5 |
| HC-E014 | hive-core | from KB | lookup | pass | pass | 5 |
| HC-E015 | hive-core | from KB | lookup | pass | pass | 6 |
| HC-E016 | hive-core | from KB | lookup | pass | pass | 6 |
| HC-E017 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E018 | hive-core | from KB | lookup | pass | pass | 6 |
| HC-E019 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E020 | hive-core | from KB | lookup | pass | pass | 5 |
| HC-E021 | hive-core | from KB | reasoning | pass | pass | 6 |
| HC-E022 | hive-core | from KB | reasoning | pass | pass | 7 |
| HC-E023 | hive-core | from KB | reasoning | fail | pass | 5 |
| HC-E024 | hive-core | from KB | reasoning | pass | pass | 7 |
| HC-E025 | hive-core | from KB | reasoning | pass | pass | 6 |
| HC-E026 | hive-core | from KB | trap | fail | pass | 5 |
| HC-E027 | hive-core | from KB | trap | pass | pass | 5 |
| WAX-E001 | wax | from KB | trap | pass | pass | 5 |
| WAX-E002 | wax | from KB | lookup | pass | pass | 3 |
| WAX-E003 | wax | from KB | lookup | pass | pass | 5 |
| WAX-E004 | wax | from KB | trap | pass | pass | 4 |
| WAX-E005 | wax | from KB | trap | pass | pass | 4 |
| WAX-E006 | wax | from KB | trap | pass | fail | 7 |
| WAX-E007 | wax | from KB | lookup | abstain | pass | 5 |
| WAX-E008 | wax | from KB | lookup | fail | fail | 5 |
| WAX-E009 | wax | from KB | reasoning | pass | pass | 9 |
| WAX-E010 | wax | from KB | reasoning | pass | pass | 4 |
| WAX-E011 | wax | held-out | trap | fail | fail | 3 |
| WAX-E012 | wax | held-out | reasoning | pass | pass | 4 |
| WAX-E013 | wax | held-out | lookup | fail | fail | 4 |
| WAX-E014 | wax | held-out | trap | abstain | abstain | 5 |
| WAX-E015 | wax | held-out | reasoning | pass | pass | 5 |
| WAX-E016 | wax | held-out | lookup | pass | fail | 4 |
| WAX-E017 | wax | held-out | reasoning | fail | pass | 6 |
| HAF-E001 | haf | from KB | trap | pass | pass | 8 |
| HAF-E002 | haf | from KB | trap | pass | pass | 4 |
| HAF-E003 | haf | from KB | trap | fail | pass | 7 |
| HAF-E004 | haf | from KB | lookup | fail | pass | 5 |
| HAF-E005 | haf | from KB | lookup | pass | pass | 3 |
| HAF-E006 | haf | from KB | lookup | fail | pass | 5 |
| HAF-E007 | haf | from KB | reasoning | pass | pass | 8 |
| HAF-E008 | haf | from KB | reasoning | pass | pass | 5 |
| HAF-E009 | haf | held-out | trap | fail | pass | 3 |
| HAF-E010 | haf | held-out | trap | fail | fail | 2 |
| HAF-E011 | haf | held-out | reasoning | pass | abstain | 3 |
| HAF-E012 | haf | held-out | trap | pass | pass | 6 |
| HAF-E013 | haf | held-out | reasoning | pass | pass | 5 |
| HAF-E014 | haf | held-out | lookup | fail | fail | 2 |
| HAF-E015 | haf | held-out | lookup | fail | fail | 5 |
| HAF-E016 | haf | held-out | reasoning | pass | fail | 2 |
| HM-E001 | hivemind | from KB | trap | pass | pass | 6 |
| HM-E002 | hivemind | from KB | trap | pass | pass | 5 |
| HM-E003 | hivemind | from KB | trap | pass | pass | 5 |
| HM-E004 | hivemind | from KB | trap | pass | pass | 6 |
| HM-E005 | hivemind | from KB | lookup | pass | pass | 6 |
| HM-E006 | hivemind | from KB | lookup | fail | pass | 5 |
| HM-E007 | hivemind | from KB | lookup | pass | pass | 5 |
| HM-E008 | hivemind | from KB | lookup | fail | pass | 4 |
| HM-E009 | hivemind | from KB | reasoning | pass | pass | 7 |
| HM-E010 | hivemind | from KB | reasoning | pass | pass | 5 |
