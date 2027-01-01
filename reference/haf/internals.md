# HAF Reference - Architecture & Indexing Internals

How HAF works end to end. Deep detail: `findings/01-architecture-dataflow.md`,
`findings/06-indexing-internals.md`.

## The two halves

```
hived ──(sql_serializer C++ plugin)──> Postgres ──(hive_fork_manager extension)──> apps
        writes block/op data               hafd + hive schemas      contexts + views
```

- **`sql_serializer/`** (C++): a hived plugin that consumes block/operation data via chain
  signals and writes it to Postgres.
- **`hive_fork_manager/`** (PL/pgSQL; its C functions are a C++ library, `shared_lib/`): the SQL
  framework that stores it (reversible + irreversible; irreversible only in lite mode) and serves
  apps via contexts/views.
- Events-source, pull model: hived only *schedules* events; apps process at their own pace.
  Since 1.28.8 hived also sends `NOTIFY haf_new_block` / `haf_new_irreversible`
  (`hived_api.sql:90`, `:137`, `:167`, `:213`), which wakes an app waiting for a block in a
  session that LISTENs on them, as `hive.app_next_iteration` does (part 03, section "The consume
  loop").

## Components (`src/`)

| Dir | Role |
|-----|------|
| `sql_serializer/` | hived plugin: cache -> dump -> Postgres |
| `hive_fork_manager/` | SQL framework (schemas, contexts, tables, views, rewind) |
| `applications/`, `query_supervisor/`, `transaction_controllers/` | Python app helper package `utils/` (out of date at 1.28.12; the app loop itself is SQL in `hive_fork_manager/`; part 01, section "Components (`src/`)"), query limits, DB tx helpers |
| `filter_utils/`, `pq_utils/`, `psql_utils/` | the `op_body_filter` tool for writing body-filter regexes (the filters themselves are in `sql_serializer/`, [filtering.md](filtering.md)), libpq/Postgres C++ utils |

## Dataflow (sql_serializer)

hived signals -> `sql_serializer_plugin_impl` (`sql_serializer.cpp:304`) handlers
(`connect_signals`, `sql_serializer.cpp:647-684`): `pre_apply_operation` (cache each op + impacted
accounts; virtual ops, the hardfork one included, come through it too: there is no post-apply
operation handler), `pre/post_apply_block`, `pre/post_reindex`, `end_of_syncing`, `switch_fork`
(during P2P sync or lite-mode live sync, drops the cached data above the fork block,
`indexation_state.cpp:709-727`) and `fail_apply_block` (rolls the cache back to its snapshot,
`sql_serializer.cpp:668-683`). Since 1.28.10
the operation handler also receives the `delegate_rc_operation` (operation 37) that hived
reports, in blocks from HF26 on, for each effective RC delegation of an "rc" custom_json; HAF
stores it after that custom_json as an `op_type_id` 37 row with the same `trx_in_block`
and `op_pos` (`sql_serializer.cpp:796-850`; part 01, section "Dataflow: `sql_serializer`
(hived -> Postgres)"; hive-core Part 02, section "RC Delegation Operation"). Data accumulates in
`cached_data_t` (parallel vectors), then a mode-specific trigger flushes via a dumper.

## Sync modes & dumpers

| Mode | Flush trigger (`indexation_state.cpp`) | Dumper | Write path |
|------|----------------------------------------|--------|-----------|
| MASSIVE / reindex (replay) | `reindex_flush_trigger` (`indexation_state.cpp:83`) | `reindex_data_dumper` | `COPY` into the irreversible tables (not `INSERT`s, `container_data_writer.h:111-132`), high-volume tables split across writer threads (`chunks_for_writers_spillter.h:142-163`); all tables in one transaction while the foreign keys are kept (`reindex_data_dumper.cpp:84-121`) |
| P2P | `p2p_flush_trigger` (`indexation_state.cpp:111`) | `reindex_data_dumper` | as MASSIVE, for the blocks that became irreversible, once the irreversible block moved by at least `MINIMUM_BLOCKS_PER_FLUSH` (1000) since the last flush (`indexation_state.cpp:124-136`, `:456-476`) |
| LIVE | `live_flush_trigger` (`indexation_state.cpp:99`) | `livesync_data_dumper` | one fork-aware `hive.push_block` call per block, through HAF's WAL; since 1.28.10 the WAL thread commits all queued calls in one transaction, each block atomic (at 1.28.6 one call per transaction) (`livesync_data_dumper.cpp:284-326`) |
| LIVE (lite: `psql-lite-mode` or `psql-lite-schema`) | `lite_live_flush_trigger` (`indexation_state.cpp:143`) | `livesync_data_dumper` | `hive.push_block_lite` (`livesync_data_dumper.cpp:72`), irreversible blocks only, one per flush (`indexation_state.cpp:143-170`); since 1.28.10 the P2P sync's reversible tail stays cached at LIVE entry and is written as it becomes irreversible (`:573-580`) |

A started node begins in `START`. Without a replay it goes straight to `LIVE` at its first block only if the
head block is younger than `psql-livesync-threshold` * 3 seconds or hived has already signalled the end of
syncing; otherwise it passes through P2P until that signal. The option counts 3-second block intervals and defaults to 0, so by default a
restart normally goes through P2P (`sql_serializer.cpp:1075`; `indexation_state.cpp:241-244`, `:310-359`).

**Stops and exit codes** (since 1.28.12; part 01, section "Dataflow: `sql_serializer` (hived -> Postgres)"):

| hived's exit code | Meaning | Restart? |
|---|---|---|
| 0 | a normal stop; a failure that appears only while hived is stopping does not change it | - |
| 90 | HAF stopped hived because a database operation failed (`exit_codes.hpp:6`): a write, or `hive.connect` refusing the database at the first block of a start without replay | a limited number of times: it helps only if the cause was temporary, the log names it |
| 91 | refused to continue an interrupted massive sync over P2P: the first block does not follow the last one in the database (`exit_codes.hpp:9`, `indexation_state.cpp:397-433`) | no: replay from a `block_log`, or start with a new database |
| 255 | an exception while hived was starting, not new in 1.28.12. HAF's causes: the extension `hive_fork_manager` is missing or the irreversible data are inconsistent (`sql_serializer.cpp:97-100`, `:125-134`, `:1124-1126`), a wrong option value (`:1107-1120`), a database it refuses at the start of a replay (`tests/integration/system/haf/test_replay_restart_over_populated_db.py:65-68`), PostgreSQL that cannot be reached | only after the cause in the log is gone: a PostgreSQL that was not reachable answers again |

At 1.28.11 the stops with 90 and 91 ended with 0. A stop in P2P or `LIVE` writes only irreversible blocks
(`indexation_state.cpp:665-701`); at 1.28.11 a stop in P2P wrote the cached reversible ones too.

## Indexing internals (`include/hive/plugins/sql_serializer/`)

- **Cache**: `cached_data_t` (`cached_data.h:6`) - per-batch vectors (blocks, transactions,
  transactions_multisig, operations, accounts, account_operations, applied_hardforks), pre-reserved.
- **Processors**: `data_processor` (`data_processor.hpp:25`) - **one worker thread per writer**,
  one or more writers per data type; `trigger(chunk)` queues the chunk and returns (since 1.28.10
  it blocks only while 2 chunks already wait behind the one in progress; at 1.28.6 it waited
  until the thread took the chunk; `data_processor.hpp:51-62`), `complete_data_processing()`
  waits until every queued chunk is processed. Types convert+write
  in parallel; the splitter (`chunks_for_sql_writers_splitter`) parallelizes high-volume
  tables further.
- **WAL**: `write_ahead_log.hpp:14-27` - crash consistency between hived and Postgres in live
  sync, its only user (`write_ahead_log.hpp:38-39`);
  replayed on startup (`replay_wal_if_necessary`, `sql_serializer.cpp:553`).
- **Index/constraint management**: `indexes_controler.h:41` - drop indexes+constraints above
  `_psql_index_threshold` (option `psql-index-threshold`, default 20M blocks,
  `sql_serializer.cpp:1059`) at the start of a massive sync, bulk-insert, recreate at LIVE
  entry or at a replay's stop block (`indexation_state.cpp:280-285`, `:534-535`). Which
  indexes are dropped follows `psql-massive-index-policy` (since 1.28.10;
  `indexes_controler.h:20-25`): `drop-all` (default, the 1.28.6 behavior: every index and
  PK/UNIQUE constraint of the irreversible tables) or `keep-monotonic` (only those classified
  `defer`, so that apps that opted in with `hive.app_context_set_early_block_processing` can
  process blocks during the sync; part 03, section "The stages state machine"); with pruning
  only the foreign keys are dropped (`hived_api.sql:327-329`). Since 1.28.10 the recreate runs
  `CALL hive.proc_restore_indexes('<table>')` per table with helper sessions,
  `hafd.account_operations` first (`indexes_controler.cpp:1154-1199`, `:1283-1348`); at 1.28.6
  `SELECT hive.restore_indexes('<table>')` per table (part 06, section "Index & constraint
  management (`indexes_controler.h`)").
- **Support**: `vacuum_cleaner` (every 100,000 blocks a plain `VACUUM` of `hafd.contexts` and
  `hafd.hive_state`; with pruning, every 500,000 blocks a `VACUUM FULL` of every other `hafd`
  table, application shadow tables included, as they are created in `hafd`
  (`register_table.sql:123`); each command is skipped when its table lock is not granted within
  1 s (`vacuum_cleaner.cpp:21-55`, `hived_api.sql:1194-1214`). This is the behavior since
  1.28.10: at 1.28.6 the two tables got a `VACUUM FULL`, at a pruning multiple of 500,000 every
  `hafd` table instead, with no lock timeout. The application loop also vacuums its shadow tables,
  `hive.app_perform_maintenance`, part 03, section "The stages state machine"),
  `accounts_collector` (new accounts and `account_operations` rows with each account's operation
  counter, `accounts_collector.cpp:115-156`),
  `blockchain_data_filter` (filtering -> [filtering.md](filtering.md)).
- **Since 1.28.10** (part 06, section "Supporting machinery"): `massive_sync_vacuum` (default
  on: hived vacuums the tables a massive sync fills, their insert autovacuum off meanwhile;
  `massive_sync_vacuum.hpp:62-77`), `massive_sync_pacing` (default on: paces a massive sync to
  the contexts registered with `hive.app_set_massive_sync_pacing`, bounded by
  `psql-massive-sync-pacing-max-pause`, default 1,800 s, and `-stall-time`, default 600 s, and
  ended once HAF's head is within `-release-distance`, default 2,000,000 blocks, of the block the
  sync ends at (`massive_sync_pacing.hpp:67-72`);
  `massive_sync_pacing.hpp:29-35`, `:92-110`), `operation_stage` (default on: stages
  10,000-block chunks of `hafd.operations` for the contexts that called
  `hive.app_attach_staged_operations` and are not live; `operation_stage.hpp:22-28`),
  `contexts_compactor` (while live, `VACUUM FULL hafd.contexts`
  once its heap exceeds `psql-contexts-compaction-threshold`, default 64 pages;
  `contexts_compactor.hpp:15-19`, `:36-43`) and `account_operations_recluster` (re-clusters
  `hafd.account_operations` partitions, off by default; `account_operations_recluster.hpp:20-40`).
