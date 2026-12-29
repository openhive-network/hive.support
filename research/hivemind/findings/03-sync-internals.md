# Hivemind Part 03 - Sync Internals (Loop, Stages, Crash Safety)

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`), on HAF `1.28.12`
(`8fde41c10a`, the HAF KB's anchor), which embeds hived one commit after `1.28.11` (`523aafd5cd`,
the hive-core KB's anchor), without protocol changes.
**Scope:** how blocks become rows - the consume loop and stage transitions, the
massive-batch and live processing pipelines (`process_multi_sql` /
`process_multi_sql_pipelined` / `process_live_block_sql` and the SQL functions behind
them), connection topology, crash-safety machinery (batch replay with per-phase
markers, reconnect, UNLOGGED-leftover recovery, WAL toggling), massive-sync
finalization ("fills") and vacuum policy, signals/shutdown, and the mock-data tooling.
*What* each operation does to the tables (follow semantics, community ops, payout
math) is part 04; this part covers the *pipeline*.

Paths are hivemind-repo-relative, against the pinned worktree
`workspace/hivemind/d280197685/`.

---

## Summary

The sync loop asks HAF for the next block range (`hive.app_next_iteration`), then
runs a staged, mostly-SQL pipeline: one load fills a filtered staging table (a scan
of `operations_view`, or in massive sync usually the batch's rows prefetched from
HAF's tables while the previous batch ran), then domain functions (accounts,
communities, posts, votes, reblogs, follows, payouts, notifications) consume it.
Massive sync splits each batch into Stage A (load, accounts, posts, community post
ops) and Stage B (votes, payouts, reblogs, follows, post tags, post data,
notifications), by default pipelined so that a batch's Stage B runs beside the next
batch's Stage A; its phases commit separately, several on parallel worker
connections, under a LOGGED crash-replay queue with per-phase markers. Live sync
runs the identical phases sequentially inside ONE transaction per range, together
with the HAF context advance, so a crash simply re-serves the range. Massive
throughput comes from dropped indexes/FKs (a catch-up near the head keeps the FKs)
and - on an initial sync with superuser -
`fsync`/`full_page_writes` off via ALTER SYSTEM; the tables stay LOGGED;
`synchronous_commit=off` is set on DbState's own session only, while the batches run on
cloned connections, new sessions with the server's setting (`hive/db/db_state.py:1062-1070`,
`hive/db/adapter.py:205-206`). A finalization pass ("fills") recomputes what was
deferred: every time the feed cache, the vote notifications (ranged after a catch-up) and
the BM25 index; when the sync spanned more than 2,000,000 blocks (`is_initial_massive`,
section 2) also the posts' vote aggregates and children counts (one pass, by post-id
ranges; a catch-up keeps them per batch), the payout-stats view, community ranks and the
notification cache, after which `hive_posts` is compacted later, in live sync; the
reputation-corrected scores when that applies, a first sync or a pending rescore (or it
leaves them to live sync) (`hive/db/db_state.py:1472-1485,2167-2271`).

---

## Key Discoveries

### 1. One staging scan, 17 op types, and the HAF custom_json type filter
- **What**: `load_ops_staging(first, last)` DELETEs `_ops_staging`, then INSERTs
  from `operations_view` filtered to
  `op_type_id IN (0,1,9,10,14,17,18,19,23,30,41,43,51,53,61,72,73)`, and for
  custom_json (18) only rows whose `custom_json_type_id` maps to
  `'follow','reblog','community','notify'` in `hafd.custom_json_types` - HAF's
  typed-custom_json column (see the 2026-07-23 contrib note; HAF KB
  `reference/haf/schema.md`, section "Core tables (irreversible / reversible
  pairs)"); hivemind requests no index on it. Ends with a partial `ANALYZE` that
  skips the JSONB column. In massive sync the batch's rows normally come from the
  prefetch instead: `OpsPrefetch` (own thread and connection) loads the range
  `app_next_iteration` is expected to hand out next into UNLOGGED
  `_ops_staging_next` once the current batch's load has committed, with the same
  filter and date rule, up to `hive.app_get_irreversible_block()`, from HAF's shared
  operation stage (`hive.app_attach_staged_operations`) when that covers the whole
  range and every type hivemind loads, else from `hafd.operations` one block at a
  time; a prefetch that does not cover the batch is discarded and
  `load_ops_staging` runs (`_ops_staging_next` is in no reset: each prefetch truncates it,
  `massive_sync.sql:926`). `_follow_notification_events` is cleared by the follows
  phase. Every 10 calls or 10,000 blocks, whichever comes first, one TRUNCATE resets
  every staging table (live sync, non-pipelined massive sync); in pipelined massive
  sync each stage truncates only its own tables, on its own count
  (`reset_stage_a/b_staging_tables`, `hive/indexer/blocks.py:1138-1163`).
- **Where**: `hive/db/sql_scripts/massive_sync.sql:708-747`; prefetch
  `massive_sync.sql:749-1095`, `hive/indexer/ops_prefetch.py:132-218`,
  `hive/indexer/blocks.py:559-575`; resets `massive_sync.sql:505-567`,
  `blocks.py:94-103,1137-1163`; follows phase `hafapp_api.sql:141-143`.
- **Impact**: everything downstream reads `_ops_staging` (Stage B its handoff copy, section 3), not HAF views - the
  filter list IS hivemind's op surface (mapped op-by-op in part 04). Date
  semantics are preserved from the old Python: virtual ops (`op_type_id >= 50`)
  get the *current* block's timestamp, regular ops the *previous* block's
  (`lag()` window; `massive_sync.sql:716-732`).

### 2. Two-counter consistency: HAF context vs `hive_state.last_completed_block_num`
- **What**: "imported" = HAF context head (`hive.app_get_current_block_num`,
  `hive/indexer/blocks.py:222-229`); "completed" = hivemind's own
  `hive_state.last_completed_block_num` (`blocks.py:231-238`), advanced by
  `update_last_completed_block`
  (`hive/db/sql_scripts/update_hive_blocks_consistency_flag.sql:2-14`). Live sync
  advances it inside the same transaction as the block work
  (`blocks.py:1391-1397`); massive sync leaves it behind and catches it up only at
  finalization, as the last write of its completion-marker transaction
  (`hive/db/db_state.py:1759-1821`). The completed-block function hivemind
  registers in HAF's application registry, `hivemind_app.completed_block_num()`,
  reports the context position, or the first block of the oldest in-flight
  `_batch_queue` batch minus 1 when that is lower
  (`hive/indexer/hive_db/haf_functions.py:162-173`).
- **Where**: as cited; gap check `Blocks.is_consistency` (`blocks.py:1404-1415`);
  finalize trigger `imported > completed` (`db_state.py:2508-2510`).
- **Impact**: the gap *is* the state machine: `ensure_finalize_massive_sync` fires
  on any gap; `is_initial_massive` = gap > 2,000,000 blocks
  (`MASSIVE_WITHOUT_INDEXES_THRESHOLD_BLOCKS`, `db_state.py:2521-2523`; 201,600 at
  1.28.6), while an initial sync (`DbState.is_initial_sync`) is one whose
  `last_completed_block_num` is still at most its seed 1 (`db_state.py:1152-1166`);
  and the UNLOGGED-loss detector uses `context ahead AND seed row missing` as its
  signature, but only while a table an older hivemind left UNLOGGED remains (part
  01 section 9, `hive/indexer/sync.py:553-662`, gate `:577-585`).

### 3. Live block ranges are single atomic transactions; massive phases are not
- **What**: in `live` the main loop does not COMMIT after `hive.app_next_iteration`,
  and `process_live_block_sql` runs load + all processing + notifications +
  post-processing + `update_last_completed_block` inside that open transaction on
  the shared connection, so its final COMMIT makes the HAF context advance, the
  range's work and `last_completed_block_num` durable together - "a crash or
  connection loss at any point rolls all of them back together and
  app_next_iteration() returns the same range again". Massive (`process_multi_sql`,
  `process_multi_sql_pipelined`) commits per phase and relies for replay on the
  LOGGED `_batch_queue` row (inserted atomically with the context advance, part 01)
  with per-phase markers, on seven LOGGED side tables holding what a replay cannot
  rebuild (`_post_id_slots`, `_batch_mute_changes`, `_batch_post_results`,
  `_batch_deleted_posts`, `_batch_post_tags`, `_batch_post_partitions`,
  `_deferred_payouts`) - so a replay skips each committed non-idempotent phase
  (posts, post data flush, follows' mute record, post counts, post tags, posts
  partitions) and reserves the same post ids - and on idempotent SQL (vote
  `num_changes`/`block_num`, `last_payout_block` guards) for the rest.
- **Where**: `hive/indexer/blocks.py:1047-1135` (live; atomicity docstring `:1051-1061`),
  `hive/indexer/sync.py:292-316`; `blocks.py:267-389,536-764` (massive); markers
  `hive/db/sql_scripts/massive_sync.sql:11-171`, guards `massive_sync.sql:1476-1481,2001-2006`;
  replay `hive/indexer/sync.py:445-481`.
- **Impact**: live crash-recovery needs no marker at all; massive recovery
  replays up to two batches (pipelined, a batch's Stage B runs beside the next
  one's Stage A), oldest first, one whose Stage A committed by its Stage B only.
  The differing transaction granularity explains why massive phases can deadlock
  (Discovery 5) and live cannot.

### 4. With superuser, an initial massive sync turns off fsync AND full_page_writes cluster-wide
- **What**: `disable_wal_safety_for_massive_sync` acts only on an initial sync
  (`DbState.is_initial_sync`, Discovery 2): it saves current values, then
  `ALTER SYSTEM SET fsync='off'` + `full_page_writes='off'` + `pg_reload_conf()`
  on a dedicated admin connection (autocommit - ALTER SYSTEM can't run in a tx);
  gracefully skipped without superuser. Restored in `_prepare_live` (the live
  transition) and by the stop handler `_on_stop_synchronization`
  (`restore_wal_safety_after_massive_sync`, which also resets the attempted flag).
  Justification in-code: an interrupted massive sync leaves an inconsistent DB
  that must be rebuilt anyway.
- **Where**: `hive/db/db_state.py:1082-1150` (gate `:1095-1100`); call sites `hive/indexer/sync.py:322,401,877`.
- **Impact**: these persist in `postgresql.auto.conf` across PG restarts - hence
  the restore in the stop handler (`sync.py:873-878`). Operationally:
  an initial hivemind massive sync with superuser affects EVERY database in the
  cluster's crash durability, not just hivemind's tables.

### 5. Two deadlock regimes, two remedies
- **What**: (a) *Cross-app DDL*: dropping/restoring FKs and indexes needs table
  locks (AccessExclusiveLock to drop them) while other HAF apps (proxy-whitelist,
  block explorer) hold read locks - `_retry_ddl` makes up to 5 attempts with
  a growing pause (1 s x attempt), safe because HAF's save/drop/restore functions are idempotent; each FK
  drop or restore also waits at most 5 s for its locks (`SET lock_timeout`) and is
  tried again 2 s after each timeout until it gets them (since 1.28.12; at 1.28.11 after a growing
  backoff, 2 s per attempt, at most 30 s), each timeout logged with the backends that
  kept it waiting (below, "Lock blockers"). (b) *Intra-batch*: Stage
  B's lanes (votes then payouts, reblogs, follows, post tags) run on separate
  connections; the four functions that UPDATE `hive_accounts` (follows,
  account_updates, lastread, post_counts) are deliberately serialized -
  account_updates, lastread and post_counts run in one transaction AFTER all lanes.
  A deadlock (PostgreSQL 40P01) is retried, up to 3 attempts, by the wrapper of
  what hit it, never the whole batch: `_retry_deadlocks` around each Stage A phase
  after the load, the reblogs/follows/tags lanes, the rshares update and the
  account updates; `_run_parallel_sql` around a whole set of partitions (votes,
  payouts, posts) or of notification flushes. The two stages'
  `hive_posts` writers lock their rows in id order (posts phase Step 0,
  `update_posts_rshares`, payouts, community phase 2), and pipelined payouts skip
  the rows the next batch's posts phase holds, leaving them in `_deferred_payouts`
  for the next Stage B.
- **Lock blockers** (since 1.28.12): while a statement under `lock_timeout` runs longer than
  a second, a second connection reads `pg_blocking_pids()` every second
  (`hive/db/lock_blockers.py:24-38,69-109`). The warning after a timeout names the last
  blockers seen: pid, application name, role, the lock held or queued ahead and the object,
  then the state, transaction start and query where they are visible; for a session of
  another role that takes `pg_read_all_stats`, which hivemind's role does not have (code
  comment, `lock_blockers.py:22-23`). The compaction of `hive_posts` in live sync logs the
  same way.
- **Where**: `hive/db/db_state.py:173-181,301-328,1245-1304` (a);
  `hive/indexer/blocks.py:625-764` (b), retry helpers `blocks.py:891-905,1326-1367`;
  id-order locks `hive/db/sql_scripts/massive_sync.sql:2217-2241,1954-1977,4561-4584`,
  `hive/db/sql_scripts/update_posts_rshares.sql:15-48`.
- **Impact**: a lane that committed is not run again - a reblogs task must not, as
  "its reblog inserts would draw hive_reblogs ids again" (`blocks.py:659-661`) -
  while a payout or vote partition run again changes nothing
  (`massive_sync.sql:2068-2073`; `blocks.py:1209-1212`): the same idempotency that
  crash replay depends on.

### 6. Finalization starts the BM25 build first and commits its completion marker last
- **What**: `ensure_finalize_massive_sync` (on any gap): COMMIT; apply the payouts a
  pipelined Stage B deferred; RESET `hive_post_data`'s autovacuum options;
  `is_initial_massive` = gap > 2,000,000; start the BM25 build on a thread of its
  own when the index is missing (section 7); on the initial path vacuum every table
  (section 7) with `prepare_posts_children` beside it, else order a deferred
  `hive_votes`. Then `_finish_all_tables`: (1) "Part 0" in parallel - deferred
  `hive_votes` indexes, feed cache fill, one `hive_posts` task (initial:
  `recalculate_posts_votes_and_children` over post-id ranges on
  `--finalization-workers` connections, default 4, 4 ranges each - vote aggregates
  and `children` in one pass - then `propagate_all_muted_parents` from the
  descendants `prepare_posts_children` collected; then, once the BM25 build has
  ended, the deferred `hive_posts` index restore and ANALYZE; then the `root_id`
  repair, which only fixes root posts written with the former `root_id = 0`
  placeholder), on the initial path payout matview + community rank, on a catch-up
  the ranged backfill `flush_vote_notifications_for_blocks(last_completed + 1,
  head)`; a failed BM25 build fails finalization after Part 0; (2) "Part 1"
  (initial only) - `clear_muted_notifications` +
  `flush_vote_notifications_for_blocks(1, head)`; (3) on the initial path, for a
  sync that started from the seed, or when a rescore is pending: an UPDATE of
  `hive_notification_cache.score` for type_ids 11-16
  (subscribe/reply/reply_comment/reblog/follow/mention) from reptracker's
  reputations using `score = (GREATEST(log10(|rep|) - 9, 0) * sign * 7.5 + 25)::INT`
  (25 without a reputation row), then a DELETE of those rows scoring <= 0 - or
  its deferral to live sync (Discovery 7); (4) the completion marker in ONE
  transaction: a catch-up's ranged children-count delta from `last_completed + 1`,
  the root_id sanity check (a root post other than post 0 with `root_id = 0` ->
  RuntimeError), the catch-up context stages, `hive_posts_compaction_owed`
  (initial), `update_last_completed_block`. A shutdown request stops it at task
  boundaries before the marker; a failing task cancels the queued ones and waits
  for the running ones before re-raising.
- **Where**: `hive/db/db_state.py:2508-2559` (entry), parts `db_state.py:2166-2291`,
  recompute `db_state.py:1646-1720`, `hive_posts` task `db_state.py:1442-1514`,
  BM25 `db_state.py:986-1002`, rescore `db_state.py:2033-2096`, marker
  `db_state.py:1759-1821`, task pool `db_state.py:2114-2144`.
- **Impact**: the fills are where every "deferred during massive" promise is
  kept; each deferral (vote aggregates, children, muted parents, vote
  notifications) exists because the needed index or data (payouts, final
  reputation) was missing mid-sync. The marker is the last write, so an
  interrupted finalization runs again with the same range at the next start
  (`db_state.py:2146-2164`).

### 7. Notification flush policy differs by kind and mode
- **What**: massive batches flush post/follow/reblog notifications in parallel in
  Stage B, once the follows and reblogs lanes have committed, but only for blocks
  inside a 90-day window (`block_before_irreversible('90 days')`, taken per batch;
  1.28.6 cached it once). While HAF is not instance-ready and its irreversible
  block is at least 90 days old, that block is the irreversible block itself, so no
  batch up to it builds any (comment `head_block_time.sql:21-27`). Vote notifications
  are never flushed per-batch - their score needs payout data that arrives up to 7
  days later - so they run once at finalization. While a first sync's batches
  run (no finalization completed yet), or a rescore is pending, the post, follow,
  reblog, subscribe and mention writers keep the reputation-scored rows whatever
  their score (`reputation_notification_cut_deferred`; `massive_sync.sql:4900,4971,5037`,
  `community.sql:47`, `hive_post_operations.sql:974`);
  the rescore then applies the score > 0 cut (Discovery 6). Live sync flushes all
  four kinds inline per range, then `prune_notification_cache` keeps the table
  bounded.
- **Where**: `hive/indexer/blocks.py:672-715,818-842` (massive; window at `:681`),
  `blocks.py:1115-1119` (live), pruning `blocks.py:1396`, deferral rationale
  `hive/db/db_state.py:1833-1839`; flush functions
  `hive/db/sql_scripts/massive_sync.sql:4817-5084`; cut deferral
  `hive/db/sql_scripts/reputation_notification_scores.sql:14-27`.
- **Impact**: the README/CLAUDE.md operational rule that reputation_tracker be
  synced *before* hivemind finishes massive sync decides the scores at 1.28.12 only
  when no reptracker block processor runs: finalization then rescores from the
  reputations as they are, with a warning. When one runs (seen through HAF's app
  lock) and reptracker's context is behind hivemind's block, finalization writes
  `_reputation_rescore_pending` and goes live, and the transaction of each live
  range runs the rescore once reptracker has reached hivemind's last completed
  block; a `--test-max-block` stop runs a pending rescore itself, waiting for
  reptracker while its block processor runs (`db_state.py:1879-2031`;
  `blocks.py:1071-1073`).

### 8. `Reputations.flush` is dead code at the anchor
- **What**: `hive/indexer/reputations.py:17-22` still contains a `flush()` that
  would call `reptracker_process_blocks` inline, but nothing imports or calls
  `Reputations` anywhere in the tree - reputation processing is fully delegated
  to the separately-running reputation_tracker app.
- **Where**: `hive/indexer/reputations.py` (no callers; verified by grep over
  `hive/`).
- **Impact**: hivemind only *reads* reptracker tables (views, notification
  scores) and *restores its index* after massive sync
  (`hive/db/db_state.py:1041-1048`); it never advances reptracker's state. (The
  wording in part 02, Key Discovery 2, has been corrected accordingly.)

---

## 1. The consume loop and stages (recap + specifics)

Part 01 section 9 has the skeleton (`hive/indexer/sync.py:184-409`). Additional
specifics:

- `SyncHiveDb.__enter__` takes HAF's block-processor locks for `hivemind` and
  `reputation_tracker` on the main connection for the life of the process
  (`hive.acquire_app_block_processor_locks`, `sync.py:82-91`), refuses to start
  (exit 1) while the database's table schema is behind the code
  (`TableSchemaBehindError`, `sync.py:107-111`; `db_state.py:341-344`), and gives the
  context the stages of an initial sync or of a catch-up (section 7; `sync.py:115-116,127-130`).
- `run()` preamble order matters: head date -> terminate stale `hivemind_%`
  backends of the current database -> UNLOGGED-loss check ->
  `ensure_votes_constraints` -> `_replay_crashed_batch` -> skipped-live-block check
  (`sync.py:184-210`); the termination must run before the replay, which opens the
  per-domain connections, and so must the UNLOGGED-loss check (comments `sync.py:188-197`).
  The skipped-live-block check (`_recover_skipped_live_blocks`, `sync.py:483-551`)
  acts when the context is ahead of `last_completed_block_num`, `_batch_queue` is
  empty, the stage is `live` and the gap is at most `--max-batch` (else 1000)
  blocks: it logs a warning and rewinds the context to the last completed block
  (`hive.app_set_current_block_num`, detaching and re-attaching an attached
  context); a failure is logged and startup continues.
- `hive.app_next_iteration` is called with `_limit` = `--test-max-block`,
  `_override_max_batch` = `--max-batch` (NULL when unset) and `_wait => FALSE`
  (`sync.py:736-765`); the psycopg2 result is parsed with `ast.literal_eval`. An
  empty range returns at once: the `wait_for_haf` stage only logs a transition, and
  the loop rolls the empty iteration back and, in `live`, LISTENs on
  `haf_new_block` / `haf_new_irreversible` and waits on the socket up to 15 s, else
  sleeps 0.5 s (`sync.py:279-290,767-786`; HAF side: HAF KB `reference/haf/apps.md`,
  section "Key behaviors").
- In the two massive stages the range is INSERTed into `_batch_queue` and committed
  with the context advance before the batch runs; in `live` nothing is committed
  there, as the range's work runs in that transaction (Discovery 3; `sync.py:292-316`).
- Stage names come from `hive.get_current_stage_name('hivemind_app')`
  (`sync.py:274`); unknown names abort with AssertionError after a controlled
  stop (`sync.py:365-367`).
- `--test-max-block` termination goes through the FULL finalize path: Stage B
  drained (a failed one stops without finalizing), indexes restored,
  `ensure_finalize_massive_sync`, a vacuum of an ordered `hive_votes`, a pending
  reputation rescore, then stop (`sync.py:718-732`) - which is why CI test DBs are
  query-ready at exit (part 01, section "11. Build & CI").
- Live-transition housekeeping: entering `live` the loop waits for the massive
  thread, drains Stage B and closes the prefetch (`_leave_massive_sync`); the first
  live iteration, or one whose context is ahead of the last completed block, then
  runs `_prepare_live`: ROLLBACK of the pending context advance (the range is taken
  again), synchronous_commit on, the Stage B handoff names made views, indexes
  re-enabled (an initial sync defers some to finalization, section 7), WAL settings
  restored, admin connection closed, `ensure_finalize_massive_sync`, FKs restored,
  the visibility watch started (`sync.py:349-409`). The first live range reopens
  domain connections in shared mode after a connection-stability wait (issues
  #207 and #343) (`sync.py:817-831,1108-1128`). With HAF's early block processing
  (hivemind opts its context in with `hive.app_context_set_early_block_processing`
  when HAF has it, `hive/indexer/hive_db/haf_functions.py:122-142`), HAF can hand
  out the `live` stage while it still restores its indexes
  (`hive.is_instance_ready()` false): finalization then runs at once, on an empty
  iteration too, and live block processing waits (ROLLBACK, a check every 10 s)
  until `hive.is_instance_ready()` holds (`sync.py:279-288,788-815`; HAF KB part
  03, section "4. The stages state machine").

## 2. Connection topology

- Base connection + per-purpose clones, all named `hivemind_<name>`
  (`application_name`, `hive/db/adapter.py:154`), each with `synchronize_seqscans =
  off` (`adapter.py:157-163`) - the names are what the stale-backend terminator and
  the leak assertions match on, in the current database, on a fresh
  `pg_stat_activity` snapshot, leaving out the visibility watch's connections
  (`sync.py:1021-1106`).
- **Massive mode**: `Blocks.setup_own_db_access` opens a `massive_instance` clone
  (the "common block processing db", Stage A's), when pipelined a
  `stage_b_instance` clone and a `LockWaits` sampler, plus 15 per-domain clones
  (PostDataCache, Votes, Follow, Posts, Payouts, PostPartitions, Reblog, Notify,
  Accounts, Mentions, NotificationCache + 4 notification-kind holders) and
  `workers - 1` more for each of Votes, Payouts and PostPartitions
  (`--massive-vote-workers`, `--massive-payout-workers`, `--massive-post-workers`,
  default 4) (`hive/indexer/blocks.py:163-189`;
  `hive/indexer/db_adapter_holder.py:27-32,63-92,100-104`); the sync adds an
  `OpsPrefetch` clone at its first massive batch (`sync.py:838-842`).
- **Live mode**: `DbLiveContextHolder.is_live_context()` makes every domain class
  share the MAIN connection, with no worker clones, and `beginTx`/`commitTx` become
  no-ops (`db_adapter_holder.py:27-32,44-54,100-104`) - that is how `PostDataCache.flush()` lands
  inside the live block's wrapping transaction (`blocks.py:1111-1113`).
- `DbState.admin_db()` is a lazily-created clone for ALTER SYSTEM, closed when
  entering live and on every stop (`db_state.py:458-474`; `sync.py:402,902`).
- `Db.necessary_connections` is 17; `Db.set_max_connections` reads the server's
  `max_connections` and logs it at INFO, also when it is lower, without refusing to start
  (`hive/db/adapter.py:104,118-130`).

## 3. The massive batch pipeline (`Blocks.process_multi_sql`, `process_multi_sql_pipelined`)

`hive/indexer/blocks.py:267-389,536-764`; each batch logs a `[PHASE-SUMMARY]` line,
and pipelined each stage also a `[STAGE-TIMING]` line. A batch is Stage A (phases
1-3a, `_run_stage_a`, on the `massive_instance` connection; its last transaction
sets `_batch_queue.stage_a_applied`) and Stage B (phases 4-7, `_run_stage_b`). With
`--massive-sync-pipelined` (env `MASSIVE_SYNC_PIPELINED`, default true)
`process_multi_sql_pipelined` runs Stage A on the massive thread, waits for the
previous batch's Stage B, applies the payouts that Stage B deferred, hands the batch
off (`hand_off_to_stage_b`: `_ops_staging` trades names with `_ops_staging_b`; the
posts phase's results, deleted posts and post tags are copied into their `_b`
tables, `massive_sync.sql:629-663`) and submits Stage B to a one-thread pool on its
own connection (`stage_b_instance`), which deletes the batch's `_batch_queue` row
once everything has committed; the main loop then takes the next range and that
batch's Stage A runs beside the Stage B, so `_batch_queue` holds up to two rows.
With `=false`, `process_multi_sql` runs Stage B right after Stage A, the `_b` names
are views of Stage A's tables (`set_stage_b_handoff`, `massive_sync.sql:569-621`)
and the main loop deletes the queue row (`sync.py:664-677`). Leaving massive sync,
the switch to MASSIVE_WITH_INDEXES and every stop first drain Stage B; a failed
Stage B stops the sync (section 6).

| Phase | Stage, tx | SQL / work | Notes |
|-------|-----------|-----------|-------|
| 1 load | A, own | the prefetched rows (`take_prefetched_ops_staging` when pipelined, else `load_ops_staging_from_prefetch`), or `load_ops_staging(first,last)` | Discovery 1; the next range's prefetch starts after this commit |
| 2 accounts+community-state | A, own | `process_accounts_from_staging(cs)`; `process_community_from_staging(cs, 1)` | `cs` = `--community-start-block` |
| 3 posts | A | one post worker: `process_posts_from_staging(cs)` + `save_batch_post_results`, one tx; more (`--massive-post-workers`, default 4): in partitions on the `PostPartitions` connections | section 5; `posts_applied` marker |
| 3a community post-ops | A, own | `process_community_from_staging(cs, 2)` + the `stage_a_applied` marker | the community call skipped before community start; muted-parent propagation deferred to the finalization of a sync over more than 2,000,000 blocks (`db_state.py:1483-1485`; recursive CTE would seq-scan without the parent_id index; comment `blocks.py:599-605`) |
| 4 lanes | B, each on its own connections | votes lane: votes (`prepare_votes_partition` / `draw_vote_ids` / `upsert_votes_partition` on `--massive-vote-workers` connections, default 4; `process_votes_from_staging` with one), then `update_posts_rshares(post_ids)` for the batch's voted posts, then payouts (`process_payouts_from_staging` partitions on `--massive-payout-workers` connections, default 4); reblogs; follows; post tags | rshares update ONLY when indexes enabled, i.e. `MASSIVE_WITH_INDEXES` catch-up (`blocks.py:784-807`); deadlocks: Discovery 5 |
| 3b body merge | B thread | `_process_post_results_for_cache` | beside the lanes; section 5; skipped when `post_data_applied` |
| 5 flush | B thread, PostDataCache conn | `PostDataCache.flush(...)` | beside the lanes; mentions only for blocks after the 90-day block; `post_data_applied` marker |
| 6 notifications | B, 3 conns | `flush_{post,follow,reblog}_notifications_for_blocks` | after the follows and reblogs lanes commit; 90-day window; votes deferred (Discovery 7) |
| 4b serialized | B, one tx | `process_account_updates_from_staging`; `process_lastread_from_staging`; `process_post_counts_from_staging` | after all lanes - all UPDATE `hive_accounts`, as follows does (`blocks.py:665-670,722-739`) |
| 7 boundary vacuum | B | `DbState.run_boundary_vacuums` | section 7; then a staging reset when due |

`_last_safe_cashout_block` (passed to the votes and payouts functions; only the
payouts read it, taking a type-72 op's `pending_payout` and `total_vote_weight` only
from blocks after it, `massive_sync.sql:1878-1879`) = 0 while LIB is below HF17's
block 10629455 - pre-HF17 posts "could stay unpaid forever" - else
`block_before_irreversible('7 days')`: LIB - 201600, or LIB itself while HAF is not
instance-ready and the LIB block is at least 7 days old (`blocks.py:251-265`;
`head_block_time.sql:28-44`; HF17 cashout unification: hive-core KB
`reference/hardforks.md`). Pipelined, each Stage B keeps its own batch's value
(`blocks.py:334-335`).

## 4. The live pipeline (`Blocks.process_live_block_sql`)

Same functions, sequential, in one transaction, the one `app_next_iteration` left
open (`blocks.py:1047-1135`): pending reputation rescore (Discovery 7) -> load ->
accounts -> community(1) -> posts (waves) -> post tags -> body merge -> votes ->
immediate `update_posts_rshares` (API needs current values) -> reblogs -> follows
-> account_updates -> lastread -> post counts -> payouts -> community(2) ->
PostDataCache flush (mentions of every block) -> all four notification flushes ->
`on_live_blocks_processed` -> periodic actions -> staging reset when due -> COMMIT.

`on_live_blocks_processed` (`blocks.py:1383-1402`): `update_hive_posts_children_count`,
`update_hive_posts_root_id`, `update_feed_cache`, `update_last_completed_block`,
`prune_notification_cache` - per range, every iteration. Periodic extras
(`blocks.py:1369-1381`): every 1200 blocks (1 h) refresh `payout_stats_view` +
`Mentions.refresh()`; every other multiple of 200 blocks (10 min)
`update_communities_posts_and_rank`.

## 5. The posts wave algorithm and the Python remnant

With one post worker, and in live sync, the phase is `process_posts_from_staging`
(`hive/db/sql_scripts/massive_sync.sql:2461-2547`), which returns `post_staging_result`
(type at `massive_sync.sql:2190-2205`) and works in steps: lock, in id order, the live rows the
batch's comment, delete and comment_options ops update (Step 0, `massive_sync.sql:2217-2241`);
collect "ineffective delete" keys (op 73); stage comment ops with an `is_first` flag per
(author, permlink); reserve one post id per comment op from the LOGGED
`_post_id_slots` - "A post's id is then its op's rank among all comment ops of the
chain, whatever the batches were", so a replay reserves the same ids
(`massive_sync.sql:2160-2186`); then **wave-based resolution** - "each wave resolves one
level of parent-child dependency" (`massive_sync.sql:2500-2501`), so replies created in the same
batch as their parents insert in dependency order; delete/re-create cycles are
tracked via the original staging id (`_comment_staging.staging_id`,
`massive_sync.sql:205`), their ops replayed in chain order by Step 7b as chosen in
`_replay_pairs` / `_comment_staging.is_replayed` (`massive_sync.sql:2357-2399`). With more
post workers massive sync runs the phase in partitions, each step committed before
the next (comment `massive_sync.sql:3081-3112`): the rows are resolved "in one pass over the
batch's comment trees instead of a statement per depth" (`massive_sync.sql:3368-3374`), each
partition applied on its own connection and recorded in `_batch_post_partitions`;
while `hive_posts`' foreign key to itself is in place (a catch-up that keeps the
FKs, section 7) one partition takes the batch (`massive_sync.sql:3242-3250`). In massive
sync, either way the results commit with `posts_applied` (`save_batch_post_results`,
`massive_sync.sql:3741-3768`); post tags, `hive_accounts.post_count` and the removal of the
deleted posts' reblogs and feed rows are left to Stage B (part 04). Live sync runs
`process_posts_from_staging` without `save_batch_post_results` and has no Stage B
(`blocks.py:1083-1107`).

The ONLY Python left in block processing is body reconstruction
(`blocks.py:277-278` "Only PostDataCache body merging remains in Python"):
`_process_post_results_for_cache` stores full title/body/json for new posts and
for edits applies **diff-match-patch** patches to the previous body
(`blocks.py:1165-1199`; `hive/indexer/posts.py:24-50` `patch_apply`; a patch none of whose
hunks applies keeps the stored body, `posts.py:34-39`) - comment
edits on Hive may carry DMP patches instead of full bodies (part 04). The cache
then INSERTs new posts' rows and UPDATEs edited ones in one statement, processes
mentions block by block (massive: only after the 90-day block) and, for a massive
batch, sets `_batch_queue.post_data_applied` in the same transaction
(`hive/indexer/post_data_cache.py:78-196`).

## 6. Crash-safety matrix

| Failure | Detection | Recovery |
|---------|-----------|----------|
| Process dies mid-massive-batch | `_batch_queue` rows exist at startup (up to two, pipelined) | Replay the rows in block order: one with `stage_a_applied` runs its Stage B only (`process_stage_b_of_batch`: operations reloaded from HAF's tables, failing when `hive.app_get_irreversible_block()` is below the batch's last block; posts-phase results restored from `_batch_post_results`), any other the whole batch (`process_multi_sql`); markers skip the committed non-idempotent phases, idempotency guards absorb the rest; each row deleted after its replay (`sync.py:445-481`; `blocks.py:488-534`) |
| Process dies mid-live-range | nothing persisted | The whole range's tx, the HAF context advance included, rolled back; `app_next_iteration` re-serves it (`blocks.py:1051-1057`) |
| Connection lost outside massive sync | psycopg2 `OperationalError` / `InterfaceError` | Reconnect every 5 s until it succeeds or a shutdown is requested, re-take the HAF block-processor locks, resume after the last committed block; in massive sync the error is re-raised, for a restart and the replay (`sync.py:231-242,411-443`) |
| PostgreSQL crash while tables an older hivemind left UNLOGGED remain | context ahead of completed AND one of those tables still UNLOGGED AND seed account id=0 missing | Truncate the core tables and 14 staging and marker tables (of the LOGGED ones not `_post_id_slots`, `_batch_post_tags`, `_batch_post_partitions`; the UNLOGGED ones it leaves out are empty after a crash, as PostgreSQL resets them; `sync.py:598-646`), remove/recreate context, reseed, resync from 0 (`sync.py:553-662`) |
| SIGINT/SIGTERM during massive | `FINISH_SIGNAL_DURING_SYNC` counter | Rollback, wait for the massive thread, drain Stage B, skip index/FK rebuild (batch queue covers replay), restore WAL settings (`sync.py:706-716,873-903`) |
| Exception in the massive thread or in Stage B | the future re-raises in `_wait_for_massive_consume` / `wait_for_stage_b` | First exception recorded, future cleared, so the shutdown path runs with `sigint_during_massive=True`; then `run()` raises `MassiveSyncFailed` and the process exits 1 (`sync.py:251-262,679-704`; `hive/cli.py:58-60`) |
| Deadlock in a Stage A phase, a Stage B lane or a parallel set | psycopg2 `TransactionRollbackError` (40P01) | Up to 3 attempts: a phase or lane reruns its own work; a parallel set reruns every task, those that committed included (Discovery 5; `blocks.py:891-905,1326-1367`) |
| DDL deadlock with other HAF apps | same error class | `_retry_ddl`: up to 5 attempts, a pause of 1 s x attempt between them; FK DDL also under a 5 s `lock_timeout`, tried again 2 s after each timeout without a limit (a growing wait at 1.28.11; `db_state.py:301-328,1245-1304`) |
| Stale connections from a crashed run | `pg_stat_activity` names `hivemind_%` in the current database | `pg_terminate_backend` at startup + post-range leak assertions on names absent from the baseline (`sync.py:1021-1106`) |

Account ids: at 1.28.12 `hive_accounts.id` is HAF's account id; the seed puts the
genesis accounts `miners`, `null`, `temp`, `initminer` at ids 0-3 (their HAF ids, per
the code comment), so the "seed account id=0" above is `miners`, and the `''`
sentinel, the id of "no account", at -1 (at 1.28.6 the sentinel was id 0)
(`hive/db/schema.py:134-169`). A hivemind database created by 1.28.6 cannot be
upgraded in place: the table upgrade refuses a `hive_accounts` that has a `haf_id`
column and any row - "a full resync is required"
(`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`) - and `hive sync`
refuses to start while the table schema is behind (section 1).

Signals: SIGINT/SIGTERM increment an `AtomicCounter`; `can_continue_thread()`
gates every loop iteration; handlers print "PLEASE WAIT... PROCESSING DATA IN
QUEUES" and default handlers are restored before shutdown
(`hive/signals.py:33-76`; `sync.py:76,706-716`). For crash-replay tests,
`--test-pipeline-kill=POINT:BLOCK` (debug) exits with `os._exit(1)` at one of seven
points of the massive batch starting at BLOCK (`blocks.py:61-81,907-913`;
`hive/conf.py:247-263`).

## 7. Stage-support machinery (stages, indexes, FKs, memory, vacuum)

- Stages: at sync start the context's stages are rewritten when they differ
  (`set_synchronization_stages`): an initial sync (Discovery 2) gets
  MASSIVE_WITHOUT_INDEXES (minimum head distance 101 blocks), then live; any other
  sync MASSIVE_WITHOUT_INDEXES (2,000,000), MASSIVE_WITH_INDEXES (101), then live.
  MASSIVE_WITHOUT_INDEXES batches default to 10,000 blocks
  (`--massive-sync-batch-blocks`), MASSIVE_WITH_INDEXES ones are 1,000; the
  completion marker writes the catch-up stages
  (`hive/indexer/hive_db/haf_functions.py:14-44,82-119`; context creation: part 01
  section 8).
- Index drop: single `hive.app_save_and_drop_indexes('hivemind_app')`
  (`db_state.py:523-532`); restore: per-table `hive.app_restore_indexes` across
  the 14 tables of `_TABLES_WITH_REGISTERED_INDEXES` in threads (list at
  `db_state.py:109-124`; `hive_accounts` is listed but has no registered index), **plus
  `reptracker_app.account_reputations`** (`db_state.py:534-553,1013-1059`). On an
  initial sync the `hive_posts` restore waits for finalization's recompute (its
  missing indexes built on `--finalization-workers` connections, then recorded
  through `hive.app_restore_indexes`), and `hive_votes` is first rewritten in post
  order: CLUSTER on `hive_votes_post_id_block_num_rshares_vote_is_effective_idx`
  after dropping its primary key, unique constraint and other batch index, then
  ANALYZE, with the session's maintenance_work_mem raised to
  `--votes-order-maintenance-work-mem` (default 1GB, capped at an eighth of
  shared_buffers) unless the server's is higher; the two constraints are rebuilt as
  unique indexes, then `ADD CONSTRAINT ... USING INDEX`
  (`db_state.py:555-652,823-865,1310-1418`).
- BM25 handled outside HAF registration: dropped only when an initial sync enters
  MASSIVE_WITHOUT_INDEXES, built at the start of finalization when missing and
  pg_search is usable, after a `VACUUM (FREEZE, ANALYZE)` of `hive_post_data`,
  with toast autovacuum off for the build and one retry after a VACUUM on
  `DataCorrupted` (Discovery 6; `db_state.py:1175-1185,897-1002`).
- The tables stay LOGGED through massive sync; `ensure_indexes_are_enabled` first
  SETs LOGGED only the tables an older hivemind left UNLOGGED (`ensure_tables_logged`,
  `hive/db/schema.py:534-602`; `db_state.py:1335-1340`).
- FKs: `hive.app_save_and_drop_foreign_keys` / `app_restore_foreign_keys` over
  the 5 FK tables, each under the 5 s `lock_timeout`, tried again 2 s after a timeout (Discovery 5); in
  MASSIVE_WITH_INDEXES `ensure_fk_for_catch_up` drops them only when at least
  `--catch-up-fk-drop-blocks` (default 50,000) blocks behind
  `GREATEST(irreversible block, estimated hive head)`; nearer, the batches run with
  the FKs and the posts phase in one partition (`db_state.py:1196-1304,1420-1440`;
  `haf_functions.py:47-54`; one partition: `massive_sync.sql:3242-3250`).
- Heavy fill queries run with `SET LOCAL work_mem = total_mem/64 MB` and assert
  the setting took effect and, when run in a transaction of their own, reverted
  (`db_state.py:496-521`).
- Vacuum policy: from the entry into MASSIVE_WITHOUT_INDEXES (`db_state.py:1169-1188`;
  `sync.py:324-326`) autovacuum is off on `hive_post_data` and
  its toast table, and Stage B vacuums it at a batch boundary once its
  `n_dead_tup` reaches 50,000; finalization RESETs the options
  (`db_state.py:203-215,2293-2337`). Before the finalization of a sync over more than
  2,000,000 blocks (`is_initial_massive`, `db_state.py:2521-2523,2545-2553`) every
  `hivemind_app` base table not named `__*` is vacuumed once, at most
  `--vacuum-workers` (default 4) at a time: the 7 tables finalization writes plain
  (VERBOSE, ANALYZE), the others with FREEZE, `hive_post_data` on its own task (or
  in the BM25 build) and a deferred `hive_votes` ordering on its own task; after it
  the 6 written tables other than `hive_posts` get FREEZE
  (`db_state.py:2462-2502,2545-2553`). `hive_posts` is compacted in live sync
  instead: the completion marker sets `hive_state.hive_posts_compaction_owed`, and
  the visibility watch live sync starts first waits for every snapshot older than
  its start (no limit unless `--compaction-horizon-wait`; a check every 15 s), then
  runs `VACUUM (FULL, VERBOSE)` under a 5 s `lock_timeout`, retried after 2 s per attempt
  (at most 30 s), and clears the marker; `--post-live-compaction=false` leaves it owed
  (`db_state.py:160-164,1516-1599`). The watch then vacuums each hivemind table of at least
  1 GiB below 95% all-visible once no snapshot older than its round's target holds
  the xmin horizon, rounds 30 s apart doubling to 300 s, at most 5 vacuum rounds
  (`hive/db/visibility.py:26-28,183-271`). Each table is vacuumed once per pass, and
  a vacuum is skipped after 5 failed connection attempts (`db_state.py:2339-2402`).

## 8. Mock-data tooling (test-only)

`mocker` (console script, part 01) is a separate CLI: it requires an existing
replayed HAF DB (aborts if `hafd.blocks` is empty -
`hive/indexer/mocking/populate_haf_with_mocked_data.py:97-107`), loads JSON mock
files (`MOCK_BLOCK_DATA_PATH` / `MOCK_VOPS_DATA_PATH`, same env vars the sync
loop also accepts, `hive/conf.py:290-302`) and appends mock blocks/vops
continuing after the DB head (`mock_block.py` `BlockMock`/`BlockMockAfterDb`,
providers in `mock_block_provider.py`/`mock_vops_provider.py`). The container
path is `setup --add-mocks="true"` -> `ci/add-mocks-to-db.sh` (part 01 section 6.1).
Mock content itself (what ops the files inject for tests) is out of scope here.

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Massive batch pipeline | hive/indexer/blocks.py | 267-389,536-764 | Stage A/B, pipelining, lanes, deadlock retry, 90-day window |
| Stage B thread, handoff, Stage B replay | hive/indexer/blocks.py | 391-534 | Stage B task deletes its queue row; process_stage_b_of_batch |
| Posts phase dispatch | hive/indexer/blocks.py | 915-1045 | One tx vs partitions; replay reuse |
| Live pipeline (atomic) | hive/indexer/blocks.py | 1047-1135 | One tx per range, context advance included; inline rshares + notifications |
| Live post-processing | hive/indexer/blocks.py | 1369-1402 | children/root_id/feed/completed/prune + periodic 1200/200 |
| Body merge (Python remnant) | hive/indexer/blocks.py | 1165-1199 | New vs DMP-patched edits |
| DMP patch apply | hive/indexer/posts.py | 24-50 | diff-match-patch body reconstruction; no hunk applied keeps the body |
| PostDataCache flush | hive/indexer/post_data_cache.py | 78-196 | INSERT/UPDATE hive_post_data; mentions per block; post_data_applied |
| Counters (imported/completed) | hive/indexer/blocks.py | 216-238 | HAF context vs hive_state |
| Safe-cashout threshold | hive/indexer/blocks.py | 251-265 | 0 before HF17 block 10629455, else block_before_irreversible('7 days') |
| Ops prefetch | hive/indexer/ops_prefetch.py | 119-218 | Next batch's operations, own thread and connection |
| Staging load + op filter | hive/db/sql_scripts/massive_sync.sql | 708-747 | 17 op types; custom_json_type_id filter; date semantics |
| Prefetch SQL | hive/db/sql_scripts/massive_sync.sql | 749-1095 | Operation stage or hafd.operations; take or copy into _ops_staging |
| Replay markers + LOGGED side tables | hive/db/sql_scripts/massive_sync.sql | 11-171 | _batch_queue markers; _post_id_slots ... _deferred_payouts |
| Staging resets + Stage B handoff | hive/db/sql_scripts/massive_sync.sql | 505-663 | reset_*staging_tables; set_stage_b_handoff; hand_off_to_stage_b |
| Posts wave algorithm | hive/db/sql_scripts/massive_sync.sql | 2156-3079 | post_staging_result; id reservation; waves; chain-order replay |
| Posts phase in partitions | hive/db/sql_scripts/massive_sync.sql | 3081-3805 | One-pass resolution; partition markers; results save/restore |
| Notification flush fns | hive/db/sql_scripts/massive_sync.sql | 4817-5084 | vote/post/follow/reblog + reputation_score |
| Muted-parent propagation | hive/db/sql_scripts/massive_sync.sql | 4683-4769 | Batch fn (deferred) + propagate_all_muted_parents |
| Rescore marker + cut deferral | hive/db/sql_scripts/reputation_notification_scores.sql | 1-27 | _reputation_rescore_pending; reputation_notification_cut_deferred |
| update_last_completed_block | hive/db/sql_scripts/update_hive_blocks_consistency_flag.sql | 2-14 | Advances hive_state |
| get_head_state | hive/db/sql_scripts/utility_functions.sql | 77-102 | context_data_view + blocks_view |
| Block cutoffs | hive/db/sql_scripts/head_block_time.sql | 21-44 | block_before_irreversible, incl. while HAF is not instance-ready |
| Consume loop | hive/indexer/sync.py | 184-409 | Stages, batch queue, transitions (part 01 recap) |
| Reconnect | hive/indexer/sync.py | 231-242,411-443 | Outside massive sync |
| Crash replay | hive/indexer/sync.py | 445-481 | _batch_queue rows in block order; Stage-B-only replay |
| Skipped live block check | hive/indexer/sync.py | 483-551 | Context rewind at startup |
| UNLOGGED-loss recovery | hive/indexer/sync.py | 553-662 | Detect + full reset (UNLOGGED leftovers only) |
| Connection hygiene | hive/indexer/sync.py | 1021-1128 | Terminate stale (current database); leak assertions; stability wait |
| Context stages | hive/indexer/hive_db/haf_functions.py | 14-119 | Initial vs catch-up stages; batch sizes |
| DDL deadlock retry | hive/db/db_state.py | 301-328 | Cross-app lock contention |
| Index drop/restore | hive/db/db_state.py | 523-553,1004-1059 | HAF-managed + reptracker index restore |
| hive_votes ordering | hive/db/db_state.py | 555-895 | CLUSTER by post; constraints and index rebuilds |
| WAL toggling | hive/db/db_state.py | 1082-1150 | ALTER SYSTEM fsync/full_page_writes (initial sync) |
| Index/FK ensure fns | hive/db/db_state.py | 1168-1440 | Deferred restore, LOGGED leftovers, FK lock_timeout, catch-up FK rule |
| Fills orchestration | hive/db/db_state.py | 2166-2291 | Part 0/1, rescore, completion marker last |
| Lock waits | hive/db/lock_blockers.py | 24-109 | Who holds a lock an FK change or the compaction waits for (since 1.28.12) |
| Finish helpers | hive/db/db_state.py | 1442-2096 | hive_posts task/recompute/compaction, feed/payout/communities/muted, marker, vote-notifs, rescore |
| Finalize trigger + vacuum | hive/db/db_state.py | 2293-2559 | Boundary vacuums; vacuum passes; visibility watch; is_initial_massive |
| Visibility watch | hive/db/visibility.py | 183-271 | Owed hive_posts compaction, then all-visible vacuums |
| Signals | hive/signals.py | 33-76 | AtomicCounters, graceful handlers |
| Adapter holder / live sharing | hive/indexer/db_adapter_holder.py | 8-118 | Shared-conn live mode; massive_instance; stage_b_instance; worker clones |
| Dead code: inline reptracker | hive/indexer/reputations.py | 13-22 | flush() has no callers |
| Mocker entry | hive/indexer/mocking/populate_haf_with_mocked_data.py | 97-107 | Requires replayed HAF; appends mocks |

## Cross-references to existing parts

- **Part 01** sections 8-9: context/stages creation, the loop skeleton, batch
  queue atomicity comment, healthcheck marker.
- **Part 02**: staging DDL (section 2), `_batch_queue` LOGGED rationale,
  registered-index list, UNLOGGED leftovers, `__post_children`,
  `payout_stats_view`, notification snowflake + `NotifyType` (11-16 = the
  reputation-scored kinds). Part 02's Key Discovery 2 wording on
  `Reputations.flush` is corrected by Discovery 8 here.
- **HAF KB part 03**: `app_next_iteration`, stages, early block processing and
  `hive.is_instance_ready()` (section "4. The stages state machine"),
  `app_save_and_drop_indexes`, `app_save_and_drop_foreign_keys`, context views;
  `_wait` and the block notifications (`reference/haf/apps.md`, section "Key
  behaviors"); the shared operation stage (`reference/haf/schema.md`, section
  "Context registry").
- **hive-core KB**: HF17 (block 10629455) cashout unification
  (`reference/hardforks.md`); op type ids for the staging filter (part 04 will
  map all 17); payout virtual ops (`reference/operations.md`).

## Open Questions (for later parts)

- Part 04: map the 17 staged op_type_ids to protocol operations and their
  handlers (`process_accounts_from_staging`, `process_community_op`,
  vote/payout SQL, follow ops incl. `_follow_notification_events` consumers);
  `legacy_amount`/`sbd_amount` JSONB asset parsing
  (`massive_sync.sql:2088-2146`); the ineffective-delete (op 73) semantics;
  community op validation helpers (`_validate_json_keys` etc.,
  `massive_sync.sql:3885-3954`).
- Part 04/07: `prune_notification_cache` retention math and
  `clear_muted_notifications` semantics.
- Upstream-worthy observations: `Reputations.flush` dead code; the double
  `VACUUM` of 1.28.6's `vacuum_table` is gone since 1.28.10 - each table is
  vacuumed once per pass (`db_state.py:2352-2356`);
  `hafapp_api.sql`'s legacy block-provider functions (`get_ops_for_hivemind`,
  `get_ops_for_hivemind_v2`, `get_blocks_and_ops_for_hivemind_v2`,
  `get_block_dates_for_hivemind`; `hafapp_api.sql:10-43,591-731`) are superseded
  by `load_ops_staging` and have no callers in either the Python tree or the SQL
  scripts (verified by grep) - only `process_follows_for_blocks` (`hafapp_api.sql:130`)
  and the two helpers it calls (`record_mute_reset`, `record_batch_mute_changes`,
  `hafapp_api.sql:51,75`) are live in that file.
- [inferred from the code, not run] An initial sync whose gap at finalization is
  at most 2,000,000 blocks (a chain that short, e.g. a testnet) runs only
  MASSIVE_WITHOUT_INDEXES batches, which update no vote aggregates
  (`blocks.py:791`), and then finalizes on the catch-up path, which recomputes
  none (`db_state.py:1483-1485,2521-2523`): the vote aggregates of the posts voted
  during those batches would stay as the batches left them until a later vote on the
  post makes live sync's `update_posts_rshares` recompute them from all its votes
  (`blocks.py:1092-1101`; `update_posts_rshares.sql:19-59`).
