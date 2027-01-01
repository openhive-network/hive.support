# Hive Configuration Constants Reference

Source: hive-core release 1.28.11 (`523aafd5cd`). Constants from `libraries/protocol/include/hive/protocol/config.hpp` unless noted.

Percentage values use basis-point encoding: `HIVE_100_PERCENT = 10,000`, `HIVE_1_PERCENT = 100`, `HIVE_1_BASIS_POINT = 1`.

---

## Timing

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_BLOCK_INTERVAL` | 3 s | Block production interval |
| `HIVE_BLOCKS_PER_HOUR` | 1,200 | |
| `HIVE_BLOCKS_PER_DAY` | 28,800 | |
| `HIVE_BLOCKS_PER_YEAR` | 10,512,000 | |
| `HIVE_ONE_DAY_SECONDS` | 86,400 | |
| `HIVE_SECONDS_PER_YEAR` | 31,536,000 | |
| `HIVE_MAX_TIME_UNTIL_EXPIRATION` | 3,600 s | Runtime expiration cap (1 hr); before HF28 also the hard limit on the `expiration` field |
| `HIVE_MAX_TIME_UNTIL_SIGNATURE_EXPIRATION` | 86,400 s | HF28+: max offset of the `expiration` field (1 day); the node still treats the tx as expired 1 hr after first validation (`database.cpp:2792-2804`) |
| `HIVE_CASHOUT_WINDOW_SECONDS` | 604,800 s | Post payout window (7 days) |
| `HIVE_CASHOUT_WINDOW_SECONDS_PRE_HF12` | 86,400 s | 1 day |
| `HIVE_CASHOUT_WINDOW_SECONDS_PRE_HF17` | 43,200 s | 12 hours |
| `HIVE_SECOND_CASHOUT_WINDOW` | 2,592,000 s | 30 days |
| `HIVE_MAX_CASHOUT_WINDOW_SECONDS` | 1,209,600 s | 14 days |
| `HIVE_UPVOTE_LOCKOUT_SECONDS` | 43,200 s | 12 hours before cashout; since HF20 a vote in this window scales linearly to 0 rshares; before HF20 a vote that raised a vote's rshares was rejected within the last `HIVE_UPVOTE_LOCKOUT_HF17` (12 h on mainnet) before cashout from HF17, and within the last `HIVE_UPVOTE_LOCKOUT_HF7` (1 minute) before payout from HF7 (`hive_evaluator_social.cpp:384-389`) |
| `HIVE_MIN_ROOT_COMMENT_INTERVAL` | 300 s | 5 min between root posts |
| `HIVE_MIN_REPLY_INTERVAL` | 3 s | Between replies |
| `HIVE_MIN_COMMENT_EDIT_INTERVAL` | 3 s | Between edits |
| `HIVE_POST_AVERAGE_WINDOW` | 86,400 s | 1 day |
| `HIVE_REVERSE_AUCTION_WINDOW_SECONDS_HF6` | 1,800 s | 30 min |
| `HIVE_REVERSE_AUCTION_WINDOW_SECONDS_HF20` | 900 s | 15 min |
| `HIVE_REVERSE_AUCTION_WINDOW_SECONDS_HF21` | 300 s | 5 min |
| `HIVE_REVERSE_AUCTION_WINDOW_SECONDS_HF25` | 0 s | Disabled |
| `HIVE_EARLY_VOTING_SECONDS_HF25` | 86,400 s | 24 hours |
| `HIVE_MID_VOTING_SECONDS_HF25` | 172,800 s | 48 hours |

## Block / Transaction Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_MAX_BLOCK_SIZE` | 2,097,152 B | 2 MB hard maximum |
| `HIVE_MIN_BLOCK_SIZE_LIMIT` | 65,536 B | = MAX_TRANSACTION_SIZE; floor of the witness-voted `maximum_block_size` |
| `HIVE_MIN_BLOCK_SIZE` | 115 B | A smaller block is only logged, not rejected (`database.cpp:2530-2531`) |
| `HIVE_MAX_TRANSACTION_SIZE` | 65,536 B | 64 KB; not checked against transactions (the push path limits one to the voted `maximum_block_size` minus 256 bytes); only defines `HIVE_MIN_BLOCK_SIZE_LIMIT` (Part 02, section Transaction-Level Constraints) |
| `HIVE_MIN_TRANSACTION_SIZE_LIMIT` | 1,024 B | 1 KB; not used by chain code (reported by `get_config`) |
| `HIVE_MAX_MEMO_SIZE` | 2,048 | Bytes (a memo holds at most 2,047) |
| `HIVE_MAX_PERMLINK_LENGTH` | 256 | Bytes (a permlink holds at most 255) |
| `HIVE_MAX_WITNESS_URL_LENGTH` | 2,048 | Bytes (a witness URL holds at most 2,048) |
| `HIVE_MAX_URL_LENGTH` | 127 | Not used by chain code (reported by `get_config`); witness URLs are checked against `HIVE_MAX_WITNESS_URL_LENGTH` (`hive_operations.cpp:282`, `:372`) |
| `HIVE_MAX_SHARE_SUPPLY` | 10^15 | Not enforced: no chain code uses it (reported by `get_config`) |
| `HIVE_MAX_SATOSHIS` | 2^62 - 1 | Not a limit on amounts: only builds the sentinel prices, `max()` and `min()` of `price` and `tiny_price` (`asset.cpp:337-340`) |
| `HIVE_BLOCKCHAIN_PRECISION` | 1,000 | 10^3 (HIVE/HBD precision) |
| `HIVE_BLOCK_GENERATION_POSTPONED_TX_LIMIT` | 5 | Block production stops taking pending txs once more than 5 did not fit (node policy, `block_producer.cpp:181-182`) |
| `HIVE_PENDING_TRANSACTION_EXECUTION_LIMIT` | 200 ms | Time budget for re-applying pending txs after a block; the rest are kept unapplied up to the mempool size limit (node policy, `database.hpp:755-759`, `db_with.hpp:128-129`) |
| `HIVE_MAX_UNDO_HISTORY` | 10,000 | Head - LIB must stay below it, else the block being applied fails (Part 06, section Undo History and Reorg Depth Limits) |

