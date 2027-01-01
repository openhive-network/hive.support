# Hive Operations Reference

Source: hive-core release 1.28.11 (`523aafd5cd`). 50 regular operations (IDs 0-49) + 43 virtual operations (IDs 50-92).

---

## Index Table

| ID | Name | Category | Authority | Status |
|----|------|----------|-----------|--------|
| 0 | vote | Social | posting | active |
| 1 | comment | Social | posting | active |
| 2 | transfer | Transfer | active | active |
| 3 | transfer_to_vesting | Vesting | active | active |
| 4 | withdraw_vesting | Vesting | active | active |
| 5 | limit_order_create | Market | active | active |
| 6 | limit_order_cancel | Market | active | active |
| 7 | feed_publish | Witness | active | active |
| 8 | convert | Transfer | active | active |
| 9 | account_create | Account | active | active |
| 10 | account_update | Account | owner/active | active |
| 11 | witness_update | Witness | active | active |
| 12 | account_witness_vote | Governance | active | active |
| 13 | account_witness_proxy | Governance | active | active |
| 14 | pow | -- | -- | disabled (HF13) |
| 15 | custom | Custom | active | active |
| 16 | witness_block_approve | Witness | witness | fast-confirm only (HF26+) |
| 17 | delete_comment | Social | posting | active |
| 18 | custom_json | Custom | active+posting | active |
| 19 | comment_options | Social | posting | active |
| 20 | set_withdraw_vesting_route | Vesting | active | active |
| 21 | limit_order_create2 | Market | active | active |
| 22 | claim_account | Account | active | active (HF20+) |
| 23 | create_claimed_account | Account | active | active (HF20+) |
| 24 | request_account_recovery | Account | active | active |
| 25 | recover_account | Account | dual custom | active |
| 26 | change_recovery_account | Account | owner | active |
| 27 | escrow_transfer | Escrow | active | active |
| 28 | escrow_dispute | Escrow | active | active |
| 29 | escrow_release | Escrow | active | active |
| 30 | pow2 | -- | -- | disabled (HF17) |
| 31 | escrow_approve | Escrow | active | active |
| 32 | transfer_to_savings | Transfer | active | active |
| 33 | transfer_from_savings | Transfer | active | active |
| 34 | cancel_transfer_from_savings | Transfer | active | active |
| 35 | custom_binary | Custom | multi-level | disabled |
| 36 | decline_voting_rights | Governance | owner | active |
| 37 | delegate_rc | RC | posting | rejected before HF29 (HF29 inactive on mainnet) |
| 38 | set_reset_account | -- | -- | disabled (never implemented) |
| 39 | claim_reward_balance | Transfer | posting | active |
| 40 | delegate_vesting_shares | Vesting | active | active |
| 41 | account_create_with_delegation | Account | active | disabled (HF20) |
| 42 | witness_set_properties | Witness | signing key | active (HF20+) |
| 43 | account_update2 | Account | owner/active/posting | active (HF21+) |
| 44 | create_proposal | DHF | active | active (HF21+) |
| 45 | update_proposal_votes | DHF | active | active (HF21+) |
| 46 | remove_proposal | DHF | active | active (HF21+) |
| 47 | update_proposal | DHF | active | active (HF24+) |
| 48 | collateralized_convert | Transfer | active | active (HF25+) |
| 49 | recurrent_transfer | Transfer | active | active (HF25+) |

---

## Disabled Operations

- **pow_operation (14)**: Deprecated at HF13. Use pow2 (also disabled).
- **pow2_operation (30)**: Mining disabled at HF17.
- **witness_block_approve_operation (16)**: Never included in a block, its evaluator always rejects. Since HF26 it travels only as a stand-alone fast-confirmation transaction that the node handles out of band (Part 04, section Out-of-Band Operation Handling).
- **custom_binary_operation (35)**: Evaluator always rejects. Dead code.
- **delegate_rc_operation (37)**: Since 1.28.10 (before 1.28.10 that slot held the never-used `reset_account_operation` placeholder). `validate()` accepts a well-formed one; its evaluator rejects it before HF29, which is inactive on mainnet, so RC delegation goes through custom_json id "rc". Plugins such as account history nevertheless receive operation 37 entries: since 1.28.10 each effective "rc" delegation is reported as one (delegate_rc_operation (ID: 37) below, Notes).
- **set_reset_account_operation (38)**: validate() always fails. Never implemented placeholder.
- **account_create_with_delegation_operation (41)**: Deprecated at HF20. Evaluator rejects.

---

## Social/Content Operations

