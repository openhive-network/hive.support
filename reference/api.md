# Hive API Reference

Source: hive-core release 1.28.11 (`523aafd5cd`). 18 API plugins registering methods + the built-in `jsonrpc` introspection API (19 method namespaces); 198 registered endpoints. JSON-RPC 2.0.

---

## Transport

| Transport | Config Flag | Default |
|-----------|------------|---------|
| HTTP | `--webserver-http-endpoint` | unset (not bound) |
| HTTPS | `--webserver-https-endpoint` | unset (not bound) |
| WebSocket | `--webserver-ws-endpoint` | unset (not bound) |
| Unix Socket | `--webserver-unix-endpoint` | unset (not bound) |

No endpoint has a default in hived (`webserver_plugin.cpp:739-750`); the exchange and ahnode sample configs set HTTP `127.0.0.1:8091` and WebSocket `127.0.0.1:8090` (`contrib/example-exchange-config.ini:75-76`, `contrib/config-for-ahnode.ini:43-44`). Thread pool: `--webserver-thread-pool-size` (default 16). WebSocket permessage-deflate is off unless `--webserver-ws-deflate` is set, and then used only if the client requests it. No per-client rate limiting at the node level (handle via reverse proxy).

## Calling Convention

Two equivalent forms:

```json
{"jsonrpc":"2.0", "method":"database_api.find_accounts", "params":{"accounts":["alice"]}, "id":1}
```

```json
{"jsonrpc":"2.0", "method":"call", "params":["database_api","find_accounts",{"accounts":["alice"]}], "id":1}
```

JSON-RPC error codes: -32700 (parse: a request that is not a JSON object; text that is not valid JSON gets -32000), -32600 (invalid request), -32601 (method not found: defined but not reached, an unknown API or method gets -32002), -32602 and -32603 (defined, never emitted), -32000 (server), -32001 (no params), -32002 (param parse), -32003 (error during call). Emission sites: Part 10, section JSON-RPC Framework.

A Returns cell without braces gives the payload type. database_api, block_api, rc_api, account_history_api, market_history_api, reputation_api and account_by_key_api wrap a list or an optional object in a named member of the result, for example `{block: ...}` and `{blocks: [...]}` (`block_api_args.hpp:34-49`), `{rc_accounts: [...]}` (`rc_api.hpp:107-114`), `{ops: [...]}` and `{history: [...]}` (`account_history_api.hpp:60-63`, `:93-96`), `{trades: [...]}` and `{buckets: [...]}` (`market_history_api.hpp:83-105`), `{reputations: [...]}` (`reputation_api.hpp:33-36`), `{accounts: [...]}` for `get_key_references` (`account_by_key_api.hpp:28-31`). condenser_api returns the bare value (`condenser_api.hpp:868-927`).

---

## Plugin Overview

Default Enabled? column: with no `--plugin` option and no config, hived runs only `chain`, `p2p`, `webserver`, `json_rpc`, `witness`, `account_by_key`, `account_by_key_api` and `state_snapshot` (`programs/hived/main.cpp:129-143`), so every other API starts only when named with `--plugin` or in `config.ini`, or when a plugin that requires it is enabled. "docker" marks an API that `contrib/example-exchange-config.ini` enables, the sample config the Docker image ships (as an example, not as `config.ini`), "ahnode" one that only `contrib/config-for-ahnode.ini` adds (Part 10, section Default Plugin Configuration (three tiers)).

