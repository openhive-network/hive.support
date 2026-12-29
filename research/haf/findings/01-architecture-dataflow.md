# HAF Part 01 - Architecture & Dataflow

**Anchor:** HAF `1.28.11` (`a3da4ba931f192194de9af0f42117f4dc79766ba`).
**Protocol alignment:** HAF 1.28.11 bundles the `hive` submodule at
`523aafd5cd153c2a078a49df757f2387a2cad404` (hived release 1.28.11) - the **exact commit** the hive-core KB is
pinned to. So HAF's protocol layer matches that KB precisely; this part cross-references
it rather than re-deriving operations/consensus.

**Scope:** the overall shape of HAF - what it is, its components, how blockchain data
flows from `hived` into Postgres (`sql_serializer`), and how apps consume it (the
`hive_fork_manager` events-source model). Deep detail on the SQL framework, app API,
data model, forks, indexing internals, and filtering is parts 02-07.

Paths are HAF-repo-relative, against the pinned worktree `workspace/haf/a3da4ba931/`.

---

## 1. What HAF is

HAF (Hive Application Framework) is a **PostgreSQL indexing layer** for Hive. It is not a
node and not a client library - it runs *alongside* `hived` and turns the blockchain into
queryable SQL, with built-in fork/reversibility handling so apps don't have to reimplement
it.

It is an **"events-source" architecture** (`src/hive_fork_manager/Readme.md`): during live
sync `hived` only *schedules events* by writing block data into the database; HAF apps then
process those events at their own pace via the fork-manager API. Multiple apps share one
block database and process **independently** - no app needs to lock the shared blockchain
tables.

Two cooperating halves:

```
   hived  ──(C++ plugin)──>  Postgres  ──(SQL framework)──>  HAF apps
   sql_serializer            hafd/hive schemas               contexts + app tables
   (writes block data)       (reversible + irreversible)     (read views, at own pace)
```

---

## 2. Components (`src/`)

| Component | Lang | Role |
|-----------|------|------|
| `sql_serializer/` | C++ | a **hived plugin** that consumes block/operation data and writes it into Postgres (section 3) |
| `hive_fork_manager/` | PL/pgSQL, C++ | the **SQL framework**: the `hive`/`hafd` schemas, app contexts, reversible/irreversible tables, fork handling (section 4); its C functions are the C++ library in `shared_lib/` |
| `applications/` | Python | an app helper package, `utils/`: an abstract app base class over `hive.app_next_block` with context attach/detach (`src/applications/utils/haf_base.py:35`, `haf_sql.py:12-24`) and a SQLAlchemy wrapper (`adapter.py:1`), out of date at 1.28.11 (it calls `hive.app_create_context` without the required `_schema` and two functions HAF does not define, `hive.app_context_detached_save_block_num` and `_get_block_num`, `haf_sql.py:12`, `:19-20`); the app loop itself is SQL in `hive_fork_manager/` (part 03) |
| `query_supervisor/` | C++ | guards app queries: a Postgres module that limits the queries of the roles it is enabled for (tuples processed, inserted, updated and deleted; duration) (`src/query_supervisor/configuration.hpp:13-18`; `src/query_supervisor/README.md:3`, `src/query_supervisor/README.md:18-23`) |
| `transaction_controllers/` | C++ | DB transaction helpers; since 1.28.10 they commit synchronously, retry a statement on a new connection only while its transaction has executed nothing, re-run a transaction whose connection was lost as a whole (`run_transaction`), and keep reconnecting while PostgreSQL starts up or recovers from a crash (`psql-recovery-wait`) (`src/transaction_controllers/include/transactions_controller/transaction_controllers.hpp:65-81`; `src/transaction_controllers/transaction_controllers.cpp:155-189`, `:564-593`) |
| `filter_utils/` | C++ | the `op_body_filter` tool, which runs the serializer's body filter over a saved `block_api.get_block` result to help write `psql-track-body-operations` regexes (`src/filter_utils/op_body_filter.cpp:29-30`); the filters themselves are in `sql_serializer/` (part 07) |
| `pq_utils/`, `psql_utils/` | C++ | libpq / Postgres C++ utilities |

