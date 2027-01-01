# HAF Part 02 - The hive_fork_manager Schema

**Anchor:** HAF `1.28.12` (`8fde41c10a`).
**Scope:** the SQL framework's schema - the `hive`/`hafd` schemas, the context registry,
the irreversible/reversible core tables, the events queue, and the type system. This is
the structural map; the per-column data model of blocks/transactions/operations is part 04,
and the fork-rewind mechanics (shadow tables, triggers in action) are part 05.

Paths are relative to `src/hive_fork_manager/` in the pinned worktree; those starting with `src/`
are relative to the worktree's root.

---

## 1. The schemas

| Schema | Holds | Lifecycle |
|--------|-------|-----------|
| `hafd` | persistent **data** + the domains/types that data uses | never dropped: an update keeps its data and migrates its tables in place (`hive_fork_manager_update_script_generator.sh.in:529-723`); `pg_extension_config_dump` marks the extension script's tables for `pg_dump` (section 7, finding 1) |
| `hive` | runtime **code**: functions, procedures, **views**, composite types | dropped and recreated on every HAF update |
| `hive_update` | update-time helper functions | - |

Apps interact with the `hive` schema (e.g. the views `hive.blocks_view` and `hive.operations_view`,
`block_views_for_head_block.sql:64`, `:233`, and the `hive.app_*` functions), which exposes the
`hafd` data through views and functions - so the data is
upgrade-stable while the access code is freely replaceable (part 01).

The 1.28.12 update script refuses a database created by HAF 1.28.6: it compares the column names and
types of the `hafd` tables (partitions and tables created at run time aside) and the function
`hive.start_provider_<name>` of each state provider in use with those of a fresh 1.28.12 install and
stops on any difference (`hive_fork_manager_update_script_generator.sh.in:202-227`;
`update.sql:757-774`, `:798-845`), and it has no migration for `hafd.transactions.rc_cost` (since 1.28.8), whose
values cannot be backfilled (`hive_fork_manager_update_script_generator.sh.in:719-721`). Moving from
1.28.6 to 1.28.12 needs a new database and a full sync.

---

## 2. The context registry (`context_rewind/data_schema.sql`)

A **context** is the unit of app state. Core tables:

### `hafd.contexts` (`data_schema.sql:9-39`)

The per-app processing state:

| Column | Meaning |
|--------|---------|
| `name`, `schema` | context name (`hafd.context_name` domain, `data_schema.sql:3`) and its SQL schema |
| `current_block_num` | last block the app has processed |
| `irreversible_block` | the context's view of irreversibility |
| `events_id` | cursor into `hafd.events_queue` (the last consumed event; `0` = none) |
| `fork_id` | the fork the context is on |
| `back_from_fork` | the context is recovering from a fork |
| `is_forking` | whether this context rewinds on forks (default TRUE) |
| `owner` | the role that owns the context |
| `last_active_at` | updated by `app_next_block`, `app_next_iteration` and other context calls - basis for dead-app detection |
| `baseclass_id` | `REGCLASS` of the context base table |
| `stages`, `loop` | application-stage / loop state (part 03) |
| `early_block_processing` | since 1.28.10 (`data_schema.sql:25-27`): the context may get irreversible blocks during a hived massive sync run with `psql-massive-index-policy=keep-monotonic`, once the indexes that policy keeps exist (`app_api_impl.sql:25-50`, `:108-125`); set by `hive.app_context_set_early_block_processing` (`app_api.sql:921-945`), effective for a group only when all of its contexts have it |
| `is_finalizing` | since 1.28.10 (`data_schema.sql:28-30`): the application is finalizing its sync (`hive.app_set_finalizing`, `app_api.sql:947-969`); meanwhile hived starts no `CREATE INDEX CONCURRENTLY` of an index registered with `hive.register_index_dependency`, for at most `psql-index-build-max-deferral` seconds after the index's registration (default 6 h, `src/sql_serializer/include/hive/plugins/sql_serializer/indexes_controler.h:38`) |
| `massive_sync_max_lead` | since 1.28.10 (`data_schema.sql:31-33`): the maximum lead, in blocks, the context registered for hived's massive-sync pacing, NULL when not registered (`hive.app_set_massive_sync_pacing` refuses a negative lead and clears on 0 or NULL, as does `hive.app_clear_massive_sync_pacing`; `app_api.sql:971-1014`): during a massive sync hived pauses dumping blocks while the context, not in its live stage, trails by more than this lead (as its `psql-massive-sync-pacing*` options measure it), until it is within 75% of it; a pause a context holds is bounded by `psql-massive-sync-pacing-max-pause` (default 30 min), and a context that does not move for `psql-massive-sync-pacing-stall-time` (default 10 min) is not paced; pacing ends once HAF's head is within `psql-massive-sync-pacing-release-distance` blocks (default 2,000,000) of the block the sync ends at (`src/sql_serializer/include/hive/plugins/sql_serializer/massive_sync_pacing.hpp:97`, `:99`, `:105`) |
| `operation_stage_consumer` | since 1.28.10 (`data_schema.sql:34-36`): set by `hive.app_attach_staged_operations` (`operation_stage.sql:426`, `:454-456`); until the context is live, hived's stager keeps the shared operation stage for it, and while hived dumps a massive sync the context's ranges stop at a 10,000-block chunk boundary at or below HAF's head (`hive.operation_stage_hold`, `operation_stage.sql:229-255`; section 4) |