| Plugin | Methods | Purpose | Default Enabled? |
|--------|---------|---------|-----------------|
| database_api | 51 | Direct chain state access (find/list pattern) | No (docker) |
| condenser_api | 62 | Legacy API for Steem-era clients (delegates to other APIs) | No (docker) |
| block_api | 3 | Block retrieval | No (docker) |
| account_history_api | 4 | Account operation history, virtual ops enumeration | No (docker; needs `account_history_rocksdb`) |
| account_by_key_api | 1 | Reverse lookup: public key to accounts | Yes (with `account_by_key`) |
| network_broadcast_api | 1 | Transaction broadcast to network | No (docker) |
| rc_api | 7 | Resource Credits: mana, costs, delegations | No (docker) |
| market_history_api | 7 | Internal market OHLCV, ticker, order book | No (ahnode; needs `market_history`) |
| wallet_bridge_api | 35 | Unified wallet convenience API (aggregates other APIs) | No (docker) |
| reputation_api | 1 | Account reputation scores | No (ahnode; needs `reputation`) |
| rewards_api | 1 | Reward curve simulation (a stub that always fails, see below) | No |
| transaction_status_api | 1 | Transaction lifecycle tracking | No (docker; needs `transaction_status`) |
| chain_api | 1 | Direct transaction push (bypasses broadcast) | No |
| node_status_api | 1 | Node sync status | No (docker) |
| app_status_api | 1 | Application health status | No |
| witness_api | 3 | Fast-confirm control (witness nodes only) | No (needs `witness`) |
| network_node_api | 4 | P2P peer management | No |
| debug_node_api | 12 | Testing/debugging (NOT for production) | No (needs `debug_node`; never in production) |
| jsonrpc | 2 | Introspection: list methods, get signatures | Always (built-in) |

---

## database_api (51 methods)

Direct access to chain state objects. Uses find/list pattern: `find_*` does direct key lookup, `list_*` does ordered pagination. The Returns column gives the payload type. Most methods wrap it in a named member of the return object (for example `get_reward_funds` returns `{funds: [...]}`, `database_api_args.hpp:123-126`); `get_config`, `get_version`, `get_dynamic_global_properties`, `get_witness_schedule`, `get_hardfork_properties`, `get_current_price_feed` and `get_feed_history` return the object itself (`database_api_args.hpp:88-138`; Part 10, section API Reference).

Pagination: `{start: variant, limit: uint32, order: sort_order}`. Max limit: 1000.

### Global Properties

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_config | (none) | variant_object | All consensus config constants |
| get_version | (none) | variant_object | Version info (incl. `node_type`) + chain_id; `blockchain_version` is `HIVE_BLOCKCHAIN_VERSION`, 1.28.10 in a mainnet build of 1.28.11 (`libraries/protocol/include/hive/protocol/config.hpp:139`) |
| get_dynamic_global_properties | (none) | api_dynamic_global_property_object | 43 keys incl. `id` since 1.28.8 (45 at 1.28.7; `total_reward_fund_hive` and `total_reward_shares2` removed, `database_api_objects.hpp:691-703`): head block, supplies, rates, timing |
| get_witness_schedule | include_future?: bool | api_witness_schedule_object | Optional future schedule |
| get_hardfork_properties | (none) | api_hardfork_property_object | HF history and versions |
| get_reward_funds | (none) | vector\<api_reward_fund_object\> | All reward funds; the reward pool (`reward_balance`, `recent_claims`) is read here |
| get_current_price_feed | (none) | price | Current median feed price |
| get_feed_history | (none) | api_feed_history_object | Current and market median, min/max, price history |

### Witnesses

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| find_witnesses | owners: string[] | api_witness_object[] | Direct lookup by name |
| list_witnesses | start, limit, order | api_witness_object[] | Orders: by_name, by_vote_name, by_schedule_time |
| list_witness_votes | start, limit, order | api_witness_vote_object[] | Orders: by_account_witness, by_witness_account |
| get_active_witnesses | include_future?: bool | witnesses + future_witnesses | Current (and optional future) schedule |

### Accounts (12 find/list pairs = 24 methods)

