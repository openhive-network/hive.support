# HAF Reference - Schema & Data Model

The `hive_fork_manager` schema. Deep detail: `findings/02-fork-manager-schema.md`,
`findings/04-data-model.md`. Paths relative to `src/hive_fork_manager/` unless they start with `src/`.

## Schemas

| Schema | Holds | On update |
|--------|-------|-----------|
| `hafd` | persistent data + its domains/types | never dropped: an update keeps its data and migrates its tables in place (`hive_fork_manager_update_script_generator.sh.in:529-723`) |
| `hive` | runtime code: functions, procedures, **views**, composite types | dropped & recreated |
| `hive_update` | update-time helpers | - |

`pg_extension_config_dump` marks the `hafd` tables of the extension script for `pg_dump` (all but
`hafd.deps_saved_ddl`), not the tables HAF creates in `hafd` at run time, for example shadow and
state-provider tables and, since 1.28.10, the `hafd.account_operations` range partitions and the
operation-stage chunk tables (every update of the extension drops the latter, `operation_stage.sql:26-42`;
`findings/02-fork-manager-schema.md`, section "Notable findings").

The 1.28.12 update script refuses a database created by HAF 1.28.6: its schema check compares the
column names and types of the `hafd` tables (partitions and run-time tables aside), and the function
`hive.start_provider_<name>` of each state provider in use, with those of a fresh 1.28.12 install and stops on any difference
(`hive_fork_manager_update_script_generator.sh.in:202-227`; `update.sql:827-845`), and it has no migration for
`hafd.transactions.rc_cost` (since 1.28.8), whose values cannot be backfilled
(`hive_fork_manager_update_script_generator.sh.in:719-721`). Moving from 1.28.6 to 1.28.12 needs a new
database and a full sync.

## Context registry (`context_rewind/data_schema.sql`)

- `hafd.contexts` (`context_rewind/data_schema.sql:9-39`): per-app cursor - `name`, `schema`, `current_block_num`,
  `irreversible_block`, `events_id` (queue cursor), `fork_id`, `is_forking`, `owner`,
  `last_active_at`, `stages`, `loop`; since 1.28.10 also `early_block_processing`, `is_finalizing`,
  `massive_sync_max_lead` and `operation_stage_consumer` (`context_rewind/data_schema.sql:25-36`), set by
  `hive.app_context_set_early_block_processing`, `hive.app_set_finalizing`, `hive.app_set_massive_sync_pacing`
  and `hive.app_attach_staged_operations` (meaning and bounds: `findings/02-fork-manager-schema.md`,
  section "The context registry").
- `hafd.contexts_attachment` (`context_rewind/data_schema.sql:48`): attached (its tables' rewind
  triggers installed when the context is forking) vs detached (no triggers).
- `hafd.registered_tables` (`context_rewind/data_schema.sql:58`): app table -> shadow table (for
  rewind; none in the lite schema).
- `hafd.triggers` (`context_rewind/data_schema.sql:78`): the names of each registered table's rewind
  triggers and trigger functions (full schema); the triggers are installed only while the context is
  attached and, since 1.28.10, forking.
- `hafd.applications` (`applications.sql:21-38`) and `hafd.application_dependencies` (`applications.sql:43-50`),
  since 1.28.8: the application registry - a named group of contexts (the first is the lead; none for a
  lock-only application, since 1.28.10) with a `paused` flag and an optional process procedure,
  completed-block function and (since 1.28.10) health function, plus the applications each one depends
  on; API: `hive.app_register` and related (`app_registry.sql`).
- domain `context_name` (`context_rewind/data_schema.sql:3`); enums `state_providers` (`:5`; it still
  lists `KEYAUTH`, whose provider is gone since 1.28.10) and `event_type` (`:7`).

## Core tables (irreversible / reversible pairs)

Each block-derived table has `hafd.X` (irreversible) + `hafd.X_reversible` (fork-tagged).

