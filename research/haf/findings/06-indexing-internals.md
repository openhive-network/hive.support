# HAF Part 06 - sql_serializer Indexing Internals

**Anchor:** HAF `1.28.12` (`8fde41c10a`).
**Scope:** the C++ internals of the `sql_serializer` plugin - the in-memory cache, the
per-type processor threads, the two dumpers, the write-ahead log, and index/constraint
management for bulk load. Builds on the part-01 dataflow (signals, sync modes); the SQL
target tables are part 02/04.

Paths relative to `src/sql_serializer/`; headers under
`include/hive/plugins/sql_serializer/`.

---

## 1. The pipeline

```
hived signals ──> cache (cached_data_t) ──> flush trigger (mode) ──> dumper
                                                                       │
                       WAL (durability)                    per-type data_processor threads
                                                                       │
                                                                  Postgres (hafd.*)
```

The plugin (`sql_serializer_plugin_impl`, part 01) gathers each block's data into an
in-memory cache; a mode-specific flush trigger decides when to dump; a dumper converts the
cache to SQL using a pool of worker threads; and, in live sync, a write-ahead log guarantees
no block is lost between hived and Postgres (section 5).

---

## 2. The cache (`cached_data.h`)

`cached_data_t` (`cached_data.h:6`) is the per-batch accumulator - parallel vectors, one per
entity:

`blocks` (`cached_data.h:8`), `transactions` (`:9`), `transactions_multisig` (`:10`),
`operations` (`cached_data.h:11`), `accounts` (`:12`), `account_operations` (`:13`),
`applied_hardforks` (`cached_data.h:14`). It pre-reserves space
(`cached_data_t(reservation_size)`, `cached_data.h:30`) and adds up an approximate
`total_size` (`cached_data.h:16`) that is only logged; the flush triggers go by block numbers
(`indexation_state.cpp:89-93`, `:124-136`). The cache is owned as
`cached_containter_t = std::unique_ptr<cached_data_t>` (`cached_data.h:77`), created once
(`sql_serializer.cpp:1191`) and passed to each flush by reference (`sql_serializer.cpp:906`);
the dumper moves the contents of the cache's vectors into its writers' chunks
(`reindex_data_dumper.cpp:75-81`).

---

## 3. The processor model (`data_processor.hpp`)

`data_processor` (`data_processor.hpp:25`) is a **single dedicated worker thread** fed
chunks of one data kind:

- Constructed with a `data_processing_fn`
  (`std::function<data_processing_status(const data_chunk_ptr&)>`, `data_processor.hpp:40`) -
  the convert+write step - and a `block_num_rendezvous_trigger` (`data_processor.hpp:43`;
  since 1.28.10 the constructor also takes the `appbase::application`).
- `trigger(data_chunk_ptr, last_blocknum)` (`data_processor.hpp:54`) queues a chunk for the
  thread and returns, blocking only while `MAX_QUEUED_CHUNKS` = 2 chunks already wait behind
  the one in progress (`data_processor.hpp:51-53`, `:62`; since 1.28.10: at 1.28.6 it put the
  chunk in a single slot and waited until the thread took it);
  `complete_data_processing()` (`data_processor.hpp:58`) blocks the caller until every queued
  chunk has been processed; `join()` (`data_processor.hpp:60`) drains the queue and stops the
  thread, while `cancel()` drops the queued chunks (`data_processor.cpp:50-54`).

The concurrency model: **one or more processors per data type** (several for the split types,
section 4), so blocks, transactions, operations, and account_operations are converted and
written **in parallel**; the dumper `trigger`s them all, and the rendezvous runs the dumper's
per-batch callback once every processor has reported the batch (section 7). The bounded queue
is the back-pressure between the serializer and each processor (`data_processor.cpp:119-120`);
the live dumper also waits for every writer (`complete_data_processing`,
`livesync_data_dumper.cpp:137-143`).

---

## 4. The two dumpers