| Object | find_ Params | list_ Order Options |
|--------|-------------|-------------------|
| accounts | accounts: string[], delayed_votes_active?: bool | by_name, by_proxy, by_next_vesting_withdrawal |
| owner_histories | owner: string | by_account |
| account_recovery_requests | accounts: string[] | by_account, by_expiration |
| change_recovery_account_requests | accounts: string[] | by_account, by_effective_date |
| escrows | from: string | by_from_id, by_ratification_deadline |
| withdraw_vesting_routes | account + order | by_withdraw_route, by_destination |
| savings_withdrawals | account: string | by_from_id, by_complete_from_id, by_to_complete |
| vesting_delegations | account: string | by_delegation |
| vesting_delegation_expirations | account: string | by_expiration, by_account_expiration |
| hbd_conversion_requests | account: string | by_account, by_conversion_date |
| collateralized_conversion_requests | account: string | by_account, by_conversion_date |
| decline_voting_rights_requests | accounts: string[] | by_account, by_effective_date |

### Content

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_comment_pending_payouts | comments: [[author, permlink], ...] | comment_pending_payout_info[] | Cashout: rshares, votes, payout timing |

### Market / Orders

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| find_limit_orders | account: string | api_limit_order_object[] | Orders for account |
| list_limit_orders | start, limit, order | api_limit_order_object[] | Orders: by_price, by_account |
| get_order_book | limit: uint32 | {asks, bids} | Internal market order book |

### DHF Proposals

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| find_proposals | proposal_ids: int64[] | api_proposal_object[] | By proposal ID |
| list_proposals | start, limit, order, order_direction, status, last_id? | api_proposal_object[] | Orders: by_creator, by_start_date, by_end_date, by_total_votes |
| list_proposal_votes | start, limit, order, order_direction, status | api_proposal_vote_object[] | Orders: by_voter_proposal, by_proposal_voter |

Proposal status filter: `all`, `inactive`, `active`, `expired`, `votable`.

### Other

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| find_recurrent_transfers | from: string | api_recurrent_transfer_object[] | |

### Authority / Validation (7 methods)

The Returns column of this table shows the whole return object (`database_api_args.hpp:520-622`); the condenser_api calls of the same names return the bare value.

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_transaction_hex | trx | {hex: string} | Serialize transaction, legacy packing only, signatures included (`database_api_crypto.cpp:55-58`) |
| get_required_signatures | trx + available_keys | {keys: set\<pubkey\>} | Which keys needed |
| get_potential_signatures | trx | {keys: set\<pubkey\>} | All possible signers |
| verify_authority | trx, pack? (default legacy) | {valid: true} | Throws (a JSON-RPC error) when the check fails (`database_api_crypto.cpp:89-101`) |
| verify_account_authority | account, signers, level? | {valid: bool} | level: owner/active/posting; throws (a JSON-RPC error) for an unknown account (`database_api_crypto.cpp:105-106`) |
| verify_signatures | hash, signatures, required_owner, required_active, required_posting, required_witness, required_other | {valid: bool} | Low-level check: recovers a key from each signature over `hash` (two signatures of the same key fail the call, `tx_duplicate_sig`), then checks the accounts in `required_owner`, `required_active` and `required_posting` against their owner, active and posting authority in state, `required_witness` against witness signing keys and `required_other` as given; a failed authority check, an unknown account included, gives `valid: false` (`database_api_crypto.cpp:132-161`) |
| is_known_transaction | id | {is_known: bool} | In the unexpired-transaction index or the mempool? (`database.cpp:362-369`) |

---

## condenser_api (62 methods)

Legacy API for Steem-era clients. All methods take positional args (`vector<variant>`). Returns use legacy asset format ("1.000 HIVE" strings). Delegates to database_api, block_api, account_history_api, and others internally.

**One method is permanently broken:** `get_account_references` throws "Needs to be refactored for Hive."

### condenser_api to database_api mapping

Most condenser_api methods map 1:1 to database_api equivalents with legacy serialization applied. Key differences:
- condenser_api uses positional args; database_api uses named params
- condenser_api returns legacy_asset ("1.000 HIVE"); database_api returns NAI format ({amount, precision, nai})
- condenser_api `get_accounts` returns extended_account: the api_account_object plus `reputation` (always present, 0 unless reputation_api is enabled, `condenser_api.cpp:361-364`) and `witness_votes`; its `*_history` maps come back empty and its `feed`, `blog` and other optional members are left out of the JSON (`condenser_api.cpp:340-375`); database_api `find_accounts` returns api_account_object, takes 1 to 1000 names and silently leaves out names that do not exist (`database_api_accounts.cpp:240-254`)

