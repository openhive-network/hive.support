# Hivemind Part 08 - L1 Consistency Cross-Check (hivemind vs hive-core)

**Anchors:** hivemind `1.28.12` (`d280197685`, worktree
`workspace/hivemind/d280197685/`) cross-checked against hive-core `1.28.11`
(`523aafd5cd`, worktree `workspace/hive-core/523aafd5cd/`); HAF `1.28.12`
(`8fde41c10a`, worktree `workspace/haf/8fde41c10a/`) embeds as its `hive` submodule
the hived commit after it (`f3165499e`, exit codes, no protocol change). HAF is
consulted where L1 semantics live in HAF.

**Scope:** hivemind is an L2 that RE-DERIVES protocol semantics instead of
reading hived state. Every re-derivation embeds an assumption about how Hive
works. This part enumerates those assumptions and verifies each against
hive-core source, classifying:

- **CONSISTENT** - verified match with L1;
- **LEGACY-DELIBERATE** - faithful port of old hivemind/condenser behavior
  that knowingly deviates from L1 precision;
- **GAP** - a real inconsistency (wrong or missing relative to L1);
- **APPROXIMATION** - close-enough model with bounded drift.

Citations: hivemind paths as in parts 01-07; hive-core paths prefixed `core:`,
HAF paths `haf:`.

---

## Summary

The cross-check found **no false L1 assumption in hivemind's payout, vote,
delete, or hardfork-constant logic** - the subtle constants (HF1 block 905693
rshares scaling, HF17 block 10629455, cumulative pre-HF19 reward vops,
comment_payout_update emission rules) all check out exactly. It found **one
genuine data gap** (accounts created by hardfork code - the DHF treasuries -
never enter `hive_accounts`), **one dead L2 flag** (`is_declined` has no
producer), and a set of **deliberate legacy deviations** worth knowing:
the processors of social custom_jsons skip active-auth ops, `author_payout_value`
silently includes the beneficiary cut, and post timestamps carry the previous
block's time (3 s behind their blocks unless a slot was missed). Two smaller differences: before HF21 hivemind does not copy an
`account_update`'s `json_metadata` into `posting_json_metadata` as hived's
metadata plugin and HAF do (Discovery 8), and its seeded genesis accounts
carry HAF's ids only on a mainnet hived build (Discovery 9).

---

## Key Discoveries

