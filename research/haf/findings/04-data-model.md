# HAF Part 04 - Data Model: Tables, Views, Derived Data

**Anchor:** HAF `1.28.11` (`a3da4ba931`).
**Scope:** the per-column data model - what `hafd.blocks` / `transactions` / `operations`
actually hold, how the per-context views merge reversible + irreversible rows, and the
derived data HAF computes (impacted accounts, account-operations, impacted balances, the
state providers). The schema *inventory* and reversibility *concept* are part 02; the fork
*rewind mechanics* are part 05. Operation field semantics defer to the hive-core KB.

Paths relative to `src/hive_fork_manager/` unless they start with `src/`.

---

## 1. Core tables (columns)

### `hafd.blocks` (`irreversible_blocks.sql:7-34`)

Block header **plus a per-block DGPO snapshot**:

- Header: `num` (PK), `hash`, `prev`, `created_at`, `producer_account_id`,
  `transaction_merkle_root`, `extensions` (jsonb), `witness_signature`, `signing_key`.
- DGPO at that block (`irreversible_blocks.sql:18-31`): `hbd_interest_rate`,
  `total_vesting_fund_hive`, `total_vesting_shares`, `total_reward_fund_hive`, `virtual_supply`,
  `current_supply`, `current_hbd_supply`, `dhf_interval_ledger`. The serializer fills
  `dhf_interval_ledger` with the DGPO's `init_hbd_supply`, not its `dhf_interval_ledger`
  (`src/sql_serializer/sql_serializer.cpp:894`; the same at 1.28.6). Since 1.28.8 it derives
  `total_reward_fund_hive`, a field hived's DGPO no longer has (hive-core Part 05, section
  "dynamic_global_property_object (Singleton)"): the reward fund's balance before HF17 and 0
  from HF17 on, which its code comment gives as the old field's values
  (`src/sql_serializer/sql_serializer.cpp:864-869`).

So economics queries (HP price, supply, interest) can read the chain state *as of any
block* without replaying - a notable HAF convenience.

### `hafd.transactions` (`irreversible_blocks.sql:63`) / `hafd.transactions_multisig` (`:79`)

`transactions`: `block_num`, `trx_in_block`, `trx_hash` (PK), `ref_block_num`,
`ref_block_prefix`, `expiration`, `signature` and, since 1.28.8, `rc_cost BIGINT`: the RC cost
hived computed for the transaction while applying its block, NULL for blocks before HF20
(`irreversible_blocks.sql:71`; `src/sql_serializer/sql_serializer.cpp:945`, `:959`; hive-core
Part 15, section "Transaction pipeline integration"). `transactions_reversible` has it too
(`reversible_blocks.sql:14-20`), and the transactions views expose it
(`blocks_views_for_contexts.sql:403`, `:443`, `:476`; `block_views_for_head_block.sql:140`).
The update script adds no such column to an existing database
(`hive_fork_manager_update_script_generator.sh.in:719-721`), so its schema check (`:202-227`)
refuses a 1.28.6 database: going from 1.28.6 to 1.28.11 needs a new database and a full sync.
`transactions_multisig`: `(trx_hash, signature)` - the extra signatures for multi-sig
transactions.

### `hafd.operations` (`irreversible_blocks.sql:103-112`)

- `id BIGINT` - **encoded `|| 32b block_num | 32b seq ||`** (`irreversible_blocks.sql:104`), so
  operation id sorts by block then position and embeds the block number. Decode it with
  `hafd.operation_id_to_block_num(id)` and `hafd.operation_id_to_pos(id)`, build one with
  `hafd.operation_id(block_num, pos)` (`types/operation/operation_id.sql:3`, `:8`, `:14`); the views
  compute their `block_num` from the id (`blocks_views_for_contexts.sql:526`).