### Version and Config (3)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_version | (none) | {blockchain_version, hive_revision, fc_revision, node_type, chain_id} |
| get_config | (none) | variant_object |
| get_hardfork_version | (none) | string (e.g. "1.27.0") |

### Global State (5)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_dynamic_global_properties | (none) | extended_dynamic_global_properties | Head block, supplies, rates; 42 keys since 1.28.8 (44 at 1.28.7; the same two reward-fund fields removed, `condenser_api.hpp:1046-1059`) |
| get_chain_properties | (none) | api_chain_properties | Median witness props |
| get_current_median_history_price | (none) | legacy_price | HBD/HIVE price feed |
| get_feed_history | (none) | api_feed_history_object | Price history with min/max/median |
| get_next_scheduled_hardfork | (none) | scheduled_hardfork | Next HF version and time |

### Witnesses (9)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_active_witnesses | (include_future?: bool) | account_name[] | |
| get_witness_schedule | (include_future?: bool) | api_witness_schedule_object | |
| get_witnesses | (ids: witness_id[]) | api_witness_object?[] | By numeric ID |
| get_witness_by_account | (account: string) | api_witness_object? | |
| get_witnesses_by_vote | (start: string, limit: uint32) | api_witness_object[] | Descending vote order |
| lookup_witness_accounts | (lower_bound: string, limit: uint32) | string[] | Name pagination |
| get_witness_count | (none) | uint64 | |
| get_reward_fund | (name: string) | api_reward_fund_object | e.g. "post" |
| list_rc_direct_delegations | (start, limit) | rc_direct_delegation[] | |

### Accounts (11)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_accounts | (names: string[], delayed_votes?: bool) | extended_account[] | Full account objects |
| lookup_account_names | (names: string[], delayed_votes?: bool) | api_account_object?[] | Nulls for missing |
| lookup_accounts | (lower_bound: string, limit: uint32) | set\<string\> | Max 1000 |
| get_account_count | (none) | uint64 | |
| get_account_references | (account) | -- | DEPRECATED: throws exception |
| get_account_reputations | (name, limit?) | account_reputation[] | Requires reputation_api |
| get_key_references | (keys: public_key[]) | string[][] | Accounts using these keys |
| get_owner_history | (account: string) | owner_authority_history[] | |
| get_recovery_request | (account: string) | recovery_request? | |
| find_rc_accounts | (accounts: string[]) | rc_account[] | RC mana pools |
| list_rc_accounts | (start: string, limit: uint32) | rc_account[] | |

### Vesting and Delegation (5)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_vesting_delegations | (delegator, start, limit) | vesting_delegation[] |
| get_expiring_vesting_delegations | (delegator, start_time, limit) | vesting_delegation_expiration[] |
| get_withdraw_routes | (account, type?) | withdraw_vesting_route[] |
| get_savings_withdraw_from | (account) | savings_withdraw[] |
| get_savings_withdraw_to | (account) | savings_withdraw[] |

### Escrow and Conversions (4)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_escrow | (from, escrow_id) | escrow_object? |
| get_conversion_requests | (account) | convert_request[] |
| get_collateralized_conversion_requests | (account) | collateralized_convert_request[] |
| find_recurrent_transfers | (account) | recurrent_transfer[] |

### Blockchain Data (5)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_block_header | (block_num) | block_header? | Legacy serialization |
| get_block | (block_num) | legacy_signed_block? | Legacy format; since 1.28.10 `extensions` can also hold a `state_stamp` (`condenser_api_legacy_objects.hpp:12-17`), the header extension of the HF29 switch `STAMP_BLOCK_EXTENSION` (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)) |
| get_ops_in_block | (block_num, only_virtual?) | api_operation_object[] | |
| get_account_history | (account, from: uint64, limit, op_filter_low?, op_filter_high?) | map | `limit` <= 1000 and `from` >= `limit` - 1, else -32003 (`account_history_api.cpp:125-126`). Bitmask operation filtering |
| is_known_transaction | (txid) | bool | |

