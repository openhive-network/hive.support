# Hivemind: Schema & Data Model (cheat sheet)

Anchor `1.28.11` (`b3353882bb`, the same commit as 1.28.10). Depth: findings
part 02. All tables in `hivemind_app` unless
noted. DDL: `hive/db/sql_scripts/schema/create_tables.sql`.

## Core tables (23)

Sizes: production magnitudes from 1.28.6 code comments (removed since 1.28.10).

| Table | Key(s) | Holds | Notes |
|-------|--------|-------|-------|
| hive_posts (~83 GB) | PK id SERIAL (since 1.28.10 the posts phase inserts each new post with the id reserved for its comment op); UQ (author_id, permlink_id, **counter_deleted**) | tree (root/parent/depth), moderation flags, payout mirror, sc_trend/sc_hot, muted_reasons bitmask | sentinel id=0; `block_num` moves on edit, `block_num_created` doesn't; `last_payout_block` = payout replay guard |
| hive_post_data (~127 GB) | PK id = posts.id (1:1, NO FK) | title VARCHAR(512), body/json TEXT | BM25 target |
| hive_permlink_data (~27 GB) / hive_category_data / hive_tag_data | UQ text dicts (COLLATE "C") | dictionaries | id 0 = '' sentinels |
| hive_post_tags | 2 indexes, no PK | (post_id, tag_id) | UQ (tag_id, post_id DESC) added in Python |
| hive_replies | no PK; index (parent_author_id, post_id DESC) | (parent_author_id, post_id): every reply, deleted ones too, under the author of the post it replies to | since 1.28.10; added with the reply's row, not removed when the reply is deleted |
| hive_votes (~319 GB) | PK BIGSERIAL; UQ (voter_id, author_id, **permlink_id**) | weight/rshares/vote_percent/num_changes/is_effective | vote identity = protocol triple, not (voter, post) |
| hive_accounts (~748 MB) | PK id = HAF's account id, no default (since 1.28.10; at 1.28.6 an own SERIAL, HAF's id in `haf_id`); UQ name | follower counters, rank, lastread_at, metadata, `post_count` (since 1.28.10: its `counter_deleted = 0` hive_posts rows, kept per batch by `process_post_counts_from_staging`) | NO reputation column; seeds: -1 = '' sentinel and the id of "no account" (0 at 1.28.6), 0-3 = miners/null/temp/initminer (HAF's ids on a mainnet hived build: part 08, Key Discovery 9) |
| follows / muted / blacklisted / follow_muted / follow_blacklisted | PK (follower, following) | the 5 relationship kinds | + following & block_num indexes; since 1.28.10 `follows` also stores `follower_name`, and its following index is (following, follower_name) |
| hive_communities | PK id = community account's hive_accounts.id; UQ name | type_id 1/2/3, settings JSONB, denormalized counters | GIN FT index on title+about |
| hive_roles | PK (account_id, community_id) | role_id, title | roles: -2 muted, 0 guest, 2 member, 4 mod, 6 admin, 8 owner |
| hive_subscriptions | UQ (account_id, community_id) | membership | |
| hive_moderation_log | PK id BIGSERIAL | one row per successful setRole/setUserTitle/mutePost/unmutePost/pinPost/unpinPost/flagPost (`action` 1-7): actor, target account/post, old/new value, notes, block | since 1.28.10; 4 indexes, all HAF-registered; no FK |
| hive_feed_cache | PK (account_id, post_id) | blog feed (own posts + reblogs) | covering (account, created DESC, post DESC) |
| hive_reblogs | UQ (blogger_id, post_id) | reblogs | its indexes NOT HAF-registered |
| hive_mentions | UQ (post_id, account_id, block_num) | @mentions | regex-extracted from bodies by `process_hive_post_mentions`, since 1.28.10 per post and per block it had comment ops in; `block_num` = first block of the mention's last unbroken run (part 04, Derived state (maintenance functions)) |
| hive_notification_cache | PK snowflake BIGINT; UQ (src,dst,type_id,post_id,block_num) | 90-day notification stream | partial (dst, score) index |
| hive_state | single row, NO PK | last_completed_block_num, db_version, version stamps; since 1.28.10 `hive_posts_compaction_owed` (set by the finalization of a massive sync over 2,000,000 blocks, cleared once live sync has run VACUUM FULL on hive_posts, with `--post-live-compaction`, on by default) | git_date type drifts fresh(TS) vs upgraded(TSTZ) |

Bookkeeping: `hive_db_patch_level` (SERIAL level + revision),
`hive_db_vacuum_needed`, `hive_db_data_migration` (upgrade-time),
`deps_saved_ddl` (view-dependency save/restore; created unqualified), and since
1.28.10 `hive_table_schema`: one row, the SHA-256 of the two upgrade scripts,
recorded by setup and by every upgrade. A database whose digest differs, or that
records none (any 1.28.6 one), is behind: `hive sync` refuses it (exit 1) before
reloading the runtime code, `hive build_schema` applies the pending upgrade
(part 02, section 1.7, Bookkeeping).

## Staging tables (massive_sync.sql)

Since 1.28.10 (at 1.28.6: `_batch_queue` + 7 UNLOGGED). **LOGGED** (must
survive a crash): `_batch_queue` (a row per in-flight batch, with per-phase replay
markers), `_post_id_slots`, `_batch_mute_changes`, `_batch_post_results`,
`_batch_deleted_posts`, `_batch_post_tags`, `_batch_post_partitions`,
`_deferred_payouts`, and `_reputation_rescore_pending`
(`reputation_notification_scores.sql`). 17 UNLOGGED: `_ops_staging`
(op id/block/date/type/JSONB payload) + `_ops_staging_next`, `_comment_staging`,
`_replay_pairs`, `_post_results`, `_deleted_posts`, `_post_tags`, `_post_batch`,
`_post_rows`, `_post_keys`, `_post_options`, `_batch_permlinks`, `_vote_folded`,
`_vote_upsert`, `_reblog_ops`, `_reblog_final`, `_follow_notification_events`
(re-follow events the final-state tables can't express). Stage B handoffs
`_ops_staging_b`, `_post_results_b`, `_deleted_posts_b`, `_post_tags_b`: views,
or UNLOGGED tables of their own for pipelined massive sync. `_vote_batch` is a
session TEMP table. Helper UNLOGGED `__post_children` (+ `__post_tree`,
`__muted_descendants`; `update_posts_rshares.sql`). Sequence
`community_op_counter` (read by no code). In utilities schema:
`nai_currency_map` (VESTS precision 6 since 1.28.8, 3 at 1.28.6; every `to_nai`
caller passes HBD). Depth: part 02, section 2, Staging & auxiliary tables.

## Views (all recreated at every indexer start)

| View | Shape |
|------|-------|
| live_posts_comments_view / live_posts_view / live_comments_view | posts with counter_deleted=0 / +depth=0 / +depth!=0 |
| hive_posts_base_view | minimal payout projection |
| hive_posts_parent_view | post+parent join; `parent_permlink_or_category` |
| hive_accounts_view | accounts + reptracker reputation (JOIN on `id`, HAF's account id; on `haf_id` at 1.28.6; `is_grayed` = rep <= -464800000000; `account_reputations` bound via search_path) + `post_count` |
| hive_accounts_info_view(_lite) | + post_count, the stored `hive_accounts.post_count` since 1.28.10 (a LATERAL count at 1.28.6) (+ active_at = GREATEST(created, last post, last vote)) |
| hive_votes_view | votes + voter (with rep) + author + permlink names |
| muted_accounts_by_id_view | direct UNION one level of followed mute lists (follow_muted -> muted) |
| payout_stats_view (MATERIALIZED) | pending payouts per (community, author) + rollups; UQ enables REFRESH CONCURRENTLY (hourly in live, at the fills of a sync over 2,000,000 blocks, on shutdown) |

**Canonical post record**: `hivemind_app.get_post_view_by_id(id)` returns the
62-field `get_post_view_by_id_return_t` that API post objects are built from
(function-local `SET join_collapse_limit = 6`). HAF-view helpers:
`head_block_time()`, `block_before_head(interval)`,
`block_before_irreversible(interval)` (3 s/block; since 1.28.10 it returns the
irreversible block itself while `hive.is_instance_ready()` is false and that
block is at least the interval old, as during HAF early block processing, which
hivemind's context opts in to; with HAF pruning on, HAF is ready once it has
events: HAF KB part 03, section 4, The stages state machine).

## Indexes & FKs

- 52 secondary indexes; heavy use of partials (`counter_deleted = 0`,
  `NOT is_paidout AND depth = 0`), expression indexes on
  `(payout + pending_payout)`, INCLUDE covering indexes.
- **46 HAF-registered** (dropped in MASSIVE_WITHOUT_INDEXES): all of
  posts/votes/feed_cache/subscriptions/follows-family/replies/moderation_log + 1
  communities + 2 notification_cache. NOT registered (always present): PKs/UQs,
  both reblogs indexes, both post_tags indexes, communities (rank,id),
  roles_ix1, the GIN FT, notification UQ; but an initial sync's ordering of
  hive_votes drops its PK and UQ before the CLUSTER and rebuilds them after.
  BM25 handled manually: dropped only when an initial sync drops the indexes,
  built when missing (pg_search usable) at the start of finalization ("fills")
  (part 02, Key Discovery 4).
- 13 FKs, all `DEFERRABLE NOT VALID`: posts(3), votes(4), post_tags(2),
  reblogs(2), mentions(2). Everything else FK-free (incl. post_data 1:1!).
- Extended statistics on 6 tables; fillfactor 90 (posts, votes); per-table
  autovacuum thresholds; since 1.28.10 also autovacuum every 100,000 inserts on
  hive_votes, hive_post_data, hive_permlink_data, hive_post_tags,
  hive_feed_cache and hive_replies.

## Encodings

| Encoding | Definition |
|----------|-----------|
| Notification id | `(seconds_since_genesis << 6 \| type_id) << 22 \| counter` (type <= 63, counter <= 2^22-1); inverse `extract_from_notification_id` |
| NotifyType | 1 new_community ... 11 subscribe, 12 reply, 13 reply_comment, 14 reblog, 15 follow, 16 mention, 17 vote |
| muted_reasons bits | 0 COMMUNITY_MODERATION, 1 COMMUNITY_TYPE, 2 PARENT, 3 REPUTATION*, 4 ROLE_COMMUNITY* (*computed at read time) |
| Community type_id | 1 topic, 2 journal, 3 council |
| role_id | -2 muted, 0 guest, 2 member, 4 mod, 6 admin, 8 owner |
| NAI map | HBD @@000000013, HIVE @@000000021, VESTS @@000000037 (precision 3/3/6; VESTS 6 since 1.28.8, 3 at 1.28.6; every `to_nai` caller passes HBD) |
| Account ids | HAF's account ids since 1.28.10 (hivemind's own numbering, with HAF's in `haf_id`, at 1.28.6); -1 = '' sentinel and "no account" (0 at 1.28.6); 0-3 = miners/null/temp/initminer; a database created by 1.28.6 cannot be upgraded in place (Upgrade machinery) |

## Upgrade machinery

`upgrade_schema` (and, since 1.28.10, `build_schema` on a database whose table
schema is behind) runs, in this order since 1.28.10:
`upgrade_table_schema.sql`, which first refuses a `hive_accounts` that has a
`haf_id` column and rows, as every database set up by 1.28.6 (or 1.28.8) has:
such a database cannot be upgraded in place ("a full resync is required":
uninstall hivemind and sync it again); then it asserts install-time optimizer
settings -> idempotent DDL retrofits, since 1.28.10 also `follower_name`,
`post_count`, the compaction flag, `hive_moderation_log`, `hive_replies`, the
author payout index and the insert thresholds -> `upgrade_runtime_migration.sql`:
the legacy `tags_ids` -> hive_post_tags migration, whose INHERIT of the table
into `hive.hivemind_app` + `haf_tablespace` does not run [inferred]: its guard
compares `information_schema.columns.table_name`, an unqualified name, with
`'hivemind_app.hive_posts'`; and since 1.28.8 the rewrite of the context's
stages to hivemind's catch-up stages (part 01, section 8, HAF integration:
context & stages) -> `postgres_handle_view_changes.sql` -> the plpython3u
runtime functions -> optional `VACUUM FULL` when `hive_db_vacuum_needed` says
so (no script at 1.28.11 writes a row to it) -> the table-schema digest
(part 02, section 7, Upgrade machinery). Fresh
installs register NO tables with HAF.
