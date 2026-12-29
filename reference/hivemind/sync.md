# Hivemind: Sync Internals (cheat sheet)

Anchor `1.28.12` (`d280197685`). Depth: findings part 03.
Python: `hive/indexer/sync.py`, `hive/indexer/blocks.py`, `hive/db/db_state.py`,
`hive/indexer/ops_prefetch.py`, `hive/db/visibility.py`; SQL: `massive_sync.sql`.

## The two counters

| Counter | Source | Advanced |
|---------|--------|----------|
| last **imported** | HAF context head (`hive.app_get_current_block_num`) | by `app_next_iteration`; committed with the `_batch_queue` insert before a massive batch runs, with the range's work in live |
| last **completed** | `hive_state.last_completed_block_num` | `update_last_completed_block` - per live range (in-tx) / at massive finalization (the last write of its completion-marker tx) |

Gap => finalization pending; gap > 2,000,000 (`MASSIVE_WITHOUT_INDEXES_THRESHOLD_BLOCKS`;
201,600 at 1.28.6) => `is_initial_massive` (the full finalization path); gap + a table
an older hivemind left UNLOGGED + seed account id=0 missing => UNLOGGED data loss (full
reset + resync from 0). Initial sync (`DbState.is_initial_sync`) = `last_completed_block_num`
at most its seed 1: only it turns WAL safety off, drops BM25 and orders `hive_votes`,
and its context stages skip MASSIVE_WITH_INDEXES (part 03 section 7).
`hive_accounts.id` is HAF's account id: `''`, the id of "no account", is -1 (0 at
1.28.6), seed id 0 is `miners`; a 1.28.6 database cannot be upgraded in place ("a full
resync is required"; part 02, sections "1.3 Accounts" and "7. Upgrade machinery").

## Massive batch pipeline (`Blocks.process_multi_sql` / `process_multi_sql_pipelined`, phase-per-tx)

Stage A = rows 1-3a (`massive_instance` conn; its last tx sets
`_batch_queue.stage_a_applied`), Stage B = the rest. Pipelined by default
(`--massive-sync-pipelined`, env `MASSIVE_SYNC_PIPELINED`; `=false` runs Stage B right
after Stage A): a batch's Stage B runs on its own thread and conn beside the next
batch's Stage A, so `_batch_queue` holds up to 2 rows (Stage B deletes its own).

| # | Phase | SQL |
|---|-------|-----|
| 1 | load (A) | the batch's rows `OpsPrefetch` (own thread + conn) loaded while the previous batch ran, if they cover it; else `load_ops_staging(first,last)` - one `operations_view` scan (filter: see operations.md) |
| 2 | accounts + community state (A) | `process_accounts_from_staging`, `process_community_from_staging(cs, 1)` |
| 3 | posts (A) | one post worker: `process_posts_from_staging` (waves); `--massive-post-workers` (default 4): partitions on their own conns, replies in one recursive pass (one partition while hive_posts' FK to itself is in place); `save_batch_post_results` sets `posts_applied` -> rows for Python body merge |
| 3a | community post-ops (A) | `process_community_from_staging(cs, 2)` (skipped pre-community) + `stage_a_applied`; muted-parent propagation deferred to an initial-massive finalization |
| 4 | lanes (B, own conns) | votes (`--massive-vote-workers`, default 4) -> `update_posts_rshares` of the voted posts (only when indexes are enabled: MASSIVE_WITH_INDEXES catch-up) -> payouts (`--massive-payout-workers`, default 4); reblogs; follows; post tags - deadlock retry per lane, 3 attempts |
| 3b+5 | body merge + flush (B thread) | Python DMP body merge, `PostDataCache.flush()` -> hive_post_data (mentions only after the 90-day block; sets `post_data_applied`) - beside the lanes |
| 6 | notifications (B, 3 conns) | post/follow/reblog flushes once the follows + reblogs lanes commit - only within 90-day window; VOTE notifications deferred to fills |
| 4b | serialized (B, one tx) | account_updates, lastread, post_counts after all lanes (all hive_accounts UPDATE writers serialized) |
| 7 | boundary vacuum (B) | `hive_post_data` once its dead tuples reach 50,000 (its autovacuum: below); then staging reset when due |

`_last_safe_cashout_block` (votes and payouts get it, only the payouts read it) = 0 while
LIB < HF17 block 10629455, else `block_before_irreversible('7 days')`: LIB - 201600, or
LIB itself while `hive.is_instance_ready()` is false (HAF early block processing; with
pruning on, true once HAF has events: HAF KB part 03, section "4. The stages state machine") and the LIB block
is >= 7 days old. The 90-day block comes from the same function. Pipelined, each Stage B
keeps its own batch's value.

## Live pipeline (`Blocks.process_live_block_sql`)

Same functions, sequential on the shared connection (posts in waves, no worker
conns), **ONE transaction per range**: the one `app_next_iteration` left open, so
the HAF context advance commits with the work (crash = rollback = HAF re-serves
the range). Adds: a pending reputation rescore first, immediate
`update_posts_rshares`, mentions of every block, all 4
notification flushes, then `on_live_blocks_processed`: children count, root_id,
feed cache, `update_last_completed_block`, `prune_notification_cache`.
Periodic: every 1200 blocks (1 h) payout_stats refresh + mentions cleanup;
at the other multiples of 200 blocks (10 min) community rank update. The ONLY
Python left in block processing: diff-match-patch body reconstruction for
comment edits (a patch none of whose hunks applies keeps the stored body).

## Crash-safety matrix

| Failure | Detection | Recovery |
|---------|-----------|----------|
| Death mid-massive-batch | `_batch_queue` rows (LOGGED; up to 2 pipelined) | replay in block order, a `stage_a_applied` row by its Stage B only; per-phase markers skip committed non-idempotent phases, 7 LOGGED side tables keep what a replay cannot rebuild; idempotency guards (vote num_changes/block_num, last_payout_block) |
| Death mid-live-range | - | whole-range tx rolled back, HAF context advance included; same range re-served |
| Connection lost outside massive sync | psycopg2 OperationalError / InterfaceError | reconnect every 5 s, resume after the last committed block (in massive: re-raised; restart + replay) |
| PG crash while tables an older hivemind left UNLOGGED remain | context ahead + such a table still UNLOGGED + seed id=0 missing | truncate the core tables and 14 staging/marker tables (of the LOGGED ones not `_post_id_slots`, `_batch_post_tags`, `_batch_post_partitions`), recreate context, reseed, resync from 0 |
| SIGINT/SIGTERM in massive | signal counters | rollback, drain Stage B, skip index/FK rebuild (batch queue covers), restore WAL settings |
| Exception in the massive thread or Stage B | the future re-raises | stop as on SIGINT, then `MassiveSyncFailed`, exit 1 |
| Deadlock in a Stage A phase / Stage B lane / parallel set | PG 40P01 | up to 3 attempts of what hit it; a parallel set (vote/payout/post partitions, notification flushes) reruns all its tasks |
| Cross-app DDL deadlock | 40P01 during FK/index drop-restore | `_retry_ddl`: up to 5 attempts (other HAF apps hold read locks); FK DDL also under a 5 s `lock_timeout`, tried again 2 s after each timeout until it runs (at 1.28.11 after 2 s x attempt, max 30 s); each timeout logs what held the lock (since 1.28.12) |
| Stale connections | `pg_stat_activity` name `hivemind_%`, current database | terminated at startup; leak-asserted per live range (new names only) |

## Massive-mode switches

- Session: `synchronous_commit = OFF` on the main (root) connection only; the batches
  run on cloned connections, with the server's setting.
- Cluster (superuser, via admin conn), initial sync only: `ALTER SYSTEM SET fsync=off,
  full_page_writes=off` + `pg_reload_conf()` - restored at the live transition and by
  the stop handler (persists in postgresql.auto.conf!). Graceful skip without superuser.
- Indexes: `hive.app_save_and_drop_indexes('hivemind_app')` (all 46); restore
  per-table in threads (the 14 `_TABLES_WITH_REGISTERED_INDEXES`) +
  `reptracker_app.account_reputations`; an initial sync first CLUSTERs `hive_votes` by
  post, and `hive_posts`' restore waits for finalization's recompute. BM25 dropped only when
  an initial sync enters MASSIVE_WITHOUT_INDEXES; built when finalization starts.
- Tables stay LOGGED; any an older hivemind left UNLOGGED are SET LOGGED before the
  index restore (`ensure_tables_logged`).
- FKs (5 tables) dropped in MASSIVE_WITHOUT_INDEXES; MASSIVE_WITH_INDEXES drops them
  only >= `--catch-up-fk-drop-blocks` (default 50,000) behind HAF's head, nearer none
  (with the FKs in place the posts phase runs in one partition).
- `hive_post_data` (+ toast) autovacuum off from the entry into MASSIVE_WITHOUT_INDEXES;
  Stage B's boundary vacuum instead; finalization RESETs it.
- Fill queries run with `SET LOCAL work_mem = total_mem/64`.

## Finalization ("fills", `ensure_finalize_massive_sync` -> `_finish_all_tables`)

Runs on any gap, at the live transition (`_prepare_live`, which first rolls back the
pending context advance) or a `--test-max-block` stop; with HAF early block processing
it can run while HAF restores its indexes, live blocks then waiting for
`hive.is_instance_ready()`. "Initial" = `is_initial_massive`. Entry: COMMIT; apply the
payouts a pipelined Stage B deferred; RESET `hive_post_data` autovacuum; start the
**BM25 build** on its own thread (when missing); initial: the vacuum pass below beside
`prepare_posts_children`, else order a deferred `hive_votes`.
1. **Part 0** (parallel): deferred `hive_votes` indexes; feed cache; one `hive_posts`
   task (initial: `recalculate_posts_votes_and_children` by post-id ranges on
   `--finalization-workers` conns, default 4 - vote aggregates + children in one pass -
   then `propagate_all_muted_parents`; then, after the BM25 build, the deferred
   `hive_posts` index restore; then the root_id repair, which only fixes root posts
   with the former `root_id = 0` placeholder); if initial: payout matview, community
   rank, else `flush_vote_notifications_for_blocks(last_completed + 1, head)`. A failed
   BM25 build fails finalization after Part 0.
2. **Part 1** (initial only): `clear_muted_notifications` +
   `flush_vote_notifications_for_blocks(1, head)`.
3. Reputation rescore (initial, a sync from the seed, or one pending): types 11-16
   from reptracker's values (`(GREATEST(log10|rep|-9,0)*sign*7.5+25)`, 25 without a
   reputation row), then DELETE score <= 0; left to live sync instead while reptracker
   is behind hivemind's block and its block processor runs.
4. Completion marker, ONE tx, the LAST write: catch-up children delta, root_id sanity
   check (-> RuntimeError), catch-up context stages, `hive_posts_compaction_owed`
   (initial), `update_last_completed_block`; an interrupted finalization reruns.
Vacuum (initial): one pass before the fills (`--vacuum-workers`, default 4) - the 7
tables finalization writes plain, the others FREEZE (`hive_votes` ordered instead when
that is pending) - and FREEZE of those 7 but `hive_posts` after them; `hive_posts`'
VACUUM FULL is left owed to live sync's visibility watch. Each table is vacuumed once
per pass (twice at 1.28.6 and 1.28.8).
[inferred from the code, not run] An initial sync over at most 2,000,000 blocks takes
the catch-up path: its batches update no vote aggregates and that path recomputes none.

## Dead code (verified no callers)

`Reputations.flush` (inline reptracker driving), `hafapp_api.sql` legacy block
providers (`get_ops_for_hivemind`, `_v2`, `get_blocks_and_ops_for_hivemind_v2`,
`get_block_dates_for_hivemind`) - only `process_follows_for_blocks` and the two
helpers it calls (`record_mute_reset`, `record_batch_mute_changes`) are live in that file.

## Mocks (test-only)

`mocker` CLI appends mock blocks/vops after an existing replayed HAF head
(requires non-empty `hafd.blocks`); env `MOCK_BLOCK_DATA_PATH`/
`MOCK_VOPS_DATA_PATH`; container path `setup --add-mocks="true"`.