### vote_operation (ID: 0)
**Authority**: posting (voter)
**Fields**: voter (account), author (account), permlink (string), weight (int16)
**Validation**: |weight| <= 10000; permlink < 256 bytes, UTF-8
**Evaluator**: Returns early (no mana used, no rshares, no comment_vote_object, no virtual op) when the comment has already paid out: on HF19+ mainnet the comment_cashout_object is removed at payout, so a vote on any paid-out comment by a voter who has not declined voting rights succeeds as a consensus no-op (RC is still charged). Otherwise deducts voting mana proportional to |weight|, computes rshares and applies them to the comment. HF20+: mana-based voting; HIVE_VOTE_DUST_THRESHOLD is subtracted from rshares (a dust vote succeeds with 0 rshares and still consumes its mana), not asserted as pre-HF20. HF21+: separate downvote mana pool (25%; `downvote_pool_percent` is 0 until the HF21 migration sets it). HF28+: stake-based vote cost from effective vesting shares, so a 100% vote costs ceil(E/50) = 2% of max mana for upvotes and downvotes alike; the downvote gate is strict (`>`) while the upvote gate is `has_mana` (>=), so a zero-stake account can upvote (0 rshares) but not downvote. Creates/updates comment_vote_object.
**Virtual ops**: effective_comment_vote_operation (on every vote that reaches the comment, including unvotes; none for a vote on a paid-out comment)
**Notes**: No vote lockout since HF20: every vote, downvotes included, scales linearly to 0 rshares over the last 12h before payout. Before HF20 a vote that raised the voter's rshares on the comment was rejected in the last 12h (HF17-HF19; the last minute from HF7). Vote edits get curation rewards since HF26. Three-phase curation weighting since HF25 (early=full, mid=/2, late=/8). Common question: "do votes on old (paid-out) posts consume voting mana?" - no (see Evaluator); they only cost RC.

### comment_operation (ID: 1)
**Authority**: posting (author)
**Fields**: parent_author (account), parent_permlink (string), author (account), permlink (string), title (string), body (string), json_metadata (json)
**Validation**: title <= 255 bytes; body non-empty; permlink < 256 bytes; all UTF-8; json_metadata valid JSON if non-empty
**Evaluator**: Creates or edits post/comment. New: sets cashout time (now + 7 days HF17+), increments parent reply count. Edit: updates content only. Posting frequency limits: root posts every 5 min, replies every 3 sec (HF6+). Depth limit 6 before HF17, 65,535 since; a node in control (new transactions, blocks it produces) applies 255 (node policy, not block validity).
**Virtual ops**: None directly. Payouts happen via process_comment_cashout at end-of-block.

### delete_comment_operation (ID: 17)
**Authority**: posting (author)
**Fields**: author (account), permlink (string)
**Validation**: Valid account and permlink
**Evaluator**: Removes comment, all votes, and cashout objects. Fails if comment has replies or net_rshares > 0 (HF19+; pre-HF19 was silent no-op for voted comments). Cannot delete after payout.
**Virtual ops**: ineffective_delete_comment_operation (pre-HF19 only, on soft failure)

### comment_options_operation (ID: 19)
**Authority**: posting (author)
**Fields**: author (account), permlink (string), max_accepted_payout (HBD asset), percent_hbd (uint16), allow_votes (bool), allow_curation_rewards (bool), extensions (beneficiaries)
**Validation**: percent_hbd <= 10000; max_accepted_payout HBD >= 0; beneficiaries sorted by account, total weight <= 100%, max 127 entries
**Evaluator**: Options can only be made MORE restrictive (one-way ratchet). Once the comment has been voted on, an operation with allow_votes or allow_curation_rewards false or with a lower max_accepted_payout is rejected, so at most percent_hbd can still be lowered (`hive_evaluator_social.cpp:156-162`). Beneficiaries: set once, before any votes, each account must exist; max 8 when the node is in control (node policy, not block validity; validate() allows 127).
**Notes**: Extensions contain comment_payout_beneficiaries with (account, weight) pairs.

---

## Transfer/Financial Operations

### transfer_operation (ID: 2)
**Authority**: active (from)
**Fields**: from (account), to (account), amount (asset), memo (string)
**Validation**: amount > 0; HIVE or HBD only (no VESTS); memo <= 2047 bytes, UTF-8. Note: from==to is allowed at protocol level.
**Evaluator**: Deducts from sender, credits receiver. Before HF25 an HBD transfer also settles the liquid-HBD interest of both accounts (paid once 30 days have passed since the last payment); since HF25 only savings HBD earns interest. To the treasury: only HBD from HF21; since HF24 HIVE sent there is auto-converted to HBD.
**Virtual ops**: dhf_conversion_operation (HIVE to treasury, HF24+)

### transfer_to_savings_operation (ID: 32)
**Authority**: active (from)
**Fields**: from (account), to (account), amount (asset), memo (string)
**Validation**: amount > 0; HIVE or HBD; memo <= 2047 bytes, UTF-8
**Evaluator**: Moves liquid balance to savings. Cannot send to treasury savings. Triggers HBD interest on savings balance.

### transfer_from_savings_operation (ID: 33)
**Authority**: active (from)
**Fields**: from (account), request_id (uint32), to (account), amount (asset), memo (string)
**Validation**: amount > 0; HIVE or HBD; memo <= 2047 bytes, UTF-8
**Evaluator**: Creates 3-day pending withdrawal. Deducts savings immediately. Max pending requests: HIVE_SAVINGS_WITHDRAW_REQUEST_LIMIT. Only HBD can be withdrawn to treasury.
**Virtual ops**: fill_transfer_from_savings_operation (on completion, 3 days later)

### cancel_transfer_from_savings_operation (ID: 34)
**Authority**: active (from)
**Fields**: from (account), request_id (uint32)
**Evaluator**: Returns funds to savings, removes pending withdrawal.

