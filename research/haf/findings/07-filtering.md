# HAF Part 07 - Filtering (Indexing a Subset)

**Anchor:** HAF `1.28.12` (`8fde41c10a`).
**Scope:** how a HAF node can be configured to index only a **subset** of the chain -
filtering by account, operation type, or operation body - so an app-specific node stays
small and syncs fast. Builds on impacted-accounts (part 04) and the indexing pipeline
(part 06).

Paths relative to `src/`; paths marked hived are in hived 1.28.11 (`523aafd5cd`, the
hive-core KB's anchor); HAF 1.28.12 embeds the next commit, `f3165499e`, in which the cited code is the same
(in `libraries/chain/database.cpp` two lines lower).

---

## 1. Why filter

A full HAF node indexes every operation of the whole chain - large and slow to sync. Most
apps need only a slice: one community's accounts, a few operation types, or `custom_json`s
matching a pattern. HAF lets the operator restrict what `sql_serializer` writes to Postgres,
so a node can be a fraction of the size while still serving its app. Filtering is applied at
**index time** (in the plugin), not at query time.

---

## 2. The three filter dimensions

Configured via `sql_serializer` plugin options (`sql_serializer.cpp:1076-1079`):

| Option | Filters by | Notes |
|--------|-----------|-------|
| `psql-track-account-range` | **accounts** in a range `["from","to"]` | repeatable; an op is kept if it impacts a tracked account |
| `psql-track-operations` | **operation types** | repeatable; keep only these op types |
| `psql-track-body-operations` | **operation body** (per-type regex) | repeatable; an operation whose body matches its type's regex is kept, and once a body regex is set, operation types without one are not kept (hived `libraries/chain/util/data_filter.cpp:175-180`, `:223`); the help text says the regex "decides exclusion" and that a "complex regex can cause slowdown or [be] abandoned" |
| `psql-enable-filter` (default `true`) | master switch | with no track-* options the filter accepts everything (full index); tracks narrow it |

So the default node indexes the whole chain; you **opt into** a subset by adding track
options. Account-range filtering uses the impacted accounts the serializer computes with
hived's `operation_get_owner_impacted_accounts` (`sql_serializer/accounts_collector.cpp:19`),
which runs the same visitor as the SQL `hive.get_impacted_accounts` (part 04, section
"Impacted accounts & account-operations") - an operation is account-tracked when any account it
impacts falls in a tracked range.

**Operation 37.** In the hived HAF embeds since 1.28.10, operation 37 is
`delegate_rc_operation` (`from`, `delegatees`, `max_rc`, `extensions`; hive-core Part 02,
section "RC Delegation Operation"); in the hived HAF 1.28.6 embeds, that slot was the never-used
`reset_account_operation`. So since 1.28.10, the first HAF release that embeds this hived, the
operation and body filters take the name `delegate_rc_operation` for it, and
`reset_account_operation` no longer resolves (unknown names: section 3). A body regex for it
sees the JSON of those four fields (hived `libraries/chain/util/data_filter.cpp:191-201`).
Operation 37 impacts `from` and every delegatee (hive-core Part 08, section "RC Delegation";
hived `libraries/protocol/forward_impacted.cpp:289-296`), while the `custom_json` that carries
an "rc" delegation impacts only its signers, `required_auths` and `required_posting_auths`
(hived `libraries/protocol/forward_impacted.cpp:22-30` and
`libraries/protocol/include/hive/protocol/hive_operations.hpp:545-546`). As a transaction
operation it is rejected before HF29, which is inactive on mainnet (hive-core Part 01, section
"HF29 (Defined Since 1.28.8, Inactive on Mainnet)"); section 4 covers the delegations hived
reports as operation 37.

---

## 3. The filter classes

`blockchain_data_filter` (`sql_serializer/include/.../blockchain_data_filter.hpp:12`) is the
interface:

- `is_enabled()` (`blockchain_data_filter.hpp:14`/`:46`)
- `is_tracked_account(account_name)` (`blockchain_data_filter.hpp:15`/`:49`)
- `is_tracked_operation(operation)` (`blockchain_data_filter.hpp:16`/`:50`)

`blockchain_filter` (`blockchain_data_filter.hpp:19`) is the implementation, holding three pluggable trackers
(`blockchain_data_filter.hpp:36-38`): an `account_filter`, an `operation_filter` (by type), and an
`operation_body_filter` (regex). `fill(options, tracked_accounts, tracked_operations,
tracked_operation_body_filters)` (`blockchain_data_filter.hpp:53`) builds them from the plugin options
(wired at `sql_serializer.cpp:1193`); `is_trx_accepted` / `remember_trx_id` (`blockchain_data_filter.hpp:47`, `:52`)
track which transactions had any accepted operation.
Operation names (the type name without its namespace, as in `transfer_operation`) resolve to an
operation id through hived's `operation_extractor` (hived
`libraries/chain/util/operation_extractor.cpp:18-22`); a name that does not resolve is skipped
without an error (hived `libraries/chain/util/data_filter.cpp:89-104`, `:154-161`, `:278-286`).
A tracker left empty is not installed, and with none installed `fill` switches filtering off,
so the node indexes everything (`blockchain_data_filter.cpp:63-73`).

