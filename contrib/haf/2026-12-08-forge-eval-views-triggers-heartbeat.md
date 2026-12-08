# Context views, non-forking triggers, the heartbeat and the filters: five corrections

- **Topic**: haf
- **Type**: correction
- **Affects**: reference/haf/schema.md (context views), research/haf/findings/04-data-model.md
  (create_blocks_view), research/haf/findings/05-forks-reversibility.md (5. Forking vs
  non-forking), reference/haf/apps.md (heartbeat), reference/haf/README.md (heartbeat; account filter),
  research/haf/findings/02-fork-manager-schema.md (last_active_at), research/haf/findings/03-app-development.md
  (dead-app auto-detach; processing_alarm_threshold row), reference/haf/filtering.md and
  research/haf/findings/07-filtering.md (account filter; what a filtered node writes), evals/haf.json (HAF-E001, HAF-E004, HAF-E007, HAF-E008, corrected)
- **Source**: HAF 1.28.6 (`222c848355`), `src/hive_fork_manager/`

## Description

Found by the 2026-12-08 evals v2 audit; the eval items written from this KB text (HAF-E001,
HAF-E004, HAF-E007, HAF-E008) were corrected from the source in the same change. The KB text waits
for the HAF pass (P2).

1. **Irreversible part of the context views.** The KB says the views take irreversible rows with
   `num <= irreversible_block`. The bound is `LEAST(irreversible_block, current_block_num)`, so an
   app that lags its irreversible block does not see blocks past its own cursor.
2. **Non-forking contexts and triggers.** Part 05 says a non-forking (or lite) context "registers no
   triggers/shadow tables". Attaching a non-forking context does not create the fork-capture
   triggers, but registering a table while a context is attached creates them whatever its forking
   mode; HAF's own test asserts the triggers for a table registered in a non-forking context.
3. **Heartbeat.** The KB names `hive.app_next_block` as the call that stamps `last_active_at`.
   `hive.app_next_iteration` also stamps it on every call; it calls `app_next_block` only when it
   re-analyzes the stages.
4. **Account filter.** The KB says account tracking uses `hive.get_impacted_accounts`; the
   serializer computes the impacted accounts in C++ (`operation_get_owner_impacted_accounts`) and
   keeps an operation if any of them is tracked.
5. **What a filtered node writes.** `reference/haf/filtering.md` says "Only accepted data is dumped".
   Operations and account operations are filtered, and a transaction is written only if one of its
   operations is stored, but every block and every account are still written: the account creation
   path calls the base `accounts_collector::is_op_accepted()`, which always returns true, and HAF's
   own replay patterns show the same block and account counts with and without filters. (The eval
   run's KB-condition answer to HAF-E010 read the KB line as "accounts are written only when they fall
   in a tracked range".)
6. **Question for the HAF pass.** The `SLOW_PROCESSING` alarm in `hive.app_next_iteration` is
   guarded by `__lead_context_state IS NOT NULL`, a test on a composite value; in PostgreSQL that is
   true only when every field is non-null, and `last_shadow_vacuum_block` stays NULL until the first
   live-sync shadow vacuum. If that reading holds, the alarm (part 03: "warn if an iteration runs
   longer than this") cannot fire during massive sync or on a lite schema. Not run.

## Evidence

- `blocks_views_for_contexts.sql:25-28` (`LEAST(hc.irreversible_block, hc.current_block_num) AS
  min_block`), `:130` (`WHERE hb.num <= c.min_block`).
- `context_rewind/detach_table.sql:98-101` (attach returns before creating triggers when the context
  is not forking); `context_rewind/register_table.sql:430-432` (`IF __attached_context THEN PERFORM
  hive.create_triggers(...)`, no forking check);
  `tests/integration/functional/hive_fork_manager/context_rewind/register_table_non_forking_test.sql:7`,
  `:42-57`.
- `application_loop/loop.sql:234-236` (`UPDATE hafd.contexts SET last_active_at = __now`),
  `:270-288` (`app_next_block` only inside the stage re-analysis branch).
- `src/sql_serializer/accounts_collector.cpp:14-18` (impacted accounts for the filter).
- `src/sql_serializer/include/hive/plugins/sql_serializer/accounts_collector.h:23` (base
  `is_op_accepted()` returns true), `src/sql_serializer/accounts_collector.cpp:85-90` (account creation
  checks the base version); `tests/integration/replay/patterns/*/haf_rows_count.json` (BLOCKS_COUNT
  5000000 and ACCOUNTS_COUNT 92462 in no_filter and in every filtered pattern).
- `application_loop/loop.sql:260-268` (the alarm condition); `application_loop/stages.sql:59`
  (`last_shadow_vacuum_block INTEGER`); `application_loop/loop.sql:215-219` (set only in live sync,
  not on a lite schema).
