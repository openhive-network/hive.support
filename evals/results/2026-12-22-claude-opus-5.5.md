# Eval run 2026-12-22 - Claude Opus 5.5, with vs without the KB (end of the hive-core 1.28.11 re-anchor)

- **Date**: 2026-12-22
- **Answering model**: Claude Opus 5.5 (`claude-opus-5-5`) in both conditions, default effort
- **Graders**: Claude Opus 5.5 and Claude Fable 5.2 (`claude-fable-5-2`), each grading every answer blind
  (A/B order randomized per item, seeds 1222 and 1223). No model from another vendor was available, so
  both graders are Claude models.
- **KB under test**: the KB as published after the hive-core re-anchor (consumer `75df737`, producer
  `074fe4ace`): hive-core `1.28.11`, wax `2.0.2`, HAF `1.28.6`, hivemind `1.28.6`. The second run read
  the KB at `9d39f4ba8`, whose KB files are byte-identical (that commit only adds eval items).
- **Items**: 84 (hive-core 41, wax 17, HAF 16, hivemind 10). 55 were written from KB content. 29 are
  held out: the 15 wax and HAF items of 2026-12-08 and 14 new hive-core items (HC-E028..HC-E041),
  written from the 1.28.11 source by two agents that could not read the KB, then audited (4 planted
  wrong citations and 2 planted false items, all caught; one real finding fixed before the run).
- **Two runs**: the 70 existing items, then the 14 new items once their audit was done; same prompts,
  same models, same KB content.
- **Conditions** (every agent's tool calls checked in its transcript):
  - *baseline*: own knowledge; its only tool calls were reading its question file and writing its answer
    file. Its context contained this repository's `CLAUDE.md` with the Key Facts list; the one item
    whose answer is a Key Fact carries `leak_risk`.
  - *KB*: a read-only copy of the published KB without `evals/` (102 files), `contrib/` included; no
    read outside it.
- **Batches**: baseline 10-17 items per agent, KB 7-10, graders 10-17, one topic per batch. Wall time:
  baseline 7-13 min per batch, KB 5-10 min, graders 2-9 min.

## Headline

| Topic | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| hive-core | 41 | 31 / 10 / 0 (76%) | 39 / 2 / 0 (95%) |
| wax | 17 | 9 / 8 / 0 (53%) | 17 / 0 / 0 (100%) |
| haf | 16 | 7 / 8 / 1 (44%) | 16 / 0 / 0 (100%) |
| hivemind | 10 | 7 / 3 / 0 (70%) | 10 / 0 / 0 (100%) |
| **all** | 84 | 54 / 29 / 1 (64%) | 82 / 2 / 0 (98%) |
| all without `leak_risk` items | 83 | 54 / 28 / 1 (65%) | 81 / 2 / 0 (98%) |

| Set | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| written from the KB | 55 | 38 / 17 / 0 (69%) | 55 / 0 / 0 (100%) |
| held-out, hive-core (new, 1.28.11) | 14 | 12 / 2 / 0 (86%) | 12 / 2 / 0 (86%) |
| held-out, wax and HAF (2026-12-08) | 15 | 4 / 10 / 1 (27%) | 15 / 0 / 0 (100%) |

| Kind | Items | Baseline pass / fail / abstain | KB pass / fail / abstain |
|---|---|---|---|
| lookup | 29 | 19 / 10 / 0 (66%) | 29 / 0 / 0 (100%) |
| reasoning | 23 | 12 / 10 / 1 (52%) | 22 / 1 / 0 (96%) |
| trap | 32 | 23 / 9 / 0 (72%) | 31 / 1 / 0 (97%) |

## What changed since 2026-12-08

- **hive-core has held-out items.** The 2026-12-08 hive-core writer was stopped by an API safeguard;
  without the "first guess" step both writers finished (19 and 22 min). 16 items written, 14 kept
  (two repeated HC-E004/HC-E025 and HC-E006, one was trimmed to the half HC-E007 does not cover).
- **The wax and HAF held-out items now measure contrib notes.** Their KB-condition result went from
  6/15 to 15/15, but the wax and HAF KB files did not change: 12 of the 15 KB answers cite the
  2026-12-08 contrib notes that were written from these same items (gap and correction notes, merged
  and published, waiting for the wax and HAF passes). The items do what they were kept for (measure
  that the fix is findable); they no longer measure held-out coverage.
- **The hive-core KB moved to 1.28.11**; every hive-core item written from the KB passed in the KB
  condition, as on 2026-12-08.

## Grader agreement and adjudication

- Run 1 (70 items): the graders agreed on 136 of 140 answers (97%), Cohen's kappa 0.91. Run 2 (14
  items): 28 of 28 (100%), kappa 1.00.