---

## 4. Application during indexing

`filter_collector` (`.../filter_collector.hpp:7`) applies the filter as the plugin walks a
block:

- `is_operation_tracked(...)` / `collect_tracked_operation(op)` (`filter_collector.hpp:30-31`) - keep an
  operation if its type/body passes,
- `is_account_tracked(account)` / `collect_tracked_account(account)` (`filter_collector.hpp:27-28`) - accumulate
  the impacted accounts that fall in a tracked range (into `_accounts_accepted`, a
  `flat_set`).

With filtering on, an operation is accepted when it passes the type/body filters and at least
one account it impacts is tracked (`filter_collector.cpp:9-12`). Only accepted operations,
the transactions they belong to (`sql_serializer.cpp:818`, `:943`) and, with
`psql-enable-account-operations-dump` (default on), their `account_operations` rows for
tracked accounts (`accounts_collector.cpp:141`, `:171-174`) are converted and dumped to
Postgres (part 06) - the rest of the operation data is dropped before it reaches the
database. Every block and every new account (`hafd.accounts`) are still written
(`sql_serializer.cpp:879`; `accounts_collector.cpp:86-91`, whose check calls the base class's
`is_op_accepted`, which returns true, `accounts_collector.h:24`). So the filter shrinks the
cache, the writes, and the stored operation data together.

**Reported RC delegations (since 1.28.10).** hived reports each effective delegation of a
`custom_json` with id "rc" (from HF26, not tied to HF29) as a non-virtual operation 37 with its
carrier's `trx_in_block` and `op_in_trx` (hive-core Part 04, section "1.6 Custom Operation
Dispatch"; hived `libraries/chain/database.cpp:1011-1025`). The serializer handles only
pre-apply operation notifications (`sql_serializer.cpp:650`) and runs this one through the
collector like any operation (`sql_serializer.cpp:813-818`), so the filters apply to it: an
operation filter keeps it only if it names `delegate_rc_operation` (naming
`custom_json_operation` keeps only the carriers); once a body filter is set, only a matching
`delegate_rc_operation` entry keeps it (a regex under `custom_json_operation` sees only the
carrier; hived `libraries/chain/util/data_filter.cpp:175-180`); an account range keeps it when
`from` or a delegatee is tracked, and with it the carrier's transaction, but not the carrier
unless one of its signers is tracked. How these rows are stored (`op_type_id` 37 right after
the carrier, with its `op_pos`) is part 04, section "Core tables (columns)".

---

## 5. The `op_body_filter` tool