## Witness / DPoS

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_MAX_WITNESSES` | 21 | Witnesses per round |
| `HIVE_MAX_VOTED_WITNESSES_HF0` | 19 | Elected (pre-HF17) |
| `HIVE_MAX_MINER_WITNESSES_HF0` | 1 | Miner slots (pre-HF17) |
| `HIVE_MAX_RUNNER_WITNESSES_HF0` | 1 | Runner-up (pre-HF17) |
| `HIVE_MAX_VOTED_WITNESSES_HF17` | 20 | Elected (post-HF17) |
| `HIVE_MAX_MINER_WITNESSES_HF17` | 0 | Mining disabled |
| `HIVE_MAX_RUNNER_WITNESSES_HF17` | 1 | Runner-up (post-HF17) |
| `HIVE_HARDFORK_REQUIRED_WITNESSES` | 17 | 17/21 for HF activation |
| `HIVE_MAX_ACCOUNT_WITNESS_VOTES` | 30 | Max votes per account |
| `HIVE_WITNESS_SHUTDOWN_THRESHOLD` | 28,800 blocks | 1 day before shutdown, HF14-HF19 only (Part 06, section Missed Blocks) |
| `HIVE_START_MINER_VOTING_BLOCK` | 864,000 | 30 days of blocks |
| `HIVE_START_VESTING_BLOCK` | 201,600 | 7 days of blocks |
| `HIVE_IRREVERSIBLE_THRESHOLD` | 7,500 | 75% for irreversibility |

## Vesting / Power Down

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_VESTING_WITHDRAW_INTERVALS` | 13 | 13 weekly withdrawals (current) |
| `HIVE_VESTING_WITHDRAW_INTERVALS_PRE_HF_16` | 104 | 2 years weekly (pre-HF16) |
| `HIVE_VESTING_WITHDRAW_INTERVAL_SECONDS` | 604,800 s | 1 week per interval |
| `HIVE_MAX_WITHDRAW_ROUTES` | 10 | Max withdrawal destinations |
| `HIVE_VOTING_MANA_REGENERATION_SECONDS` | 432,000 s | 5 days full regen |
| `HIVE_DELAYED_VOTING_TOTAL_INTERVAL_SECONDS` | 2,592,000 s | 30-day delay for new vests |
| `HIVE_DELAYED_VOTING_INTERVAL_SECONDS` | 86,400 s | 1-day granularity |
| `HIVE_INITIAL_VOTE_POWER_RATE` | 40 | Votes/day at full power (dgpo `vote_power_reserve_rate` until HF19) |
| `HIVE_REDUCED_VOTE_POWER_RATE` | 10 | Reduced rate, since HF19 |