### Supporting tables

- `hafd.contexts_attachment` (`data_schema.sql:48`) - is a context **attached** (the rewind
  triggers of its tables installed when it is forking) or detached (no triggers; for example while
  an app bulk-processes irreversible blocks, part 03); a paused application (below) keeps its
  contexts attached (`app_registry.sql:228-229`).
- `hafd.registered_tables` (`data_schema.sql:58`) - each app table the context manages, mapped to a
  **shadow table** (`shadow_table_name`) plus its `origin_table_columns`. The shadow table
  stores undo data for rewind (part 05); the lite schema creates no shadow table and leaves
  `shadow_table_name` empty (`context_rewind/register_table.sql:233-246`).
- `hafd.triggers` (`data_schema.sql:78`) - the names of each registered table's four rewind
  triggers and their trigger functions (`trigger_name`, `function_name`), written when the table is
  registered in the full schema (`context_rewind/register_table.sql:461-467`); the triggers themselves
  are installed only on an attached forking context (`context_rewind/register_table.sql:454-456`,
  `context_rewind/detach_table.sql:98-101`).
- `hafd.contexts_log` (`application_loop/contexts_log.sql:12`) + `hafd.context_event`
  enum (`application_loop/contexts_log.sql:3`) - a log of context lifecycle events.
- `hafd.applications` (`applications.sql:21-38`) and `hafd.application_dependencies` (`:43-50`),
  since 1.28.8 - the application registry: an application is a named group of contexts (the first
  is the lead; a lock-only application, registered with `hive.app_register_lock_only`
  (`app_registry.sql:86`, since 1.28.10), has none) with an optional process procedure (what a block-processing driver calls for each
  range), an optional completed-block function (the highest block whose data it has committed, for
  dependency gating), an optional health function (since 1.28.10; it returns NULL when the installation is
  healthy, otherwise why it is broken) and a `paused` flag; the second table lists the applications
  each one depends on. `hive.app_next_iteration`, and `hive.app_next_block` unless its caller passes
  a `_block_limit`, never give a registered application a block that one of its dependencies has not
  committed (`applications.sql:6-10`, `application_loop/loop.sql:416`, `app_api.sql:213`; section 4).
  Both tables live in `hafd` like `hafd.contexts`; their API (`hive.app_register` and related) is in
  `app_registry.sql`.

Two enums live in `context_rewind/data_schema.sql` too: `hafd.state_providers`
(`ACCOUNTS`/`KEYAUTH`/`METADATA`, `context_rewind/data_schema.sql:5`; the enum keeps `KEYAUTH`, whose
provider is gone since 1.28.10, section 6) and `hafd.event_type` (`context_rewind/data_schema.sql:7`,
section 4).

---

## 3. Core data tables: the irreversible / reversible split

Every block-derived table exists in **two forms** - a final irreversible table and a
fork-tagged reversible table. The per-context views (part 01) merge them.

### Irreversible (`irreversible_blocks.sql`)