### convert_operation (ID: 8)
**Authority**: active (owner)
**Fields**: owner (account), requestid (uint32), amount (asset)
**Validation**: amount > 0; HBD only
**Evaluator**: HBD->HIVE conversion. Deducts HBD immediately; HIVE paid after 3.5-day delay (HIVE_CONVERSION_DELAY) at median price at completion time.
**Virtual ops**: fill_convert_request_operation (on completion)

### collateralized_convert_operation (ID: 48)
**Authority**: active (owner)
**Fields**: owner (account), requestid (uint32), amount (asset)
**Validation**: amount > 0; HIVE only
**Evaluator**: HIVE->HBD with 2x overcollateralization. HBD for half the collateral delivered immediately at current_min_history price with the 5% fee applied. After HIVE_COLLATERALIZED_CONVERSION_DELAY the collateral beyond the HIVE that this HBD is worth at the market median price (plus the fee) is returned. Requires hbd_print_rate > 0.
**Virtual ops**: collateralized_convert_immediate_conversion_operation (always); fill_collateralized_convert_request_operation (on completion)
**Notes**: HF25+. Fails if new HBD would violate global hbd_stop_percent cap.

### claim_reward_balance_operation (ID: 39)
**Authority**: posting (account)
**Fields**: account (account), reward_hive (HIVE asset), reward_hbd (HBD asset), reward_vests (VESTS asset)
**Validation**: Each >= 0; at least one > 0; correct asset types
**Evaluator**: Moves earned rewards from reward balances to active balances. VESTS become active HP. Updates governance vote weight. Cannot claim more than earned.

### recurrent_transfer_operation (ID: 49)
**Authority**: active (from)
**Fields**: from (account), to (account), amount (asset), memo (string), recurrence (uint16 hours), executions (uint16), extensions (pair_id)
**Validation**: from != to; HIVE or HBD; amount >= 0 (0 = cancel); recurrence >= 24 hours; executions >= 1 since 1.28.8 (>= 2 at 1.28.7); memo <= 2047 bytes, UTF-8
**Evaluator**: Creates/updates/deletes scheduled recurring transfer. Sufficient balance required for first execution. Max open transfers per account limited. pair_id extension allows multiple recurrent transfers between same accounts. Executions minimum, HF29 switch `ALLOW_MODIFY_LAST_RECURRENT_TRANSFER` (defined in code since 1.28.8, inactive on mainnet): a recurrent transfer may be modified or deleted with `executions == 1`; before HF29 the evaluator requires at least 2 on every path, and creation always does (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)).
**Virtual ops**: fill_recurrent_transfer_operation (each execution); failed_recurrent_transfer_operation (insufficient funds)
**Notes**: HF25+. A failed execution is not retried and uses up one of `executions`, like a successful one. Auto-deleted when no execution remains or after HIVE_MAX_CONSECUTIVE_RECURRENT_TRANSFER_FAILURES (10) consecutive failures, whichever comes first (`database_dhf.cpp:64-139`).

---

## Account Operations

### account_create_operation (ID: 9)
**Authority**: active (creator)
**Fields**: fee (HIVE asset), creator (account), new_account_name (account), owner (authority), active (authority), posting (authority), memo_key (public_key), json_metadata (json)
**Validation**: fee HIVE >= 0, <= 1,000,000 HIVE (`HIVE_MAX_ACCOUNT_CREATION_FEE`); auth sizes <= 40; valid JSON if non-empty
**Evaluator**: HF20+: fee must exactly equal median account_creation_fee, fee burned to null. Pre-HF20: fee >= median from HF1, >= 30 x median from HF19 (`HIVE_CREATE_ACCOUNT_WITH_HIVE_MODIFIER`); converted to VESTS for new account.
**Virtual ops**: account_created_operation

### account_update_operation (ID: 10)
**Authority**: owner if owner field set; otherwise active
**Fields**: account (account), owner (optional authority), active (optional authority), posting (optional authority), memo_key (public_key), json_metadata (json)
**Evaluator**: Updates account authorities and metadata. Owner changes rate-limited (HF11+): once per hour (HF26+: twice per hour). Creates owner_authority_history_object on owner change.

### account_update2_operation (ID: 43)
**Authority**: owner if owner set; active if active/posting/memo_key/json_metadata set; posting when none of owner, active, posting, memo_key and json_metadata is set, so also for an update with only posting_json_metadata or with nothing at all, which validate() does not reject (`hive_operations.hpp:94-95`, `hive_operations.cpp:107-123`; Part 02, section Account Operations)
**Fields**: account (account), owner/active/posting (optional authorities), memo_key (optional public_key), json_metadata (json), posting_json_metadata (json), extensions
**Evaluator**: Same as account_update but memo_key is optional and adds posting_json_metadata field. Three-tier authority model.
**Notes**: HF21+. The only operation allowing profile metadata updates with just posting authority.

### claim_account_operation (ID: 22)
**Authority**: active (creator)
**Fields**: creator (account), fee (HIVE asset), extensions
**Validation**: fee HIVE >= 0
**Evaluator**: Two paths: (A) fee > 0: must equal exact median fee, burned to null. (B) fee == 0: draws one account's worth (`HIVE_ACCOUNT_SUBSIDY_PRECISION`) from the network-wide account subsidy pool and, while applied in a block, from the producing witness's own pool; that witness must be elected (Part 17, Key Discovery 1). Increments pending_claimed_accounts.
**Notes**: HF20+. First half of claim+create account flow.