## Rewards

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_INFLATION_RATE_START_PERCENT` | 978 | 9.78% initial inflation |
| `HIVE_INFLATION_RATE_STOP_PERCENT` | 95 | 0.95% long-term floor |
| `HIVE_INFLATION_NARROWING_PERIOD` | 250,000 blocks | -0.01% per period |
| `HIVE_CONTENT_REWARD_PERCENT_HF16` | 7,500 | 75% to content |
| `HIVE_CONTENT_REWARD_PERCENT_HF21` | 6,500 | 65% to content |
| `HIVE_VESTING_FUND_PERCENT_HF16` | 1,500 | 15% to vesting |
| `HIVE_MINER_PAY_PERCENT` | 100 | 1%; not used by chain code: witnesses get what remains of inflation after the content, vesting and DHF shares (Part 07, section Distribution Splits) |
| `HIVE_MIN_PAYOUT_HBD` | 0.020 HBD | Minimum payout threshold |
| `HIVE_VOTE_DUST_THRESHOLD` | 50,000,000 | Before HF20 a vote with rshares not above it was rejected from HF13, except `abs_rshares == 1` before HF14 and weight-0 votes (vote removal) from HF14 (`hive_evaluator_social.cpp:368-375`); since HF20 it is subtracted from every vote's rshares |
| `HIVE_DOWNVOTE_POOL_PERCENT_HF21` | 2,500 | 25% free downvote pool |

## HBD / Stablecoin

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_DEFAULT_HBD_INTEREST_RATE` | 1,000 | 10% APR default |
| `HIVE_HBD_INTEREST_COMPOUND_INTERVAL_SEC` | 2,592,000 s | Compounds every 30 days |
| `HIVE_HBD_START_PERCENT_HF14` | 200 | Start reducing at 2% cap |
| `HIVE_HBD_STOP_PERCENT_HF14` | 500 | Stop printing at 5% cap |
| `HIVE_HBD_START_PERCENT_HF20` | 900 | Start reducing at 9% cap |
| `HIVE_HBD_STOP_PERCENT_HF20` | 1,000 | Stop printing at 10% cap |
| `HIVE_HBD_START_PERCENT_HF26` | 2,000 | Binary cutoff at 20% cap |
| `HIVE_HBD_STOP_PERCENT_HF26` | 2,000 | Same as start (no gradual) |
| `HIVE_HBD_HARD_LIMIT_PRE_HF26` | 1,000 | Artificial price floor at 10% |
| `HIVE_HBD_HARD_LIMIT` | 3,000 | Artificial price floor at 30% |
| `HIVE_CONVERSION_DELAY` | ~3.5 days | HBD-to-HIVE conversion delay |
| `HIVE_CONVERSION_DELAY_PRE_HF_16` | ~7 days | Double (pre-HF16) |
| `HIVE_COLLATERALIZED_CONVERSION_DELAY` | ~3.5 days | HIVE-to-HBD conversion delay |
| `HIVE_CONVERSION_COLLATERAL_RATIO` | 20,000 | 200% collateral required |
| `HIVE_COLLATERALIZED_CONVERSION_FEE` | 500 | 5% fee |
| `HIVE_SAVINGS_WITHDRAW_TIME` | 3 days | Mandatory savings delay |
| `HIVE_SAVINGS_WITHDRAW_REQUEST_LIMIT` | 100 | Max pending savings withdrawals |