| Table | Line |
|-------|------|
| `hafd.blocks` | `irreversible_blocks.sql:7` |
| `hafd.transactions` | `irreversible_blocks.sql:63` |
| `hafd.transactions_multisig` | `irreversible_blocks.sql:79` |
| `hafd.operations` | `irreversible_blocks.sql:103` |
| `hafd.applied_hardforks` | `irreversible_blocks.sql:116` |
| `hafd.accounts` | `irreversible_blocks.sql:128` |
| `hafd.account_operations` | `irreversible_blocks.sql:141` |
| `hafd.operation_types` (catalog) | `irreversible_blocks.sql:87` |
| `hafd.custom_json_types` (catalog) | `irreversible_blocks.sql:96` |
| `hafd.hive_state` (+ `hafd.sync_state` enum) | `irreversible_blocks.sql:39-44` |

In a database created by 1.28.10 or later `hafd.account_operations` is partitioned by `account_id`
ranges: its rows stay in the default partition `hafd.account_operations_default` until the reorder of
hived's post-replay index restore attaches sorted ranges as partitions, and a database created by an
earlier release keeps its plain table unless the update is run with `--partition-account-operations`
(`irreversible_blocks.sql:150-156`; `hive_fork_manager_update_script_generator.sh.in:28-30`,
`hive_fork_manager_update_script_generator.sh.in:272-278`; `update.sql:371`). Layout and indexes: part 04.

### Reversible (`reversible_blocks.sql`) - mirror tables, fork-tagged

`hafd.blocks_reversible` (`reversible_blocks.sql:1`), `transactions_reversible` (`:14`),
`transactions_multisig_reversible` (`reversible_blocks.sql:28`), `operations_reversible` (`:42`),
`accounts_reversible` (`reversible_blocks.sql:58`), `account_operations_reversible` (`:74`),
`applied_hardforks_reversible` (`reversible_blocks.sql:90`).

So all seven block-derived tables - blocks, transactions, transactions_multisig, operations,
applied_hardforks, accounts and account_operations - have both forms, and hived writes all of them
(reversible rows in `hive.push_block`, `hived_api.sql:92-99`; copied to the irreversible tables by
`hive.set_irreversible`, `hived_api.sql:187-193`); the state providers' tables are separate, per-context
tables (section 6). In lite mode `hive.push_block` hands each block to `hive.push_block_lite`, which
writes the irreversible tables directly (`hived_api.sql:77-80`, `:104-149`), so the reversible ones stay
empty. Column-level detail is part 04.

Reversible rows carry a `fork_id`. A fork switch deletes none of them: in full mode
`hive.back_from_fork` adds a `hafd.fork` row and a `BACK_FROM_FORK` event (section 4), and the
per-context views of a forking context take, per block, the newest fork not above the context's
`fork_id` (`blocks_views_for_contexts.sql:136-151`; part 04). Rows leave the reversible tables when
hived advances irreversibility: `hive.set_irreversible` and `hive.end_massive_sync`, when they get the
`hafd.contexts_attachment` lock without waiting (`hived_api.sql:198-205`, `:230-237`), call
`hive.remove_obsolete_reversible_data`, which deletes the rows at or below the lower of the new
irreversible block and the lowest `irreversible_block` of the attached forking contexts (if any), and a
row of an older fork - below the lowest `fork_id` of those contexts and below the newest fork - only
when its block is above the `block_num` of some later fork (`hived_api_impl.sql:239-338`, conditions
`hived_api_impl.sql:286-335`). Rewind mechanics: part 05.

---

## 4. The events queue and forks

### `hafd.events_queue` (`events_queue.sql:6`)

The single event channel from hived to apps - `(id BIGSERIAL, event hafd.event_type,
block_num BIGINT)`. `block_num` is **overloaded by event type** (`events_queue.sql:1-5`):

| `event` | `block_num` means |
|---------|-------------------|
| `NEW_BLOCK` | the new block number |
| `NEW_IRREVERSIBLE` | the new irreversible block |
| `BACK_FROM_FORK` | the **fork id** (not a block) |
| `MASSIVE_SYNC` | head irreversible block after a hived massive push |