### create_claimed_account_operation (ID: 23)
**Authority**: active (creator)
**Fields**: creator (account), new_account_name (account), owner/active/posting (authorities), memo_key (public_key), json_metadata (json), extensions
**Evaluator**: Consumes one pending_claimed_accounts token. No HIVE deducted. Creates account.
**Virtual ops**: account_created_operation
**Notes**: HF20+. Second half of claim+create flow.

### request_account_recovery_operation (ID: 24)
**Authority**: active (recovery_account)
**Fields**: recovery_account (account), account_to_recover (account), new_owner_authority (authority), extensions
**Evaluator**: Creates recovery request valid for HIVE_ACCOUNT_RECOVERY_REQUEST_EXPIRATION_PERIOD (24h). Recovery account must be the target's configured recovery partner (default: top-voted witness). weight_threshold == 0 cancels. Authority size: HF29 switch `FIX_ENFORCEMENT_OF_AUTHORITY_SIZE_ON_RECOVERY_REQUEST` (defined in code since 1.28.8, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet); Part 16, Key Discovery 3; Part 11, Key Discovery 5).

### recover_account_operation (ID: 25)
**Authority**: must satisfy BOTH new_owner_authority AND recent_owner_authority
**Fields**: account_to_recover (account), new_owner_authority (authority), recent_owner_authority (authority)
**Validation**: new != recent; both non-impossible
**Evaluator**: Requires dual proof: matching recovery request + knowledge of previous owner key (found in authority history, valid 30 days). Recovery cooldown: 1 hour.
**Notes**: The only operation requiring two separate authority objects simultaneously.

### change_recovery_account_operation (ID: 26)
**Authority**: owner (account_to_recover)
**Fields**: account_to_recover (account), new_recovery_account (account), extensions
**Evaluator**: 30-day delay before taking effect. Can be updated/cancelled before effective.
**Virtual ops**: changed_recovery_account_operation (when change takes effect)

---

## Witness Operations

### feed_publish_operation (ID: 7)
**Authority**: active (publisher)
**Fields**: publisher (account), exchange_rate (price)
**Validation**: Must be HIVE/HBD pair; both sides > 0
**Evaluator**: Updates witness's published price feed. HF20+: must be HBD base / HIVE quote. Since 1.28.10 a node in control (a new transaction from API or P2P, or a block it produces) refuses a feed more than 100 times above or below the market median of the feed history (`market_median_history`) in builds without `IS_TEST_NET` (testnet builds: `alternate-chain-spec` key `max_feed_deviation_from_median`, 0 = off by default); node policy, not a rule for blocks of other producers (`hive_evaluator.cpp:36-57`, `:642`; Part 04, section feed_publish_evaluator). Median computation happens in update_median_feed() at end-of-block.

### witness_update_operation (ID: 11)
**Authority**: active (owner)
**Fields**: owner (account), url (string), block_signing_key (public_key), props (legacy_chain_properties), fee (asset)
**Validation**: url 1-2048 bytes, UTF-8; fee >= 0; props validated (creation_fee, block_size, interest_rate)
**Evaluator**: Creates or updates witness. Setting block_signing_key to null key disables witness.

### witness_set_properties_operation (ID: 42)
**Authority**: custom -- signed by witness signing key (from props["key"])
**Fields**: owner (account), props (flat_map<string, bytes>), extensions
**Validation**: props["key"] required; individual property values validated if present
**Evaluator**: Selective property update. Properties: key, new_signing_key, account_creation_fee, maximum_block_size, hbd_interest_rate, hbd_exchange_rate, url, account_subsidy_budget, account_subsidy_decay. Accepts legacy "sbd_" prefixed names (looked up first; before HF24 the evaluator reads only those). `key` must equal the witness's current signing key (`hive_evaluator.cpp:162-167`), so a witness whose signing key is the null key cannot use this operation (no signature exists for the null key); `witness_update` (active authority) sets a new key. Unknown keys are ignored by `validate()` and the evaluator: a misspelled key gives a valid operation that changes nothing. The value ranges are checked in `validate()` only; in addition, since 1.28.10 a node in control refuses an `hbd_exchange_rate` (or legacy `sbd_exchange_rate`) more than 100 times above or below the market median, as for feed_publish (node policy, not a rule for blocks of other producers; `hive_evaluator.cpp:213`; Part 04, section feed_publish_evaluator).
**Encoding**: `props` is a JSON array of `[name, hex]` pairs (an object is rejected); in binary the entries are in key order. Each value is the `fc::raw` packing of the key's type, as hex, integers little-endian: `key`/`new_signing_key` `public_key_type` (33 bytes: the base58 part after `STM` minus its 4-byte checksum), `account_creation_fee` `asset` (16 or 12 bytes), `maximum_block_size` `uint32_t`, `hbd_interest_rate` `uint16_t` (basis points of 10000), `hbd_exchange_rate` `price` (HBD base + HIVE quote, 24, 28 or 32 bytes: each asset's symbol is decoded on its own), `url` string (varint length + UTF-8), `account_subsidy_budget` `int32_t`, `account_subsidy_decay` `uint32_t`. An asset is an int64 amount plus either the 8-byte legacy symbol (HIVE `03535445454d0000`, HBD `0353424400000000`) or the 4-byte NAI (HIVE `2320bcbe`, HBD `0320bcbe`); both are accepted. Examples: rate 800 (8%) = `"2003"`; fee 1.000 HIVE = `"e80300000000000003535445454d0000"` or `"e8030000000000002320bcbe"`; price 0.034 HBD / 1.000 HIVE = `"22000000000000000353424400000000e80300000000000003535445454d0000"`; url `https://testurl` = `"0f68747470733a2f2f7465737475726c"` (Part 02, section Witness Operations).
**Trap**: decoding is lenient. Hex becomes `len/2` bytes and an odd last character is never read; extra bytes are ignored; an empty value is skipped. So `"2003z"` and `"20030000"` read as 800, the JSON number `800` (read as `"800"`, one byte) fails, and `8` or `"8"` becomes an empty value: `validate()` passes and the evaluator stores the default 1000, a 10% vote (`hive_evaluator.cpp:154`, `:186-188`, `:227-228`; Part 02, section Witness Operations).
**Notes**: HF20+. Does not use owner/active/posting authority at all.

