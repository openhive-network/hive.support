# HAF Reference - Navigation Guide

Compact, source-verified quick-lookup for **HAF** (Hive Application Framework) - the
PostgreSQL indexing layer for Hive. Anchored to HAF `1.28.12` (`8fde41c10a`). For deep
analysis with `file:line` citations, see `../../research/haf/findings/`.

HAF documents **infrastructure** (indexing + the SQL app framework). For the protocol it
indexes (operations, consensus, economics) use the hive-core reference (`../operations.md`,
...) - HAF 1.28.12 embeds `f3165499e`, one commit after hived 1.28.11 (the hive-core KB's anchor), which
adds exit codes and no protocol change, so its operation types (and the names the operation and body
filters take) are those of hived 1.28.11:
operation 37 is `delegate_rc_operation` (since 1.28.10; at 1.28.6 the never-used
`reset_account_operation`; hive-core Part 02, section "RC Delegation Operation").

## Quick Lookup

| I need to know... | Read |
|-------------------|------|
| How HAF works end to end (plugin -> Postgres -> apps), sync modes, the indexing pipeline | [internals.md](internals.md) |
| The schemas, tables, data model, views, types | [schema.md](schema.md) |
| How to build a HAF app (context, the loop, stages) | [apps.md](apps.md) |
| Fork handling & reversibility (the rewind machinery) | [forks.md](forks.md) |
| Indexing only a subset (account/operation/body filters) | [filtering.md](filtering.md) |

## Key Numbers

- **2 cooperating halves**: the `sql_serializer` hived plugin (C++, writes) + the
  `hive_fork_manager` Postgres extension (PL/pgSQL and C++ functions, serves apps).
- **3 schemas**: `hafd` (persistent data, survives updates), `hive` (runtime code/views,
  dropped+recreated on update), `hive_update`.
- **3 sync modes**: MASSIVE/reindex, P2P, LIVE (+ lite), with mode-specific flush triggers;
  MASSIVE and P2P share the COPY dumper, LIVE has its own (`hive.push_block` per block,
  `hive.push_block_lite` in lite mode).
- **4 event types**: `NEW_BLOCK`, `NEW_IRREVERSIBLE`, `BACK_FROM_FORK`, `MASSIVE_SYNC`.
- **3 filter axes**: account range, operation type, operation-body regex.

## Important Non-Obvious Facts

- **`hive` schema is disposable, `hafd` is sacred** - updates drop & recreate all of `hive`
  (code/views) but keep `hafd`'s data, migrating its tables in place where the schema
  changed (new columns and tables, a changed unique key, operation type 37's name). The
  upgrade-safety boundary. The 1.28.12 update script refuses a 1.28.6 database: moving to
  1.28.12 needs a new database and a full sync
  (`findings/02-fork-manager-schema.md`, section "The schemas").
- **The per-context `*_view`s are the API** - apps query `blocks_view`/`operations_view`/...
  and never the raw `_reversible` tables; a forking context's views merge reversible +
  irreversible for the context's fork, while those of a non-forking or detached context read
  only the irreversible tables.
- **`events_queue.block_num` is polymorphic** - for `BACK_FROM_FORK` it's a **fork id**, not
  a block number. Reading it without the `event` type is a bug.
- **Operation `id` encodes `|32b block_num | 32b seq|`** - sorts and locates an op in one
  bigint; `body_value` is JSONB typed by `op_type_id`.
- **Operation 37 rows sit next to "rc" `custom_json`s** (since 1.28.10) - hived reports each
  effective RC delegation of an "rc" `custom_json` (blocks from HF26 on) as a
  `delegate_rc_operation`, stored as its own `op_type_id` 37 row with the carrier's
  `trx_in_block` and `op_pos`, so `op_pos` is not unique within a transaction
  (`findings/04-data-model.md`, section "Core tables (columns)").
- **Per-block DGPO is stored** in `hafd.blocks` - point-in-time supply, HP price (vesting
  totals) and HBD interest rate are a column read, not a replay.
- **`app_next_block` and `app_next_iteration` are the heartbeat** - both stamp
  `last_active_at`; an app that stops calling them is auto-detached (dead-app detection:
  attached contexts not stamped for 4 hours, by default) where the detector is scheduled: the
  HAF Docker image runs it every 30 minutes through pg_cron (`findings/03-app-development.md`, section "5. Context lifecycle").
- **Stages auto-scale batch size** by distance-to-head (bulk when behind, 1 block when live).
- **Rewind = reverse-replay of a shadow undo log** - only **forking** contexts pay for it
  (capture triggers + undo records); non-forking/lite contexts are never rewound (a
  non-forking context gets no capture triggers since 1.28.10, but in the full schema its
  tables still get shadow tables, which no trigger fills; the lite schema creates none).
- **The WAL is crash-consistency, not performance** - used only in live sync, it closes the
  window where hived processed a block but Postgres hadn't committed.
- **Default is a full index** - filtering (account/op/body) is opt-in; account-tracking =
  impacted-account membership (hived's impacted-account visitor, which the SQL
  `get_impacted_accounts` also runs), i.e. account-history semantics.
- **Account-history & balance-tracking are first-class SQL** (`hafd.account_operations`,
  filled by hived; `get_impacted_accounts`, `get_impacted_balances`) - HAF re-implements the
  old AH/balance plugins.

## In one line

`hived` + the `sql_serializer` plugin write block data into Postgres; the
`hive_fork_manager` extension serves it to apps via fork-managed contexts and views, so apps
write ordinary SQL and get fork-correct data. See [internals.md](internals.md).

## Found an error?

Write a contribution file in `contrib/` - see `../../CONTRIBUTING.md`.