An app's `hafd.contexts.events_id` is its cursor; `app_next_block` advances it and returns
the implied work (part 03). This is the "events-source" mechanism from part 01.
Under a block limit - the dependencies of a registered application (since 1.28.8) or the
operation-stage hold of a stage consumer (since 1.28.10), `hive.app_block_limit`
(`app_registry.sql:319-338`) - a `NEW_BLOCK` event above the limit stays unconsumed
(`app_api_impl.sql:648-663`).

Since 1.28.8 hived also sends `NOTIFY haf_new_block` for each block `hive.push_block` queues and
`NOTIFY haf_new_irreversible` for each block `hive.push_block_lite` writes (lite mode) and each
irreversible advance of `hive.set_irreversible` (`hived_api.sql:90`, `:137`, `:167`, `:213`). The
notifications carry no data: `hive.app_next_iteration` listens on both channels
(`application_loop/loop.sql:335-336`), and without a block limit an app's wait for a block ends
on one of them (then another 0.25 s) or after 4 s (`app_api_impl.sql:887-904`; part 03).

### `hafd.fork` (`forks.sql:1`)

`(id BIGSERIAL, block_num INT, time_of_fork TIMESTAMP)` - a row per fork switch
(`block_num` = head after reverting the fork's blocks; written when hived sends the
`back_from_fork` notification), also when hived rewinds a block that failed to apply
(`livesync_data_dumper.cpp:204-206`) and when `hive.connect` rewinds at hived start
(`hived_api.sql:755-759`), plus an initial row from the extension's data initialization
(`hived_api.sql:1031-1032`). Referenced by `contexts.fork_id` and `BACK_FROM_FORK`
events. That is full mode (`hived_api.sql:50-55`); in lite mode nothing calls `hive.back_from_fork` (part 05):
at hived start `hive.connect` deletes the rows above the start block from the irreversible tables
and sets `hafd.accounts.block_num` to NULL above it (`hived_api.sql:717-735`), as the function's
own lite branch would (`hived_api.sql:33-48`).

---

## 5. The type system

Two layers, by schema:

- **`hafd` domains** (`types/domains.sql`) - the physical column types: `account_name_type`
  `VARCHAR(16)` (`types/domains.sql:4`), `permlink` `VARCHAR(255)` (`:7`), `memo` `VARCHAR(2048)`,
  `public_key_type`, `weight_type` `int4`, `share_type` `int8`, `signature_type`/
  `block_id_type`/`transaction_id_type`/`digest_type` `bytea`, `asset_symbol` `int8`,
  plus asset domains (`vest_amount`/`hive_amount`/`hbd_amount` `NUMERIC`,
  `irreversible_blocks.sql:1-5`).
- **`hive` composite types** (`types/types.sql`) - the structured value/operation
  representation used by views and functions: `hive.asset` (`types/types.sql:4`), `hive.price` (`:11`),
  `hive.legacy_hive_asset` (`types/types.sql:22`), `hive.beneficiary_route_type` (`:37`),
  `hive.comment_operation` (`types/types.sql:76`), and the operation/extension composite types. These mirror
  the protocol types of the embedded hived, which are those of hived 1.28.11, the hive-core KB's
  anchor (cross-ref the hive-core KB `reference/operations.md`). Since 1.28.10 operation 37 is
  `hive.delegate_rc_operation` (`types/types.sql:284-289`; cast `types/casts.sql:85-87`;
  `hive.process_operation` case `types/process_operation.sql:56`), replacing
  `hive.reset_account_operation`: at 1.28.6 operation 37 was the never-used `reset_account_operation`
  (hive-core Part 02, section "RC Delegation Operation"). Since hived 1.28.10, hived reports each
  effective delegation sent as an "rc" custom_json (blocks from HF26 on) as an operation 37, so HAF
  stores those as `op_type_id` 37 rows next to their custom_json, with the custom_json's `op_pos`
  (`src/sql_serializer/sql_serializer.cpp:839-847`; part 04, section 1).

---

## 6. State providers

