# Hivemind: Operation Semantics (cheat sheet)

Anchor `1.28.12` (`d280197685`).
Depth: findings part 04. Handlers live in
`massive_sync.sql`, `hive_post_operations.sql`, `hafapp_api.sql`,
`follow_ops.sql`, `community.sql`.

## The op filter (staging)

`load_ops_staging` stages `op_type_id IN (0,1,9,10,14,17,18,19,23,30,41,43,
51,53,61,72,73)`; custom_json (18) only for ids
`follow`/`reblog`/`community`/`notify` (HAF `custom_json_type_id`). Date quirk:
vops (>= 50) get the CURRENT block's timestamp, real ops the PREVIOUS block's.
In massive sync a batch normally comes from a prefetch with the same filter and
date rule (part 03, Key Discovery 1).

| id | Operation | Effect |
|----|-----------|--------|
| 0 | vote | vote_percent + last_update |
| 1 | comment | post create/edit (dependency waves; since 1.28.10 massive sync with `--massive-post-workers` > 1, default 4, resolves replies in one recursive pass) |
| 9 / 23 / 41 | account_create / create_claimed / with_delegation | new account + metadata |
| 14 / 30 | pow / pow2 | miner account (no metadata; pow2 name nested) |
| 10 / 43 | account_update / account_update2 | json_metadata (both), posting_json_metadata (43 only); empty string = no change |
| 17 | delete_comment | delete / delete-create cycles |
| 18 | custom_json (4 ids) | follows / reblogs / community ops / setLastRead |
| 19 | comment_options | max_accepted_payout, percent_hbd, allow_*, beneficiaries |
| 51 | author_reward (vop) | author_rewards_{hive,hbd,vests} |
| 53 | comment_reward (vop) | author_rewards units; total/curator payout strings; `payout` = total+curator+beneficiary; zeroes pending |
| 61 | comment_payout_update (vop) | is_paidout, payout_at, cashout_time='infinity', zero pending + total_vote_weight; sc_hot/sc_trend 0 (since 1.28.10) |
| 72 | effective_comment_vote (vop) | weight/rshares/is_effective (rshares **x1e6 before block 905693**); pending_payout + total_vote_weight (blocks past the safe-cashout block, part 03 section 3) |
| 73 | ineffective_delete_comment (vop) | cancels the matching op-17 delete (pre-HF19) |

Accounts (9/14/23/30/41): since 1.28.10 `hive_accounts.id` is HAF's account
id; -1 is the '' sentinel and the id of "no account" (0 at 1.28.6). A database
created by 1.28.6 cannot be upgraded in place ("a full resync is required";
part 04, Accounts).

Payouts, since 1.28.10 per (author, permlink, block): within a block 53
supersedes 72's pending data and 61 finalizes; each block updates the post
version live at the end of that block, and a version's blocks fold to each
column's latest non-NULL value (1.28.6: one pass per batch, live version only).
`author_rewards` accumulates every block's 53 (1.28.6: only the batch's last),
guarded by the `last_payout_block` high-water mark. Votes, since 1.28.10, fold
per (voter, author, permlink, block): the block's last 0-op + last 72-op, on
the post version live at the end of that block; the blocks then fold to the
last block's post/percent/time and the last effective block's weight/rshares,
with `num_changes` = sum over blocks of GREATEST(ECV count, 1) minus 1 (1.28.6:
ECV count - 1 per batch), replay-guarded by block_num. A block with no ECV
(e.g. a vote on a paid-out comment) counts one change and sets no
weight/rshares (part 08, Key Discovery 12).

## Follow custom_json (id `follow`)

Array `['follow', {follower, following, what: [action]}]` (bare object
auto-wrapped pre-block-6M). Since 1.28.10 an action counts only when both its
accounts exist by the end of its block (a reset: its follower); per (follower,
following, group) the batch's last counted action wins. A reset applies at
once and drops the follower's earlier actions on the lists it resets.

| Action | Table | Group |
|--------|-------|-------|
| blog / follow | follows | follow_group |
| ignore | muted | follow_group |
| '' (empty) | clears follows + muted | follow_group |
| blacklist / unblacklist | blacklisted | blacklist_group |
| follow_blacklist / unfollow_blacklist | follow_blacklisted | follow_blacklist_group |
| follow_muted / unfollow_muted | follow_muted | follow_muted_group |
| reset_blacklist / reset_following_list / reset_muted_list / reset_follow_blacklist / reset_follow_muted_list / reset_all_lists | bulk deletes | - |

## Reblog custom_json (ids `follow` OR `reblog`)

`['reblog', {account, author, permlink[, delete: "delete"]}]` - exactly 1
posting auth, 0 active auths, `account` == auth; since 1.28.10 the post
resolves as live at the end of the batch, ops from blocks before that version's
creation are ignored, and per (author, permlink, account) the first create after
the batch's last delete wins, else that delete (1.28.6: the last op); any delete
also purges prior feed entries. The batch's deleted post versions lose their
reblogs and their author's feed-cache row in this phase (in the posts phase at
1.28.6).

## Community custom_json (id `community`)

Two-phase: phase 1 state ops (`subscribe`, `unsubscribe`, `updateProps`,
`setRole`, `setUserTitle`) BEFORE posts; phase 2 post ops (`mutePost`,
`unmutePost`, `pinPost`, `unpinPost`, `flagPost`) after. The actor is the
posting auth; `account` in the payload is the target: the account given a role
or title, or the author of the post. Communities are
new accounts named like `^hive-[123]\d{4,6}$`, registered at creation past the
community start block (a start block of 0 turns registration off: no account ever becomes a
community); `hive_communities.id` = the account id (HAF's account
id since 1.28.10); the community account itself gets role 8 (owner). Since
1.28.10 each successful setRole, setUserTitle, mutePost, unmutePost, pinPost,
unpinPost and flagPost also writes a `hive_moderation_log` row, also outside
the 90-day notification window (part 04, Communities).