- `trx_in_block`, `op_type_id` (-> `operation_types`), `op_pos`, `body_value JSONB`
  (`irreversible_blocks.sql:109` - the operation body as JSON), `custom_json_type_id`. There is no
  binary body column; `operations_view` and `operations_view_extended` add `body` =
  `{"type": <the operation_types name without the hive::protocol:: prefix>, "value": body_value}`
  next to `body_value` (`blocks_views_for_contexts.sql:531-532`, `:615-616`).
- Since 1.28.10 `op_pos` is not unique within a transaction. hived reports each effective RC
  delegation sent as an "rc" `custom_json` (from HF26 on, so on mainnet before HF29 too) as an
  operation 37, `delegate_rc_operation` (hive-core Part 04, section "1.6 Custom Operation
  Dispatch"), and the serializer stores it like any operation: a non-virtual row with the
  carrier's `trx_in_block` and `op_pos`, placed right after the carrier in the block's `id`
  sequence; a carrier with several embedded delegations reports them in turn, so the k-th gets
  the carrier's `id` + k (hived `libraries/chain/rc/rc_utility.cpp:868-869`;
  `src/sql_serializer/sql_serializer.cpp:806`, `:832-842`). The seq part of `id` counts these
  rows, so the later operations of such a block get higher ids than in a database synced by
  1.28.6. `hive.get_block_from_views` rebuilds each transaction from the first row of each
  `op_pos`, unless `_include_virtual` (`api_helpers/block_api_support.sql:99-124`).
- **Per-type indexes, requested by apps.** HAF creates no index on `custom_json_type_id` by default
  (comment `custom_json_type_schema_update.sql:39-41`); for operation types it creates one general
  index, `hive_operations_op_type_id_block_num` on `(op_type_id, block number)`
  (`irreversible_blocks.sql:206`). An app requests a partial index on `hafd.operations`, keyed on
  block number, for its context:
  `hive.register_custom_json_type_index(context, ARRAY['follow', ...])` for custom_json ids
  (`custom_json_type_schema_update.sql:271-284`; registered once every requested id has a row in
  `hafd.custom_json_types`, i.e. hived has met it in a block; a context has one such request, and
  the index of a previous set is released once the new one exists) and, since 1.28.10,
  `hive.register_op_type_partial_index(context, ARRAY[op_type_ids])` for operation types
  (`custom_json_type_schema_update.sql:361-373`; much smaller than the general index for an app
  that reads a few types over block ranges, comment `custom_json_type_schema_update.sql:361-363`;
  contexts requesting the same set share one index). Both go through
  `hive.register_index_dependency`, so hived builds the index itself (part 06, section
  "Index & constraint management (`indexes_controler.h`)"). The planner uses such a partial index
  only when the query's id condition is provable at plan time: write the ids as literals
  (`custom_json_type_id IN (2, 5)`, comment `custom_json_type_schema_update.sql:46-48`). The older
  `hive.create_custom_json_type_index(ARRAY[...])` and `hive.create_op_type_partial_index(...)` are
  deprecated since 1.28.10 and raise a WARNING (`custom_json_type_schema_update.sql:50`,
  `custom_json_type_schema_update.sql:423-429`).

### Catalog + status tables

- `hafd.operation_types` (`irreversible_blocks.sql:87`): `id`, `name`, `is_virtual` - the
  catalog of every operation type (the hive-core KB's 50 regular + 43 virtual = 93;
  `is_virtual` flags them). Since 1.28.10 row 37 is the non-virtual
  `hive::protocol::delegate_rc_operation` (at 1.28.6 the never-used `reset_account_operation`);
  hived adds operation types only to a new database, so the update renames row 37 in an
  existing one (`hive_fork_manager_update_script_generator.sh.in:711-717`).
- `hafd.custom_json_types` (`irreversible_blocks.sql:96`): `id`, `custom_json_id` - the catalog of seen
  `custom_json` ids (follow/rc/community/...).
- `hafd.applied_hardforks` (`irreversible_blocks.sql:116`): `hardfork_num`, `block_num`,
  `hardfork_vop_id`.