Both implement `data_dumper` (`data_dumper.h`); the mode picks which (part 01).

### `reindex_data_dumper` (MASSIVE / replay) - `reindex_data_dumper.h:20`

Streams the cache into the tables with **`COPY`** (`pqxx::stream_to::raw_table`,
`container_data_writer.h:121-126`), not `INSERT`s, with the heaviest types split across
threads:

- blocks: a single `table_data_writer<hive_blocks>` (`reindex_data_dumper.h:47`),
- transactions / operations / account_operations: a
  `chunks_for_sql_writers_splitter<table_data_writer<...>>` (`reindex_data_dumper.h:48`, `:58`, `:75`) -
  the splitter slices the container and runs multiple `table_data_writer`s concurrently (each
  `container_view` gets a chunk). Bulk insert, maximum parallelism.

Each writer commits its slice of a batch in its own transaction
(`queries_commit_data_processor.cpp:7-14`). This parallel path runs when the sync dropped the
foreign keys (above `psql-index-threshold`, section 6); otherwise the dumper is built in
synchronous mode and copies all seven tables of a batch in one transaction, in foreign-key
order (`reindex_data_dumper.cpp:84-121`; `indexation_state.cpp:449-468`, `:489-511`). Both the
replay (REINDEX) and the P2P massive sync use this dumper.

### `livesync_data_dumper` (LIVE) - `livesync_data_dumper.h`

Converts each block into one `SELECT hive.push_block(...)` call (`hive.push_block_lite` in
lite mode), with multithreaded string building (`livesync_data_dumper.cpp:56-95`; part 01;
`dataflow.txt` at the repo root). The command is appended to the write-ahead log and queued
for the WAL thread (`livesync_data_dumper.cpp:358-372`), which commits it together with the
WAL sequence-number update, so a block is written atomically (the fork-manager sees a
coherent block). Since 1.28.10 the thread takes every queued command - possibly several
blocks, plus the queued `hive.set_irreversible` and `hive.back_from_fork` calls - and commits
them in **one transaction** with one sequence-number update
(`livesync_data_dumper.cpp:284-326`); at 1.28.6 it committed each command in its own
transaction. So live sync goes through the fork-aware SQL path (outside lite mode); massive
sync bypasses it with `COPY`.

---

## 5. The write-ahead log (`write_ahead_log.hpp`)

The WAL exists because there is a window between hived finishing a block and Postgres
committing its data (`write_ahead_log.hpp:14-27`): if power fails in that window, hived
restarts at block `x+1` and block `x`'s data is never written - silent desync. The WAL
persists each live-sync SQL command first (`livesync_data_dumper.cpp:358-372`), so on restart
`replay_wal_if_necessary` (`sql_serializer.cpp:553`) re-applies the logged commands after the
sequence number the database last committed. The comment notes the window is **far worse in
massive/p2p sync** (many blocks at once - a crash would force a full replay), but the WAL is
used only in live sync (`write_ahead_log.hpp:38-39`; a per-connection WAL for massive/p2p sync
is listed under "FUTURE PLANS", `write_ahead_log.hpp:40-59`). So the WAL is the
crash-consistency guarantee for hived<->Postgres in live sync.

---

## 6. Index & constraint management (`indexes_controler.h`)

Bulk inserting into indexed tables is slow, so for a large massive sync HAF drops and rebuilds
(`indexes_controler.h:41`):

- `disable_indexes_depends_on_blocks(n_blocks)` (`indexes_controler.h:44`) /
  `enable_indexes()` (`indexes_controler.h:45`) - drop indexes before a large insert,
  recreate after. Which indexes are dropped follows `psql-massive-index-policy` (since
  1.28.10; `indexes_controler.h:20-25`, `indexes_controler.cpp:1136-1152`): `drop-all`
  (the default, the 1.28.6 behavior) drops every index and PK/UNIQUE constraint of the
  irreversible tables; `keep-monotonic` drops only those classified `defer` in
  `hafd.indexes_constraints.massive_sync_class` and keeps the `keep` ones: indexes whose leading key grows with the chain, those of
  `hafd.applied_hardforks` and the `hafd.accounts` indexes, its name constraint included
  (`src/hive_fork_manager/hived_api_impl.sql:386-391`, `:413-416`; the option's help text,
  `sql_serializer.cpp:1060`, names only the growing keys; `src/hive_fork_manager/hived_api.sql:310-337`).
  With pruning no index is dropped (`src/hive_fork_manager/hived_api.sql:327-329`),