### Feed System

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_FEED_INTERVAL_BLOCKS` | 1,200 | Every hour |
| `HIVE_FEED_HISTORY_WINDOW` | 84 | 3.5 days of intervals |
| `HIVE_FEED_HISTORY_WINDOW_PRE_HF_16` | 168 | 7 days of intervals |
| `HIVE_MAX_FEED_AGE_SECONDS` | 604,800 s | 7 days before feed expires |
| `HIVE_MIN_FEEDS` | 7 | MAX_WITNESSES/3 required |

## DHF / Proposals

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_PROPOSAL_FUND_PERCENT_HF0` | 0 | No DHF before HF21 |
| `HIVE_PROPOSAL_FUND_PERCENT_HF21` | 1,000 | 10% of inflation to DHF |
| `HIVE_TREASURY_FEE` | 10,000 | 10 HBD proposal creation fee |
| `HIVE_PROPOSAL_SUBJECT_MAX_LENGTH` | 80 | Bytes |
| `HIVE_PROPOSAL_MAX_IDS_NUMBER` | 5 | Max IDs per update/remove op |
| `HIVE_PROPOSAL_FEE_INCREASE_DAYS` | 60 | Days before fee increases |
| `HIVE_PROPOSAL_FEE_INCREASE_AMOUNT` | 1,000 | Since HF24: +1 HBD per whole day of proposal duration beyond the first 60 days |
| `HIVE_PROPOSAL_CONVERSION_RATE` | 5 | 0.05% (5 basis points) |
| `HIVE_PROPOSAL_MAX_DAILY_PAY` | 292,471,208,677 | Since 1.28.10: 292,471,208.677 HBD (`protocol/config.hpp:471`); its use: HF29 switch `FIX_DHF_DAILY_PAY_OVERFLOW` (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)) |
| `HIVE_PROPOSAL_MAINTENANCE_PERIOD` | 3,600 s | Process proposals hourly |
| `HIVE_PROPOSAL_MAINTENANCE_CLEANUP` | 86,400 s | 1 day |
| `HIVE_DAILY_PROPOSAL_MAINTENANCE_PERIOD` | 86,400 s | 1 day |
| `HIVE_GOVERNANCE_VOTE_EXPIRATION_PERIOD` | 365 days | Governance votes expire yearly |

## Account Creation

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_MIN_ACCOUNT_NAME_LENGTH` | 3 | Characters |
| `HIVE_MAX_ACCOUNT_NAME_LENGTH` | 16 | Characters |
| `HIVE_MIN_ACCOUNT_CREATION_FEE` | 1 | 0.001 HIVE on every network since 1.28.8 (0 on testnet at 1.28.7) |
| `HIVE_MAX_ACCOUNT_CREATION_FEE` | 1,000,000,000 | 1,000,000 HIVE |
| `HIVE_CREATE_ACCOUNT_WITH_HIVE_MODIFIER` | 30 | Not applied since HF20: the fee is exactly the median `account_creation_fee` (`hive_evaluator_account.cpp:164-168`). From HF19 to HF20 `account_create` had to pay at least 30 x the median; HF20 multiplied the stored fees by 30 once |
| `HIVE_CREATE_ACCOUNT_DELEGATION_RATIO` | 5 | Delegation-to-fee ratio (used only by `account_create_with_delegation`, rejected since HF20) |
| `HIVE_CREATE_ACCOUNT_DELEGATION_TIME` | 30 days | Delegation lock period (used only by `account_create_with_delegation`, rejected since HF20) |
| `HIVE_MAX_AUTHORITY_MEMBERSHIP` | 40 | Max keys+accounts per authority |
| `HIVE_MAX_SIG_CHECK_DEPTH` | 2 | Authority recursion depth |
| `HIVE_MAX_SIG_CHECK_ACCOUNTS` | 125 | Max accounts in sig verification |
| `HIVE_MAX_PROXY_RECURSION_DEPTH` | 4 | Witness vote proxy chain depth |

### Owner Key Recovery

| Constant | Mainnet | Testnet | Description |
|----------|---------|---------|-------------|
| `HIVE_OWNER_AUTH_RECOVERY_PERIOD` | 30 days | 60 s | Recovery window |
| `HIVE_ACCOUNT_RECOVERY_REQUEST_EXPIRATION_PERIOD` | 1 day | 12 s | Request expiration |
| `HIVE_OWNER_UPDATE_LIMIT` | 60 min | 6 s | Rate limit on owner key changes |
| `HIVE_OWNER_AUTH_HISTORY_TRACKING_START_BLOCK_NUM` | 3,186,477 | 1 | |

## RC (Resource Credits)

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_RC_REGEN_TIME` | 432,000 s | 5 days (= voting mana regen) |
| `HIVE_RC_BUCKET_TIME_LENGTH` | 3,600 s | 1 hour per bucket |
| `HIVE_RC_WINDOW_BUCKET_COUNT` | 24 | 24 hours of buckets |
| `HIVE_RC_STATS_REPORT_FREQUENCY` | 28,800 blocks | 1 report per day |
| `HIVE_RC_HISTORICAL_ACCOUNT_CREATION_ADJUSTMENT` | 2,020,748,973 | ~2020.75 VESTS = 1 HIVE at HF20 |
| `HIVE_RC_MAX_ACCOUNTS_PER_DELEGATION_OP` | 100 | Max accounts per RC delegation |