- `hafd.hive_state` (`irreversible_blocks.sql:44-53`): the single-row HAF status -
  `consistent_block`, `is_dirty`, `state` (`hafd.sync_state` enum:
  `START`/`WAIT`/`REINDEX_WAIT`/`REINDEX`/`P2P`/`LIVE`, `irreversible_blocks.sql:39`), `pruning`,
  `lite_mode`, `lite_schema`.

---

## 2. The per-context views (the reversible/irreversible merge)

Each context gets auto-generated views; an app queries these and never the raw `hafd`
tables. `blocks_views_for_contexts.sql`:

- `create_context_data_view(ctx)` (`blocks_views_for_contexts.sql:1`) ->
  `{schema}.context_data_view`, exposing the context's `current_block_num`, `irreversible_block`,
  `fork_id`, `min_block` = `LEAST(irreversible_block, current_block_num)` and a
  **`reversible_range`** flag = `current_block_num > irreversible_block AND is_forking`
  (`blocks_views_for_contexts.sql:14-29`). Since 1.28.10 no generated view reads it (at 1.28.6
  each one joined it): they read the same fields, computed the same way, through the
  `hive.context_view_horizon_*` functions (`blocks_views_for_contexts.sql:85-103`;
  `shared_lib/context_view_horizon.cpp:167-168`).
- `create_blocks_view(ctx)` (`blocks_views_for_contexts.sql:207`) -> `{schema}.blocks_view`, a
  `UNION ALL` of:
  - **irreversible** rows from `hafd.blocks` with `num <= min_block`, as at 1.28.6
    (`blocks_views_for_contexts.sql:121-129`), and
  - **reversible** rows from `hafd.blocks_reversible` selected for *this context's fork*: when
    `reversible_range` holds, for each `num` above `irreversible_block` and `<= current_block_num`,
    the row whose `fork_id` is the `MAX(fork_id) <= context.fork_id` of that `num`
    (`blocks_views_for_contexts.sql:136-151`, `:157-165`).
  Since 1.28.10 the two legs have no WHERE of their own: one outer WHERE filters both
  (`blocks_views_for_contexts.sql:174-187`, `:242-286`).

The same shape produces `transactions_view`, `operations_view`, `accounts_view`,
`account_operations_view` and `applied_hardforks_view`; `operations_view_extended` keeps a filter
in each leg (`blocks_views_for_contexts.sql:517-565`) and `TRANSACTIONS_MULTISIG_VIEW` checks the
block of each signature's transaction with EXISTS (`blocks_views_for_contexts.sql:784-817`). So
the view yields exactly the blocks visible at the context's fork+position; a non-forking/lite
context uses a simpler variant that reads `hafd.blocks` up to `min_block`, with no reversible
union (`blocks_views_for_contexts.sql:288-312`).

> This is the payoff of the whole design: apps write ordinary SQL against one `*_view` and
> get fork-correct, reversibility-correct data for their own cursor.

---

## 3. Impacted accounts & account-operations

`hive.get_impacted_accounts(hafd.operation)` (`src/hive_fork_manager/get_impacted_accounts.sql:1`)
returns the set of accounts an operation touches - the basis for **account-operations** indexing
(the `account_operations` table, with reversible/irreversible forms from part 02). hived's
sql_serializer fills the table without the SQL function: it computes the same set with hived's
`operation_get_owner_impacted_accounts`, which runs the visitor the SQL function runs
(`src/sql_serializer/accounts_collector.cpp:19`; `shared_lib/utilities.cpp:61`), and writes one
row per impacted account: `account_id`, `transacting_account_id`, `account_op_seq_no` (a
per-account counter that hived increments for every operation impacting the account, also when no
row is written for it, `src/sql_serializer/accounts_collector.cpp:125-155`; the serializer runs it
for every operation before the filter's verdict, `src/sql_serializer/sql_serializer.cpp:807-809`,
so on a filtered node the stored values keep the unfiltered numbering and can have gaps), `operation_id`, `op_type_id` (`irreversible_blocks.sql:141-150`;
`src/sql_serializer/accounts_collector.cpp:141-155`), with `psql-enable-account-operations-dump`
on (the default, `src/sql_serializer/sql_serializer.cpp:1066`) and, on a filtered node, only for
tracked accounts (part 07, section "Application during indexing"). This is HAF's
equivalent of the old account-history plugin: "give me every operation that impacted account
X", in SQL. The encoded operation `id` (block+seq) gives the ordering.