| Table | Key columns | File:line |
|-------|-------------|-----------|
| `hafd.blocks` | `num`, `hash`, `prev`, producer, merkle root + **per-block DGPO** (supplies, vesting fund, interest) | `irreversible_blocks.sql:7` |
| `hafd.transactions` | `block_num`, `trx_in_block`, `trx_hash`, `ref_block_*`, `expiration`, `signature`, `rc_cost` (since 1.28.8) | `irreversible_blocks.sql:63` |
| `hafd.transactions_multisig` | `(trx_hash, signature)` | `irreversible_blocks.sql:79` |
| `hafd.operations` | `id` (= `\|32b block\|32b seq\|`), `trx_in_block`, `op_type_id`, `op_pos`, `body_value` JSONB, `custom_json_type_id` | `irreversible_blocks.sql:103` |
| `hafd.operation_types` | `id`, `name`, `is_virtual` (the 93-op catalog) | `irreversible_blocks.sql:87` |
| `hafd.custom_json_types` | `id`, `custom_json_id` | `irreversible_blocks.sql:96` |
| `hafd.applied_hardforks` | `hardfork_num`, `block_num`, `hardfork_vop_id` | `irreversible_blocks.sql:116` |
| `hafd.accounts` | `id`, `name`, `block_num` | `irreversible_blocks.sql:128` |
| `hafd.account_operations` | `account_id`, `transacting_account_id`, `account_op_seq_no`, `operation_id`, `op_type_id` | `irreversible_blocks.sql:141` |
| `hafd.hive_state` | sync status: `consistent_block`, `state` (sync_state enum), `pruning`, `lite_mode` | `irreversible_blocks.sql:44` |

Reversible mirrors (carry `fork_id`): `reversible_blocks.sql:1`,`:14`,`:28`,`:42`,`:58`
(accounts), `reversible_blocks.sql:74` (account_operations), `:90` (applied_hardforks).

- `hafd.blocks`: `dhf_interval_ledger` holds the DGPO's `init_hbd_supply`; since 1.28.8 the serializer
  derives `total_reward_fund_hive`, the reward fund's balance before HF17 and 0 from HF17 on
  (`src/sql_serializer/sql_serializer.cpp:871-876`, `:901`).
- `hafd.operations`: decode `id` with `hafd.operation_id_to_block_num(id)` and
  `hafd.operation_id_to_pos(id)`, build it with `hafd.operation_id(block_num, pos)`
  (`types/operation/operation_id.sql:3`, `:8`, `:14`); there is no binary body column, and the
  operations views add `body` = `{"type", "value"}` next to `body_value`
  (`blocks_views_for_contexts.sql:531-532`).
- Per-type indexes: none on `custom_json_type_id` by default, and for operation types only the
  general index on `(op_type_id, block number)` (`irreversible_blocks.sql:206`); an app requests a
  partial index on `hafd.operations` for its context with `hive.register_custom_json_type_index(context, ids)` or, since 1.28.10,
  `hive.register_op_type_partial_index(context, op_type_ids)`, and hived builds it
  (`custom_json_type_schema_update.sql:271-284`, `:361-373`; the older `create_*` functions are
  deprecated since 1.28.10; `findings/04-data-model.md`, section "1. Core tables (columns)").
- `hafd.transactions.rc_cost` (`irreversible_blocks.sql:71`): the RC cost hived computed for the
  transaction while applying its block, NULL for blocks before HF20
  (`src/sql_serializer/sql_serializer.cpp:952`, `:966`; hive-core Part 15,
  section "Transaction pipeline integration"); the transactions views expose it too.
- Operation 37 (since 1.28.10): row 37 of `hafd.operation_types` is `delegate_rc_operation` (an update
  renames the never-used `reset_account_operation`, `hive_fork_manager_update_script_generator.sh.in:711-717`),
  and hived reports each effective RC delegation sent as an "rc" `custom_json` (blocks from HF26 on) as
  an operation 37, stored as an `op_type_id` 37 row right after its custom_json with the same
  `trx_in_block` and `op_pos`, so `op_pos` is not unique within a transaction
  (`src/sql_serializer/sql_serializer.cpp:813`, `:839-849`; hive-core Part 02,
  section "RC Delegation Operation").
- `hafd.account_operations.account_op_seq_no` counts every operation impacting the account, also
  those for which no row is written, so on a filtered node the stored values can have gaps
  (`src/sql_serializer/accounts_collector.cpp:125-155`; `findings/04-data-model.md`, section
  "3. Impacted accounts & account-operations").
- `hafd.account_operations`: since 1.28.10 a new database creates it range-partitioned by `account_id`
  (rows in the default partition `hafd.account_operations_default` until the reorder of hived's first
  post-replay index restore attaches sorted ranges; its foreign keys only on PostgreSQL 18 and later),
  and its unique key `hive_account_operations_uq1` `(account_id, account_op_seq_no)` has
  `INCLUDE (op_type_id)` (`irreversible_blocks.sql:141-174`); a database created earlier keeps a plain
  table unless updated with `--partition-account-operations`
  (`hive_fork_manager_update_script_generator.sh.in:28-30`), and the update migrates the key in place
  (`hive_fork_manager_update_script_generator.sh.in:403-475`; `findings/04-data-model.md`,
  section "Impacted accounts & account-operations").

## Events & forks