Body regexes are fiddly, so HAF ships a standalone helper, `op_body_filter`
(`filter_utils/op_body_filter.cpp`, `filter_utils/README.md`): feed it the output of
`block_api.get_block` and iterate on a regex until it matches the operations you want, then
use it as a `psql-track-body-operations` value. Examples live in `filter_utils/examples.info`.
It builds its filter with the plugin's own code (`utils::make_filter`,
`sql_serializer/blockchain_data_filter.cpp:83-114`, called at
`filter_utils/op_body_filter.cpp:30`), so `--op-type` takes the names of section 3. It reads
only the operations of the block's transactions (`filter_utils/op_body_filter.cpp:58-95`), so
its `block_api.get_block` input never holds the delegations hived reports as operation 37
(section 4), which are not operations of the block.

---

## 6. Notable findings

1. **Index-time, three-axis filtering** (account range / op type / op body) lets a HAF node
   be app-sized, not chain-sized - the main operational lever for HAF deployments.
2. **Account filtering = impacted-account membership** - it reuses hived's impacted-account
   visitor, which the SQL `get_impacted_accounts` also runs (part 04), so "track account X"
   means "keep every op that touches X", which is exactly account-history semantics (since
   1.28.10 operation 37 touches `from` and every delegatee, section 2).
3. **Body filtering is regex on the op body** and explicitly warned to be a performance
   footgun (`sql_serializer.cpp:1078`) - powerful but use sparingly.
4. **Default is full index** - filtering is opt-in via track options even though
   `psql-enable-filter` defaults true.
5. **Filtering is upstream of everything** - dropped data never enters the cache/WAL/tables,
   so a filtered node is smaller end to end, not just in queries.

---

## 7. Code References

| Topic | File:line |
|-------|-----------|
| Filter interface | `sql_serializer/include/.../blockchain_data_filter.hpp:12-16` |
| blockchain_filter (trackers, fill) | `.../blockchain_data_filter.hpp:19-38`,`:46-57` |
| filter_collector | `.../filter_collector.hpp:7`,`:27-31` |
| Plugin options | `sql_serializer/sql_serializer.cpp:1076-1079` (filter `fill` at `:1193`) |
| Name resolution, empty trackers | `sql_serializer/blockchain_data_filter.cpp:63-73`; hived `libraries/chain/util/operation_extractor.cpp:18-22`; hived `libraries/chain/util/data_filter.cpp:89-104`, `:139-163`, `:270-287` |
| What is written (accepted data; blocks, accounts) | `sql_serializer/filter_collector.cpp:9-12`; `sql_serializer/sql_serializer.cpp:818`, `:879`, `:943`; `sql_serializer/accounts_collector.cpp:86-91`, `:141`, `:171-174` |
| Reported RC delegations (operation 37) | `sql_serializer/sql_serializer.cpp:650`, `:813-818`; hived `libraries/chain/rc/rc_utility.cpp:848-870`; hived `libraries/chain/database.cpp:1011-1025` |
| Account-tracking <-> impacted accounts | `sql_serializer/accounts_collector.cpp:19`; hived `libraries/protocol/forward_impacted.cpp:661-671` (operation 37: `:289-296`); SQL `hive_fork_manager/get_impacted_accounts.sql:1` (part 04) |
| op_body_filter tool | `filter_utils/op_body_filter.cpp`; `filter_utils/README.md` |

---

## 8. Open Questions (for later parts / zoom)

- **Range semantics** - whether `psql-track-account-range` is lexicographic on account name
  and how multiple ranges compose.
- **Filtering + state providers** - whether the accounts/metadata providers (part 04; since
  1.28.10 there is no KEYAUTH provider, part 04, section "State providers (opt-in derived
  state)") respect the account filter or always cover all accounts.
- **Re-filtering an existing node** - whether widening a filter requires a replay (likely)
  and any tooling for it.
- **Interaction with lite/pruning mode** and the exact `is_tracked_operation` evaluation
  order (type before body, short-circuiting).