### account_witness_vote_operation (ID: 12)
**Authority**: active (account)
**Fields**: account (account), witness (account), approve (bool)
**Evaluator**: Vote/unvote for a witness. Max 30 witness votes per account (HF2+). Cannot vote if proxy is set or voting rights declined.

### account_witness_proxy_operation (ID: 13)
**Authority**: active (account)
**Fields**: account (account), proxy (account)
**Validation**: proxy != account; proxy valid name if not clearing (empty string clears)
**Evaluator**: Delegates governance vote weight to proxy. The chain from the account upward, itself included, may hold at most 4 accounts. Checks for loops. Setting proxy clears individual witness votes. Clearing proxy restores direct voting.
**Virtual ops**: proxy_cleared_operation (on clear/switch)

---

## Market Operations

### limit_order_create_operation (ID: 5)
**Authority**: active (owner)
**Fields**: owner (account), orderid (uint32), amount_to_sell (asset), min_to_receive (asset), fill_or_kill (bool), expiration (time)
**Validation**: HIVE:HBD pair, though validate() also admits an SMT NAI symbol paired with HIVE (Part 02, section SMT residue in limit-order validation); implied price valid (both > 0). Market check, HF29 switch `FIX_LIMIT_ORDER_ASSETS` (defined in code since 1.28.8, inactive on mainnet): `limit_order_create` and `limit_order_create2` accept only the HIVE:HBD market (`hive_evaluator_transfer.cpp:540-546, 578-584`). A node, from 1.28.8 through 1.28.11, already rejects other markets in new transactions submitted to it and in blocks it produces (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)).
**Evaluator**: Creates limit order on internal HIVE/HBD DEX. Deducts sell amount. Immediately attempts matching. fill_or_kill reverts if not fully filled. Max 28-day expiration (HF20+).
**Virtual ops**: fill_order_operation (on match); limit_order_cancelled_operation (on cancel/expiry)

### limit_order_create2_operation (ID: 21)
**Authority**: active (owner)
**Fields**: owner (account), orderid (uint32), amount_to_sell (asset), exchange_rate (price), fill_or_kill (bool), expiration (time)
**Validation**: amount_to_sell matches exchange_rate.base symbol; result > 0; same market rule and HF29 switch as limit_order_create
**Evaluator**: Same as limit_order_create but takes explicit exchange_rate instead of min_to_receive.

### limit_order_cancel_operation (ID: 6)
**Authority**: active (owner)
**Fields**: owner (account), orderid (uint32)
**Evaluator**: Returns unsold amount to seller. Removes order.
**Virtual ops**: limit_order_cancelled_operation

---

## Governance/DHF Operations

### create_proposal_operation (ID: 44)
**Authority**: active (creator)
**Fields**: creator (account), receiver (account), start_date (time), end_date (time), daily_pay (HBD asset), subject (string), permlink (string), extensions
**Validation**: end_date > start_date; daily_pay HBD >= 0; subject 1-80 bytes, UTF-8; permlink non-empty
**Evaluator**: Creates DHF proposal. Fee: 10 HBD base + 1 HBD/day beyond 60 days (HF24+). Permlink must point to a post by creator or receiver. End date must be in future (start can be past). HF29 switch `FIX_DHF_DAILY_PAY_OVERFLOW` (defined in code since 1.28.10, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)): `create_proposal` rejects a `daily_pay` above `HIVE_PROPOSAL_MAX_DAILY_PAY` = 292471208677, i.e. 292,471,208.677 HBD (`dhf_evaluator.cpp:90-94`, `libraries/protocol/include/hive/protocol/config.hpp:471`); HF29's one-time migration lowers the `daily_pay` of every existing proposal above that bound to it, with no virtual operation (`database_hardfork.cpp:511-528`).
**Virtual ops**: proposal_fee_operation
**Notes**: HF21+.