**Posting gate** (`process_community_post`, inlined by the batch insert paths; at post insert):

| Community type | Rule |
|----------------|------|
| 1 topic | never muted |
| 2 journal | comments free; top posts need role >= 2 (member) |
| 3 council | everything needs role >= 2 |

Failing => `is_muted` + reason bit 1 (COMMUNITY_TYPE); muted parent => bit 2
(PARENT) on the comment. At the finalization of an initial massive sync
(`is_initial_massive`: the sync spans more than 2,000,000 blocks)
`propagate_all_muted_parents` marks the descendants of posts muted by
moderation (bit 0) with bit 2; the per-batch variant has no reachable caller
(both releases; live sync runs neither).

## Notifications (write-time production)

| Kind (type_id) | Trigger | Score | Extra gates |
|----------------|---------|-------|-------------|
| vote (17) | effective votes | payout-based (`calculate_notify_vote_score`) | rshares >= 10e9, value >= 0.02 HBD, score >= 0, voter != author, vote's block within 90 d of the irreversible block, post's `block_num` (moved by edits) within 97 d of head, mute-filtered (direct, or every followed mute list mutes the voter), counter = 2xN |
| subscribe (11), reply/reply_comment (12/13), reblog (14), follow (15) | subscribes/posts/reblogs/follow events | reputation `*7.5+25` (25 without a reputation row) | 90-day window; score > 0 cut (below) |
| mention (16) | regex `@name` in bodies, per post and block (since 1.28.10) | same formula, via `reputation_score()` (since 1.28.10; inlined at 1.28.6) | 90-day window (massive sync parses only blocks past it, since 1.28.10); hourly old-mention cleanup |
| community kinds (1-9) + error (10) | registration (1), community ops | fixed (e.g. 35) | per-block counters; the `community_op_counter` sequence is read by no code (both releases) |

Reputation-scored kinds (11-16) drop a row scoring <= 0 at write time, except
while `reputation_notification_cut_deferred()` holds (a first sync's batches,
before any finalization completed, or a pending rescore); the rescore (at
finalization, or later in live sync) rewrites types 11-16 and deletes the rows
scoring <= 0 (since 1.28.10; 1.28.6 rewrote 12-15 and deleted none; part 03,
Key Discoveries 6-7). The reply, follow, reblog and mention writers apply the
mute filter with the lists as they stood at the end of the notification's
block when the batch's follows phase changed a list they read (since 1.28.10;
massive sync runs the mention writer beside that phase [inferred: it sees what
the phase committed by then]), else, like the vote writer, with the lists as
they are (part 04, Key Discovery 6).

Retention: hourly prune of rows older than 90 days; `clear_muted_notifications`
purges muted pairs at an initial massive sync's finalization.
`setLastRead` (custom_json `notify`)
updates `hive_accounts.lastread_at` (regex-validated, clamped to block time).

## Derived-state maintenance

| Function | Purpose |
|----------|---------|
| update_posts_rshares / recalculate_all_posts_votes_and_children | vote aggregates + sc_trend/sc_hot (0 for paid-out posts and comments); the full recompute (since 1.28.10, replacing recalculate_all_posts_rshares) also sets `children` |
| hot_and_trends.sql | log10(rshares/1e7) mod-score + time component (sec/10000 hot, sec/240000 trending) |
| update_feed_cache | own top posts + reblogs -> hive_feed_cache (NULL range = full; no caller passes it) |
| update_hive_posts_children_count / prepare_posts_children | children counters (by block range / full count into __post_children for the full recompute, since 1.28.10) |
| update_hive_posts_root_id | repairs root posts left with the old root_id 0 placeholder; since 1.28.10 root posts are inserted with root_id = own id |
| update_communities_posts_and_rank | community rank (live ranges ending at a block divisible by 200 but not 1200; an initial massive sync's finalization) |
| process_hive_post_mentions / delete_hive_posts_mentions | mention extraction (per post and block since 1.28.10) / hourly prune of rows older than 90 days |

## Gotchas

- One reference hardcodes `reptracker_app.`: `reputation_score()`, which every
  writer of types 11-16 calls (the mention writer since 1.28.10; 1.28.6 also
  joined the table in mention scoring) - a custom `--reptracker-schema-name`
  breaks their write-time scoring [inferred].
- Edits bump `hive_posts.block_num` (vote notifications test the post's 97-day
  age on it), `updated_at` and `active` (since 1.28.10 also for a post's later edits
  within one batch, whose `active` 1.28.6 did not update). Since 1.28.10 each vote
  block lands on the post version live at the end of that block, so a vote cast
  before a delete and re-create stays on the deleted version.
- Delete-create cycles mint NEW post ids (votes do not carry over). Since
  1.28.10 ids are reserved per comment op (a post takes `_id_base + seq_id` of
  the op that creates or re-creates it), and the cycles replay in chain order
  across pairs: each comment op resolves its parent then and each
  comment_options op applies to the row live then, with no re-link step (1.28.6
  re-linked children and re-applied comment_options).
- Last edit's tags fully override creation tags for root posts (since 1.28.10
  applied after the posts phase, in massive sync by Stage B).
- `posting_json_metadata` comes from op 43 only; before HF21 hived's metadata
  plugin and HAF also copy an op 10 `json_metadata` into it (part 08, Key
  Discovery 8).