### 1. GAP: hardfork-created accounts (the treasuries) never enter hive_accounts
- **What**: hivemind creates accounts only from ops 9/14/23/30/41
  (`massive_sync.sql:1102-1167`). But L1 also creates accounts in hardfork code:
  `steem.dao` at HF21 and `hive.fund` at HF24, each when the name is still free
  (`core:libraries/chain/database_hardfork.cpp:428-432,547-551` - each with an
  `account_created_operation`, vop id 80, which the hive-core KB
  `reference/operations.md` (Virtual Operations table) lists for "All account
  creation methods"). Hivemind does not stage vop 80 (`massive_sync.sql:737`),
  and only 4 of the genesis accounts are hand-seeded
  (`hive/db/schema.py:154-157`), so both treasury accounts are absent from
  `hivemind_app.hive_accounts`.
- **Mainnet correction (empirical, 2026-08-02)**: on the REAL chain this gap
  is neutralized by historical accident. Both names were registered as
  ORDINARY accounts months before their hardforks - `steem.dao` created
  2019-02-11 (HF21: 2019-08-27), `hive.fund` created 2020-03-18 (HF24:
  2020-10-14) per `condenser_api.get_accounts` - so they entered history via
  regular creation ops that hivemind ingests; the hardfork code found them
  existing and only emptied their authorities (both show keyless owner/active
  and self-recovery). Production `bridge.get_profile` works for both
  (steem.dao: 73 followers, hive.fund: 83 - proving follows of them work
  too).
- **What remains true**: hivemind ignores vop 80, so the gap is LATENT: any
  future hardfork-created account whose name was not pre-registered, and any
  from-scratch chain (testnet/mirrornet) where the treasury names are free at
  HF time, produces accounts that exist on L1 but not in `hive_accounts`
  (mention join drops, follow resolution drops, get_profile errors). A hived
  build with `IS_TEST_NET` or `HIVE_CONVERTER_ICEBERG_PLUGIN_ENABLED` creates
  both treasuries at genesis instead
  (`core:libraries/chain/database_init.cpp:267-272`), announced only by vop 80
  at block 1 (Discovery 9), so there they are absent too [inferred].
- **Impact**: none observed on mainnet today; robustness/portability issue
  only. Fix shape if desired upstream: stage vop 80.

### 2. CONSISTENT: the pre-905693 rshares x1e6 scaling IS the HF1 vesting split
- **What**: hivemind multiplies `effective_comment_vote.rshares` by 1,000,000
  for `block_num < 905693` (`massive_sync.sql:1285-1288`). hive-core KB
  `reference/hardforks.md:11`: HF1 activated at block **905,693** and its
  payload was the **vesting share split (all VESTS x1,000,000)**. Pre-HF1
  rshares derive from unsplit VESTS, so they are 1e6 smaller; hivemind
  normalizes the whole history to post-split scale.
- **Impact**: the magic constant is exactly right, and now has its L1
  explanation on record. Any re-derivation of trending/vote data from raw
  vops must replicate it.

### 3. CONSISTENT: safe-cashout block 10629455 == HF17, and the 7-day rule holds
- **What**: `Blocks.set_end_of_sync_lib` treats posts older than
  `block_before_irreversible('7 days')` (LIB - 201600 blocks, or LIB itself
  while HAF is not instance-ready and the LIB block is at least 7 days old,
  Discovery 14) as certainly-paid only once LIB is at or past block
  10629455, "posts created before HF17 could stay unpaid forever"
  (`hive/indexer/blocks.py:251-265`).
  hive-core KB `reference/hardforks.md:27`: HF17 = block **10,629,455**
  (2017-03-30), the reward-fund rework that unified cashout to the single
  7-day window (`reference/economics.md`). Exact match, correct semantics on
  both sides of the boundary.

### 4. CONSISTENT (with one misnamed L1 field): payout mirroring matches vop emission
- **What**: at emission (`core:libraries/chain/database_comment.cpp:255,319-333`),
  `comment_reward_operation` is filled with: vop `payout` = the TOTAL claimed
  reward in HBD; **`total_payout_value` = the AUTHOR-ONLY portion** (HBD +
  HIVE + vesting parts converted to HBD - despite the "total" name; struct
  comments at `core:libraries/protocol/include/hive/protocol/hive_virtual_operations.hpp:88-93`);
  `curator_payout_value` and `beneficiary_payout_value` separate; and
  pre-HF19 all three value fields are CUMULATIVE across cashouts
  (`add_payout_values` at `core:libraries/chain/database_comment.cpp:322-331`).
  Hivemind (part 04): `payout = total + curator + beneficiary` reconstructs
  the vop's total (`massive_sync.sql:2010-2018`; consistent); the latest
  comment_reward of each post version wins (the last of each block, then the
  latest block, `massive_sync.sql:1873-1875,1915-1917`), which is correct
  precisely BECAUSE the pre-HF19 fields are cumulative (consistent);
  `author_rewards` (per-cashout, HIVE satoshis) adds every block's
  comment_reward (`massive_sync.sql:1913-1914,2002-2006`), matching its
  non-cumulative nature (consistent).
- **Impact**: a re-derivation minefield navigated correctly; documented here
  because the field naming invites the opposite (wrong) reading.

### 5. LEGACY-DELIBERATE: `author_payout_value` includes the beneficiary cut
- **What**: the bridge post object computes
  `author_payout_value = payout - curator_payout_value`
  (`postgrest/utilities/create_bridge_post_object.sql:130-141`); the condenser
  object has no `author_payout_value` field and writes the same difference into
  `total_payout_value` (`create_condenser_post_object.sql:67-107`, assignments at
  `create_condenser_post_object.sql:75` and `:106`). Since `payout` = author +
  curator + beneficiary (Discovery 4), the result = author + beneficiary -
  beneficiary rewards are presented as author payout. This mirrors old
  hivemind/condenser exactly (same subtraction).
- **Impact**: not a bug to fix silently (API compatibility), but an L1
  imprecision every consumer comparing against `author_reward_operation`
  values will hit on posts with beneficiaries.

### 6. LEGACY-DELIBERATE: the processors of social custom_jsons skip active-auth ops
- **What**: L1 accepts custom_json with active auths, posting auths, or any
  mix (>= 1 total; `core:libraries/protocol/hive_operations.cpp:423-429`).
  The processors of follows (`hafapp_api.sql:216-224`), reblogs
  (`massive_sync.sql:1572-1578`), setLastRead (`massive_sync.sql:1764-1767`)
  and community ops (`massive_sync.sql:4602-4608`) require EXACTLY one posting
  auth and zero active auths, silently skipping everything else.
- **Impact**: a follow/reblog/community op signed with an active key is valid
  on-chain, charged RC, included in blocks - and its processor skips it. Same
  as old hivemind (compat), but an L1-capability mismatch integrators should
  know: always broadcast social custom_jsons with posting auth.

### 7. CONSISTENT (security): actor identity is enforced against the auth
- **What**: follows require `follower == required_posting_auths[0]`
  (`hafapp_api.sql:256-257`), reblogs require `account == auth`
  (`massive_sync.sql:1610-1615`), community ops resolve the ACTOR from the auth
  account, not from payload fields (`massive_sync.sql:4030`).
- **Impact**: payload spoofing (naming someone else as follower/account) is
  neutralized - consistent with L1's authorization model even though L1 never
  interprets the payloads.

### 8. CONSISTENT: "empty metadata = no change" matches the canonical L1-side rule
- **What**: hived's consensus code does not store account metadata (no
  `json_metadata` handling in `core:libraries/chain/hive_evaluator_account.cpp`'s
  account_update path); hived's `metadata` plugin, which is not in hived's
  default plugin set (hive-core KB `research/hive-core/findings/05-state-objects.md`,
  account_metadata_object), stores it and skips an empty field
  (`core:libraries/plugins/metadata/metadata_plugin.cpp:123-153`), and HAF's
  metadata state provider takes the last NON-EMPTY value per field
  (`haf:src/hive_fork_manager/state_providers/metadata.sql:116-137`).
  Hivemind implements the identical rule with per-field last-non-empty
  aggregation (`massive_sync.sql:1712-1735`); the "metadata_plugin.cpp" its
  code comment cites (`massive_sync.sql:1704-1706`) is that hived plugin. One
  mapping differs: before HF21 the plugin (`core:libraries/plugins/metadata/metadata_plugin.cpp:132-135`) and
  HAF's provider (`haf:src/hive_fork_manager/state_providers/metadata.sql:97-105`,
  through `core:libraries/protocol/forward_impacted.cpp:1117-1123`) also write
  an `account_update`'s `json_metadata` into `posting_json_metadata`, while
  hivemind takes `posting_json_metadata` from op 43 only
  (`massive_sync.sql:1718-1721`), so where L1's `posting_json_metadata`
  holds a pre-HF21 `json_metadata`, hivemind's stays empty until an op 43
  sets it [inferred].

