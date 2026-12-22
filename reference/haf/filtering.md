# HAF Reference - Filtering (Index a Subset)

Configure a HAF node to index only part of the chain - smaller DB, faster sync. Deep
detail: `findings/07-filtering.md`. Filtering is applied at **index time** (in the
`sql_serializer` plugin), so dropped data never enters the cache/WAL/tables.

## Three filter axes (plugin options, `sql_serializer.cpp:1069-1072`)

| Option | Filters by | Notes |
|--------|-----------|-------|
| `psql-track-account-range` | accounts in a range `["from","to"]` | repeatable; keep ops impacting a tracked account |
| `psql-track-operations` | operation types | repeatable; type names without namespace, as in `transfer_operation` (hived `libraries/chain/util/operation_extractor.cpp:18-22`); an unknown name is skipped without an error (hived `libraries/chain/util/data_filter.cpp:154-161`); operation 37 is `delegate_rc_operation` since 1.28.10 (below) |
| `psql-track-body-operations` | operation body (per-type regex) | repeatable; same type names; an op passes when its type's regex finds a match in its body JSON, and once one is set, types without a regex never pass (hived `libraries/chain/util/data_filter.cpp:175-180`, `:223`); a perf footgun - "complex regex can cause slowdown or [be] abandoned" |
| `psql-enable-filter` (default `true`) | master switch | with **no** track-* options, accepts everything (full index); an option whose entries are all dropped as unknown names installs no tracker, and with no tracker installed `fill` turns filtering off (`blockchain_data_filter.cpp:63-73`) |

**Default = full index.** You opt into a subset by adding track options.

## How it applies

- `blockchain_filter` (`blockchain_data_filter.hpp:19`): `is_tracked_account` /
  `is_tracked_operation`, built from the options via `fill(...)` (`blockchain_data_filter.hpp:53`; wired at
  `sql_serializer.cpp:1186`). Holds an `account_filter` + `operation_filter` +
  `operation_body_filter` (`blockchain_data_filter.hpp:36-38`).
- `filter_collector` (`filter_collector.hpp:7`): during indexing, accepts and collects the
  ops/accounts that pass (`is_operation_tracked`/`collect_tracked_operation`
  `filter_collector.hpp:30-31`; `is_account_tracked`/`collect_tracked_account`
  `filter_collector.hpp:27-28`). An op is accepted when it passes the type/body filters and at
  least one account it impacts is tracked (`filter_collector.cpp:9-12`). Of the operation data,
  only accepted ops, their transactions (`sql_serializer.cpp:936`) and (with
  `psql-enable-account-operations-dump`, default on) their `account_operations` rows for tracked
  accounts are dumped; every block and every new account (`hafd.accounts`) are written whatever
  the filter (`sql_serializer.cpp:872`; `accounts_collector.cpp:86-91`, whose check calls the
  base class's `is_op_accepted`, which returns true, `accounts_collector.h:24`).
- **Account-tracking = impacted-account membership** - the serializer computes the set with
  hived's `operation_get_owner_impacted_accounts` (`accounts_collector.cpp:19`), which runs the
  same visitor as the SQL `get_impacted_accounts` (schema.md, section "Derived data"), i.e.
  "track account X" = "keep every op that touches X" = account-history semantics. Since
  1.28.10 operation 37 touches `from` and every delegatee (hive-core Part 08, section "RC
  Delegation"; hived `libraries/protocol/forward_impacted.cpp:289-296`), while the
  `custom_json` that carries an "rc" delegation touches only its signers.
- **Operation 37** (since 1.28.10): HAF 1.28.11 (`a3da4ba931`) embeds hived 1.28.11
  (`523aafd5cd`, the hive-core KB's anchor), where operation 37 is `delegate_rc_operation`
  (`from`, `delegatees`, `max_rc`, `extensions`; hive-core Part 02, section "RC Delegation
  Operation"); at 1.28.6 slot 37 was the never-used `reset_account_operation`, a name that no
  longer resolves. A body regex for it sees the JSON of those four fields (hived
  `libraries/chain/util/data_filter.cpp:191-201`). As a transaction operation it is rejected
  before HF29, inactive on mainnet (hive-core Part 01, section "HF29 (Defined Since 1.28.8,
  Inactive on Mainnet)"), but for blocks from HF26 on hived reports each effective delegation of
  an "rc" `custom_json` as a non-virtual operation 37 with its carrier's `trx_in_block` and
  `op_in_trx` (hive-core Part 04, section "1.6 Custom Operation Dispatch"; hived
  `libraries/chain/database.cpp:1011-1025`), and the serializer runs it through the filters like
  any operation (`sql_serializer.cpp:806-811`): a type or body filter keeps it only through its
  own `delegate_rc_operation` entry, an account range when `from` or a delegatee is tracked
  (then with the carrier's transaction, but not the carrier unless one of its signers is
  tracked). Detail: `findings/07-filtering.md`, sections "The three filter dimensions" and
  "Application during indexing"; storage: `findings/04-data-model.md`, section "Core tables
  (columns)".

## Tooling

`op_body_filter` (`filter_utils/op_body_filter.cpp`, `filter_utils/README.md`) builds/tests
body regexes from `block_api.get_block` output; examples in `filter_utils/examples.info`.

## Use cases

App-specific nodes: a node that tracks only one community's accounts, or only `custom_json`
ops with a given id, is a fraction of a full node - end to end (cache, WAL, storage), not
just at query time. For the id "rc", since 1.28.10 the effective delegations are also stored
as separate operation 37 rows, which a type or body filter keeps only through its own
`delegate_rc_operation` entry (How it applies, "Operation 37").