Optional **derived state** an app can request per context (the `hafd.state_providers` enum):
`ACCOUNTS` (`state_providers/accounts.sql`) and `METADATA` (`state_providers/metadata.sql`). Since
1.28.10 the enum's `KEYAUTH` has no provider: `hive.app_state_provider_import` raises for it
(`app_api.sql:778-780`), the update script refuses a database whose contexts still have it registered
(`hive_fork_manager_update_script_generator.sh.in:477-495`), and only the key-authority extraction
functions remain (`hive.get_keyauths` and its genesis/HF09/HF21/HF24 variants,
`get_keyauths.sql:29-118`). These maintain extra tables
(the account list, account metadata; `hafd.<context>_accounts`, `hafd.<context>_metadata`)
beyond the raw block data, kept fork-consistent like everything else. Detailed in part 04.

---

## 7. Notable findings

1. **`hafd` = data, `hive` = code** is the schema-level expression of the upgrade-safety
   boundary (part 01); the `hafd` tables of the extension script are registered with
   `pg_extension_config_dump` so they survive dump/restore (all but `hafd.deps_saved_ddl`,
   `save_restore_view_data.sql:9`), and an update keeps them (section 1). Tables HAF creates in
   `hafd` at run time are not registered, for example the shadow tables, the state-provider tables
   and, since 1.28.10, the range partitions of `hafd.account_operations`
   (`hived_api_impl.sql:1445-1509`) and the operation-stage chunk tables
   (`operation_stage.sql:301-319`), which every install or update of the extension drops
   (`operation_stage.sql:26-42`).
2. **Two tables per block-derived entity** (X / X_reversible) is the storage shape of
   reversibility; the merge is hidden behind per-context views, so apps see one logical
   table.
3. **The context row is the whole cursor** - block, event, and fork position live in
   `hafd.contexts`, which is why apps are stateless between `app_next_block` calls.
4. **`events_queue.block_num` is polymorphic** - reading it without the `event` type is a
   bug (a `BACK_FROM_FORK` "block_num" is a fork id).
5. **Registered table -> shadow table + trigger** is the rewind substrate set up here and
   exercised in part 05 (full schema only; the triggers are installed only on an attached forking
   context, section 2).
6. **`last_active_at`** on the context underpins dead-app auto-detach (a procedure the HAF
   Docker image runs every 30 minutes through pg_cron; part 03, section 5).

---

## 8. Code References

| Topic | File:line |
|-------|-----------|
| context_name / state_providers / event_type | `context_rewind/data_schema.sql:3`,`:5`,`:7` |
| `hafd.contexts` | `context_rewind/data_schema.sql:9-39` |
| contexts_attachment / registered_tables / triggers | `context_rewind/data_schema.sql:48`,`:58`,`:78` |
| contexts_log | `application_loop/contexts_log.sql:3`,`:12` |
| Application registry (since 1.28.8) | `applications.sql:21-38`,`:43-50` |
| Irreversible tables | `irreversible_blocks.sql:7`,`:63`,`:79`,`:87`,`:96`,`:103`,`:116`,`:128`,`:141` |
| Reversible tables | `reversible_blocks.sql:1`,`:14`,`:28`,`:42`,`:58`,`:74`,`:90` |
| Removal of obsolete reversible rows | `hived_api_impl.sql:239-338` |
| events_queue (+ block_num semantics) | `events_queue.sql:1-13` |
| fork | `forks.sql:1` |
| hafd domains | `types/domains.sql`; `irreversible_blocks.sql:1-5` |
| hive composite types | `types/types.sql:4`,`:11`,`:76`,`:284` |
| State providers | `state_providers/{accounts,metadata}.sql`; KEYAUTH refused `app_api.sql:778-780` |
| Update schema check | `hive_fork_manager_update_script_generator.sh.in:202-227`,`:719-721` |

---

## 9. Open Questions (for later parts / zoom)

- **Per-column data model** of blocks/transactions/operations and the catalog tables
  (`operation_types`, `custom_json_types`), plus `account_operations` - part 04.
- **The auto-view SQL** (`blocks_views_for_contexts.sql`) that merges reversible +
  irreversible per context - part 04.
- **State-provider internals** (how `accounts`/`metadata` are maintained and
  rewound) - part 04/05.
- **Shadow-table + trigger mechanics** for rewind (`context_rewind/`) - part 05.
- **`application_stages` / `application_loop_state`** on the context - part 03.