- `hafd.events_queue` (`events_queue.sql:6`): `(id, event, block_num)`. `block_num` is
  **per-event-type** - `NEW_BLOCK`=block, `NEW_IRREVERSIBLE`=irrev block,
  `BACK_FROM_FORK`=**fork id**, `MASSIVE_SYNC`=head irrev after massive push.
- `hafd.fork` (`forks.sql:1`): `(id, block_num, time_of_fork)`.
- Since 1.28.8 hived also sends `NOTIFY haf_new_block` (each block `hive.push_block` queues) and
  `NOTIFY haf_new_irreversible` (each lite-mode block, each irreversible advance), with no payload
  (`hived_api.sql:90`, `:137`, `:167`, `:213`). `hive.app_next_iteration` listens on both
  (`application_loop/loop.sql:335-336`), and without a block limit an app's wait for a block ends on
  one of them (then another 0.25 s) or after 4 s (`app_api_impl.sql:887-904`).

## The per-context views (the merge)

`blocks_views_for_contexts.sql` generates, per context (`blocks_views_for_contexts.sql:1199-1220`), `{schema}.blocks_view`
(`blocks_views_for_contexts.sql:207-318`), `transactions_view`, `transactions_multisig_view`,
`operations_view`, `operations_view_extended`, `accounts_view`, `account_operations_view` and
`applied_hardforks_view`, plus `context_data_view` (`blocks_views_for_contexts.sql:1-37`). For an attached forking context each of the eight
views is a `UNION ALL` of irreversible rows (`num <= min_block`, the `LEAST(irreversible_block, current_block_num)`;
`blocks_views_for_contexts.sql:121-129`) + the context's-fork reversible rows (if `reversible_range`:
`num > irreversible_block AND num <= current_block_num`, per `num` the row of the
`MAX(fork_id) <= ctx.fork_id`; `blocks_views_for_contexts.sql:136-151`). Since 1.28.10 the views read
these bounds through the `hive.context_view_horizon_*` functions instead of joining `context_data_view`
(`blocks_views_for_contexts.sql:85-103`, `:174-187`). An attached non-forking context's views read only
the irreversible tables up to `min_block` (`blocks_views_for_contexts.sql:288-312`), after
`hive.app_context_detach` a context's views read the irreversible tables with no block bound
(`app_api.sql:333-343`), while a context created detached keeps the ordinary views until it is
attached and detached again (`app_api.sql:44`, `:79`). **Apps query the view, never the raw tables.**

## Derived data

- `hive.get_impacted_accounts(operation)` (`src/hive_fork_manager/get_impacted_accounts.sql:1`) -> accounts an op
  touches; hived's serializer writes `account_operations` (AH-style queries) for the same set, computed
  in C++ by the visitor this function runs (`src/sql_serializer/accounts_collector.cpp:19`); since 1.28.10
  operation 37 touches `from` and every delegatee (hive-core Part 08, section "RC Delegation").
- `hive.get_impacted_balances(operation, ...)` (`src/hive_fork_manager/get_impacted_balances.sql:10`) -> balance
  deltas; `get_balance_impacting_operations()` (`src/hive_fork_manager/get_impacted_balances.sql:52`).
- **State providers** (opt-in per context): `ACCOUNTS` / `METADATA` (`state_providers/accounts.sql`,
  `state_providers/metadata.sql`) maintain the account list / account metadata in per-context tables
  (`hafd.<context>_accounts`, `hafd.<context>_metadata`), registered for rewind when imported into a
  forking context (`app_api.sql:810-818`). Since 1.28.10 there is no `KEYAUTH` provider: the enum keeps
  the value, `hive.app_state_provider_import` raises for it (`app_api.sql:777-780`), the update script
  refuses a database whose contexts still have it registered
  (`hive_fork_manager_update_script_generator.sh.in:477-495`), and only the key-authority extraction
  functions remain (`hive.get_keyauths` and its genesis/HF09/HF21/HF24 variants, `get_keyauths.sql:29-118`).

## Types

`hafd` **domains** = column types (`account_name_type VARCHAR(16)`, `permlink VARCHAR(255)`,
`block_id_type bytea`, `asset_symbol int8`, ...; `types/domains.sql`). `hive` **composite
types** = value/operation shapes (`hive.asset`, `hive.price`, `hive.comment_operation`, ...;
`types/types.sql`), mirroring the protocol types of the embedded hived, which are those of hived
1.28.11, the hive-core KB's anchor. Since 1.28.10 operation 37 is `hive.delegate_rc_operation`
(`types/types.sql:284-289`), replacing `hive.reset_account_operation` (hive-core Part 02,
section "RC Delegation Operation").