Since 1.28.10 the table also holds the operation 37 rows of section 1: one for `from` and one
for each delegatee, each with `transacting_account_id` = `from`
(`src/sql_serializer/include/hive/plugins/sql_serializer/accounts_collector.h:50-80`; impacted
accounts in hive-core Part 08, section "RC Delegation"), while the carrier `custom_json` gets
rows only for its signers (`required_auths`, `required_posting_auths`).

Layout: since 1.28.10 a new database creates the table range-partitioned by `account_id`, its
default partition holding the rows until the reorder of hived's first post-replay index restore
attaches sorted range partitions, and with its three foreign keys only on PostgreSQL 18 and
later (`irreversible_blocks.sql:141-174`); a database created by an earlier release keeps a
plain table (comment `irreversible_blocks.sql:155`) unless its update converts it
(`--partition-account-operations`, `hive_fork_manager_update_script_generator.sh.in:28-30`). The
unique key `hive_account_operations_uq1` is `(account_id, account_op_seq_no)`, since 1.28.10
with `INCLUDE (op_type_id)` (`irreversible_blocks.sql:161`; an update migrates an existing
key in place, `hive_fork_manager_update_script_generator.sh.in:403-475`), and hived's
post-replay index restore reorders the table in that order (comment
`irreversible_blocks.sql:208-210`).

---

## 4. Impacted balances

`hive.get_impacted_balances(operation, ...)`
(`src/hive_fork_manager/get_impacted_balances.sql:10`,`:28`) returns the balance deltas an
operation causes (account / asset / amount), and `hive.get_balance_impacting_operations()`
(`src/hive_fork_manager/get_impacted_balances.sql:52`) is the set of operation types that move
balances. There is an `_is_hf01` / block-number variant because some balance effects are
hardfork-conditional (cross-ref the hive-core economics KB). This feeds balance-tracking
apps (e.g. balance_tracker) without re-deriving consensus math.

---

## 5. State providers (opt-in derived state)

Beyond raw block data, a context can enable **state providers** (the
`hafd.state_providers` enum, part 02) that maintain extra fork-consistent tables:

| Provider | File | Maintains |
|----------|------|-----------|
| `ACCOUNTS` | `state_providers/accounts.sql` | the account list (`hafd.<context>_accounts`: its own SERIAL id <-> name), filled from the virtual `account_created_operation` (`state_providers/accounts.sql:23-29`, `:71-81`) |
| `METADATA` | `state_providers/metadata.sql` | account (JSON) metadata |

Since 1.28.10 there is no `KEYAUTH` provider (account key authorities at 1.28.6). The enum
keeps the value (`context_rewind/data_schema.sql:5`), but `hive.app_state_provider_import`
raises for it, naming the l2_framework HAF application as the replacement
(`app_api.sql:783-786`); the authority extraction functions `hive.get_keyauths`,
`hive.get_genesis_keyauths`, `hive.get_hf09_keyauths`, `hive.get_hf21_keyauths` and
`hive.get_hf24_keyauths` remain (`get_keyauths.sql:29-118`).

Each provider has `start_provider_*` (create its table, e.g. `state_providers/accounts.sql:4`),
`update_state_provider_*` (advance it over a block range, e.g. `state_providers/accounts.sql:51`), and
`drop_state_provider_*` (e.g. `state_providers/accounts.sql:87`). The app advances a context's providers with
`hive.app_state_providers_update(first, last, context)` for the blocks it processes (one block
per call while the context is attached; `app_api.sql:831-865`); imported into a forking context,
their tables become registered tables of the context (`app_api.sql:816-824`), rewound on forks
like any registered table.