## Assets

| Asset | Symbol | Legacy Symbol | Precision | NAI String | `asset_num` |
|-------|--------|---------------|-----------|------------|-------------|
| HIVE | `HIVE` | `STEEM` | 3 | `@@000000021` | 3,200,000,035 |
| HBD | `HBD` | `SBD` | 3 | `@@000000013` | 3,200,000,003 |
| VESTS | `VESTS` | `VESTS` | 6 | `@@000000037` | 3,200,000,070 |

## Misc

| Constant | Value | Description |
|----------|-------|-------------|
| `HIVE_ADDRESS_PREFIX` | `"STM"` | Public key prefix (kept from Steem) |
| `HIVE_NUM_HARDFORKS` | 28 | Hardforks a build registers: 28 on mainnet builds; 29 on testnet and mirrornet builds since 1.28.8 (HF29 defined since 1.28.8, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)) |
| `HIVE_MAX_COMMENT_DEPTH` | 65,535 | Consensus limit since HF17 |
| `HIVE_MAX_COMMENT_DEPTH_PRE_HF17` | 6 | Very shallow |
| `HIVE_SOFT_MAX_COMMENT_DEPTH` | 255 | Applied only when the node is in control (new transactions, blocks it produces); node policy |
| `HIVE_MAX_COMMENT_BENEFICIARIES` | 8 | Beneficiary routes per comment, checked only when the node is in control (node policy) |
| `HIVE_BENEFICIARY_LIMIT` | 128 | validate() allows at most 127 beneficiaries |
| `HIVE_COMMENT_TITLE_LIMIT` | 256 | Bytes (a title holds at most 255) |
| `HIVE_CUSTOM_OP_ID_MAX_LENGTH` | 32 | Bytes |
| `HIVE_CUSTOM_OP_DATA_MAX_LENGTH` | 8,192 | Bytes |
| `HIVE_CUSTOM_OP_BLOCK_LIMIT` | 5 | Custom operations per account in a node's pending transactions (push path, node policy; Part 02, section Transaction-Level Constraints) |
| `HIVE_MAX_RECURRENT_TRANSFER_END_DATE` | 730 days | 2 years |
| `HIVE_MAX_RECURRENT_TRANSFERS_PER_BLOCK` | 1,000 | Processing limit per block |
| `HIVE_MIN_RECURRENT_TRANSFERS_RECURRENCE` | 24 hr | Minimum interval |
| `HIVE_MAX_OPEN_RECURRENT_TRANSFERS` | 255 | Per account |
| `HIVE_MAX_CONSECUTIVE_RECURRENT_TRANSFER_FAILURES` | 10 | Before cancellation |
| `HIVE_MAX_PENDING_TRANSFERS` | 255 | Max open escrow transfers per account |
| `HIVE_MAX_LIMIT_ORDER_EXPIRATION` | 2,419,200 s | 28 days |
| `HIVE_GLOBAL_REMOVE_THRESHOLD` | 200 | Default object-removal limit of throttled cleanups (dgpo `current_remove_threshold`); 20 on testnet |
| `HIVE_INIT_MINER_NAME` | `"initminer"` | Genesis block producer |
| `HIVE_MINER_ACCOUNT` | `"miners"` | Represents current witnesses |
| `HIVE_NULL_ACCOUNT` | `"null"` | Black hole (no authority) |
| `HIVE_TEMP_ACCOUNT` | `"temp"` | Wildcard authority (anyone) |
| `OBSOLETE_TREASURY_ACCOUNT` | `"steem.dao"` | Old treasury |
| `NEW_HIVE_TREASURY_ACCOUNT` | `"hive.fund"` | Current treasury (since HF24) |
| `HIVE_PROXY_TO_SELF_ACCOUNT` | `""` | Empty = vote directly |