### 9. CONSISTENT: genesis epoch and genesis accounts; one cosmetic drift
- **What**: `hive_genesis_time()` returns 2016-03-24T16:00:00
  (`utility_functions.sql:104-113`) == `HIVE_GENESIS_TIME` 1458835200
  (`core:libraries/protocol/include/hive/protocol/config.hpp:151`) - the
  notification snowflake epoch is exact. The 4 seeded system accounts
  (miners/null/temp/initminer, `hive/db/schema.py:154-157`) are L1's genesis
  set but one: a mainnet hived build's `init_genesis` creates them in this
  order and then `steem` (`core:libraries/chain/database_init.cpp:261-318`;
  `core:libraries/protocol/include/hive/protocol/config.hpp:215,442-446`; hive-core KB
  `research/hive-core/findings/01-protocol-foundation.md`, Genesis State), and
  block 1 emits `account_created` for each
  (`core:libraries/chain/database.cpp:2464-2466,2630-2656`). Hivemind gets
  `steem` from the pow op that mined it on the original chain (per hived's
  comment, `core:libraries/chain/database_init.cpp:300-305`), so with the time
  of the block before that op's block as `created_at`, as for every real op
  (Discovery 13; `massive_sync.sql:729-732,1125`).
- **Account ids (at 1.28.12)**: the seeds carry ids 0-3, HAF's ids for them on
  a mainnet hived build: HAF stores hived's account object id
  (`haf:src/sql_serializer/accounts_collector.cpp:115-122`) and such a build
  creates these four first. Every other account takes its HAF id when its
  creating op is processed (`massive_sync.sql:1148-1156`); -1, the ''
  sentinel (`hive/db/schema.py:153`), means "no account"
  (`utility_functions.sql:52-56`; 0 at 1.28.6). A build with `IS_TEST_NET` or
  `HIVE_CONVERTER_ICEBERG_PLUGIN_ENABLED` creates both treasuries between
  `null` and `temp` (`core:libraries/chain/database_init.cpp:267-272`), so
  there HAF gives `temp` and `initminer` ids 4-5 while hivemind seeds them at
  2-3 [inferred]. A database created by 1.28.6 cannot be upgraded in place:
  the upgrade refuses it, "a full resync is required"
  (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`; part 02,
  section 7, Upgrade machinery).
- **Cosmetic**: hivemind seeds their `created_at` as 16:05:00 (block-1 time)
  while L1 creates them at genesis 16:00:00 - a 5-minute display drift on 4
  accounts.

### 10. CONSISTENT: comment_payout_update semantics exactly match emission rules
- **What**: hivemind treats CPU (op 61) as "final - is_paidout, cashout
  'infinity', zero pending" (part 04; `massive_sync.sql:1920-1924,2022-2029`).
  L1 emits CPU at cashout only
  `if( has_hardfork( HIVE_HARDFORK_0_17__769 ) || payout_time == maximum() )`
  (`core:libraries/chain/database_comment.cpp:377-379`) - i.e. post-HF17
  always at the (single) final cashout, pre-HF17 only when NO further cashout
  is scheduled. Intermediate pre-HF17 cashouts emit comment_reward without
  CPU, and hivemind correspondingly zeroes pending without marking paidout.
- **Impact**: the multi-cashout era is modeled correctly - a place where a
  "CPU fires at every payout" assumption would have corrupted pre-2017 state.

### 11. GAP (vestigial): nothing has written `is_declined` since the 2020 rewrite
- **What**: `hive_posts.is_declined` (`schema/create_tables.sql:43`) has no
  producer in the entire tree - the comment_options handler
  (`massive_sync.sql:2609-2685`) does not derive it from
  `max_accepted_payout == 0.000 HBD` (the L1 payout-decline mechanism,
  hive-core KB `reference/operations.md` comment_options). History (from
  git): the column was added to the posts cache table by `758fabeb8`
  (2017-12-08) and filled by the indexer from `c8b79af8a` (2017-12-11) on; the
  rewrite of 2020 moved it to `hive_posts` (`d7269c254`) and removed that
  writer (`74e8d6a34`, 2020-07-30). So it is a flag that lost its writer, and
  no release since has one (grepped: v1.24.0, v1.24.2, v1.25.2, v1.26.0,
  1.27.10, 1.28.6, 1.28.8, 1.28.11, 1.28.12). Since 1.28.8 its only readers
  are the two pending-rewards REST endpoints
  (`endpoints/accounts/get_account_pending_author_rewards.sql:99`,
  `endpoints/accounts/get_account_pending_curation_rewards.sql:79`), whose
  `is_declined` branches never fire; a declined post still contributes 0
  there through their `max_accepted_payout` cap
  (`get_account_pending_author_rewards.sql:100`,
  `get_account_pending_curation_rewards.sql:81`).
- **Impact**: zero user-visible effect - the API never exposes the flag, and
  frontends detect "Declined" from `max_accepted_payout == '0.000 HBD'`
  (which hivemind mirrors correctly); payout math is also right (declined
  posts get CPU but no comment_reward, so payout stays 0 and pending zeroes
  at cashout). The real hazards: (a) anyone querying the COLUMN directly
  (analytics, HAF apps, agents reading the schema) gets FALSE for every post
  ever - silently wrong data; (b) declined posts take part in trending and
  hot like any other (scores from vote rshares and age,
  `update_posts_rshares.sql:54-55`), and through pending payouts that will
  pay 0 in the payout-sorted lists, the sums of `payout_stats_view`, the
  totals of `condenser_api.get_trending_tags` and the ranking of communities
  (`condenser_api_get_trending_tags.sql:23,37`; `update_communities_rank.sql:15,23`) -
  internally consistent, but payout-sorted surfaces can show never-paying posts. Recommend upstream:
  drop the column, or wire it if decline-aware filtering is wanted.

### 12. CONSISTENT: ECV fires for every vote application, including unvotes
- **What**: `effective_comment_vote_operation` is pushed at the end of both
  vote-evaluator paths (`core:libraries/chain/hive_evaluator_social.cpp:604,853`),
  including weight-0 unvotes (rshares 0 from HF14 on; before HF14 the pre-HF20
  path still gives a weight-0 vote rshares of at least 1,
  `core:libraries/chain/hive_evaluator_social.cpp:355-366,381`); a vote on a paid-out comment (no
  cashout object, or a payout time at maximum, which the pre-HF20 path tests only
  from HF12) gets none, as both paths return before any state change
  (`core:libraries/chain/hive_evaluator_social.cpp:329-333,622-625`;
  hive-core KB `research/hive-core/findings/04-chain-evaluators.md`,
  vote_evaluator). Hivemind's merge model (type 0 gives percent/time, type 72
  gives weight/rshares/is_effective, `num_changes` = the sum over the vote's
  blocks of max(ECV count, 1), minus 1, `massive_sync.sql:1297-1307,1396`) is
  therefore complete over the real event stream: `num_changes` is the ECV
  count minus 1 when each of the vote's blocks holds an ECV, and a block
  whose vote op has none (a paid-out comment) counts like a block with one
  ECV and writes `vote_percent`/`last_update` without changing a stored
  weight or rshares (`massive_sync.sql:1468-1480`).

### 13. LEGACY-DELIBERATE: real-op timestamps are the previous block's time
- **What**: `load_ops_staging` assigns real ops the PREVIOUS block's
  timestamp and vops the current block's (`massive_sync.sql:716-732`,
  replicating the old Python `_head_block_date`; massive sync's prefetch,
  which loads the same rows, applies the same rule,
  `massive_sync.sql:942-952,983-993`). L1 truth: an op in block N
  happens at block N's timestamp.
- **Impact**: every `created_at`/`updated_at`/`last_update` in hivemind is
  the previous block's time, 3 s earlier than the L1 block time or more after
  a missed slot (vop-derived times are exact). Harmless
  for display, but exact-time joins against HAF/hived data will off-by-one-
  block unless this is known.

### 14. APPROXIMATION: time windows assume a perfect 3-second cadence
- **What**: `block_before_head(interval)` computes `head - seconds/3`
  (`head_block_time.sql:13-19`) - correct only if no block slots were ever
  missed. The chain has missed slots (most in the 2016 mining era), so
  block-counted windows (notification 90 days, post age 97 days) reach
  slightly FURTHER back in wall time than labeled. The indexer's own cutoffs
  (the 90-day window it writes notifications in, the 7-day safe-cashout block
  of Discovery 3) use `block_before_irreversible(interval)`, the same
  arithmetic from the irreversible block (`hive/indexer/blocks.py:263-265,681`),
  except that while HAF is not instance-ready (`hive.is_instance_ready()`
  false: HAF's context-0 indexes not all built yet; with HAF pruning enabled
  it is true) and the irreversible block is at least `interval` old by now(),
  it returns the irreversible block itself (`head_block_time.sql:28-44`).
  Hivemind's context opts into HAF's early block processing
  (`hive/indexer/hive_db/haf_functions.py:122-142`), which hands it blocks in
  that state (HAF KB `research/haf/findings/03-app-development.md`, section 4).
- **Impact**: bounded, one-sided drift; irrelevant for UX, relevant only if
  someone treats the windows as exact wall-clock cutoffs.

---

## Verified-consistent quick list (no discussion needed)

| Assumption | hivemind | hive-core evidence |
|------------|----------|--------------------|
| Op id map (17 staged ids) | part 04 table | `reference/operations.md` ids match 1:1 |
| Vote identity = (voter, author, permlink) | `hive_votes` UQ | protocol vote/comment_vote identity |
| Ineffective delete (73) pre-HF19 only | posts step 1/7 | `reference/operations.md:98,434` |
| comment_options defaults 10000 / 1,000,000.000 HBD | step 6 COALESCEs | protocol defaults (`reference/operations.md`) |
| Beneficiaries extension shape `{type, value:{beneficiaries}}` | step 6 extraction | HAF op-body serialization of static_variant extensions |
| Vops occupy ids 50-92 at 1.28 (date rule `>= 50`) | `massive_sync.sql:729` | 50 real + 43 virtual (`reference/operations.md`) |
| pow2 name at `work.value.input.worker_account` | accounts processor | pow2 static_variant body shape |
| 3 s block interval in time math | `head_block_time.sql` | `HIVE_BLOCK_INTERVAL` = 3 |

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Treasury creation (HF21/HF24) | core:libraries/chain/database_hardfork.cpp | 428-432,547-551 | account_created vops hivemind never stages (name still free) |
| Genesis account_created loop | core:libraries/chain/database.cpp | 2464-2466,2630-2656 | Genesis accounts announced via vop 80 at block 1 |
| Genesis account creation order | core:libraries/chain/database_init.cpp | 261-318 | miners, null, (test/iceberg builds: both treasuries), temp, initminer, steem |
| account_created emission (5 ops) | core:libraries/chain/hive_evaluator.cpp, hive_evaluator_account.cpp | 464,606; 200,270,476 | The op set hivemind mirrors |
| comment_reward field semantics | core:libraries/protocol/include/hive/protocol/hive_virtual_operations.hpp | 79-94 | total_payout_value = author-only (comments) |
| comment_reward emission + pre-HF19 accumulation | core:libraries/chain/database_comment.cpp | 255,319-333 | payout composition; add_payout_values |
| CPU emission condition | core:libraries/chain/database_comment.cpp | 377-379 | HF17-or-final rule |
| ECV emission (both paths) | core:libraries/chain/hive_evaluator_social.cpp | 604,853 | Every vote that reaches the comment, incl. unvote |
| No ECV on a paid-out comment | core:libraries/chain/hive_evaluator_social.cpp | 329-333,622-625 | Early return before any state change (pre-HF20 path: a payout time at maximum only from HF12) |
| custom_json auth validation | core:libraries/protocol/hive_operations.cpp | 423-429 | Active-auth form legal on L1 |
| Genesis time + special accounts | core:libraries/protocol/include/hive/protocol/config.hpp | 151,215,442-446 | 1458835200; miners/null/temp/initminer |
| HF1/HF17 blocks | reference/hardforks.md | 11,27 | 905693 vesting split; 10629455 |
| hived metadata plugin rule | core:libraries/plugins/metadata/metadata_plugin.cpp | 123-153 | Empty field = no change; pre-HF21 account_update also sets posting_json_metadata |
| Metadata last-non-empty rule (HAF provider) | haf:src/hive_fork_manager/state_providers/metadata.sql | 120-137 | Matches hivemind's rule |
| Metadata rule (hivemind) | hive/db/sql_scripts/massive_sync.sql | 1712-1735 | posting_json_metadata from op 43 only |
| HAF account id = hived account object id | haf:src/sql_serializer/accounts_collector.cpp | 115-122 | The ids hivemind's accounts take |
| Follow auth + follower==auth | hive/db/sql_scripts/hafapp_api.sql | 216-224,256-257 | Posting-only; spoof-proof |
| Community auth + actor | hive/db/sql_scripts/massive_sync.sql | 4602-4608,4030 | Same pattern |
| Reblog account==auth | hive/db/sql_scripts/massive_sync.sql | 1610-1615 | Same pattern |
| rshares HF1 scaling | hive/db/sql_scripts/massive_sync.sql | 1285-1288 | x1e6 below 905693 |
| Safe-cashout constant | hive/indexer/blocks.py | 251-265 | block_before_irreversible('7 days') once LIB >= 10629455 |
| Irreversible-relative cutoffs | hive/db/sql_scripts/head_block_time.sql | 28-44 | LIB - interval/3 s; LIB itself while HAF not ready and the LIB block is at least interval old |
| Real-op timestamp lag | hive/db/sql_scripts/massive_sync.sql | 716-732 | prev-block date for real ops |
| Genesis epoch fn | hive/db/sql_scripts/utility_functions.sql | 104-113 | 2016-03-24T16:00:00 |
| Seeded system accounts | hive/db/schema.py | 154-157 | 4 names at ids 0-3 @ 16:05:00 |
| Dead is_declined | hive/db/sql_scripts/schema/create_tables.sql | 43 | No producer (grep-verified); since 1.28.8 read only by 2 REST endpoints |

## Cross-references to existing parts

- Parts 02/04/05 for the hivemind-side mechanics each check leans on
  (accounts processor, payout mirror, post objects, mention join).
- hive-core KB `reference/hardforks.md`, `reference/operations.md`,
  `reference/economics.md` - the L1 facts used as ground truth.
- HAF KB part 04 (state providers) for the metadata rule's home.
- hive-core KB findings parts 01 (Genesis State), 04 (vote_evaluator) and 05
  (account_metadata_object) for the genesis accounts, ECV emission and the
  metadata plugin; HAF KB part 03, section 4, for early block processing and
  `hive.is_instance_ready()`.

## Open Questions

- Whether any OTHER account has ever been created outside the 5 ops + genesis
  + treasuries on mainnet (a full answer needs a HAF query over vop 80 vs
  hivemind's account set - empirical, out of scope for source-only research).
- Whether upstream wants `is_declined` reconnected (set from
  `max_accepted_payout == 0`) or dropped; and whether staging vop 80 (or
  seeding the treasuries) is the preferred fix for Discovery 1.
- The exact wall-clock drift of the 90-day windows (needs missed-slot counts
  from chain data; bounded and small post-2016).

## Upstream-worthy summary (hivemind repo)

1. vop 80 (`account_created`) not staged (Discovery 1) - latent
   robustness/portability gap; harmless on mainnet today because both
   treasury names pre-existed as regular accounts, but bites on fresh chains
   and any future hardfork-created account.
2. `is_declined` dead column (Discovery 11), without a writer since 2020;
   drop or wire (since 1.28.8 two REST endpoints read it, in branches that
   never fire).
3. (Documentation-grade) processors skip active-auth custom_jsons (Discovery 6) and
   `author_payout_value` includes beneficiaries (Discovery 5) - worth stating
   in hivemind's own docs even if behavior stays for compatibility.
4. (Documentation-grade) pre-HF21 `account_update` metadata is not mirrored
   into `posting_json_metadata` (Discovery 8), and the genesis-account seeds
   at ids 0-3 match HAF's ids only on a mainnet hived build (Discovery 9).