---

## 6. Notable findings

1. **Per-block DGPO is stored** (`irreversible_blocks.sql:18-31`) - point-in-time
   supply/price/interest is a column read, not a replay. Big for economics/analytics apps.
2. **Operation `id` encodes block+seq** (`irreversible_blocks.sql:104`) - global ordering and
   block membership in one bigint; no join needed to sort or locate an op.
3. **Operation bodies are JSONB** (`body_value`) typed by `op_type_id` - so SQL can filter by
   type cheaply and dig into the body with JSON operators.
4. **The views are the API.** Reversibility + fork correctness are entirely inside the
   auto-generated `*_view`s (`blocks_views_for_contexts.sql`); apps never touch `_reversible`
   tables directly.
5. **Account-history and balance-tracking are first-class** via the `account_operations` table
   (filled by hived), `get_impacted_accounts` / `get_impacted_balances` - HAF re-implements the
   old AH/balance plugins as SQL.
6. **State providers are opt-in** - an app only pays for the accounts/metadata it asks for
   (no keyauth provider since 1.28.10).

---

## 7. Code References

| Topic | File:line |
|-------|-----------|
| blocks (+ per-block DGPO) | `irreversible_blocks.sql:7-34` |
| blocks DGPO values written by the serializer | `src/sql_serializer/sql_serializer.cpp:864-869`,`:883-894` |
| hive_state (+ sync_state enum) | `irreversible_blocks.sql:39`,`:44-53` |
| transactions / multisig | `irreversible_blocks.sql:63`,`:79` |
| transactions.rc_cost | `irreversible_blocks.sql:71`; `src/sql_serializer/sql_serializer.cpp:945`,`:959` |
| operations (id encoding, JSONB body) | `irreversible_blocks.sql:103-112` |
| operation 37 rows sharing op_pos | `src/sql_serializer/sql_serializer.cpp:806`,`:832-842`; `api_helpers/block_api_support.sql:99-124` |
| operation_types / custom_json_types | `irreversible_blocks.sql:87`,`:96` |
| operation type 37 renamed by the update | `hive_fork_manager_update_script_generator.sh.in:711-717` |
| applied_hardforks | `irreversible_blocks.sql:116` |
| context_data_view / blocks_view (merge) | `blocks_views_for_contexts.sql:1`,`:207`,`:136-151`,`:174-187` |
| view horizon functions and filters / non-forking variant | `blocks_views_for_contexts.sql:85-103`,`:121-187`,`:288-312` |
| get_impacted_accounts | `src/hive_fork_manager/get_impacted_accounts.sql:1` |
| account_operations (layout, rows) | `irreversible_blocks.sql:141-174`,`:208-210`; `src/sql_serializer/accounts_collector.cpp:19`,`:141-155` |
| get_impacted_balances / balance-impacting ops | `src/hive_fork_manager/get_impacted_balances.sql:10`,`:28`,`:52` |
| State providers | `state_providers/{accounts,metadata}.sql`; `app_api.sql:783-786`,`:816-824`,`:831-865` |

---

## 8. Open Questions (for later parts / zoom)

- **The view-generation SQL in full** (operations_view / transactions_view variants, the
  non-forking path) and how `op_type_id` joins to `operation_types` in queries.
- **`account_operations` query plans** - how AH-style queries (one account, newest first,
  filtered by type) use `hive_account_operations_uq1` and the partitions (section 3 has the
  columns, keys and order).
- **State-provider rewind** - whether the `accounts`/`metadata` tables of a provider imported
  while its context was non-forking are registered when the context switches to forking
  (section 5: registered at import into a forking context); rewind mechanics in part 05.
- **`body_value` shape** - whether it is HF26 JSON or a HAF-specific form, and the
  `get_legacy_style_operation` path.
- **Pruning** (`hafd.hive_state.pruning`) - how pruned/lite mode changes the data model.