The `hive` submodule (uninitialized in the worktree) supplies the protocol/`hived`
side; it is `523aafd5cd`, the 1.28.11 commit the hive-core KB documents.

---

## 3. Dataflow: `sql_serializer` (hived -> Postgres)

`sql_serializer_plugin_impl` (`src/sql_serializer/sql_serializer.cpp:297`) is the hived
plugin that drives indexing. It hooks `hived`'s chain signals in `connect_signals`
(`sql_serializer.cpp:640-677`):

| hived signal -> handler | Purpose |
|-------------------------|---------|
| `pre_apply_operation` (`sql_serializer.cpp:389`) | gather each operation + its impacted accounts into an in-memory cache (`:789-843`); virtual operations, the hardfork one included, come through this handler too: there is no post-apply operation handler (`dataflow.txt` describes one). Since 1.28.10 it also receives the `delegate_rc_operation` (operation 37) that hived reports, in blocks from HF26 on, for each effective RC delegation of an "rc" custom_json (hive-core Part 02, section "RC Delegation Operation"); HAF stores it after that custom_json as an `op_type_id` 37 row with the same `trx_in_block` and `op_pos` (part 04, section "Core tables (columns)"; filtering: part 07) |
| `pre_apply_block` (`sql_serializer.cpp:390`) | first call replays HAF's write-ahead log if needed and calls `hive.connect`; since 1.28.10 it also refuses to dump into an empty `hafd.blocks` while hived's chain state is past block 0 unless `psql-first-block` is above 1, and a failure in these steps stops block application (`:612-623`, `:692-713`); the handler disconnects itself once the serializer can collect blocks (`:720-722`) |
| `post_apply_block` (`sql_serializer.cpp:391`) | push block + transaction data into the cache; may trigger a flush |
| `pre_reindex` / `post_reindex` (`sql_serializer.cpp:647-648`) | switch processing mode (replay vs sync) |
| `end_of_syncing` | switch into LIVE-SYNC mode |
| `switch_fork` (`sql_serializer.cpp:650-651`) | during P2P sync or lite-mode live sync, drop the cached data above the fork block (`indexation_state.cpp:693-711`); otherwise nothing |
| `fail_apply_block` (`sql_serializer.cpp:661-676`) | roll the cache back to its snapshot, dropping what the failed block added |

A virtual operation is **supplemented** here (`hive::util::supplement_operation`, `sql_serializer.cpp:800-801`):
`effective_comment_vote_operation` gets its estimated `pending_payout` -
extra data not produced during normal state evaluation, needed by downstream services
(e.g. Hivemind) - mirroring the old account-history RocksDB plugin. (Detail: `dataflow.txt`,
identical at both releases; where it differs from the code, this part follows the code.)

### Sync modes and flush triggers

`indexation_state` flushes the cache to SQL differently per mode (`INDEXATION` enum;
`src/sql_serializer/indexation_state.cpp`):

| Mode | Flush trigger | Behavior |
|------|---------------|----------|
| MASSIVE / reindex (replay) | `reindex_flush_trigger` (`indexation_state.cpp:79`) | flush every `BLOCKS_PER_FLUSH`; incoming data is **implicitly irreversible** |
| P2P-SYNC | `p2p_flush_trigger` (`indexation_state.cpp:107`) | once the irreversible block has advanced by at least `MINIMUM_BLOCKS_PER_FLUSH` (1000) since the last flush (the count starts at 0, so the first flush comes with the first irreversible-block notification, `indexation_state.cpp:114`), flush the blocks that became irreversible, through the massive dumper (`:120-132`, `:452-472`) |
| LIVE-SYNC | `live_flush_trigger` (`indexation_state.cpp:95`) | flush every block; irreversible immediately follows the chain's irreversible |
| LIVE (lite) | `lite_live_flush_trigger` (`indexation_state.cpp:139`) | LIVE variant (`psql-lite-mode` or `psql-lite-schema`) that flushes only irreversible blocks, one per flush (`:139-166`); since 1.28.10 the reversible tail of the P2P sync stays cached at LIVE entry and is written as it becomes irreversible (`:569-576`, `:661-711`) |

