# Hivemind Part 02 - Schema & Data Model

**Anchor:** hivemind `1.28.11` (`b3353882bb714566669902e0344a52ec3d878cff`, the same commit as 1.28.10).
**Scope:** everything that lives in the database - the `hivemind_app` tables (core,
bookkeeping, staging), views and the canonical post record, the index strategy
(incl. HAF-managed drop/restore registration), foreign keys, id/enum encodings, and
the upgrade machinery. How rows get *written* is part 03 (sync flow) / part 04
(operation semantics); how they are *read* is parts 05-07 (API).

Paths are hivemind-repo-relative, against the pinned worktree
`workspace/hivemind/b3353882bb/`. Table DDL cites
`hive/db/sql_scripts/schema/create_tables.sql` (below: `create_tables.sql`).

---

## Summary

`hivemind_app` holds 23 core tables (`create_tables.sql`) plus bookkeeping and
staging tables created elsewhere. The model is aggressively denormalized for read
speed: dictionary tables (permlink/category/tag) shrink hot rows, `hive_posts` is
split from its bulky text (`hive_post_data`), counters (followers, children,
subscribers, rank, an account's post count) are materialized into columns, and 52
secondary indexes - many partial or on expressions - serve the ranking queries
directly. 46 of those indexes are registered with HAF for drop/restore around
massive sync; FKs exist only on 5 tables and are `DEFERRABLE NOT VALID`.
Reputation is deliberately NOT stored: it joins in from reputation_tracker at view
level via a `search_path` trick at code-deploy time. Since 1.28.10 account ids are
HAF's account ids (-1 means "no account"), and a database created by 1.28.6 cannot
be upgraded in place: a full resync is required (section 7).

---

## Key Discoveries

### 1. The whole SQL API is redeployed on every indexer start, binding the reptracker schema via search_path
- **What**: `DbState.initialize` ends with `SET SEARCH_PATH TO
  {REPTRACKER_SCHEMA_NAME}` + `SET custom.swagger_url = ...` and then re-runs
  `setup_runtime_code` (163 scripts: the 33 listed in `hive/db/schema.py:296-331`, then
  the 130 `\ir` entries of `hive/db/sql_scripts/postgrest/load_order.sql:15-144`) - so
  all views/functions are dropped/recreated at each `hive sync`/`build_schema` start
  (a `hive sync` that refuses the database, section 1.7, exits before this), and the
  unqualified `account_reputations` reference in `hive_accounts_view` binds to the
  configured reptracker schema *at CREATE VIEW time*.
- **Where**: `hive/db/db_state.py:363-365`; `hive/db/sql_scripts/hive_accounts_view.sql:18`
  (comment "schema needs to be removed to support custom schema"); option plumbed
  from `--reptracker-schema-name` (`hive/conf.py:389-390`).
- **Impact**: schema objects are versionless runtime artifacts - only *tables* are
  migration-managed (since 1.28.10 the database also records which table upgrade it
  has, section 1.7). Anyone inspecting a live DB sees view/function definitions of
  whatever binary last started, and the reptracker schema name is frozen into view
  definitions, not looked up per query.

### 2. Reputation and account identity: `hive_accounts.id` is HAF's account id
- **What**: since 1.28.10 `hive_accounts.id` is HAF's account id
  (`hafd.accounts.id`), with no default: the account insert takes it from HAF's
  `accounts_view` when the account's creating op is processed. -1 is the '' sentinel
  account and the id of "no account" (`find_account_id` returns it for an empty name,
  and for an unknown one when `_check` is false). At 1.28.6 `id` was hivemind's own
  SERIAL, a `haf_id` column held HAF's id and the sentinel was 0; such a database
  cannot be upgraded in place (section 7). `hive_accounts_view` LEFT JOINs reptracker's `account_reputations`
  ON `ar.account_id = ha.id`, exposing `reputation`, `is_implicit`, and
  `is_grayed` (`reputation <= -464800000000`, "biggest number where rep_log10
  gives < 1.0").
- **Where**: `create_tables.sql:5-17` (id `:6`); `hive/db/sql_scripts/massive_sync.sql:1148-1155`;
  `hive/db/sql_scripts/utility_functions.sql:52-56`; `hive/db/sql_scripts/hive_accounts_view.sql:4-18`.
- **Impact**: every account column (`author_id`, `voter_id`, `follower`, notification
  `src`/`dst`, `hive_communities.id`, ...) holds HAF account ids [inferred from the id
  assignment]; every reputation-aware query pays a cross-app join keyed on
  `hive_accounts.id`; hivemind never writes or advances reputation state (a leftover
  `Reputations.flush` that would call `reptracker_process_blocks` inline exists
  at `hive/indexer/reputations.py:17-22` but has no callers - part 03, Key
  Discovery 8).

### 3. Post identity allows permlink reuse: `counter_deleted` is part of the unique key
- **What**: `hive_posts` uniqueness is `(author_id, permlink_id, counter_deleted)`;
  deleted posts keep their row (counter bumped), and the "live" subset is always
  `counter_deleted = 0` - encoded in the `live_posts_comments_view` family and in
  nearly every partial index predicate.
- **Where**: `create_tables.sql:69`; `hive/db/sql_scripts/hive_posts_view.sql:1-5`.
- **Impact**: joins that forget the `counter_deleted = 0` filter silently include
  deleted revisions; the sentinel row `id = 0` (part 01, seed data) must also be
  excluded (`hp.id <> 0` appears in views/matviews).

### 4. 46 indexes are HAF-managed (dropped during massive sync); the exceptions are deliberate
- **What**: `register_indexes.sql` registers 46 index-creation statements via
  `hive.app_register_index_dependency` (SECURITY DEFINER). NOT registered - hence
  always present: all PKs/unique constraints, both `hive_reblogs` indexes, both
  `hive_post_tags` indexes, `hive_communities_ix1 (rank, id)`, `hive_roles_ix1`,
  the `hive_notification_cache` unique index, and the communities GIN FT index.
  One exception: on an initial sync, finalization's ordering of `hive_votes` drops
  that table's PK and unique constraint before its CLUSTER and rebuilds them after
  (`hive/db/db_state.py:601-604`, `:821-857`; part 03 section 7).
  The BM25 index is not registered either; the note at `register_indexes.sql:69-71`
  gives the reason, which `hive/db/db_state.py:898-900` places in older versions (a
  pg_search MetaPage blocked their UNLOGGED conversion). Hivemind drops it itself only
  when an initial sync drops the indexes, and builds it, when missing and pg_search is
  usable, at the start of the massive-sync finalize ("fills") phase, after a FREEZE
  vacuum of `hive_post_data`.
- **Where**: `hive/db/sql_scripts/schema/register_indexes.sql:1-71` (BM25 note `:69-71`);
  BM25 drop `hive/db/db_state.py:1172-1182`, build `:895-928`, started at `:983-999`.
- **Impact**: during `MASSIVE_WITHOUT_INDEXES` the surviving indexes are exactly
  the constraint set + the unregistered ones (less BM25 on an initial sync); a schema
  reader can tell which indexes exist mid-sync from this list alone (cross-ref HAF KB
  part 03 for the stage machinery).

### 5. Notification ids are snowflakes; the cache is capped by score and time
- **What**: `hive_notification_cache.id` = `(seconds_since_hive_genesis << 6 |
  type_id) << 22 | counter` (type_id <= 63, counter <= 4194303 = 2^22-1), built by
  `hivemind_app.notification_id()` with an `extract_from_notification_id` inverse.
  17 active notification types are defined in Python (`NotifyType`, values 1-17).
- **Where**: `hive/db/sql_scripts/utility_functions.sql:123-136` (genesis fn `:104`);
  `hive/indexer/notify_type.py:4-25`; example producer
  `hive/db/sql_scripts/massive_sync.sql:3034-3043`.
- **Impact**: ids sort chronologically and are collision-free per (second, type)
  up to 4.19M events; community ops take their counter from a per-block counter
  (`hive/db/sql_scripts/massive_sync.sql:4661-4665`) - the `community_op_counter`
  sequence (`massive_sync.sql:9`) is created but read by no code.

### 6. The NAI map's VESTS row: precision 6 since 1.28.8, and no caller converts VESTS
- **What**: `hivemind_postgrest_utilities.nai_currency_map` seeds
  `('VESTS','@@000000037', 6)`, the protocol's VESTS precision (hive-core KB,
  `reference/constants.md`, section Assets); since 1.28.8 (precision 3 at 1.28.6).
  Every `to_nai` call passes HBD: the post payout fields (`curator_payout_value`,
  `total_payout_value`, `max_accepted_payout`, asserted HBD) and the pending-reward
  amounts of the REST pending-rewards endpoints - so the VESTS row is not
  exercised at 1.28.11.
- **Where**: `hive/db/sql_scripts/postgrest/utilities/assets_operations.sql:11` (map), `:15` (`to_nai`), `:41` (`parse_asset`);
  call sites `postgrest/utilities/create_database_post_object.sql:47-53`,
  `postgrest/utilities/assets_operations.sql:221-224`,
  `endpoints/accounts/get_account_pending_author_rewards.sql:243-246`.
- **Impact**: none at 1.28.11; a VESTS amount converted through this map would get
  the protocol precision.

### 7. Fresh installs register NO tables with HAF; the one legacy INHERIT branch appears unreachable
- **What**: no `INHERITS (hive.hivemind_app)` anywhere in `create_tables.sql` -
  consistent with the non-forking (irreversible-only) context, which needs no undo
  log. The only `INHERIT` is inside the legacy `tags_ids` migration
  (`ALTER TABLE hivemind_app.hive_post_tags INHERIT hive.hivemind_app`; also uses
  `TABLESPACE haf_tablespace`), meant to run only if the pre-1.28
  `hive_posts.tags_ids` column exists. Its guard compares
  `information_schema.columns.table_name` with the schema-qualified
  `'hivemind_app.hive_posts'`, which an unqualified table name never equals, so the
  branch does not run [inferred from PostgreSQL's `information_schema`, not executed].
- **Where**: `hive/db/sql_scripts/upgrade/upgrade_runtime_migration.sql:9-36` (guard `:9`, INHERIT `:31`, tablespace `:28`).
- **Impact**: `upgrade/upgrade_table_schema.sql:158-166` still declares a HAF-shaped
  `hive_post_tags` (explicit `hive_rowid`), but only for a database without that table
  (`CREATE TABLE IF NOT EXISTS`); with the INHERIT branch not taken [inferred], no
  1.28.11 install or upgrade makes `hive_post_tags` a HAF-registered table.

---

## 1. Core tables (`create_tables.sql`)

23 tables. Sizes below are the production magnitudes that 1.28.6 code comments
recorded (removed since 1.28.10; a 1.28.11 comment puts mainnet's `hive_votes` at
1.2 billion votes, 130GB, `hive/db/db_state.py:233-234`).

### 1.1 Posts cluster

| Table | Lines | Keys | Notes |
|-------|-------|------|-------|
| `hive_posts` (~83 GB) | 20-88 | PK `id` SERIAL - since 1.28.10 the posts phase inserts each new post with the id reserved for its comment op, keeping the sequence ahead (`hive/db/sql_scripts/massive_sync.sql:2160-2186`; part 04); UNIQUE `(author_id, permlink_id, counter_deleted)` | The hot row: tree links (`root_id`, `parent_id`, `depth`), dictionary FKs, community/moderation state, payout mirror, ranking scores |
| `hive_post_data` (~127 GB) | 91-96 | PK `id` (= `hive_posts.id`, 1:1, **no FK**) | `title VARCHAR(512)`, `body TEXT`, `json TEXT` - the bulk split out of `hive_posts`; BM25 target |
| `hive_permlink_data` (~27 GB) | 100-104 | PK; UNIQUE `permlink` (VARCHAR(255) COLLATE "C") | Dictionary |
| `hive_category_data` | 107-111 | PK; UNIQUE `category` | Dictionary |
| `hive_tag_data` | 150-154 | PK; UNIQUE `tag` (VARCHAR(64)) | Dictionary; id 0 = '' sentinel |
| `hive_post_tags` (~12 GB) | 135-139 | none (heap) + 2 indexes | `(post_id, tag_id)` pairs; btree `(post_id, tag_id)` here + UNIQUE `(tag_id, post_id DESC)` added in Python (`hive/db/schema.py:247-251`) |
| `hive_replies` | 143-147 | none (heap) + 1 index `(parent_author_id, post_id DESC)` | Since 1.28.10: one row per reply, deleted replies included, under the author of the post it replies to; added when a reply row is inserted, not removed when the reply is deleted (`hive/db/sql_scripts/hive_post_operations.sql:233-237`; part 04) |

`hive_posts` column semantics worth knowing (`create_tables.sql:20-69`): `counter_deleted`
(see Key Discovery 3); `muted_reasons INTEGER` bitmask (section 6);
`is_muted/is_valid/is_pinned/is_hidden/is_nsfw/is_declined/is_full_power`
moderation & payout flags; payout mirror columns - `payout`/`pending_payout
DECIMAL(10,3)`, `payout_at/last_payout_at/cashout_time`, `is_paidout`,
`author_rewards{,_hive,_hbd,_vests} BIGINT`, legacy formatted strings
`total_payout_value`/`curator_payout_value`/`max_accepted_payout VARCHAR(30)`
(defaults `'0.000 HBD'`, `'1000000.000 HBD'`), `percent_hbd` default 10000;
vote aggregates `abs_rshares`/`vote_rshares NUMERIC`, `total_vote_weight`,
`total_votes`/`net_votes BIGINT`; ranking `sc_trend`/`sc_hot REAL`;
`beneficiaries JSON` default `[]`; provenance `block_num` vs `block_num_created`;
`last_payout_block` (payout idempotency high-water mark for crash replay, also
retrofitted by `upgrade/upgrade_table_schema.sql:179`).

### 1.2 Votes

`hive_votes` (~319 GB; `create_tables.sql:114-132`): PK BIGSERIAL; **UNIQUE `(voter_id,
author_id, permlink_id)`** - protocol vote identity, not `(voter, post)`;
`post_id` is resolved. `weight NUMERIC`, `rshares BIGINT`, `vote_percent`,
`num_changes` (edit counter; a replayed op, whose `block_num` is not above the stored one, does
not increment it, `hive/db/sql_scripts/massive_sync.sql:1476-1481`), `is_effective`, `last_update`, `block_num`.

### 1.3 Accounts

`hive_accounts` (~748 MB; `create_tables.sql:5-17`): PK `id INTEGER`, HAF's account id,
no default (since 1.28.10; at 1.28.6 a SERIAL of hivemind's own, with HAF's id in an
indexed `haf_id` column - Key Discovery 2), UNIQUE `name` (VARCHAR(16)
COLLATE "C"), denormalized `followers`/`following`
counters, `rank`, `lastread_at` (notification read marker),
`posting_json_metadata`/`json_metadata TEXT`, and since 1.28.10 `post_count` (the
account's `hive_posts` rows with `counter_deleted = 0`, kept by each batch's net
change in `process_post_counts_from_staging`,
`hive/db/sql_scripts/massive_sync.sql:3807-3835`; part 04). **No reputation column**
(Key Discovery 2). Seed rows (`hive/db/schema.py:152-157`): id -1 = the '' sentinel,
the id of "no account" (`post_count` 1, author of post 0), and
`miners`/`null`/`temp`/`initminer` at ids 0-3, which the seed's docstring calls their
HAF ids (hived creates these four first, in this order, on a mainnet build: hive-core
KB part 01, section Genesis State) (part 01).

### 1.4 Follows family (5 tables)

`follows`, `muted`, `blacklisted`, `follow_muted`, `follow_blacklisted`
(`create_tables.sql:289-337`): each `(follower, following, block_num)` with PK `(follower,
following)` + `following` index + `block_num` index. Since 1.28.10 `follows` also
stores `follower_name` (the follower's `hive_accounts.name`, filled in the sync by
`process_follows_for_blocks`, `hive/db/sql_scripts/hafapp_api.sql:436-441`; `insert_follows`,
`hive/db/sql_scripts/follow_ops.sql:110-117`, fills it too, but its only caller `flush_follows` is not called;
the upgrade fills existing rows, `hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:90-111`), and its `following` index is
`(following, follower_name)` (`create_tables.sql:293`, `:296`). This replaced the old
single `hive_follows` state-int table; each relation kind is its own table.
`muted_accounts_by_id_view`
(`hive/db/sql_scripts/hive_muted_accounts_by_id_view.sql:2-12`) computes
effective mutes = direct `muted` UNION transitive (accounts muted by lists you
follow: `follow_muted JOIN muted`).

### 1.5 Communities cluster

| Table | Lines | Keys | Notes |
|-------|-------|------|-------|
| `hive_communities` | 202-225 | **PK `id` = the community account's `hive_accounts.id`** (assigned, not serial - `hive/db/sql_scripts/community.sql:169-170`); UNIQUE `name` | `type_id SMALLINT` (1/2/3 - part 04), `lang CHAR(2)` default 'en', profile fields, `settings JSONB`, denormalized `sum_pending`/`num_pending`/`num_authors`/`rank`/`subscribers` |
| `hive_roles` | 228-236 | PK `(account_id, community_id)` | `role_id SMALLINT` (8 = owner set at creation, `hive/db/sql_scripts/community.sql:172-173`; full enum part 04), `title VARCHAR(140)` |
| `hive_subscriptions` | 239-248 | PK SERIAL; UNIQUE `(account_id, community_id)` | + community and block_num indexes |
| `hive_moderation_log` | 251-267 | PK `id` BIGSERIAL; no unique key; 4 indexes (community, actor, target account, block_num), all HAF-registered | Since 1.28.10: one row per successful setRole/setUserTitle/mutePost/unmutePost/pinPost/unpinPost/flagPost (`action` 1-7) with actor, target account/post, old and new value, notes and block, written by `process_community_op` (`hive/db/sql_scripts/massive_sync.sql:3959`; the setRole row at `:4189-4201`; part 04, section Communities); no FK |

Plus the GIN full-text index on `title || ' ' || about`
(`hive_communities_ft1`, created in Python, `hive/db/schema.py:233-234`).

### 1.6 Feeds, reblogs, mentions, notifications

| Table | Lines | Keys | Notes |
|-------|-------|------|-------|
| `hive_feed_cache` | 169-179 | PK `(account_id, post_id)` | Materialized blog feed: own posts + reblogs per account; `(account_id, created_at DESC, post_id DESC)` covering index |
| `hive_reblogs` | 157-166 | PK SERIAL; UNIQUE `(blogger_id, post_id)` | Indexes NOT HAF-registered (stay during massive sync) |
| `hive_mentions` | 193-199 | PK SERIAL; UNIQUE `(post_id, account_id, block_num)` | Kept per post and block by `process_hive_post_mentions` (`hive/db/sql_scripts/hive_post_operations.sql:837-846`; part 04); `delete_hive_posts_mentions` only prunes rows older than 90 days (`hive/db/sql_scripts/delete_hive_posts_mentions.sql:12-15`) |
| `hive_notification_cache` | 270-286 | PK `id` BIGINT snowflake (Key Discovery 5); UNIQUE `(src, dst, type_id, post_id, block_num)` | `dst`/`src`/`post_id`/`dst_post_id` nullable; `score INT`; `community`/`community_title`; `payload VARCHAR`; partial index `(dst, score) WHERE dst IS NOT NULL` |

### 1.7 Bookkeeping

- `hive_state` (`create_tables.sql:182-190`): single row **by convention - no PK/unique**;
  `last_completed_block_num` (read at `hive/indexer/blocks.py:237`),
  `db_version`, and the stamped `hivemind_version`/`git_rev`/`git_date`
  (write sites: part 01 section 2); since 1.28.10 also `hive_posts_compaction_owed`
  (`create_tables.sql:188-189`), set with finalization's completion marker when the
  massive sync it finishes spanned more than 2,000,000 blocks, and cleared once live
  sync has run `VACUUM (FULL)` on `hive_posts` (with `--post-live-compaction`, on by
  default; `hive/db/db_state.py:2508-2510`, `:1794-1795`, `:1505-1545`; part 03).
  NOTE: fresh DDL declares `hivemind_git_date
  TIMESTAMP`; the upgrade path adds it as `TIMESTAMP WITH TIME ZONE`
  (`upgrade/upgrade_table_schema.sql:173`) - a fresh-vs-upgraded type drift.
- `hive_db_patch_level` (Python-created, `hive/db/schema.py:236-244`): SERIAL
  `level`, `patch_date`, `patched_to_revision`; read at startup for the version
  banner (`hive/indexer/sync.py:922-925`).
- `hive_table_schema` (Python-created since 1.28.10, `hive/db/schema.py:451-477`): one row,
  `upgrade_digest`, the SHA-256 of the bytes of `upgrade/upgrade_table_schema.sql` and
  `upgrade/upgrade_runtime_migration.sql`, recorded as the last step of `setup()` and of
  every upgrade (`hive/db/schema.py:255`, `:448`). At start a database whose recorded
  digest differs from the code's, or that records none (any 1.28.6 one), is behind:
  `hive sync` refuses it ("Refusing to sync", exit 1) and `hive build_schema` applies the
  pending table upgrade (`hive/db/db_state.py:338-359`, `hive/indexer/sync.py:107-111`).
- Upgrade-only: `hive_db_data_migration`, `hive_db_vacuum_needed`
  (`upgrade/upgrade_table_schema.sql:27-37`; vacuum flag consumed by
  `hive/db/schema.py:438-446`; no script at 1.28.11 inserts a row, so that VACUUM FULL
  branch does not run).
- `deps_saved_ddl` + sequence (`hive/db/sql_scripts/postgres_handle_view_changes.sql:15-36`):
  the Pretius save-and-drop-dependencies helper every upgrade installs to tear down /
  restore dependent views (no hivemind script calls it at 1.28.11); note it is created
  with an **unqualified** name (falls wherever the admin's `search_path` points) while
  the paired DROP targets `hivemind_app.` explicitly (`postgres_handle_view_changes.sql:8-9`).

---

## 2. Staging & auxiliary tables (created by runtime SQL, not schema DDL)

Defined in `hive/db/sql_scripts/massive_sync.sql` (flow in part 03); this set is since
1.28.10 (at 1.28.6: `_batch_queue` plus 7 UNLOGGED tables):

| Table | Lines | Logged? | Purpose |
|-------|-------|---------|---------|
| `_batch_queue` | 15-61 | **LOGGED** (comment 11-14: must survive crash recovery) | One row per in-flight batch (two while pipelined massive sync runs a batch's Stage B beside the next one's Stage A), with its per-phase replay markers |
| `_post_id_slots`, `_batch_mute_changes`, `_batch_post_results`, `_batch_deleted_posts`, `_batch_post_tags`, `_batch_post_partitions`, `_deferred_payouts` | 63-171 | **LOGGED** (each "MUST remain LOGGED, like _batch_queue") | What a crash replay cannot rebuild: the last reserved post id, the follows phase's mute changes, the posts phase's results, deleted versions and tags, the committed posts partitions, the payouts deferred to the next batch |
| `_ops_staging` / `_ops_staging_next` | 173-199 | UNLOGGED | Batch's operations: HAF op id, block_num/date, `op_type_id`, pre-extracted JSONB payload; 2 indexes each; `_next` holds the prefetched next batch |
| `_comment_staging` / `_replay_pairs` | 201-232 | UNLOGGED | Comment ops of the batch (delete-create cycle detection via `staging_id`); the pairs applied in chain order |
| `_post_results` / `_deleted_posts` / `_post_tags` | 234-272 | UNLOGGED | Posts-phase output: results (post_id, muted state, community...), deleted post versions, chosen tags |
| `_post_batch` / `_post_rows` / `_post_keys` / `_post_options` / `_batch_permlinks` | 284-416 | UNLOGGED | Posts-phase working sets (waves and partitions) |
| `_vote_folded` / `_vote_upsert` | 423-470 | UNLOGGED | Vote batch folded per voter and post, then the rows the upsert writes |
| `_reblog_ops` / `_reblog_final` | 472-493 | UNLOGGED | Reblog pipeline stages |
| `_follow_notification_events` | 495-503 | UNLOGGED | Individual follow events incl. re-follows (final-state `follows` can't represent them) |

Others: `_reputation_rescore_pending` (LOGGED,
`hive/db/sql_scripts/reputation_notification_scores.sql:9-11`); the four Stage B handoff
relations `_ops_staging_b`, `_post_results_b`, `_deleted_posts_b`, `_post_tags_b` - views
of the Stage A tables, or UNLOGGED tables of their own for pipelined massive sync
(`hive/db/sql_scripts/massive_sync.sql:569-627`); `__post_children` UNLOGGED helper for
the depth-descending children count of finalization's full recount, beside `__post_tree`
and `__muted_descendants` (`hive/db/sql_scripts/update_posts_rshares.sql:116-121`, `:103`, `:183-186`);
`community_op_counter` SEQUENCE (`massive_sync.sql:9`, read by no code); TEMP tables of the
follows phase, massive and live: four `ON COMMIT DROP` (`hive/db/sql_scripts/hafapp_api.sql:145-191`) and two
created and dropped by each call (`hive/db/sql_scripts/hafapp_api.sql:396-397,426-430,514,564`),
and each vote partition's session TEMP `_vote_batch` (`hive/db/sql_scripts/massive_sync.sql:1250`).
In the utilities schema: `nai_currency_map` (Key Discovery 6). The UNLOGGED-loss recovery
path truncates every core table and 14 of the staging and marker tables (`hive/indexer/sync.py:598-646`);
since 1.28.10 it runs only while a table an older hivemind left UNLOGGED still is (`hive/indexer/sync.py:580-581`).

---

## 3. Views & the canonical post record

All recreated at every start (Key Discovery 1); files under `hive/db/sql_scripts/`.

| View | File:lines | Shape |
|------|-----------|-------|
| `live_posts_comments_view` | hive_posts_view.sql:1 | `hive_posts WHERE counter_deleted = 0` |
| `live_posts_view` / `live_comments_view` | :3 / :5 | ... `AND depth = 0` / `depth != 0` |
| `hive_posts_base_view` | hive_posts_base_view.sql:2-14 | Minimal payout projection (block_num, ids, payout, rshares) |
| `hive_posts_parent_view` | hive_posts_base_view.sql:18-66 | Post + parent join; `parent_permlink_or_category` (parent permlink for replies, category for top-level, lines 43-46); hardcoded `0 AS votes/active_votes`, `true AS allow_replies` |
| `hive_accounts_view` | hive_accounts_view.sql:2-19 | Accounts + reptracker reputation join (on `id`, HAF's account id), `is_implicit`, `is_grayed`, `post_count` |
| `hive_accounts_info_view_lite` | hive_accounts_info_view.sql:2-16 | + `post_count`, the stored `hive_accounts.post_count` (a LATERAL count at 1.28.6) |
| `hive_accounts_info_view` | hive_accounts_info_view.sql:19-48 | + `active_at` = GREATEST(created, latest post, latest vote) (LATERAL max scans, index hints in comments) |
| `hive_votes_view` | hive_votes_view.sql:3-25 | Votes + voter (with reputation) + author + permlink names; installed, read by no code at 1.28.11 |
| `muted_accounts_by_id_view` | hive_muted_accounts_by_id_view.sql:2-12 | Direct UNION transitive mutes |
| `payout_stats_view` **MATERIALIZED** | payout_stats_view.sql:3-30 | Pending payouts per (community, author) UNION ALL per-community rollup (`author IS NULL`, distinct authors); UNIQUE `(community_id, author)` enables CONCURRENTLY |

`payout_stats_view` refresh: `REFRESH MATERIALIZED VIEW CONCURRENTLY` via
`PayoutStats.generate` (`hive/utils/payout_stats.py:12-23`); call sites: live
block loop (`hive/indexer/blocks.py:1376`), massive finalize
(`hive/db/db_state.py:1721`), and sync shutdown (`hive/indexer/sync.py:141`).

**Canonical post record**: `hivemind_app.get_post_view_by_id(_id)` returns
`get_post_view_by_id_return_t` - the 62-field composite (author/permlink/body/
img_url/payout/community/role fields...) that API post objects are built from
(`hive/db/sql_scripts/get_post_view_by_id.sql:3` type, `:152` function); it serves
`bridge.get_post` / `get_posts` and the condenser get_content family, get_blog /
get_blog_entries and get_discussions_by_author_before_date. The ranked and account post
lists, `get_discussion` and the two search methods read
`get_full_post_view_by_id(_id, _observer_id)` instead: the same 62 fields plus `source`, the
observer's blacklist source for the author
(`hive/db/sql_scripts/get_post_view_by_id.sql:288-352,354-451`). It
carries function-local planner tuning `SET join_collapse_limit = 6` (`get_post_view_by_id.sql:247`),
overriding the database-wide 16 (part 01 section 7.2). Helpers in the same file:
`extract_img_url_from_json_metadata` (`get_post_view_by_id.sql:68`), `get_blacklisted_by_observer`
(`get_post_view_by_id.sql:252`; observer -1 = none). Detailed field mapping: parts 05-07.

**HAF-view helpers**: `head_block_time()` reads the context's
`hivemind_app.blocks_view` at `hive.app_get_current_block_num('hivemind_app')`
(`hive/db/sql_scripts/head_block_time.sql:2-10`); `block_before_head(interval)` computes
the current block minus interval / 3 s (`head_block_time.sql:13-19`);
`block_before_irreversible(interval)` HAF's irreversible block (`hive.app_get_irreversible_block`,
for hivemind's non-forking context, `hive/indexer/hive_db/haf_functions.py:65`, the newest block in
`hafd.blocks`: HAF KB part 03, row "Irreversible head") minus interval / 3 s, except that since 1.28.10, while `hive.is_instance_ready()` is false and that
block's `hafd.blocks.created_at` is at or before `now()` (UTC) minus the interval, it
returns the irreversible block itself (`head_block_time.sql:28-44`, branch at `:37-41`;
HAF readiness: HAF KB part 03, section 4). Other runtime SQL reads HAF's per-context
views too, e.g. `load_ops_staging` (`blocks_view`, `operations_view`: `hive/db/sql_scripts/massive_sync.sql:722,734`)
and the account insert (`accounts_view`: `hive/db/sql_scripts/massive_sync.sql:1151`) (HAF KB part 04).

---

## 4. Index strategy

52 secondary indexes in `create_tables.sql` + 2 Python-created (GIN FT,
post_tags unique) + optional BM25. Patterns:

- **Live-subset partials**: most `hive_posts` indexes carry `WHERE
  counter_deleted = 0` and often `AND NOT is_paidout AND depth = 0` - matching
  ranked-post queries exactly (e.g. `hive_posts_sc_trend_id_idx`,
  `create_tables.sql:79-80`).
- **Expression indexes** on `(payout + pending_payout)`
  (`create_tables.sql:86-87`) for payout-ordered listings, and since 1.28.10 a
  per-author one, `(author_id, (payout+pending_payout) DESC, id DESC)` on live unpaid
  posts (`create_tables.sql:88`).
- **Covering** (`INCLUDE`) indexes: `hive_posts_parent_id_id_idx INCLUDE
  (author_id)` (`create_tables.sql:73`), pinned/paidout community partials `INCLUDE (id)`
  (`create_tables.sql:75-77`).
- **Feed path**: `hive_feed_cache (account_id, created_at DESC, post_id DESC)`
  (`create_tables.sql:179`).
- **Notifications**: partial `(dst, score) WHERE dst IS NOT NULL` (`create_tables.sql:286`).
- **Extended statistics** (dependencies) on 6 tables + per-table autovacuum
  thresholds + fillfactor 90 for `hive_posts`/`hive_votes`
  (`hive/db/schema.py:34-47,480-531`); since 1.28.10 also insert-triggered autovacuum
  (`autovacuum_vacuum_insert_threshold` 100000, scale factor 0) on `hive_votes`,
  `hive_post_data`, `hive_permlink_data`, `hive_post_tags`, `hive_feed_cache` and
  `hive_replies` (`hive/db/schema.py:480-488,512-520`; set by upgrades too,
  `upgrade/upgrade_table_schema.sql:238-245`).

HAF registration split: Key Discovery 4. Full registered list:
`register_indexes.sql:6-67` (feed_cache 4, posts 18, replies 1, votes 4, subscriptions 2,
moderation_log 4, communities 1, notification_cache 2, follows family 10 = 46).

---

## 5. Foreign keys

13 FKs, all `DEFERRABLE NOT VALID` ("skip validation on creation for speed",
`create_foreign_keys.sql:2`): `hive_posts` -> accounts/posts(root)/posts(parent)
(`create_foreign_keys.sql:5-10`); `hive_votes` -> posts/accounts(voter)/accounts(author)/permlink
(`create_foreign_keys.sql:13-20`); `hive_post_tags` -> posts/tag_data (`create_foreign_keys.sql:23-26`);
`hive_reblogs` -> accounts/posts (`create_foreign_keys.sql:29-32`); `hive_mentions` ->
posts/accounts (`create_foreign_keys.sql:35-38`).

**No FKs at all** on: `hive_post_data` (1:1 with posts by id!), `hive_feed_cache`,
the 5 follows tables, communities/roles/subscriptions/moderation log, `hive_replies`,
`hive_notification_cache`, dictionaries, bookkeeping. Referential integrity there is
maintained by the indexer only. FK enable/disable during massive sync is HAF-managed
(part 03). Since 1.28.10 massive sync leaves the data tables LOGGED; `ensure_tables_logged`
only sets LOGGED the tables an older hivemind left UNLOGGED, the FK-referencing
`hive_reblogs`/`hive_mentions` after the main ones (`hive/db/schema.py:534-602`).

---

## 6. Encodings & enums

- **Notification snowflake id** + `NotifyType` 1-17: Key Discovery 5. Score
  computation for vote notifications: `calculate_notify_vote_score`
  (`hive/db/sql_scripts/notifications_view.sql:3-15` - despite the filename, this
  file defines only functions, no view).
- **`muted_reasons` bitmask** (on `hive_posts`): bit positions 0-4 =
  `MUTED_COMMUNITY_MODERATION`, `MUTED_COMMUNITY_TYPE`, `MUTED_PARENT`,
  `MUTED_REPUTATION`, `MUTED_ROLE_COMMUNITY`
  (`postgrest/utilities/muted_reasons_operations.sql:10-14`), with
  encode/decode helpers (`postgrest/utilities/muted_reasons_operations.sql:21-46`).
- **Currency ENUM + NAI map**: `currency` ENUM ('HBD','HIVE','VESTS'), map rows
  `@@000000013`/`@@000000021`/`@@000000037` with precision 3/3/6 (VESTS 6 since
  1.28.8, as the protocol - Key Discovery 6).
- **Account ids**: HAF's account ids since 1.28.10; -1 is the '' sentinel and
  "no account" (Key Discovery 2, section 1.3).
- **Community `type_id`** (1/2/3) and **`role_id`** (8 = owner at creation;
  negative roles exist) - enumerated fully in part 04 with the community.sql
  logic.

---

## 7. Upgrade machinery

`hive upgrade_schema` (part 01 section 7.4), and `hive build_schema` on a database whose
recorded table schema is behind (section 1.7), run `perform_db_upgrade`, which executes, as
admin, in this order since 1.28.10 (`hive/db/schema.py:419-448`, order `:422-427`):

1. `upgrade/upgrade_table_schema.sql` - first **refuses** a database whose `hive_accounts`
   has a `haf_id` column and any row: "... a full resync is required (uninstall hivemind
   and sync it again)" (`upgrade/upgrade_table_schema.sql:1-11`). Every database set up by
   1.28.6 (or 1.28.8) has both, so it cannot be upgraded in place: going to 1.28.11 means
   an uninstall and a full sync [inferred from the refusal and those releases' seeded
   `hive_accounts`]. The refusal comes first, so a refused upgrade changes nothing
   (comments `upgrade/upgrade_table_schema.sql:1-3`, `hive/db/schema.py:422`). Then it
   **asserts** the install-time optimizer settings (`join_collapse_limit`/`from_collapse_limit`
   = 16, `jit` = off, source='database') and aborts with "use install_app.sh" otherwise
   (`upgrade/upgrade_table_schema.sql:13-18`); `SET ROLE hivemind` (`upgrade/upgrade_table_schema.sql:25`);
   then idempotent DDL: `hive_db_data_migration`, `hive_db_vacuum_needed`
   (`upgrade/upgrade_table_schema.sql:27-37`), legacy index drops (`:154-156`), the
   HAF-shaped `hive_post_tags` re-creation with explicit `hive_rowid` column
   (`upgrade/upgrade_table_schema.sql:158-166`), the critical unique tag index (`:168-170`),
   `hive_state` column retrofits (`upgrade/upgrade_table_schema.sql:172-176`; since 1.28.10
   also `hive_posts_compaction_owed`), `hive_posts.last_payout_block` (`upgrade/upgrade_table_schema.sql:179`),
   and since 1.28.10: HAF ids for an empty `hive_accounts` that still has `haf_id`
   (`upgrade/upgrade_table_schema.sql:41-55`), `follows` rebuilt with `follower_name` (`:57-119`),
   `hive_accounts.post_count` added and filled (`upgrade/upgrade_table_schema.sql:121-152`), the
   drop of `hive_votes_voter_id_post_id_idx` (`upgrade/upgrade_table_schema.sql:181-182`),
   `hive_moderation_log` (`upgrade/upgrade_table_schema.sql:184-205`), the per-author payout
   index (`upgrade/upgrade_table_schema.sql:207-210`), `hive_replies` with a one-time fill from
   `hive_posts` (`upgrade/upgrade_table_schema.sql:212-236`), the autovacuum insert thresholds
   (`upgrade/upgrade_table_schema.sql:238-245`), and, last, the removal of the HAF index
   registrations of the three indexes it dropped (`upgrade/upgrade_table_schema.sql:249-269`).
2. `upgrade/upgrade_runtime_migration.sql` - data migrations: the `tags_ids` array ->
   `hive_post_tags` migration (with INHERIT + `haf_tablespace`; a branch that does not
   run, Key Discovery 7) and, since 1.28.8, the rewrite of the `hivemind_app` context's
   stages to hivemind's catch-up stages when they differ (`upgrade/upgrade_runtime_migration.sql:41-61`;
   part 01 section 8), ending with `TRUNCATE hive_db_data_migration`
   (`upgrade/upgrade_runtime_migration.sql:64`).
3. `postgres_handle_view_changes.sql` - installs `deps_saved_ddl` +
   `deps_save_and_drop_dependencies`/restore (view-dependency save/restore,
   `postgres_handle_view_changes.sql:41-161,168-197`).

Then the plpython3u runtime functions are re-created (since 1.28.10;
`hive/db/schema.py:433-434`, `:258-265`), `VACUUM FULL VERBOSE ANALYZE` runs if
`hive_db_vacuum_needed` says so (`hive/db/schema.py:438-446`; never at 1.28.11, section 1.7),
and the table-schema digest is recorded (since 1.28.10; `hive/db/schema.py:448`). After an
initial massive sync's finalization, the six tables finalization writes other than
`hive_posts` get a parallel `VACUUM (FREEZE, VERBOSE, ANALYZE)`
(`hive/db/db_state.py:286-296,2532-2540`); `hive_posts` is compacted later by live sync
(section 1.7; part 03).

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Core DDL (23 tables + 52 indexes) | hive/db/sql_scripts/schema/create_tables.sql | 1-337 | Fresh-install table shapes |
| HAF index registration (46) | hive/db/sql_scripts/schema/register_indexes.sql | 6-67 | Drop/restore around massive sync; BM25 exclusion note 69-71 |
| FK set (13, deferrable not valid) | hive/db/sql_scripts/schema/create_foreign_keys.sql | 5-38 | Posts/votes/tags/reblogs/mentions only |
| Staging tables | hive/db/sql_scripts/massive_sync.sql | 9-503 | `_batch_queue` + 7 LOGGED replay side tables, 17 UNLOGGED staging |
| Runtime redeploy + search_path bind | hive/db/db_state.py | 363-365 | Reptracker schema frozen into views; swagger GUC |
| Reputation join | hive/db/sql_scripts/hive_accounts_view.sql | 4-18 | Join on `id` (HAF's account id), `is_grayed` threshold |
| Live-post views | hive/db/sql_scripts/hive_posts_view.sql | 1-5 | `counter_deleted = 0` family |
| Parent view | hive/db/sql_scripts/hive_posts_base_view.sql | 18-66 | `parent_permlink_or_category` |
| Account info views | hive/db/sql_scripts/hive_accounts_info_view.sql | 2-48 | Stored post_count, `active_at` |
| Votes view | hive/db/sql_scripts/hive_votes_view.sql | 3-25 | Vote + names + reputation |
| Effective mutes | hive/db/sql_scripts/hive_muted_accounts_by_id_view.sql | 2-12 | Direct UNION transitive |
| Payout matview | hive/db/sql_scripts/payout_stats_view.sql | 3-30 | + unique idx for CONCURRENTLY |
| Matview refresh | hive/utils/payout_stats.py | 12-23 | Callers: blocks.py:1376, db_state.py:1721, sync.py:141 |
| Canonical post record | hive/db/sql_scripts/get_post_view_by_id.sql | 3,152,247 | Return type, function, local join_collapse_limit=6 |
| HAF view helpers | hive/db/sql_scripts/head_block_time.sql | 2-44 | blocks_view, block_before_* |
| Notification snowflake | hive/db/sql_scripts/utility_functions.sql | 104-156 | genesis time, pack, unpack |
| Notify types | hive/indexer/notify_type.py | 4-25 | 17 active type_ids |
| Muted-reasons bitmask | hive/db/sql_scripts/postgrest/utilities/muted_reasons_operations.sql | 10-77 | 5 reasons, encode/decode |
| NAI map | hive/db/sql_scripts/postgrest/utilities/assets_operations.sql | 2-41 | ENUM, map (VESTS=6), to_nai, parse_asset |
| Community id = account id | hive/db/sql_scripts/community.sql | 169-173 | + owner role 8 |
| Children recount helper | hive/db/sql_scripts/update_posts_rshares.sql | 86-153 | UNLOGGED `__post_children` in `prepare_posts_children` |
| Upgrade guards + DDL | hive/db/sql_scripts/upgrade/upgrade_table_schema.sql | 1-269 | haf_id refusal, optimizer asserts, bookkeeping tables, migrations, new tables and indexes, retrofits, index deregistrations |
| tags_ids migration | hive/db/sql_scripts/upgrade/upgrade_runtime_migration.sql | 9-36 | INHERIT + haf_tablespace (guard never matches, inferred) |
| View-deps helper | hive/db/sql_scripts/postgres_handle_view_changes.sql | 8-36 | deps_saved_ddl (unqualified create quirk) |
| LOGGED conversion of leftovers | hive/db/schema.py | 534-602 | Tables an older hivemind left UNLOGGED, main tables first |
| Extended stats/autovac/fillfactor | hive/db/schema.py | 34-47,480-531 | Planner & vacuum tuning, insert thresholds |
| Table-schema digest | hive/db/schema.py | 451-477 | `hive_table_schema`; sync refusal `hive/db/db_state.py:338-341` |
| UNLOGGED-loss table list | hive/indexer/sync.py | 598-636 | 22 core tables (`hive_state` apart) + 14 staging/marker tables; runs only while a leftover UNLOGGED table remains |

---

## Cross-references to existing parts

- **Part 01** (architecture): schema creation flow (section 7.3), seed data,
  extensions (plpython3u, pg_search), the three app schemas, install-time DB
  settings that upgrade asserts.
- **HAF KB part 03/04**: `app_register_index_dependency`, per-context
  `blocks_view`/`operations_view`, `app_get_current_block_num`,
  `app_get_irreversible_block`, `is_instance_ready`, stages.
- **hive-core KB** `reference/constants.md` (section Assets): asset NAIs and
  precisions (VESTS = 6, as in Key Discovery 6's map since 1.28.8);
  `reference/economics.md` / `operations.md`: vote identity
  (voter, author, permlink), payout fields mirrored in `hive_posts`.

## Open Questions (for later parts)

- Part 03: who writes `hive_state.last_completed_block_num` and when relative to
  the HAF context block (the two-counter consistency model); `_ops_staging` load
  path (`load_ops_staging`) and the wave algorithm behind
  `_comment_staging`/`_post_results`.
- Part 04: full `role_id` and community `type_id` enums; muted_reasons bit
  producers; mentions rebuild policy; notification score formulas beyond votes;
  `update_posts_rshares`, `hot_and_trends` (sc_trend/sc_hot math),
  `update_communities_rank`, feed-cache maintenance
  (`update_feed_cache`, `delete_reblog_feed_cache`).
- Part 07: which endpoints read `payout_stats_view`, the notification score
  cutoff (`prune_notification_cache`), and `custom.swagger_url` consumption in
  `endpoint_schema.sql`.
- Upstream-worthy: the `deps_saved_ddl` unqualified-creation quirk;
  `hive_state.hivemind_git_date` type drift (fresh TIMESTAMP vs upgraded
  TIMESTAMPTZ); the `tags_ids` migration guard, which compares
  `information_schema.columns.table_name` with a schema-qualified name (Key
  Discovery 7). The VESTS precision row (Key Discovery 6) is fixed since 1.28.8.