### Transactions (6)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_transaction | (txid: hex) | annotated_signed_transaction |
| get_transaction_hex | (trx) | hex_string |
| get_required_signatures | (trx, available_keys) | set\<pubkey\> |
| get_potential_signatures | (trx) | set\<pubkey\> |
| verify_authority | (trx) | bool (true, or a JSON-RPC error); checks signatures over the legacy packing only (`condenser_api.cpp:761-766`) |
| verify_account_authority | (account, signers, level?) | bool |

`get_transaction`, `get_ops_in_block` and `get_account_history` show irreversible blocks only: they call account_history_api without `include_reversible`, which then is false, and take no argument for it (`condenser_api.cpp:244`, `:744`, `:811-820`; `account_history_api.cpp:42`, `:130`, `:192`). For a transaction in a block that is not yet irreversible `get_transaction` fails with "Unknown Transaction", and `get_ops_in_block` of that block is empty; call account_history_api with `include_reversible: true` instead. The three methods of the same names in wallet_bridge_api have the same limit (`wallet_bridge_api.cpp:243`, `:401`, `:512`).

### Voting and Content (4)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_active_votes | (author, permlink) | vote_state[] |
| list_proposals | (start, limit, order, direction?, status?, last_id?) | api_proposal_object[] |
| find_proposals | (ids: int64[]) | api_proposal_object[] |
| list_proposal_votes | (start, limit, order, direction?, status?) | proposal_vote_object[] |

### Market (8)

| Method | Parameters | Returns |
|--------|-----------|---------|
| get_open_orders | (account) | api_limit_order_object[] |
| get_ticker | (none) | ticker |
| get_volume | (none) | volume |
| get_order_book | (depth?: uint32) | order_book |
| get_trade_history | (start_time, end_time, limit?) | market_trade[] |
| get_recent_trades | (limit?) | market_trade[] |
| get_market_history | (bucket_secs, start_time, end_time) | bucket_object[] |
| get_market_history_buckets | (none) | uint32[] |

Since 1.28.10 `get_trade_history` and `get_market_history` fail with -32003 when `start_time` is later than `end_time`, and `get_market_history` also when `bucket_secs` is not one of the sizes `get_market_history_buckets` returns; both delegate to market_history_api (`market_history_api.cpp:133`, `:167-170`).

### Broadcast (2)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| broadcast_transaction | (trx) | void | Async: returns after mempool acceptance |
| broadcast_transaction_synchronous | (trx) | {id, block_num, trx_num, rc_cost, expired} | Waits until a block includes the transaction or passes its expiration (`expired: true`); `rc_cost` left out when the cost is unknown; a call for a transaction id that another call (condenser_api or wallet_bridge_api) waits for fails "Transaction is a duplicate"; once the chain plugin has finished write processing (shutdown, `--stop-at-block`), a waiting call returns a result that arrived meanwhile or fails with -32000 (`network_broadcast_api.cpp:78-166`, `condenser_api.cpp:850-852`) |

---

## block_api (3 methods)

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_block_header | block_num: uint32 | block_header? | Header only |
| get_block | block_num: uint32 | api_signed_block_object? | Full block with tx IDs |
| get_block_range | starting_block_num: uint32, count: uint32 | api_signed_block_object[] | Batch retrieval |

---

## rc_api (7 methods)

Resource Credits system: mana tracking, cost estimation, delegations.

RC resource types: history (bytes), tokens, market (bytes), state (hbytes), execution (nanoseconds).