- the recreate (since 1.28.10) runs `CALL hive.proc_restore_indexes('<table>')` for each
  irreversible table and `hafd.hive_state`, `hafd.account_operations` first, each on its own
  connection, with the helper sessions `hive.index_restore_helpers` grants it; for
  `hafd.account_operations` hived also streams the reordered rows back by `COPY ... FREEZE`
  when the procedure leaves that to it; after all tables it runs
  `VACUUM (FREEZE, ANALYZE) hafd.account_operations` and queues freeze requests for
  `hafd.operations`, `transactions`, `blocks`, `accounts` and `transactions_multisig`
  (`indexes_controler.cpp:1154-1231`, `:1283-1348`;
  `src/hive_fork_manager/hived_api.sql:389-397`). At 1.28.6 it ran
  `SELECT hive.restore_indexes('<table>')` per table, each in one transaction,
- `disable_constraints(n_blocks)` (`indexes_controler.h:46`) / `enable_constrains()`
  (`indexes_controler.h:47`) - same for FK constraints, all of them under either policy,
- gated by `_psql_index_threshold` (`indexes_controler.h:61`; option `psql-index-threshold`,
  default 20,000,000, `sql_serializer.cpp:1059`) - only worth it above N blocks,
- `poll_and_create_indexes()` (`indexes_controler.h:48`) is the live-sync index monitor (the
  `haf_monitor` thread, started at LIVE entry, `indexation_state.cpp:536-558`): every 10 s it
  builds the missing indexes registered in `hafd.indexes_constraints` for `hafd` tables and
  runs the vacuums queued in `hafd.vacuum_requests` (since 1.28.10 by kind: `full`,
  `vacuum`, `analyze`, `freeze`, `indexes_controler.cpp:594-606`; at 1.28.6 always
  `VACUUM FULL ANALYZE`). Since 1.28.10 it also defers a build while a context is finalizing
  its sync (flagged with `hive.app_set_finalizing`, part 03, or in a massive-sync stage within
  `psql-index-build-finalizing-distance`, default 1,000 blocks, of the irreversible head), at
  most `psql-index-build-max-deferral` (default 21,600 s) after the index's registration
  (`sql_serializer.cpp:1061-1062`); re-clusters `hafd.account_operations` partitions when
  enabled (off by default); and after a lost connection reconnects for up to
  `psql-index-monitor-retry-budget` (default 900 s; `psql-recovery-wait` when that is longer
  and PostgreSQL is recovering) before requesting hived's shutdown (since 1.28.12 with exit code 90, part 01)
  (`indexes_controler.cpp:1375-1457`). Its queries are interruptible via
  `indexes_interruptor`.

This is the classic fast-bulk-load pattern, applied automatically at the start of a massive
sync above the threshold and never in live sync.

---

## 7. Supporting machinery

- Pruning - `psql-prune-blocks` (default 0, off) is the number of recent blocks to keep; older
  processed blocks are pruned (`sql_serializer.cpp:1083`). The serializer passes it to
  `hive.connect` at start (`sql_serializer.cpp:604-611`), which refuses to start a database that
  is already pruned with 0, as non-pruned (`src/hive_fork_manager/hived_api.sql:765-766`): the pruned rows are gone, so
  full history needs a new database and a full sync.