**From start to `LIVE`.** Every hived start sets the state to `START` (`indexation_state.cpp:237-240`). At the
first block of a start without replay HAF goes straight to `LIVE` only if the head block is younger than
`psql-livesync-threshold` * 3 seconds (`:315-335`, `:352-355`) or hived has already signalled the end of
syncing, which moves any other state to `LIVE` (`:306-313`); otherwise it enters P2P and stays there until
that signal. The option counts 3-second block intervals and
defaults to 0 (`sql_serializer.cpp:1068`), a check that fails unless the head block's timestamp is ahead of
the node's clock, so with the default a restarted node normally passes through P2P even after a short stop.

Two dumpers materialize the cache: `livesync_data_dumper` turns each block into one call of
the `hive.push_block` function (`hive.push_block_lite` in lite mode), its arguments built as
strings by writer threads (`livesync_data_dumper.cpp:53-103`); the calls pass through HAF's
write-ahead log, whose thread runs all queued commands in one transaction, so since 1.28.10
several blocks can share a transaction (`livesync_data_dumper.cpp:283-325`).
`reindex_data_dumper` streams rows with COPY straight into the irreversible tables, one writer
per data kind, transactions, operations and account operations on several threads each
(`container_data_writer.h:111-132`, `reindex_data_dumper.cpp:63-82`); while the foreign keys
are kept it writes all kinds in one transaction (`reindex_data_dumper.cpp:84-121`). So replay
and P2P sync use fast bulk COPY; live sync routes through the fork-aware `push_block`.

---

## 4. The fork manager (Postgres -> apps)

`hive_fork_manager` is a Postgres **extension** (`CREATE EXTENSION hive_fork_manager
CASCADE;`) organized into schemas (`src/hive_fork_manager/Readme.md`):

| Schema | Holds | Update behavior |
|--------|-------|-----------------|
| `hafd` | data types + **collected blockchain data** | critical; its data is **kept** on update, but the update script migrates its tables in place where the schema changed (new columns and tables, a changed unique key, the name of operation type 37) (`src/hive_fork_manager/hive_fork_manager_update_script_generator.sh.in:529-723`; `src/hive_fork_manager/Readme.md:25` still says it cannot be modified) |
| `hive` | runtime code (functions, procedures, views) | **dropped and recreated** at the start of every HAF update |
| `hive_update` | update-time functions | - |

Updating a 1.28.6 database in place to 1.28.11 is refused: the update script compares the
`hafd` tables with those of a fresh 1.28.11 install and stops on a difference, and it does not
add `hafd.transactions.rc_cost`, which a 1.28.6 database lacks
(`hive_fork_manager_update_script_generator.sh.in:202-227`, `:719-721`). Such a database needs
a new database and a full sync. The script commits its `hafd` schema changes before that check
(`hive_fork_manager_update_script_generator.sh.in:355-357`, `:727`), so a refused 1.28.6 database
is left with those changes.

Block data is stored in **two parallel table sets**: **reversible** and **irreversible**.
When a block becomes irreversible, `hived` (via the fork-manager API) signals that the data
should be moved from the reversible to the irreversible tables (`hive.set_irreversible`,
`hived_api.sql:151-218`); in lite mode (`psql-lite-mode` or `psql-lite-schema`) hived pushes
only irreversible blocks, straight into the irreversible tables (`hive.push_block_lite`,
`hived_api.sql:104-149`). Operates at `READ COMMITTED` isolation.

### The context model