### update_proposal_votes_operation (ID: 45)
**Authority**: active (voter)
**Fields**: voter (account), proposal_ids (flat_set<int64>), approve (bool), extensions
**Validation**: proposal_ids non-empty, max 5 IDs
**Evaluator**: Batch vote/unvote on proposals. Idempotent. HF28+: voting on nonexistent proposal is hard error. Cannot vote if voting rights declined.
**Notes**: HF21+.

### remove_proposal_operation (ID: 46)
**Authority**: active (proposal_owner)
**Fields**: proposal_owner (account), proposal_ids (flat_set<int64>), extensions
**Validation**: proposal_ids non-empty, max 5 IDs
**Evaluator**: Two-phase removal: immediate physical removal (throttled) then marks remaining as removed. HF28+: removing a nonexistent proposal is a hard error. HF29 switch `VALIDATE_ALL_PROPOSAL_IDS` (defined in code since 1.28.8, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)): `remove_proposal` checks every listed id: since 1.28.10 the id must be in [0, 2^32-1], and an existing proposal must belong to `proposal_owner` (`dhf_evaluator.cpp:259-274`, `:291-292`); a proposal already flagged for removal counts as nonexistent, so listing it again fails (`:285-289`; unit test `tests/unit/tests/proposal_tests.cpp:3708-3710`; switch `hardfork.d/1_29.hf:29-30`). HF29 makes the range and owner checks of every id unconditional. Before HF29 a 1.28.10 or 1.28.11 node applies them to new transactions submitted to it (API or P2P) and to blocks it produces, and to every block while the witness schedule in force records a `majority_version` of 1.28.9 or newer (`dhf_evaluator.cpp:23-30`, `:262-264`). That value is tallied once per round of 21 blocks from the versions the scheduled witnesses last reported in their blocks: the highest version that at least `HIVE_HARDFORK_REQUIRED_WITNESSES` (17) of them run, counting newer versions too (`database_witness.cpp:264-276`; `witness_schedule.cpp:59-71`, `:341-343`, `:383-386`, `:499`, `:510-512`); since HF26 the value in force during a round was tallied at the start of the previous round, over that round's witnesses (`witness_schedule.cpp:527-538`).
**Notes**: HF21+.

### update_proposal_operation (ID: 47)
**Authority**: active (creator)
**Fields**: proposal_id (int64), creator (account), daily_pay (HBD asset), subject (string), permlink (string), extensions (may include update_proposal_end_date)
**Validation**: daily_pay HBD >= 0; subject 1-80 bytes, UTF-8; proposal_id >= 0
**Evaluator**: Only creator can update. daily_pay can only decrease. End date can only shorten (HF25+ via extension). Subject freely changeable; permlink must point to a post by creator or receiver (`dhf_evaluator.cpp:135-140`).
**Notes**: HF24+.

### decline_voting_rights_operation (ID: 36)
**Authority**: owner (account)
**Fields**: account (account), decline (bool)
**Evaluator**: 30-day delay before taking effect. Once effective, can_vote is permanently false -- removes all witness votes and the proxy, and since HF28 all proposal votes (the HF28 migration made a request effective at once for every proposal voter that had already declined). decline=false cancels pending request.
**Virtual ops**: declined_voting_rights_operation (when takes effect); proxy_cleared_operation (if had proxy)

---

## Vesting Operations

### transfer_to_vesting_operation (ID: 3)
**Authority**: active (from)
**Fields**: from (account), to (account), amount (HIVE asset)
**Validation**: amount > 0; HIVE only; to can be empty (= self)
**Evaluator**: Power up. Converts HIVE to VESTS at current vesting share price. Cannot vest to treasury (HF21+). Governance power delayed 30 days (HF24+).
**Virtual ops**: transfer_to_vesting_completed_operation (always, includes VESTS received)

### withdraw_vesting_operation (ID: 4)
**Authority**: active (account)
**Fields**: account (account), vesting_shares (VESTS asset)
**Validation**: VESTS type (the sign is not checked here: since HF20 the evaluator rejects a negative amount, before HF20 it was a silent no-op); 0 = cancel power-down
**Evaluator**: Sets weekly power-down rate = amount / 13 installments (HF16+; was 104 pre-HF16). Amount 0 cancels; since HF28 a request is rejected when it would not change the withdraw rate (amount 0 with no active power-down included, `hive_evaluator_transfer.cpp:358-361`, `:389-390`). Must have sufficient non-delegated VESTS.
**Virtual ops**: fill_vesting_withdraw_operation (each weekly installment)

### set_withdraw_vesting_route_operation (ID: 20)
**Authority**: active (from_account)
**Fields**: from_account (account), to_account (account), percent (uint16), auto_vest (bool)
**Validation**: percent 0-10000
**Evaluator**: Routes power-down proceeds. auto_vest=true re-vests instead of converting to HIVE. percent=0 removes route. Total across all routes <= 100%. Max HIVE_MAX_WITHDRAW_ROUTES per account. Cannot route to treasury (HF21+).