## Testnet Overrides

Source: the `IS_TEST_NET` branch of `protocol/config.hpp` and the defaults in `testnet_blockchain_configuration.hpp`; the testnet symbol names come from `asset_symbol.hpp:34-40`. Key constants that differ from mainnet defaults.

| Constant | Mainnet | Testnet | Notes |
|----------|---------|---------|-------|
| `HIVE_CASHOUT_WINDOW_SECONDS` | 604,800 s (7 days) | 3,600 s (1 hour) | |
| `HIVE_OWNER_AUTH_RECOVERY_PERIOD` | 30 days | 60 s | |
| `HIVE_ACCOUNT_RECOVERY_REQUEST_EXPIRATION_PERIOD` | 1 day | 12 s | |
| `HIVE_OWNER_UPDATE_LIMIT` | 60 min | 6 s | |
| `HIVE_OWNER_AUTH_HISTORY_TRACKING_START_BLOCK_NUM` | 3,186,477 | 1 | |
| `HIVE_DELAYED_VOTING_TOTAL_INTERVAL_SECONDS` | 2,592,000 s (30 days) | 86,400 s (1 day) | |
| `HIVE_GOVERNANCE_VOTE_EXPIRATION_PERIOD` | 365 days | 5 days | |
| `HIVE_FEED_INTERVAL_BLOCKS` | 1,200 (1 hour) | 20 | |
| `HIVE_INIT_SUPPLY` | 0 | 243,000,000,000 | 243M HIVE |
| `HIVE_HBD_INIT_SUPPLY` | 0 | 7,000,000,000 | 7M HBD |
| `HIVE_GLOBAL_REMOVE_THRESHOLD` | 200 | 20 | |
| Price-feed deviation limit (not a `protocol/config.hpp` constant) | 100 | 0 = off (default; `alternate-chain-spec` key `max_feed_deviation_from_median`) | Since 1.28.10. Node policy: when the node is in control (new transactions, blocks it produces), it refuses a price feed more than this many times above or below the market median of the feed history (`hive_evaluator.cpp:36-57`, `testnet_blockchain_configuration.hpp:48-50`, `chain_plugin.cpp:2164-2168`; Part 04, section feed_publish_evaluator) |
| Symbol names | HIVE/HBD | TESTS/TBD | |
| Chain ID | `beeab0de00...00` (literal hex) | `18dcf0a285365fc58b71f18b3d3fec954aa0c141c44e4e5cb4cf777b9eab274e` | Mainnet id is the literal value via the `fc::sha256` hex ctor (`protocol/config.hpp:141`), **not** a hash; testnet's is `fc::sha256::hash("testnet")` (`protocol/config.hpp:72`), which hashes the fc-packed string (length byte 0x07, then `testnet`; fc `include/fc/io/raw.hpp:210`), not plain SHA-256 of `testnet` |