A HAF app groups its tables into a named **context** (alphanumerics + underscores). The
context tracks the app's processed events, last block, and the fork currently being
processed - enough for HAF to **auto-construct views** that seamlessly merge reversible +
irreversible data for a forking context (a non-forking or detached context's views read only
the irreversible tables; `blocks_views_for_contexts.sql:207-318`):
`{context_schema}.{blocks|transactions|transactions_multisig|operations|accounts|account_operations|applied_hardforks}_view`,
plus `operations_view_extended` and `context_data_view` (`app_api.sql:1-19`; the template in
`src/hive_fork_manager/Readme.md:42` names a `multi_signatures` view, which the code does not
create; part 04, section "The per-context views (the reversible/irreversible merge)").
A context is owned by, and accessible only to, the role that created it; only roles
inheriting from **`hive_applications_group`** may use the App API.

---

## 5. The app loop (consume side)

The app-facing API lives in `src/hive_fork_manager/app_api.sql`, with the loop procedure
`hive.app_next_iteration` in `application_loop/loop.sql:306` and, since 1.28.8, the
application registry (`hive.app_register`, `hive.app_add_dependency`, ...) in
`app_registry.sql:16`, `:172`. The canonical loop:

```
hive.app_create_context(...)        -- create the context (app_api.sql:22 / :57)
hive.app_register_table(...)        -- register app tables for fork rewind (app_api.sql:527)
LOOP:
  hive.app_next_block(context)      -- next block range to process (app_api.sql:209 / :235)
  -- read context views (blocks_view, operations_view, ...); write to app tables
```

Since 1.28.8 the group form also takes `_wait BOOLEAN = TRUE` and `_block_limit INT = NULL`
(`app_api.sql:209-233`): with no block to give it waits before it returns NULL, unless `_wait`
is FALSE: for hived's notification of a new block (4 s timeout) when no block limit applies,
otherwise 0.25 s (`app_api_impl.sql:887-904`); inside `hive.app_next_iteration` that wait comes
after a COMMIT (`app_api_impl.sql:906-912`); and an application registered with `hive.app_register` is given only blocks its
dependencies have committed (part 03, section "The consume loop").

