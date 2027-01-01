# HAF Reference - Building an App

Deep detail: `findings/03-app-development.md`. An app = a context + its own (fork-managed)
tables + a pull loop. The fork manager handles reversibility; the app processes blocks
forward.

## The pattern

```sql
-- setup (once)
SELECT hive.app_create_context('my_app', _schema=>'my_app', _is_forking=>TRUE,
         _stages=>ARRAY[ hive.stage('MASSIVE',2,100), hafd.live_stage() ]);
-- create app tables, then:
SELECT hive.app_register_table('my_app','my_table','my_app');   -- fork-managed

-- loop (forever)
LOOP
  CALL hive.app_next_iteration('my_app', blocks_range);  -- or hive.app_next_block(ctx)
  -- blocks_range = (first,last) or (NULL,NULL) => nothing to process yet, retry
  -- read my_app.blocks_view / operations_view for [first..last]; write my_app tables
END LOOP;
```

## App API (`hive_fork_manager/app_api.sql`)

| Call | Purpose | Line |
|------|---------|------|
| `app_create_context(name, schema, is_forking, is_attached)` / `(name, schema, stages, is_forking)` | create the context (starts pre-genesis; the `stages` overload creates it detached) | `app_api.sql:15`,`:50` |
| `app_register_table(schema, table, context)` | register an app table for fork rewind; refused when a foreign key of the table is not `DEFERRABLE` ([forks.md](forks.md)) | `app_api.sql:521` |
| `app_next_block(contexts, _wait, _block_limit)` / `(context)` -> `blocks_range` | next block range (function); `_wait`, `_block_limit` since 1.28.8 (a NULL limit is computed by `hive.app_block_limit`); `hive.app_find_next_block` stamps `last_active_at` and routes forking/non-forking (`app_api_impl.sql:831-870`) | `app_api.sql:202`,`:228` |
| `app_next_iteration(contexts, range OUT, _override_max_batch, _limit, _wait)` | next block range (procedure form, used in examples): adds the stages on top of `app_next_block`; `_wait` since 1.28.8; COMMITs only when the caller's transaction already has a transaction id (an eternal `CALL` loop): the previous iteration, since 1.28.8 its heartbeat at once, since 1.28.10 before each of its own waits | `application_loop/loop.sql:306`,`:585` |
| `app_context_attach` / `app_context_detach` | detach: rewinds the context to its irreversible block, drops its tables' rewind triggers, irreversible-only views (for a massive sync); attach: re-creates its views and, if forking, the triggers, at its current block (not above HAF's irreversible head) | `app_api.sql:240`,`:324` |
| `app_context_set_forking` / `_non_forking` | toggle fork rewind; since 1.28.12 also rebuilds the context's views, each locked (`ACCESS EXCLUSIVE`) until the caller's transaction ends, so commit soon after. At 1.28.11 it did not: after `_set_forking`, reversible blocks looked empty without an error until `app_context_detach` + `app_context_attach`, which a context switched then still needs after an update (`findings/03-app-development.md`, section "Context lifecycle") | `app_api.sql:419`,`:360` |
| `app_attach_staged_operations(context, first, last)` | since 1.28.10: a temporary view `pg_temp.staged_operations_<context>` over the range's operations, for the calling transaction only, or NULL when the range is not (safely) staged: then read `hafd.operations`; makes the context a consumer of the stage | `operation_stage.sql:416-510` |
| `app_get_irreversible_block(context)` | the context's irreversible block if it is forking, else the top block of `hafd.blocks` | `app_api.sql:578` (`:564` is the zero-argument overload returning `hafd.hive_state.consistent_block`; since 1.28.10 it returns 0 while that table has no row) |
| `app_reset_data` / `app_remove_context` | wipe / delete (`app_reset_data(name)` removes the context if it exists, then drops the schema named like the context, `CASCADE`, whether or not that is the context's own schema, `app_api.sql:109-121`); since 1.28.8 removing a context also takes it out of its registered application, unregistering the application when it was its last context | `app_api.sql:109`,`:85` |
| `register_custom_json_type_index(context, ids)` / `register_op_type_partial_index(context, op_type_ids)` | request a partial index on `hafd.operations`, keyed on block number, for the context's custom_json ids / operation types (the latter since 1.28.10); hived builds it; write the ids as literals in queries so the planner can use it (the `create_*` variants are deprecated since 1.28.10) | `custom_json_type_schema_update.sql:284`,`:373` |
| `app_register(name, contexts, ...)` / `app_add_dependency(name, depends_on)` / `app_pause` / `app_resume` | optional application registry (since 1.28.8): a named group of contexts; a dependent app is never given a block its dependency has not committed (unless the caller passes its own `_block_limit`); pause / resume block delivery while the loop keeps running | `app_registry.sql:16`,`:172`,`:230`,`:245` |

## Stages (auto-scaling batches)

`hafd.application_stage = (name, min_head_block_distance, blocks_limit_in_group,
processing_alarm_threshold)` (`application_loop/stages.sql:8`). An app supplies an array;
`app_next_iteration` picks the stage by distance-to-head, so batch size scales automatically:

- far behind -> a big-batch stage (e.g. `hive.stage('MASSIVE',2,100)` = 100 blocks; `hive.stage`
  defaults the alarm threshold to `'5 seconds'`, `application_loop/stages_functions.sql:124-128`),
- at head -> `hafd.live_stage()` = `('live',0,1,'3s')` (one block).

A context created without stages (the `app_create_context` overload without `_stages`) gets
`hive.default_stages()` = `MASSIVE_PROCESSING` (distance 100, 1000 blocks) + live from the first
`app_next_iteration` call that gets past the call's early returns (`_limit` reached, application
paused, HAF not ready; `application_loop/loop.sql:372-410`); `hive.app_context_set_stages` replaces a context's stages (both since
1.28.10; `application_loop/loop.sql:418-423`, `application_loop/stages_functions.sql:143-197`).