- `accounts_collector` / `all_accounts_dumper` - collect each operation's new accounts and
  `account_operations` rows (with each account's operation counter) into the cache
  (`accounts_collector.cpp:115-156`) / with `psql-first-block` > 1, dump every account of
  hived's state into `hafd.accounts` when the database is initialized
  (`sql_serializer.cpp:489-501`). They feed `hafd.accounts` and `hafd.account_operations`
  (part 04, section "Impacted accounts & account-operations"); the `ACCOUNTS` state provider
  builds its own table from operations (part 04, section "State providers").
- `vacuum_cleaner` - for collected blocks, at every multiple of 100,000 a plain `VACUUM` of
  `hafd.contexts` and `hafd.hive_state` (`hive.get_vacuum_periodic_commands()`) and, with
  pruning, at every multiple of 500,000 `VACUUM FULL` of the other `hafd` tables
  (`hive.get_vacuum_full_prune_commands()`), each skipped when its table lock is not granted
  within 1 s (`vacuum_cleaner.cpp:21-55`); since 1.28.10: at 1.28.6 it ran `VACUUM FULL` of
  the two tables, or of every `hafd` table at a pruning multiple of 500,000, with no lock
  timeout. Application shadow tables are vacuumed by the application loop
  (`hive.app_perform_maintenance`; part 03, section "The stages state machine"); since they live
  in `hafd` (`src/hive_fork_manager/context_rewind/register_table.sql:123`), the pruning `VACUUM FULL`
  reaches them too (`src/hive_fork_manager/hived_api.sql:1195-1203`).
- `blockchain_data_filter` / `filter_collector` - operation/account filtering of what gets
  indexed (part 07).
- `end_massive_sync_processor` - once all of a batch is committed, commits
  `SELECT hive.end_massive_sync(<last block>)`, batches queued in arrival order
  (`end_massive_sync_processor.cpp:24-43`), which sets HAF's consistent block
  (`hafd.hive_state.consistent_block`: part 04, section "Catalog + status tables").
  The transition out of MASSIVE mode is `indexation_state::update_state`; indexes and FKs are
  re-enabled at LIVE entry or when a replay stops at its stop block
  (`indexation_state.cpp:280-285`, `:534-535`).
- `block_num_rendezvous_trigger` - the per-batch rendezvous: once every writer has reported a
  batch's last block, it runs the dumper's callback (`block_num_rendezvous_trigger.cpp:24-54`).
- `massive_sync_vacuum` (since 1.28.10; `psql-massive-sync-vacuum`, default on) - turns
  insert autovacuum of the tables a massive sync fills off and vacuums them itself, on its own
  thread, as the writers' committed batches grow them (`massive_sync_vacuum.hpp:62-77`).
- `massive_sync_pacing` (since 1.28.10; `psql-massive-sync-pacing`, default on) - during a
  massive sync, paces the dump to the contexts registered with
  `hive.app_set_massive_sync_pacing` (part 03), bounded by
  `psql-massive-sync-pacing-max-pause` (default 1,800 s) and `-stall-time` (default 600 s), and
  ended for good once HAF's committed head is within `-release-distance` (default 2,000,000) blocks of
  the block the sync ends at (`massive_sync_pacing.hpp:67-72`; 0 paces to the end)
  (`massive_sync_pacing.hpp:29-35`, `:92-110`; `reindex_data_dumper.cpp:63-68`).
- `operation_stage` (since 1.28.10; `psql-operation-stage`, default on) - stages 10,000-block
  chunks of `hafd.operations` for the contexts that called `hive.app_attach_staged_operations`
  (part 03) and are not live (`operation_stage.hpp:22-28`).
- `contexts_compactor` (since 1.28.10) - while live, rewrites `hafd.contexts` with
  `VACUUM FULL` once its heap exceeds `psql-contexts-compaction-threshold` (default 64 pages)
  (`contexts_compactor.hpp:15-19`, `:36-43`).
- `account_operations_recluster` (since 1.28.10; `psql-account-operations-recluster-threads`,
  default 0 = off) - re-clusters `hafd.account_operations` partitions from the index monitor
  (`account_operations_recluster.hpp:20-40`).

---

## 8. Notable findings

1. **One or more worker threads per data type** (`data_processor`) - blocks/transactions/
   operations/account_operations convert and write concurrently; the dumper fans out and a
   rendezvous runs its per-batch callback once every writer has finished the batch (since
   1.28.10 each writer queues up to 2 batches behind the one it writes).
2. **Two write paths by mode**: massive sync (replay and P2P) streams `COPY`s
   (`reindex_data_dumper`, splitter) from parallel writers, or from one thread in one transaction
   for all tables when the foreign keys were kept (`reindex_data_dumper.cpp:70-71`, `:84-104`), live uses the fork-aware `hive.push_block` (in lite mode `hive.push_block_lite`,
   without fork handling) through the WAL thread, each block atomic (`livesync_data_dumper`).
3. **The WAL is a real crash-consistency layer**, not a perf feature - it closes the
   hived-committed-but-Postgres-didn't window (`write_ahead_log.hpp:14-27`) in live sync, its
   only user (`write_ahead_log.hpp:38-39`).
4. **Index/constraint drop-and-rebuild is automatic and threshold-gated**
   (`_psql_index_threshold`) - the reason massive sync is fast; which indexes are dropped
   follows `psql-massive-index-policy` (since 1.28.10; default `drop-all`, the 1.28.6
   behavior, or `keep-monotonic`).
5. **The splitter (`chunks_for_sql_writers_splitter`)** parallelizes only the high-volume
   tables; blocks (one per block) use a single writer.

---

## 9. Code References

| Topic | File:line |
|-------|-----------|
| cache structure | `include/.../cached_data.h:6-14`,`:30`,`:77` |
| processor (worker thread) | `include/.../data_processor.hpp:25`,`:40`,`:54-60`; queue `data_processor.cpp:112-138` |
| reindex dumper (splitter) | `include/.../reindex_data_dumper.h:20`,`:47-48`; `COPY` `include/.../container_data_writer.h:121-126`; synchronous mode `reindex_data_dumper.cpp:84-121` |
| livesync dumper | `include/.../livesync_data_dumper.h`; WAL thread `livesync_data_dumper.cpp:284-326`; `dataflow.txt` (repo root) |
| write-ahead log + rationale | `include/.../write_ahead_log.hpp:14-27`,`:38-39`; WAL replay `sql_serializer.cpp:553` |
| index/constraint controller | `include/.../indexes_controler.h:41-48`,`:61`; policy `include/.../indexes_controler.h:20-25`; restore `indexes_controler.cpp:1154-1231`; monitor `indexes_controler.cpp:1375-1457` |
| sync-mode flush triggers | `indexation_state.cpp:83`,`:99`,`:111`,`:143` (part 01) |
| supporting (vacuum, collectors, filter) | `include/.../vacuum_cleaner.h`; `include/.../accounts_collector.h`; `include/.../blockchain_data_filter.hpp`; `vacuum_cleaner.cpp:47-55`; `end_massive_sync_processor.cpp:24-43` |
| massive-sync helpers, compaction (since 1.28.10) | `include/.../massive_sync_vacuum.hpp:62-77`; `include/.../massive_sync_pacing.hpp:29-35`; `include/.../operation_stage.hpp:22-28`; `include/.../contexts_compactor.hpp:15-19` |

---

## 10. Open Questions (for later parts / zoom)

- **`data_2_sql_tuple_base` / `pqxx_conversions`** - the exact cache-row -> SQL-literal
  conversion and escaping.
- **The splitter's chunking math** - how `chunks_for_sql_writers_splitter` decides thread
  count and chunk boundaries.
- **WAL format** - what exactly is persisted and the replay protocol on restart.
- **`indexation_state::update_state`** - the precise MASSIVE -> P2P/LIVE transition steps.
- **Filtering** (`blockchain_data_filter`, `filter_collector`) - part 07.