### delegate_vesting_shares_operation (ID: 40)
**Authority**: active (delegator)
**Fields**: delegator (account), delegatee (account), vesting_shares (VESTS asset)
**Validation**: delegator != delegatee; VESTS >= 0 (0 = remove delegation)
**Evaluator**: Delegates HP to another account. Since HF20 a new or increased delegation may take at most min(current voting mana, effective VESTS - received VESTS), less the part of an active power-down beyond this week's step; since HF21 the downvote mana, scaled up to the full pool, sets a second limit in the same way (`hive_evaluator_transfer.cpp:742-791`). Decrease/removal creates expiration object for delayed return. Minimum delegation threshold derived from account_creation_fee. Affects voting mana and downvote mana of both parties.
**Notes**: A decrease returns to the delegator at max(now + delegation_return_period, the delegation's min_delegation_time).

---

## Escrow Operations

### escrow_transfer_operation (ID: 27)
**Authority**: active (from)
**Fields**: from (account), to (account), hbd_amount (HBD), hive_amount (HIVE), escrow_id (uint32, default 30), agent (account), fee (HIVE or HBD), json_meta (json), ratification_deadline (time), escrow_expiration (time)
**Validation**: agent != from and agent != to; at least one amount > 0; ratification_deadline < escrow_expiration; fee >= 0
**Evaluator**: Creates escrow. Deducts HIVE + HBD + fee from sender. Requires ratification by both `to` and `agent` before deadline.

### escrow_approve_operation (ID: 31)
**Authority**: active (who)
**Fields**: from (account), to (account), agent (account), who (account), escrow_id (uint32), approve (bool)
**Validation**: who == to or who == agent
**Evaluator**: Approve or reject. Rejection returns all funds to sender. When both approve, agent receives fee.
**Virtual ops**: escrow_approved_operation (both approve); escrow_rejected_operation (rejection)

### escrow_dispute_operation (ID: 28)
**Authority**: active (who)
**Fields**: from (account), to (account), agent (account), who (account), escrow_id (uint32)
**Validation**: who == from or who == to
**Evaluator**: Marks escrow as disputed. Once disputed, only agent can release funds. Must be approved and not expired.

### escrow_release_operation (ID: 29)
**Authority**: active (who)
**Fields**: from (account), to (account), agent (account), who (account), receiver (account), escrow_id (uint32), hbd_amount (HBD), hive_amount (HIVE)
**Validation**: who in {from, to, agent}; receiver in {from, to}; at least one amount > 0
**Evaluator**: Complex permission model: disputed -- only agent releases. Not disputed, not expired -- from releases to to and vice versa. Expired -- either party releases to either. Escrow removed when both balances reach zero.

---

## Custom Operations

### custom_operation (ID: 15)
**Authority**: active (all required_auths)
**Fields**: required_auths (set<account>), id (uint16), data (bytes)
**Validation**: At least 1 auth, max 40
**Evaluator**: Minimal -- only enforces data size limit (8192 bytes, HF26+). No interpreter invoked. Binary payload.

### custom_json_operation (ID: 18)
**Authority**: active (required_auths) + posting (required_posting_auths)
**Fields**: required_auths (set<account>), required_posting_auths (set<account>), id (string max 32), json (json string)
**Validation**: Total auths 1-40; valid JSON
**Evaluator**: Looks up custom_operation_interpreter by id. If registered, delegates. If none, silently succeeds. JSON size <= 8192 bytes (HF26+). Most commonly used custom op.
**Notes**: Well-known IDs: "rc" (RC delegation, the only chain-interpreted id; under HF29 the same delegation can also be sent as operation 37, delegate_rc_operation (ID: 37) below), "follow", "reblog", "community", "notify" (the four ids hivemind interprets; they must carry exactly one posting auth and no active auth to be indexed, see reference/hivemind/operations.md), "ssc-mainnet-hive" (Hive Engine).

### delegate_rc_operation (ID: 37)
**Authority**: posting (from)
**Fields**: from (account), delegatees (flat_set<account>), max_rc (int64, default 0; 0 = remove the delegation), extensions
**Validation**: from valid; 1-100 delegatees (`HIVE_RC_MAX_ACCOUNTS_PER_DELEGATION_OP`), each a valid account name other than from; max_rc >= 0 (`hive_operations.cpp:776-797`). The same `validate()` serves the payload of the "rc" custom_json.
**Evaluator**: HF29 switch `DELEGATE_RC_OPERATION` (defined in code since 1.28.10, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)): operation 37 is `delegate_rc_operation` (`libraries/protocol/include/hive/protocol/operations.hpp:62`; before 1.28.10 that slot held the never-used `reset_account_operation` placeholder), the delegation of the `"rc"` custom_json as a regular operation, signed with the posting authority of `from` (`libraries/protocol/include/hive/protocol/hive_operations.hpp:865-874`); its evaluator rejects it before HF29 (`rc/rc_utility.cpp:163-170`). Delegation rules: Part 08. From HF29 it runs the delegation core it shares with the custom_json form (`rc/rc_utility.cpp:50-144`; Part 08, section RC Delegation), and an exception from it fails its transaction in every node mode, as for any regular operation (Part 04, section delegate_rc_operation_evaluator).
**Virtual ops**: None
**Notes**: Before HF29, so on mainnet, RC delegation is sent as custom_json id "rc" (HF26+). Since 1.28.10 each effective delegation sent that way (from HF26, not tied to HF29, so a replay also reports those of past blocks) is also reported to plugins, account history among them, as a `delegate_rc_operation` placed right after its custom_json, with the same `op_in_trx` and with `from` and every delegatee as impacted accounts: a notification, not an operation of the block (`rc/rc_utility.cpp:848-870`, `database.cpp:1011-1025`, `forward_impacted.cpp:289-296`; Part 04, section 1.6 Custom Operation Dispatch).