| Method | Parameters | Returns | Notes |
|--------|-----------|---------|-------|
| get_resource_params | (none) | resource_names + resource_params + size_info | RC system configuration |
| get_resource_pool | (none) | resource_pool | Current pool levels and fill states |
| find_rc_accounts | accounts: string[] | rc_account_api_object[] | RC mana, max_rc, delegated/received |
| list_rc_accounts | start, limit | rc_account_api_object[] | Paginated listing |
| list_rc_direct_delegations | start, limit | rc_direct_delegation_api_object[] | RC delegation details |
| get_rc_stats | (none) | variant_object | Aggregate RC statistics |
| get_rc_operation_stats | operation: string | {count, avg_cost_rc, resource_cost, ...} | Per-operation RC cost breakdown |

rc_account_api_object: `{account, rc_manabar: {current_mana, last_update_time}, max_rc, max_rc_creation_adjustment, delegated_rc, received_delegated_rc}`

---

## Other APIs (method lists)

### account_history_api (4 methods)
- `get_ops_in_block` -- operations in a block (with only_virtual filter)
- `get_transaction` -- lookup by transaction ID
- `get_account_history` -- account ops with bitmask operation type filtering; asserts `limit` <= 1000 and `start` >= `limit` - 1 (defaults: `limit` 1000, `start` -1) (`account_history_api.cpp:125-126`)
- `enum_virtual_ops` -- cursor-paginated virtual op enumeration across block ranges, at most 2000 blocks per call, `block_range_end` excluded (`account_history_rocksdb_plugin.cpp:782-785`). Its `filter` is numbered over virtual operations only, bit N = operation id 50 + N (producer_reward, id 64, is 0x4000), unlike the operation-id bits of `get_account_history`'s `operation_filter_low`/`_high` (producer_reward is `operation_filter_high` = 0x1) (`account_history_api.hpp:206-252`)

### account_by_key_api (1 method)
- `get_key_references` -- maps public keys to account names

### network_broadcast_api (1 method)
- `broadcast_transaction` -- validate, accept to mempool, broadcast to peers
- the plugin also implements `broadcast_transaction_synchronous` of condenser_api and wallet_bridge_api, which is not one of its JSON-RPC methods; one registry of waiting calls serves both APIs (`network_broadcast_api.hpp:61-73`; Part 10, section network_broadcast_api)

### market_history_api (7 methods)
- `get_ticker`, `get_volume`, `get_order_book`, `get_trade_history`, `get_recent_trades`, `get_market_history`, `get_market_history_buckets`
- since 1.28.10 `get_trade_history` and `get_market_history` assert `start <= end`, and `get_market_history` a `bucket_seconds` among the tracked sizes that `get_market_history_buckets` returns; a failed assert is JSON-RPC -32003 (`market_history_api.cpp:133`, `:167-170`, `:186-191`)

### wallet_bridge_api (35 methods)
Convenience wrapper for wallet apps. Aggregates database_api, block_api, account_history_api, rc_api, market_history_api, account_by_key_api, network_broadcast_api. Simplified return types. Includes both sync and async broadcast.

Methods: `get_version`, `get_witness_schedule`, `get_current_median_history_price`, `get_hardfork_version`, `get_block`, `get_chain_properties`, `get_ops_in_block`, `get_feed_history`, `get_active_witnesses`, `get_withdraw_routes`, `list_my_accounts`, `list_accounts`, `get_dynamic_global_properties`, `get_account`, `get_accounts`, `get_transaction`, `list_witnesses`, `get_witness`, `get_conversion_requests`, `get_collateralized_conversion_requests`, `get_order_book`, `get_open_orders`, `get_owner_history`, `get_account_history`, `list_proposals`, `find_proposals`, `is_known_transaction`, `list_proposal_votes`, `get_reward_fund`, `broadcast_transaction_synchronous`, `broadcast_transaction`, `find_recurrent_transfers`, `find_rc_accounts`, `list_rc_accounts`, `list_rc_direct_delegations`

### reputation_api (1 method)
- `get_account_reputations` -- paginated reputation scores

### rewards_api (1 method)
- `simulate_curve_payouts` -- declared to simulate payouts under different reward curves, but a stub at 1.28.8 and 1.28.11: it always fails with `FC_ASSERT( false, "Not supported" )` (`rewards_api.cpp:23-26`), i.e. JSON-RPC -32003