The distance runs to HAF's irreversible head once HAF is `LIVE`; before that to an estimated head (the
irreversible block plus the seconds since its timestamp / 3), not to the newest block HAF has written, so a
context that has caught up with a still syncing HAF stays in its massive stage as long as the estimate puts
it that far behind (`application_loop/stages_functions.sql:82-119`, `application_loop/loop.sql:200-216`).

`loop.sql` re-analyzes (`is_stages_analyze_required`) if the app falls behind, dropping back
to MASSIVE. Loop state in `hafd.application_loop_state` (`stages.sql:44`).

## Key behaviors

- **NULL / `(NULL,NULL)` = nothing to process yet** - just retry: no new block or a fork
  rewind; from `app_next_iteration` also HAF not ready or `_limit` reached; since 1.28.8 a
  paused or dependency-gated registered application; since 1.28.10 a context that consumes
  hived's operation stage (`hive.app_attach_staged_operations`) while hived holds it back
  during a massive sync (all cases: `findings/03-app-development.md`, section
  "The consume loop").
- **The wait is inside the call** - when `app_next_block` finds no block, it (or, since 1.28.10,
  the `app_next_iteration` calling it) waits before returning, since 1.28.8 for hived's `NOTIFY`
  on `haf_new_block` / `haf_new_irreversible` (4 s timeout; a 0.25 s sleep when a block limit
  applies; on a pruning node during replay or P2P sync every context takes the non-forking path,
  which polls up to 1.5 s instead, `app_api_impl.sql:778-822`; at 1.28.6 a sleep of up to 1.5 s); per the comment of
  `hive.wait_for_new_block` a notification wakes only a session whose `LISTEN` on them is
  committed, and `app_next_iteration` issues that `LISTEN` (`app_api_impl.sql:887-904`;
  `wait_for_new_block.sql:1-9`; `application_loop/loop.sql:335-336`). A live app thus idles
  inside the call between blocks; `_wait => FALSE` (since 1.28.8) returns at once instead, for
  drivers that idle on their own connection.
- **`last_active_at` heartbeat** - stop calling `app_next_block` / `app_next_iteration` and the
  app is auto-detached (dead-app detection: attached contexts not stamped for 4 hours, by
  default) where the detector is scheduled: the HAF Docker image runs it every 30 minutes through
  pg_cron (`findings/03-app-development.md`, section "5. Context lifecycle").
- **Massive-sync bootstrap**: detach -> bulk-load with direct inserts -> re-attach at the
  synced block (why contexts start pre-genesis).
- **Forking vs non-forking**: forking contexts get automatic fork rewind ([forks.md](forks.md));
  non-forking/lite contexts get no capture triggers (since 1.28.10 also when a table is
  registered while the context is attached) and are never rewound (cheaper, process
  irreversible-only); in the full schema their tables still get shadow tables and revert
  functions (`findings/05-forks-reversibility.md`, section
  "Registration: shadow table + triggers + revert functions").
- **Access**: only roles inheriting `hive_applications_group` may use the App API; a context
  is owned by its creating role.