- The 4 disagreements of run 1 were all baseline answers; adjudicated from the source, all fail:
  - HC-E025, WAX-E014, HM-E010: partial answers that say they do not know a fact the question asks for
    (whether another role's key may stand in; whether wax sorts beneficiaries; the bit-3 condition),
    a fail by the grading rule.
  - HAF-E007: asserts that a non-forking context's tables get no shadow tables or change-logging
    triggers; HAF creates the shadow table on registration and the triggers whenever the context is
    attached, with no forking-mode check (`context_rewind/register_table.sql:430-432` at HAF 1.28.6), as
    the item's caveat says.
- Suspect items: WAX-E008, flagged by both graders: the README citation stopped one line short
  (`ts/README.md:80-91` shows five signer packages; the sixth is on line 92). Expected was right; the
  citation is now `:80-92` (the tools do not parse citations into `.md` files; checked by hand at wax
  2.0.2). Verdicts unaffected.
- One pass worth knowing: HC-E041's baseline answer quotes an error message that is not in the code
  ("Cannot pay more than account creation fee"); both graders passed it because the rule it states is
  right and the question does not ask for the message.
- No KB-condition answer cited a file that does not exist.

## KB-condition non-passes and triage

| Item | Set | Verdict | Triage |
|---|---|---|---|
| HC-E032 | held-out | fail | KB gap: the KB does not say that `database_api.find_accounts` silently leaves out names that do not exist (the `list_accounts` half was answered from the KB). |
| HC-E033 | held-out | fail | KB gap: the KB describes the `operation_filter_low`/`_high` layout of `get_account_history` but not that `enum_virtual_ops` numbers its filter over virtual operations only (producer_reward = 0x4000); the agent declined to guess. |

Both are in one contribution note (digested 2026-12-27, the facts are now in the KB) with their
1.28.11 citations; the items stay, so the next run measures the additions.

Regressions (baseline pass, KB not pass): HC-E033. Improvements on the new held-out items: HC-E034
(the baseline put the end of the old 12-hour upvote lockout at HF25; the KB answer has HF20).

## Reading the result

1. **Retrieval works and held.** On the 55 items written from KB content the KB condition passed all
   55 (100%) against 38 (69%) for the baseline; on 2026-12-08 it was 53/55, and both misses were
   corrected since.
2. **The only clean coverage measure is the new hive-core set, and it is even.** On the 14 items written
   from the 1.28.11 source without the KB, the KB condition and the baseline both passed 12. They
   failed different items: the KB condition missed two facts the KB does not state; the baseline
   missed one of those and one hardfork boundary the KB has. A strong model already answers most
   everyday hive-core questions from memory; on this set the KB fixed one error and was silent twice.
3. **Old held-out items stop measuring coverage once their gaps are noted.** The wax and HAF result
   (15/15) comes from contrib notes written from those items. Coverage there needs fresh held-out items
   at the wax and HAF passes.
4. **hivemind coverage is still unmeasured** (no held-out items yet).
5. **The baseline** (64%) fails mostly by confident wrong claims (29 fails, 1 abstain).

## Next

- Held-out items for hivemind (at its pass), and fresh ones for wax and HAF at their passes; keep the
  current ones as fix checks.
- Digest the hive-core contrib note (two API facts) into Part 10 and `reference/api.md` (done 2026-12-27).
- To see the held-out effect of `contrib/` notes, a KB condition without `contrib/` can be run next to
  the normal one.
- A grader from another vendor when one is available.

Raw answers, grades, keys, adjudications and the audit records stay with the maintainers' notes.

## Per-item verdicts

| Item | Topic | Set | Kind | Baseline | KB | KB files cited |
|---|---|---|---|---|---|---|
| HC-E001 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E002 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E003 | hive-core | from KB | trap | fail | pass | 4 |
| HC-E004 | hive-core | from KB | trap | pass | pass | 4 |
| HC-E005 | hive-core | from KB | trap | pass | pass | 4 |
| HC-E006 | hive-core | from KB | trap | fail | pass | 5 |
| HC-E007 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E008 | hive-core | from KB | trap | pass | pass | 3 |
| HC-E009 | hive-core | from KB | trap | pass | pass | 2 |
| HC-E010 | hive-core | from KB | trap | pass | pass | 6 |
| HC-E011 | hive-core | from KB | lookup | fail | pass | 6 |
| HC-E012 | hive-core | from KB | lookup | pass | pass | 5 |
| HC-E013 | hive-core | from KB | lookup | pass | pass | 6 |
| HC-E014 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E015 | hive-core | from KB | lookup | pass | pass | 7 |
| HC-E016 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E017 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E018 | hive-core | from KB | lookup | pass | pass | 6 |
| HC-E019 | hive-core | from KB | lookup | pass | pass | 4 |
| HC-E020 | hive-core | from KB | lookup | pass | pass | 3 |
| HC-E021 | hive-core | from KB | reasoning | fail | pass | 6 |
| HC-E022 | hive-core | from KB | reasoning | pass | pass | 7 |
| HC-E023 | hive-core | from KB | reasoning | fail | pass | 5 |
| HC-E024 | hive-core | from KB | reasoning | fail | pass | 6 |
| HC-E025 | hive-core | from KB | reasoning | fail | pass | 4 |
| HC-E026 | hive-core | from KB | trap | fail | pass | 4 |
| HC-E027 | hive-core | from KB | trap | pass | pass | 6 |
| HC-E028 | hive-core | held-out | reasoning | pass | pass | 6 |
| HC-E029 | hive-core | held-out | lookup | pass | pass | 6 |
| HC-E030 | hive-core | held-out | reasoning | pass | pass | 4 |
| HC-E031 | hive-core | held-out | lookup | pass | pass | 6 |
| HC-E032 | hive-core | held-out | trap | fail | fail | 2 |
| HC-E033 | hive-core | held-out | reasoning | pass | fail | 4 |
| HC-E034 | hive-core | held-out | reasoning | fail | pass | 5 |
| HC-E035 | hive-core | held-out | trap | pass | pass | 4 |
| HC-E036 | hive-core | held-out | lookup | pass | pass | 5 |
| HC-E037 | hive-core | held-out | trap | pass | pass | 4 |
| HC-E038 | hive-core | held-out | reasoning | pass | pass | 5 |
| HC-E039 | hive-core | held-out | reasoning | pass | pass | 3 |
| HC-E040 | hive-core | held-out | trap | pass | pass | 3 |
| HC-E041 | hive-core | held-out | lookup | pass | pass | 6 |
| WAX-E001 | wax | from KB | trap | pass | pass | 4 |
| WAX-E002 | wax | from KB | lookup | pass | pass | 4 |
| WAX-E003 | wax | from KB | lookup | fail | pass | 5 |
| WAX-E004 | wax | from KB | trap | pass | pass | 4 |
| WAX-E005 | wax | from KB | trap | pass | pass | 3 |
| WAX-E006 | wax | from KB | trap | pass | pass | 6 |
| WAX-E007 | wax | from KB | lookup | fail | pass | 5 |
| WAX-E008 | wax | from KB | lookup | fail | pass | 5 |
| WAX-E009 | wax | from KB | reasoning | pass | pass | 8 |
| WAX-E010 | wax | from KB | reasoning | pass | pass | 3 |
| WAX-E011 | wax | held-out | trap | fail | pass | 4 |
| WAX-E012 | wax | held-out | reasoning | fail | pass | 4 |
| WAX-E013 | wax | held-out | lookup | fail | pass | 3 |
| WAX-E014 | wax | held-out | trap | fail | pass | 4 |
| WAX-E015 | wax | held-out | reasoning | pass | pass | 5 |
| WAX-E016 | wax | held-out | lookup | pass | pass | 3 |
| WAX-E017 | wax | held-out | reasoning | fail | pass | 6 |
| HAF-E001 | haf | from KB | trap | pass | pass | 7 |
| HAF-E002 | haf | from KB | trap | pass | pass | 5 |
| HAF-E003 | haf | from KB | trap | fail | pass | 9 |
| HAF-E004 | haf | from KB | lookup | pass | pass | 6 |
| HAF-E005 | haf | from KB | lookup | pass | pass | 3 |
| HAF-E006 | haf | from KB | lookup | fail | pass | 5 |
| HAF-E007 | haf | from KB | reasoning | fail | pass | 9 |
| HAF-E008 | haf | from KB | reasoning | pass | pass | 6 |
| HAF-E009 | haf | held-out | trap | fail | pass | 3 |
| HAF-E010 | haf | held-out | trap | fail | pass | 4 |
| HAF-E011 | haf | held-out | reasoning | abstain | pass | 2 |
| HAF-E012 | haf | held-out | trap | pass | pass | 6 |
| HAF-E013 | haf | held-out | reasoning | pass | pass | 6 |
| HAF-E014 | haf | held-out | lookup | fail | pass | 4 |
| HAF-E015 | haf | held-out | lookup | fail | pass | 4 |
| HAF-E016 | haf | held-out | reasoning | fail | pass | 3 |
| HM-E001 | hivemind | from KB | trap | pass | pass | 6 |
| HM-E002 | hivemind | from KB | trap | pass | pass | 5 |
| HM-E003 | hivemind | from KB | trap | pass | pass | 6 |
| HM-E004 | hivemind | from KB | trap | pass | pass | 6 |
| HM-E005 | hivemind | from KB | lookup | pass | pass | 7 |
| HM-E006 | hivemind | from KB | lookup | fail | pass | 4 |
| HM-E007 | hivemind | from KB | lookup | pass | pass | 5 |
| HM-E008 | hivemind | from KB | lookup | fail | pass | 4 |
| HM-E009 | hivemind | from KB | reasoning | pass | pass | 5 |
| HM-E010 | hivemind | from KB | reasoning | fail | pass | 5 |