Other key calls: `app_context_attach` / `app_context_detach` (`app_api.sql:247` / `:338`; the
Readme marks the `app_context_attach` functions deprecated, `src/hive_fork_manager/Readme.md:1308-1310`)
re-attach a context / detach it for a massive sync of irreversible blocks (while detached, its
registered tables carry no fork-manager triggers and its views show only irreversible data);
`app_context_set_forking` / `app_context_set_non_forking` (`app_api.sql:429` / `:374`)
choose whether the context rewinds on forks (without rebuilding its views: part 03, section "Context
lifecycle"); `app_get_irreversible_block` (`app_api.sql:570`);
`app_create_views_for_contexts` (`app_api.sql:1`); `app_reset_data` / `app_remove_context`.

Because apps only ever read through their context's views and write to their own
fork-managed tables, the fork manager can **rewind** an app's data automatically when
`hived` switches forks - the app does not implement fork handling itself (detail: part 05).

---

## 6. Notable findings

1. **Events-source, pull-based.** hived/sql_serializer only *write* events; apps *pull*
   via `app_next_block` at their own pace. Since 1.28.8 hived also sends `NOTIFY` on
   `haf_new_block` and `haf_new_irreversible` (`hived_api.sql:90`, `:137`, `:167`, `:213`), which
   wakes an app waiting for a block in a session that runs `LISTEN` on them, as
   `hive.app_next_iteration` does (`application_loop/loop.sql:335-336`), and a registered
   application can be held to its dependencies' progress (`app_registry.sql:274-338`).
   Multiple apps share one DB and need not place locks on the shared blockchain tables
   (`src/hive_fork_manager/Readme.md:37`); since 1.28.10 `hive.app_next_block` and each
   transaction of `hive.app_next_iteration` that touches `hafd.contexts` take a shared advisory
   lock that hived takes exclusively to compact `hafd.contexts` while LIVE
   (`application_loop/loop.sql:282-294`, `:341-349`; `hived_api.sql:1216-1246`).
2. **`hive` schema is disposable, `hafd` is sacred.** Updates drop and recreate all of
   `hive` (code) and keep `hafd`'s data, migrating its tables in place where the schema
   changed - the upgrade-safety boundary. A 1.28.6 database is not updated in place to
   1.28.11: it needs a new database and a full sync (section 4).
3. **Reversible vs irreversible is first-class**, exposed through auto-generated per-context
   `*_view`s that merge both for a forking context - apps query one view and get fork-correct data.
4. **Replay and live sync use different write paths** - bulk COPY into the irreversible tables
   (`reindex_data_dumper`, also used by the P2P sync) vs the fork-aware `hive.push_block`
   (`livesync_data_dumper`) - selected by the indexation mode.
5. **Protocol layer is the hive-core KB's exact 1.28.11** (`523aafd5c`), so HAF facts about
   operations/blocks defer cleanly to that KB - for example operation 37, which is
   `delegate_rc_operation` at 1.28.11 and a transaction operation only from HF29, inactive on
   mainnet (hive-core Part 01, section "HF29 (Defined Since 1.28.8, Inactive on Mainnet)";
   Part 02, section "RC Delegation Operation").
6. **Virtual-op supplementation happens at index time** (`supplement_operation`) - HAF
   stores richer virtual-op data than bare consensus, for downstream apps.

---

## 7. Code References

| Topic | File:line |
|-------|-----------|
| HAF components | `src/` (sql_serializer, hive_fork_manager, applications, ...) |
| sql_serializer plugin impl | `src/sql_serializer/sql_serializer.cpp:297` |
| hived signal handlers / connect | `src/sql_serializer/sql_serializer.cpp:385-391`,`:640-677` |
| Sync-mode flush triggers | `src/sql_serializer/indexation_state.cpp:79`,`:95`,`:107`,`:139` |
| Dumpers | `src/sql_serializer/{livesync_data_dumper,reindex_data_dumper}.cpp` |
| Massive COPY writer; live WAL thread (one transaction per batch) | `src/sql_serializer/include/hive/plugins/sql_serializer/container_data_writer.h:111-132`; `src/sql_serializer/livesync_data_dumper.cpp:283-325` |
| Full dataflow narrative (differs from the code in places, section 3) | `dataflow.txt` |
| Fork-manager architecture + schemas | `src/hive_fork_manager/Readme.md` |
| App API (contexts, next_block, views) | `src/hive_fork_manager/app_api.sql:22`,`:209`,`:247`,`:527`,`:570` |
| Block notifications; app wait for a block | `src/hive_fork_manager/hived_api.sql:90`,`:137`,`:167`,`:213`; `src/hive_fork_manager/app_api_impl.sql:887-904` |
| Contexts compaction gate | `src/hive_fork_manager/application_loop/loop.sql:282-294`; `src/hive_fork_manager/hived_api.sql:1216-1246` |
| Update: hafd migrations, schema check | `src/hive_fork_manager/hive_fork_manager_update_script_generator.sh.in:202-227`,`:529-723` |

---

## 8. Open Questions (for later parts / zoom)

- **The `hafd`/`hive` schema in detail** (tables, the block/transaction/operation storage,
  the `hafd.contexts` registry) - part 02.
- **App lifecycle & the application loop** (`app_next_block` internals and
  `hive.app_next_iteration`, SQL in `src/hive_fork_manager/` (`app_api.sql`,
  `application_loop/`), the events queue; `applications/` only wraps them in Python) - part 03.
- **Exact data model** of blocks/transactions/operations + impacted accounts/balances and
  account-operations - part 04.
- **Fork rewind mechanics** (`context_rewind`, how registered tables are reverted on a fork
  switch) - part 05.
- **sql_serializer internals** (the cache, `write_ahead_log`, `data_processor`, the WAL
  replay at `sql_serializer.cpp:546`) - part 06.
- **Filtering** (operation/account filters, `get_impacted_accounts`) - part 07.
