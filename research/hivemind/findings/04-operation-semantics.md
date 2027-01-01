# Hivemind Part 04 - Operation Semantics (Ops -> Social State)

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`).
**Scope:** what each staged operation does to the tables - the 17-op filter mapped
to protocol operations, then per domain: accounts, posts (create/edit/delete
cycles, community assignment, muting), votes, payout mirroring, reblogs, the
follow state machine, community ops, notifications (production, thresholds,
pruning), mentions, and the derived-state maintenance functions. Pipeline
orchestration is part 03; table shapes are part 02.

Paths are hivemind-repo-relative against the pinned worktree
`workspace/hivemind/d280197685/`; `massive_sync.sql` = `hive/db/sql_scripts/massive_sync.sql`.

---

## Summary

Hivemind consumes 12 real operations + 5 virtual operations. Social state is a
deliberate re-derivation: account rows (keyed on HAF's account ids since 1.28.10)
from 5 creation ops, posts from `comment` ops resolved parent-first (dependency
waves, or since 1.28.10 one recursive pass in massive sync's partitioned posts
phase), vote rows merged from `vote` + `effective_comment_vote`, payout columns
mirrored from 4 payout vops, and the follow/mute/blacklist tables driven by a
custom_json action machine. Since 1.28.10 votes, payouts, follow actions and
mentions take the post version or the accounts as they stand at the end of the
op's block, reblogs as they stand at the end of the batch, and the notification
writers the mute lists as they stood at the end of the notification's block (with
the exceptions of Key Discovery 6). Community
rules (types topic/journal/council, roles -2..8) gate who may post unmuted;
notifications are produced per kind with score/vote-value thresholds and a
90-day retention window.

## The op filter, mapped

`load_ops_staging` (part 03) stages `op_type_id IN
(0,1,9,10,14,17,18,19,23,30,41,43,51,53,61,72,73)` (`massive_sync.sql:737`); the
prefetch from which massive sync takes a batch (part 03) stages the same set
(`massive_sync.sql:922,957-962,1001-1006`).
Names verified against hive-core KB `reference/operations.md` ids and the
handlers' own comments:

| id | Operation | Consumed by | Effect |
|----|-----------|-------------|--------|
| 0 | vote | `process_votes_from_staging` | vote_percent/last_update |
| 1 | comment | `process_posts_from_staging` | post create/edit |
| 9 / 23 / 41 | account_create / create_claimed_account / account_create_with_delegation | `process_accounts_from_staging` | new account + initial metadata |
| 14 / 30 | pow / pow2 | same | miner account creation (no metadata; pow2 name at `work.value.input.worker_account`) |
| 10 / 43 | account_update / account_update2 | `process_account_updates_from_staging` | json_metadata (both), posting_json_metadata (43 only) |
| 17 | delete_comment | posts step 7 | delete / delete-create cycles |
| 18 | custom_json (`follow`,`reblog`,`community`,`notify` only) | follows / reblogs / community / lastread processors | see sections below |
| 19 | comment_options | posts step 6 | max_accepted_payout, percent_hbd, allow_votes, allow_curation_rewards, beneficiaries |
| 51 | author_reward (vop) | `process_payouts_from_staging` | author_rewards_{hive,hbd,vests} |
| 53 | comment_reward (vop) | same | author_rewards units, total/curator payout strings, `payout` sum |
| 61 | comment_payout_update (vop) | same | is_paidout, payout_at, cashout_time='infinity', zero pending; sc_hot/sc_trend 0 (since 1.28.10) |
| 72 | effective_comment_vote (vop) | votes + payouts | weight/rshares/is_effective; pending_payout, total_vote_weight |
| 73 | ineffective_delete_comment (vop) | posts step 1 | suppresses the matching delete (pre-HF19 soft-fail deletes) |

---

## Key Discoveries

### 1. Pre-block-905693 rshares are scaled by 1,000,000
- **What**: `effective_comment_vote` rshares are multiplied by 1e6 when
  `block_num < 905693` - normalizing the early-chain rshares denomination
  change into one unit space.
- **Where**: `massive_sync.sql:1285-1288`.
- **Impact**: every rshares-derived value (vote lists, trending scores, vote
  notifications) depends on this constant; naive re-derivation from raw vops
  would be wrong for the first ~905k blocks.

### 2. Vote identity merge + the replay guard
- **What**: type 0 contributes vote_percent/last_update, type 72 contributes
  weight/rshares/is_effective. Since 1.28.10 the batch's ops are first folded
  per (voter, author, permlink, block): the block's last type-0 values
  (vote_percent 0 and last_update 1970-01-01 when the block has none), its last
  type-72 weight/rshares and its type-72 count. Each block resolves the post
  version live at the end of that block (`block_num_created <=` the block, not
  deleted by then; a deleted version's `block_num` is its delete block): a vote
  on a version deleted later still lands on that version, a vote cast before a
  delete and re-create stays with the deleted version, a block with no live
  version is dropped. The blocks then fold as successive upserts would: the last
  block's post_id/vote_percent/last_update, the last effective block's
  weight/rshares, `num_changes` = (sum over blocks of GREATEST(type-72 count, 1))
  minus 1. (1.28.6 merged the whole batch per (voter, author, permlink) with a
  FULL OUTER JOIN, `num_changes` = ECV count - 1, onto the live version only,
  dropping votes from before its `block_num_created`.) The upsert refuses to
  re-increment `num_changes` when `EXCLUDED.block_num <=` the stored one - the
  crash-replay idempotency guard from part 03; a row the batch inserts takes
  `is_effective` from its first block. `hive_votes` ids are drawn in (first
  resolved block, voter, author, permlink) order, which the vote-notification
  counters follow; massive sync runs the fold and the upsert in hash partitions
  on several connections (part 03).
- **Where**: `massive_sync.sql:1212-1523` (per-block fold `:1297-1307`, version
  `massive_sync.sql:1351-1380`, block fold `:1384-1405`, ids `:1418-1444`, guard
  `massive_sync.sql:1476-1480`, first-block is_effective `:1489-1501`).
- **Impact**: hive_votes is an eventually-exact mirror of chain vote state even
  across batch replays and delete/recreate cycles.

### 3. Community gating writes `is_muted` + `muted_reasons` at post creation
- **What**: `process_community_post`: before the community start block - no
  community, unmuted. After: community = `hive_communities.name =
  parent_permlink` (top posts) or the parent's community (comments). Type
  **topic(1)**: never muted. **journal(2)**: comments free, top posts need
  `role_id >= member(2)`. **council(3)**: everything needs member+. Failing the
  gate sets muted with reason bit 1 (`MUTED_COMMUNITY_TYPE`); a muted parent
  forces bit 2 (`MUTED_PARENT`) on the comment regardless.
- **Where**: `hive/db/sql_scripts/hive_post_operations.sql:51-113`; reason-bit
  encode `hive_post_operations.sql:29`; role names -2 muted / 0 guest / 2
  member / 4 mod / 6 admin / 8 owner
  (`postgrest/utilities/get_role_name.sql:9-16`); owner assigned at community
  registration (`hive/db/sql_scripts/community.sql:169-173`). The set-based
  posts paths inline the same gate
  (`hive/db/sql_scripts/hive_post_operations.sql:478-508,706-751`; partitioned
  path `massive_sync.sql:3294-3325,3430-3454`).
- **Impact**: muting is *derived state computed at insert time* plus later
  moderation ops; `propagate_all_muted_parents` (part 03), run at an initial
  massive sync's finalization (`hive/db/db_state.py:1483-1485`; "initial massive sync" in this
  part is the code's `is_initial_massive`: more than 2,000,000 blocks since the last completed
  finalization, `hive/db/db_state.py:2521-2523`, so a long catch-up counts too; part 03,
  section 2), marks the
  descendants of moderation-muted posts with `MUTED_PARENT`;
  `propagate_muted_parent_for_batch` is called only by
  `process_batch_phases_1_to_3a`, which nothing calls (both releases;
  `massive_sync.sql:4691-4769,5119`). The error notification (type 10) that the posts
  phase writes for a post muted at insert picks its text by testing reason values 1 and 2,
  while `encode_bitwise_mask` stores the type reason as 2 and the parent reason as 4
  (`massive_sync.sql:3049-3063`; `hive_post_operations.sql:29-37`; the same at 1.28.6): a
  type-muted post gets the "parent post/comment is muted" text and a parent-only mute an
  empty one.

### 4. Payout mirroring is last-writer-wins with explicit precedence
- **What**: the 4 payout vops are aggregated per (author, permlink, block)
  (since 1.28.10; 1.28.6 ran one GROUP BY (author, permlink) pass over the whole
  batch). Within a block `comment_reward` (53) supersedes `effective_comment_vote`
  pending data (pending_payout 0, total_vote_weight not taken from 72);
  `comment_payout_update` (61) marks paidout, zeroes pending_payout and
  total_vote_weight, sets `cashout_time='infinity'` and, since 1.28.10, sets
  `sc_hot`/`sc_trend` to 0; 72's pending data counts only from blocks past
  `_last_safe_cashout_block` (part 03). Each block updates the post version live
  at the end of that block (a version deleted later in the batch still takes it;
  1.28.6 updated only the live version), and a version's blocks fold as
  successive updates would: each column takes the latest block's non-NULL value.
  `payout = total + curator + beneficiary` values (HBD units);
  `author_rewards` ACCUMULATES across payout cycles - every block's 53 adds
  (1.28.6 added only the batch's last) - but skips accumulation on replay via
  the `last_payout_block` high-water mark. Pipelined massive sync defers the
  payouts of a row another transaction holds (the next batch's posts phase) to
  `_deferred_payouts`, applied in batch order before the next Stage B (part 03).
- **Where**: `massive_sync.sql:1820-2084` (`apply_payouts` `:1838-2042` behind
  `process_payouts_from_staging` `massive_sync.sql:2074-2084`; per-block
  precedence `massive_sync.sql:1855-1886,1918-1926`; versions and fold
  `massive_sync.sql:1887-1936`; replay guard `:2001-2006`; payout sum
  `massive_sync.sql:2010-2018`; scores `:2030-2033`; deferral `:1953-1990,2045-2065`);
  amount helpers `massive_sync.sql:2088-2144` (`legacy_amount` renders NAI JSON
  to `'1.234 HBD'` strings).
- **Impact**: `hive_posts` payout columns exactly mirror what the API must
  serve (part 02 columns); the replay guard is why `_batch_queue` replay is
  safe for payouts.

### 5. The follow machine: 10 actions + 6 resets over 5 tables, last-per-group wins
- **What**: custom_json id `follow` (array `['follow', {...}]`; pre-6M bare
  objects auto-wrapped) with `what` action: `blog`/`follow` -> `follows`;
  `ignore` -> `muted`; `''` (empty) clears follow+mute; `blacklist`/`unblacklist`;
  `follow_blacklist`/`unfollow_blacklist`; `follow_muted`/`unfollow_muted`;
  plus `reset_blacklist` / `reset_following_list` / `reset_muted_list` /
  `reset_follow_blacklist` / `reset_follow_muted_list` / `reset_all_lists`.
  Since 1.28.10 the ops come from the batch's staging (`_ops_staging_b`; 1.28.6:
  `operations_view`), and an action takes effect only when both its accounts
  exist by the end of its block (`hive_accounts.created_at` <= the op's staged
  date, the previous block's), a reset only when its follower does.
  Actions collapse per (follower, following, action-group) - groups:
  follow/blacklist/follow_blacklist/follow_muted - so the batch's last action
  per group among those whose accounts exist is applied, by direct INSERT/DELETE
  on the five tables; a reset runs its typed `reset_*` helper at once and drops
  the follower's earlier list actions (at both releases the phase calls no other
  `follow_ops.sql` helper). `follows` rows also carry `follower_name` (since
  1.28.10; part 02 section 1.4), and the phase records the batch's `muted` /
  `follow_muted` changes in `_batch_mute_changes` for the notification mute
  filter (Key Discovery 6).
- **Where**: `hive/db/sql_scripts/hafapp_api.sql:130-582` (action comment `:156`,
  staged ops `hafapp_api.sql:193-225`, legacy wrap `:226-235`, resets
  `hafapp_api.sql:263-267,314-364`, accounts by block and per-group dedup
  `hafapp_api.sql:384-420`, mute record `:47-121,366-370`); helpers
  `hive/db/sql_scripts/follow_ops.sql:97-417` (+ `flush_follows` procedure
  `follow_ops.sql:419-580`, no caller at either release). Follow events for
  notifications are recorded separately in `_follow_notification_events` because
  the final-state tables can't represent re-follows (part 02 section 2); since
  1.28.10 their flush resolves the names to accounts existing by the event's
  block (`massive_sync.sql:4988-4994`).
- **Impact**: this is the full state machine behind the 5 relationship tables;
  reset actions are bulk deletes; `follow`/`blog` are synonyms, as are the
  mute group semantics used by notification filtering.

### 6. Notification production is threshold-gated and mute-filtered at write time
- **What**: vote notifications (type 17): only if `rshares >= 10e9`,
  `vote_value >= 0.02` (USD-ish HBD), `score >= 0`, voter != author, the post's
  `block_num` (moved by edits) within 97 days of the head block, block inside
  the 90-day window; mutes filter at INSERT: a direct mute of the source by the
  recipient, or mute lists the recipient follows when every one of them mutes
  the source (a followed list that does not keeps the row); snowflake counter =
  2*N to match old Python's two-increment behavior. The post (reply), follow,
  reblog and mention writers apply that filter with the lists as they stood at
  the end of the notification's block when the batch's follows phase changed a
  list it reads (`_batch_mute_changes`, `notification_muted_at`; since 1.28.10),
  otherwise, as the vote writer always does, with the lists as they are. Since
  1.28.10 massive sync runs the mention writer (the post data flush) beside the
  batch's follows phase rather than after it (`hive/indexer/blocks.py:698-715`),
  so it reads the lists and recorded changes committed by then [inferred].
  Reputation-based score for subscribe/reply/reblog/follow/mention kinds (types
  11-16) = `(GREATEST(log10|rep|-9,0)*sign*7.5+25)` (`reputation_score`, 25
  without a reputation row; "multiplied by 7.5 rather than 9 to bring the max
  value to 100 rather than 115", `hive/db/sql_scripts/community.sql:24-26`);
  since 1.28.10 mention scores call `reputation_score()` too (1.28.6 inlined the
  formula). Rows scoring <= 0 are dropped at write time, except while
  `reputation_notification_cut_deferred()` holds (the batches of a first sync, before any
  finalization has completed, or a pending rescore; since 1.28.10;
  `reputation_notification_scores.sql:22-27`), after which the rescore
  rewrites types 11-16 and deletes those rows (part 03, Key Discovery 6).
  Retention: hourly prune of rows older than 90 days
  (`prune_notification_cache`); `clear_muted_notifications` bulk-removes
  muted-pair rows at an initial massive sync's finalization.
- **Where**: `massive_sync.sql:4817-4877` (vote flush; thresholds `:4867-4870`,
  counter comment `massive_sync.sql:4842-4844`), `reputation_score` `:4881-4887`;
  post/follow/reblog flushes `massive_sync.sql:4891-5084`; mutes at a block
  `massive_sync.sql:76-94,4776-4814`; mention scoring
  `hive/db/sql_scripts/hive_post_operations.sql:961,974`; score cut deferral
  `hive/db/sql_scripts/reputation_notification_scores.sql:14-27`;
  `hive/db/sql_scripts/prune_notification_cache.sql:2-14`;
  `hive/db/sql_scripts/clear_muted_notifications.sql:1-11`.
- **Impact**: the notification cache is a *filtered* event stream, not a log -
  thresholds, mutes, and the 90-day horizon are baked in at write time (the
  API only reads).

### 7. One hardcoded `reptracker_app.` reference defeats the configurable schema
- **What**: `reputation_score()` references `reptracker_app.account_reputations`
  with an explicit schema qualifier, while the rest of the codebase binds the
  reptracker schema via `search_path` at deploy time (part 02, Key Discovery 1)
  precisely so `--reptracker-schema-name` can change it. Since 1.28.10 the
  mention writer calls `reputation_score()` instead of joining
  `reptracker_app.account_reputations` itself (1.28.6 had both references).
- **Where**: `massive_sync.sql:4885`.
- **Impact**: running hivemind against a non-default reptracker schema would
  break the write-time scoring of every reputation-scored kind (types 11-16),
  all of which call `reputation_score()` (function creation or execution would
  target the wrong/missing schema) [inferred]. Dormant with
  default deployments; upstream-worthy (part 02's VESTS precision issue, listed with it at
  1.28.6, is fixed since 1.28.8).

---

## Domain notes (condensed)

### Accounts
5 creation ops; first occurrence per name wins; metadata only from 9/23/41;
since 1.28.10 the row's `id` is HAF's account id, taken from HAF's
`accounts_view` by name (1.28.6 numbered rows itself, kept HAF's id in `haf_id`
and inserted in HAF op-id order "to match old Python registration order"): the
insert has no ordering clause, and an account `accounts_view` lacks fails it on
the NOT NULL id; -1 is the '' sentinel and the "no account" id (0 at 1.28.6;
`hive/db/schema.py:134-169`, `hive/db/sql_scripts/utility_functions.sql:42-63`).
A hivemind database created by 1.28.6 cannot be upgraded in place: the table
upgrade refuses one whose `hive_accounts` has `haf_id` and rows, "a full resync
is required" (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`).
Community registration hook fires for new accounts named like `^hive-[123]\d{4,6}$`
(for example `hive-123456`), created after the community start block and not yet a
community (`massive_sync.sql:1102-1167,1171-1205`; pattern `:1194`). It runs only when the start block is
above 0, so `--community-start-block=0` registers no community at all; a testnet needs a positive value
below the block that creates the community account, set before that block is synced
(`massive_sync.sql:1159-1163`). Updates (10/43): empty string
means "don't change" (protocol semantics, comment cites hived's metadata_plugin);
last non-empty per field wins (`massive_sync.sql:1692-1741`). The updates and
`setLastRead` declare an id-ordered `locked` CTE that their UPDATE does not read,
so no pre-lock is taken (both releases) [inferred: PostgreSQL does not run an
unreferenced SELECT in WITH, as `hive/db/sql_scripts/hafapp_api.sql:490-491`
states]; massive Stage B runs both after its parallel lanes (follows among
them), in one transaction with the post counts (`hive/indexer/blocks.py:722-739`),
and live sync after the follows phase (`hive/indexer/blocks.py:1104-1107`).
`notify` custom_json
`setLastRead` updates `lastread_at`, date regex-validated and clamped to block
time (`massive_sync.sql:1748-1813`).

### Posts (create/edit/delete)
Steps (`massive_sync.sql:2160-3079`, map in part 03; massive sync's default
partitioned path, `massive_sync.sql:3081-3731`, states that it writes the same
rows, ids included): since 1.28.10 one post id is reserved per comment op and a
post an op inserts takes `_id_base + seq_id` (`seq_id` = the op's rank among the
batch's comment ops): "A post's id is then its op's rank among all comment ops
of the chain, whatever the batches were" (`massive_sync.sql:2160-2186`);
permlink/category dictionary upsert; root posts via `process_root_posts_batch`;
replies via `process_comments_batch` in dependency waves (live sync and one post
worker; the partitioned path resolves them in one recursive pass), each new
reply also getting a `hive_replies` row under its parent's author that outlives
the reply's deletion (since 1.28.10; part 02 section 1); edits (non-first
occurrences) reuse the first result but bump `updated_at`/`active`/`block_num`
(Step 5c bumps `active` for a post's later edits in the same batch since 1.28.10, while the
ON CONFLICT paths set it at 1.28.6 already; `massive_sync.sql:2584-2604`; the code comment's reason there,
"notification timestamps use hp.block_num - 1", is stale at 1.28.12: the notification flushes
take the time of the block before the op's own block, `massive_sync.sql:4921,4989`,
`hive_post_operations.sql:893,946-948`; `hive_posts.block_num` is read by the vote flush's
97-day test, `massive_sync.sql:4863`, by the feed cache, `root_id` and children count updates to
select the posts of a block range (`update_feed_cache.sql:20`; `update_hive_post_root_id.sql:13`;
`update_hive_posts_children_count.sql:39`), and for deleted versions, which edits
never reach, e.g. `hive_post_operations.sql:876`, `massive_sync.sql:1626,1671,4420`); tags re-derived for root posts (last edit's tags
override creation), since 1.28.10 staged in op order and applied after the posts
phase (in massive sync's Stage B) by `process_post_tags_from_staging` through
`process_tags_batch`
(`massive_sync.sql:2707-2792,3843-3875`;
`hive/db/sql_scripts/hive_post_operations.sql:595-651`); comment_options applied
last-per-post incl. beneficiaries extension extraction
(`massive_sync.sql:2608-2685`); deletes: op 73 keys suppress their matching op 17
(`massive_sync.sql:2243-2253`), simple deletes are bulk ("At full chain scale
(783K delete ops), this replaces ~4.7M individual queries",
`massive_sync.sql:2812-2816`), and since 1.28.10 every deleted version goes to
`_deleted_posts` for the later reblogs, post-tags and post-count steps (massive
sync's Stage B), which remove its reblogs, its author's feed-cache row (rebloggers'
feed-cache rows stay) and its post tags and take
it off its author's `hive_accounts.post_count` (+1 per inserted post; 1.28.6
removed those rows inside the posts phase and stored no count;
`massive_sync.sql:1540-1547,3807-3875`); delete-create cycles replay in chain
order across pairs, producing NEW post ids (votes don't carry over): Step 2b
picks every op of a pair from its first delete on and, transitively, the later
ops of replies under replayed pairs, and Step 7b runs them, each comment op
resolving its parent at that point and each comment_options op applying to the
row then live (since 1.28.10, `massive_sync.sql:2357-2399,2796-2985`; 1.28.6
replayed pair by pair, then re-applied comment_options and re-linked children of
deleted rows, its steps 7c/7f/7g).

### Reblogs
custom_json id `follow` OR `reblog`, inner `['reblog', {...}]` (bare object
tolerated pre-6M); exactly one posting auth, zero active auths, and
`data.account == auth` required; `"delete": "delete"` literal unreblogs. Since
1.28.10 posts resolve as live at the end of the batch (created by its last block
and not deleted by then), ops from blocks before that version's creation are
ignored, and per (author, permlink, account) the batch's last delete is kept
when no create follows it, else the first create after it (1.28.6: the last op
won); ANY delete in the batch also purges prior-batch feed entries via
`delete_reblog_feed_cache` (`hive/db/sql_scripts/delete_reblog_feed_cache.sql:6-43`);
inserts land in `hive_reblogs` (ids drawn in (author, permlink, account) order)
and, via `update_feed_cache`, in `hive_feed_cache`. Since 1.28.10 the phase first
removes the `hive_reblogs` and own-feed rows of the post versions the batch's
posts phase deleted (`massive_sync.sql:1530-1685`; cleanup `:1540-1547`; early
ops `massive_sync.sql:1617-1627`, kept op `:1629-1644`).

### Communities
`process_community_from_staging` phases: 1 = state ops
(`subscribe`,`unsubscribe`,`updateProps`,`setRole`,`setUserTitle`) committed
BEFORE posts; 2 = post-targeting ops
(`mutePost`,`unmutePost`,`pinPost`,`unpinPost`,`flagPost`) after posts; 0 = all
(unused by the callers at 1.28.12 - live calls 1 then 2, part 03)
(`massive_sync.sql:4535-4560`; key checks `:4001-4020`, dispatch `:4078-4384`). The actor is
the posting auth; `account` in the payload is the target: the account given a role or title, or the
author of the post (`massive_sync.sql:4029-4031`, `:4054-4061`). Action authorization &
effects live in `process_community_op` (`massive_sync.sql:3959-4495`) +
`hive/db/sql_scripts/community.sql` (role threshold checks
`hive/db/sql_scripts/community.sql:80-152`); payload validation helpers
(`_validate_json_keys`, `_validate_str`, `_is_valid_lang`,
`massive_sync.sql:3885-3954`); team notifications via `_community_notify_team`
(`massive_sync.sql:4498-4529`) and error notifications (type 10, written only for a failed
subscribe, unsubscribe, setRole or setUserTitle: the failure rows of the post actions and of
updateProps carry a NULL field, so the record test at `massive_sync.sql:4481` fails;
`hive/db/sql_scripts/community.sql:89-90`); the
notifications number themselves by a per-block counter that
`process_community_from_staging` carries from op to op
(`massive_sync.sql:4661-4674`; the `community_op_counter` sequence created at
`massive_sync.sql:9` is read by no code at either release). Since 1.28.10 each
successful setRole (action 1), setUserTitle (2), mutePost (3), unmutePost (4),
pinPost (5), unpinPost (6) and flagPost (7) also writes a `hive_moderation_log`
row (old/new value, notes, block, date) at any block past the community start
block, not only inside the 90-day notification window
(`massive_sync.sql:4189-4201,4221-4228,4245-4252,4274-4281,4303-4310,4332-4339,4361-4368`);
a pinPost/unpinPost/flagPost on a post deleted later in the same batch, when no version
of it is live by phase 2 (a post re-created later in the batch is found and acted on like
any live post, `massive_sync.sql:4263-4264,4389-4396`), acts on
the version live at the op when the function's checks pass on it (pin/unpin set
that row's `is_pinned`; the action is logged; no notification is written), while
phase 2 skips a mutePost/unmutePost followed in the batch by a delete of the same
post (both releases) (`massive_sync.sql:4385-4478,4645-4659`). Full per-action
semantics (titles,
props schema, flag payloads) intentionally summarized - the dispatch list + files
above are the map.

### Derived state (maintenance functions)
- `update_posts_rshares(post_ids)` -
  vote_rshares/abs_rshares/total_votes/net_votes aggregates + trending/hot scores
  (0 for paid-out posts and comments)
  (`hive/db/sql_scripts/update_posts_rshares.sql:1-67`); since 1.28.10 the full
  recompute is `recalculate_all_posts_votes_and_children()`:
  `prepare_posts_children()`, then `recalculate_posts_votes_and_children(first_id,
  last_id)` over post-id ranges, same formulas, also setting `children`
  (`hive/db/sql_scripts/update_posts_rshares.sql:69-346`); it replaces
  `recalculate_all_posts_rshares()`.
- Hot/trend math (`hive/db/sql_scripts/hot_and_trends.sql:44-126`): log-scaled
  `rshares/10000000` mod-score, sign-preserving (`hot_and_trends.sql:82-98`),
  plus a seconds-since-epoch time component, /10000 for hot
  (`hot_and_trends.sql:75`) and /240000 for trending (`hot_and_trends.sql:56`) -
  the classic ranking pair feeding `sc_trend`/`sc_hot` partial indexes (part 02).
- `update_feed_cache(from,to)` - own top-level posts + reblogs, idempotent
  ON CONFLICT DO NOTHING; NULL range = full rebuild, which no caller passes:
  live sync and finalization pass block ranges
  (`hive/db/sql_scripts/update_feed_cache.sql:1-32`).
- Children counts: per-range in live (`update_hive_posts_children_count`), and a
  full count by `prepare_posts_children` into `__post_children` that the
  recompute above applies on an initial massive sync's finalization
  (`hive/db/sql_scripts/update_posts_rshares.sql:86-153`; since 1.28.10
  `update_all_hive_posts_children_count` no longer exists) (parts 02/03).
- Mentions: regex `@name` extraction
  (`hive/db/sql_scripts/hive_post_operations.sql:836-983`; the mention regex at
  `hive_post_operations.sql:874`), since 1.28.10 per post and per block it had
  comment ops in, from its body at the end of that block, on the version live
  then, naming accounts created by then; the notifications (type 16) of a
  mention's last unbroken run of blocks, up to the post's last snapshot in the batch,
  are written, one per block, and `hive_mentions.block_num` is that run's first block;
  a mention missing from that last snapshot gets none, and the batch deletes its earlier
  type-16 rows and `hive_mentions` row (`hive_post_operations.sql:888-911,928-941`); massive sync skips the
  blocks at or before the 90-day notification block (since 1.28.10; 1.28.8
  skipped only whole batches before it) (`hive/indexer/post_data_cache.py:119-135`,
  `hive/indexer/blocks.py:681,700-715`); hourly `Mentions.refresh()` deletes
  too-old mentions via `delete_hive_posts_mentions`
  (`hive/indexer/mentions.py:13-18`).
- `update_communities_posts_and_rank` at live blocks divisible by 200 but not by
  1200 (those run the hourly actions) + at an initial massive sync's
  finalization (part 03) (`hive/indexer/blocks.py:1370-1381`,
  `hive/db/db_state.py:2225-2229`).

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Accounts from 5 ops | hive/db/sql_scripts/massive_sync.sql | 1102-1167 | Names per op type; metadata; id = HAF's account id |
| Votes merge + guards | hive/db/sql_scripts/massive_sync.sql | 1212-1523 | 0+72 per-block fold; 905693 scale; replay guard |
| Reblog parsing/rules | hive/db/sql_scripts/massive_sync.sql | 1530-1685 | Auth rules; legacy form; first create after last delete |
| Account metadata updates | hive/db/sql_scripts/massive_sync.sql | 1692-1741 | Empty=no-change; per-field last-wins |
| setLastRead | hive/db/sql_scripts/massive_sync.sql | 1748-1813 | notify custom_json -> lastread_at |
| Payout mirror | hive/db/sql_scripts/massive_sync.sql | 1820-2084 | 51/53/61/72 per-block precedence; replay guard |
| Amount helpers | hive/db/sql_scripts/massive_sync.sql | 2088-2144 | legacy_amount / sbd_amount |
| Posts steps 0-8 | hive/db/sql_scripts/massive_sync.sql | 2160-3079 | Ids, waves, edits, tags, options, deletes, chain-order replay |
| Posts in partitions; Stage B post counts + tags | hive/db/sql_scripts/massive_sync.sql | 3081-3875 | Default massive path; post_count; hive_post_tags |
| Community dispatch + phases | hive/db/sql_scripts/massive_sync.sql | 3959-4680 | 10 actions; moderation log; phase 1/2 split |
| Muted-parent propagation | hive/db/sql_scripts/massive_sync.sql | 4691-4769 | Batch + full variants |
| Notification flushes | hive/db/sql_scripts/massive_sync.sql | 4776-5084 | Mutes at a block; vote thresholds; rep score; 4 kinds |
| Community/mute gating | hive/db/sql_scripts/hive_post_operations.sql | 51-113 | topic/journal/council rules; reason bits |
| Batch post fns | hive/db/sql_scripts/hive_post_operations.sql | 441-1026 | roots/comments/tags/mentions/deletes |
| Mention extraction + score | hive/db/sql_scripts/hive_post_operations.sql | 836-983 | Per-block snapshots; regex; reputation_score() |
| Follow machine | hive/db/sql_scripts/hafapp_api.sql | 130-582 | Actions, resets, groups, accounts by block |
| Follow table helpers | hive/db/sql_scripts/follow_ops.sql | 97-417 | insert/delete/reset per table (only reset_* called) |
| Role names | hive/db/sql_scripts/postgrest/utilities/get_role_name.sql | 9-16 | -2..8 enum |
| Community registration | hive/db/sql_scripts/community.sql | 80-195 | Role thresholds; id=account id; owner=8 |
| Rshares/rank maintenance | hive/db/sql_scripts/update_posts_rshares.sql, hot_and_trends.sql | 1-346, 44-126 | Aggregates (+ children in the full recompute); hot/trend formulas |
| Feed cache fill | hive/db/sql_scripts/update_feed_cache.sql | 1-32 | Posts + reblogs; NULL = full |
| Prune / clear notifications | prune_notification_cache.sql / clear_muted_notifications.sql | 2-14 / 1-11 | 90d hourly prune; muted purge |
| Mentions refresh | hive/indexer/mentions.py | 13-18 | Hourly old-mention deletion |

## Cross-references to existing parts

- **hive-core KB** `reference/operations.md`: the id->operation table (0, 1, 9,
  10, 14, 17, 18, 19, 23, 30, 41, 43 real; 51, 53, 61, 72, 73 virtual - ids
  and vop trigger conditions match hivemind's usage), HF19 for
  ineffective_delete_comment, comment_options semantics.
- **Part 02**: table shapes these handlers fill; muted_reasons bitmask;
  NotifyType ids (17=vote; 11-16 rep-scored kinds); snowflake ids;
  `community_op_counter` (created, read by no code).
- **Part 03**: phase ordering & transactions; deferred rshares/vote
  notifications; `_follow_notification_events`; the fills that call
  `recalculate_all_posts_votes_and_children` (by post-id ranges),
  `propagate_all_muted_parents`, `clear_muted_notifications`,
  `flush_vote_notifications_for_blocks(1, head)` (since 1.28.8 a catch-up
  backfills its own range), and the reputation rescore of types 11-16.

## Open Questions

- Per-action community semantics (updateProps schema, flagPost payloads, title
  validation) were summarized, not exhaustively mapped - a future zoom if API
  work (parts 05-07) needs them.
- `process_community_from_staging(_phase => 0)` and `_cutoff_op_id` have no
  live callers - confirm intent upstream.
- The exact trending/hot time-decay constants (`hot_and_trends.sql`) deserve a
  side-by-side with condenser's historical formulas if anyone relies on parity.
- Upstream-worthy: the hardcoded `reptracker_app.` reference in
  `reputation_score()` (Key Discovery 7).