### transaction_status_api (1 method)
- `find_transaction` -- transaction lifecycle status: unknown, within_mempool, within_reversible_block, within_irreversible_block, expired_reversible, expired_irreversible, too_old

### chain_api (1 method)
- `push_transaction` -- direct transaction push (bypasses p2p broadcast)

### node_status_api (1 method)
- `get_node_status` -- {last_processed_block_num, last_processed_block_time}

### app_status_api (1 method)
- `get_app_status` -- application health status

### witness_api (3 methods)
- `enable_fast_confirm`, `disable_fast_confirm`, `is_fast_confirm_enabled` -- fast-confirm control for witness nodes

### network_node_api (4 methods)
- `get_info`, `add_node`, `set_allowed_peers`, `get_connected_peers` -- P2P peer management

### debug_node_api (12 methods, testing only)
- `debug_generate_blocks`, `debug_generate_blocks_until`, `debug_get_head_block`, `debug_get_witness_schedule`, `debug_get_future_witness_schedule`, `debug_get_hardfork_property_object`, `debug_set_hardfork`, `debug_has_hardfork`, `debug_get_json_schema`, `debug_throw_exception`, `debug_set_vest_price`, `debug_fail_transaction`

### jsonrpc (2 methods, built-in)
- `jsonrpc.get_methods` -- list all registered API methods
- `jsonrpc.get_signature` -- get argument/return type schema for a method

---

## Key Notes

1. **condenser_api vs database_api** -- condenser_api is the legacy compatibility layer. New code should prefer database_api (named params, NAI asset format). condenser_api uses positional args and legacy string assets ("1.000 HIVE").

2. **Dual serialization** -- `network_broadcast_api.broadcast_transaction`, `database_api.verify_authority` and the two broadcast methods of wallet_bridge_api accept a transaction as HF26 or as legacy JSON (HF26 is tried first; `json_rpc_plugin.cpp:457-489`, `wallet_bridge_api.cpp:596-613`). condenser_api accepts legacy JSON only (`["transfer", {...}]`, "1.000 HIVE"): its two broadcast methods, `get_transaction_hex`, `get_required_signatures`, `get_potential_signatures` and `verify_authority` fail on an HF26 transaction (`condenser_api.cpp:69-74`, `:732-766`, `:833-854`).

3. **Operation filtering** -- `get_account_history` uses two uint64 bitmasks (low + high) where each bit = one operation type ID. Set bit = include that type. With a filter one call looks at no more than 2000 items of the history: it then returns the matches found so far, or, with no match, fails with an error that names the `start` to continue from, so a page shorter than `limit` need not be the end of the history (`account_history_api.cpp:143`, `:162-167`). Since 1.28.10 bit 37 of the low mask (0x0000002000000000) is `delegate_rc_operation` (`account_history_api.hpp:140`); account history of a 1.28.10 or later node also records each effective RC delegation sent as `"rc"` custom_json (since HF26) as a `delegate_rc_operation`, so the bit selects records on mainnet before HF29 (Part 10, section account_history_api).

4. **Pagination** -- database_api `list_*` methods use cursor-based pagination with `{start, limit, order}`. Max limit is 1000. condenser_api limits vary per method.

5. **Optional plugins** -- a condenser_api method whose soft-dependency plugin (market_history, reputation, rc, account_history, block, ...) is not enabled throws `FC_ASSERT("X_plugin not enabled.")`, surfaced as JSON-RPC error -32003, so "plugin missing" is distinguishable from "no data" (empty result). The only silent degradations are account enrichments: the reputation field inside `get_accounts` (`condenser_api.cpp:361`), and the account `json_metadata` / `posting_json_metadata`, which stay empty without the `metadata` plugin (`database_api_objects_constructors.cpp:264-268`). Unknown api/method names come back as -32002 (via `find_api_method`), not the nominal -32601.

6. **wallet_bridge_api shortcuts** -- Some methods (`get_account`, `list_accounts`, `get_open_orders`, `get_reward_fund`) bypass database_api and query the chain DB directly.