---

## Virtual Operations

Virtual operations are never broadcast. They are generated internally during block processing to record side effects.

| ID | Name | Generated By | Key Fields |
|----|------|-------------|------------|
| 50 | fill_convert_request | HBD->HIVE conversion completes | owner, requestid, amount_in (HBD), amount_out (HIVE) |
| 51 | author_reward | Comment cashout | author, permlink, hbd/hive/vesting payouts, curators_vesting_payout (since 1.28.8 the sum of the same payout's curation rewards, at 1.28.7 converted in one step, so values can differ slightly; Part 02), payout_must_be_claimed |
| 52 | curation_reward | Comment cashout (per curator) | curator, reward (VESTS), author, permlink, payout_must_be_claimed |
| 53 | comment_reward | Comment cashout (summary) | author, permlink, payout (HBD), total/curator/beneficiary payout values |
| 54 | liquidity_reward | Market maker reward | owner, payout (HIVE). **Inactive since HF12.** |
| 55 | interest | HBD balance interest | owner, interest (HBD), is_saved_into_hbd_balance. HF25+: savings only. |
| 56 | fill_vesting_withdraw | Weekly power-down installment | from_account, to_account, withdrawn (VESTS), deposited (HIVE or VESTS) |
| 57 | fill_order | DEX order match | current_owner/orderid/pays, open_owner/orderid/pays |
| 58 | shutdown_witness | Witness disabled (signing key cleared) after a day without a block (HF14-HF19) | owner. **Inactive since HF20.** |
| 59 | fill_transfer_from_savings | Savings withdrawal completes (3-day) | from, to, amount, request_id, memo |
| 60 | hardfork | Hardfork activation | hardfork_id |
| 61 | comment_payout_update | Comment cashout time passes | author, permlink |
| 62 | return_vesting_delegation | Delegation return period expires | account, vesting_shares (VESTS) |
| 63 | comment_benefactor_reward | Comment cashout (per beneficiary) | benefactor, author, permlink, hbd/hive/vesting payouts |
| 64 | producer_reward | Every block (witness reward) | producer, vesting_shares (VESTS or HIVE) |
| 65 | clear_null_account_balance | Funds burned from @null | total_cleared (vector<asset>) |
| 66 | proposal_pay | DHF proposal funded | proposal_id, receiver, payer (treasury), payment (HBD) |
| 67 | dhf_funding | Hourly report (mainnet) of the inflation HBD already credited to the treasury in each block; not a new credit | treasury, additional_funds (HBD) |
| 68 | hardfork_hive | HF23 account exclusion | account, treasury, hbd/hive transferred, vests_converted |
| 69 | hardfork_hive_restore | HF24 late airdrop | account, treasury, hbd/hive transferred |
| 70 | delayed_voting | Fresh VESTS governance activation | voter, votes |
| 71 | consolidate_treasury_balance | Old->new treasury merge | total_moved (vector<asset>) |
| 72 | effective_comment_vote | Each vote that reaches the comment (none on a paid-out comment) | voter, author, permlink, weight, rshares, pending_payout |
| 73 | ineffective_delete_comment | Pre-HF19 delete with votes | author, permlink |
| 74 | dhf_conversion | HIVE->HBD for treasury | treasury, hive_amount_in, hbd_amount_out |
| 75 | expired_account_notification | Governance votes nullified (inactivity) | account |
| 76 | changed_recovery_account | Recovery account change takes effect | account, old/new_recovery_account |
| 77 | transfer_to_vesting_completed | Every power-up | from_account, to_account, hive_vested, vesting_shares_received |
| 78 | pow_reward | Mining reward (historical) | worker, reward. **Stopped after HF16.** |
| 79 | vesting_shares_split | HF1 VESTS precision increase | owner, before/after split amounts |
| 80 | account_created | All account creation methods | new_account_name, creator, initial_vesting/delegation |
| 81 | fill_collateralized_convert_request | Collateralized conversion completes | owner, requestid, amount_in (HIVE), amount_out (HBD), excess_collateral |
| 82 | system_warning | Various anomalies | message (string) |
| 83 | fill_recurrent_transfer | Recurrent transfer executes | from, to, amount, memo, remaining_executions |
| 84 | failed_recurrent_transfer | Recurrent transfer fails | from, to, amount, consecutive_failures, deleted |
| 85 | limit_order_cancelled | Order cancelled/expired | seller, orderid, amount_back |
| 86 | producer_missed | Witness missed block | producer |
| 87 | proposal_fee | Proposal creation fee | creator, treasury, proposal_id, fee (HBD) |
| 88 | collateralized_convert_immediate_conversion | Immediate HBD from collateralized convert | owner, requestid, hbd_out |
| 89 | escrow_approved | Escrow fully ratified | from, to, agent, escrow_id, fee |
| 90 | escrow_rejected | Escrow rejected/expired ratification | from, to, agent, escrow_id, amounts returned |
| 91 | proxy_cleared | Proxy removed | account, proxy |
| 92 | declined_voting_rights | Voting rights decline takes effect | account |
