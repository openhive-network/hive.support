# HAF Part 03 - App Development & the Application Loop

**Anchor:** HAF `1.28.12` (`8fde41c10a`).
**Scope:** how you build a HAF app - the context lifecycle (create / attach / detach),
the block-consume loop (`app_next_block` / `app_next_iteration`), and the **stages** state
machine that auto-scales batch size by distance to head. Builds on the schema (part 02);
the views an app reads are part 04, the fork rewind it relies on is part 05.

Paths relative to `src/hive_fork_manager/` unless they start with `src/`.

---

## 1. The app model

A HAF app is: **a context + its own tables + a process loop**. The app pulls block ranges
from HAF at its own pace, reads the context's auto-generated views, and writes derived
data into its own (fork-managed) tables. HAF handles reversibility and fork rewind; the
app just processes blocks forward.

Since 1.28.8 an app may also register in the **application registry** (`hafd.applications`,
`hafd.application_dependencies`; `applications.sql:21-51`):
`hive.app_register( _name, _contexts, _process_procedure, _completed_block_function )`
(`app_registry.sql:16-76`) names a group of contexts (a context belongs to one application only)
and, optionally, the procedure a block-processing driver calls with each range.
`hive.app_add_dependency( _name, _depends_on )` (`app_registry.sql:172-211`) means the loop never
gives the app a block its dependency has not committed (unless the caller passes its own
`_block_limit`, section 3): the limit is the lowest `current_block_num` of the dependency's
contexts, or the result of its `_completed_block_function` (`app_registry.sql:288-317`).
`hive.app_pause` / `hive.app_resume` (`app_registry.sql:230-258`) stop and restart block delivery
while the loop keeps running (section 3). Registration is optional: a context that belongs to no
registered application is never paused or dependency-gated.

Canonical shape (from `doc/examples/hive_fork_app.py`):

```python
# setup (once)
if not app_context_exists(CTX):
    app_create_context(CTX, _schema=>'applications', _is_forking=>TRUE,
                       _stages=>ARRAY[ hive.stage('MASSIVE',2,100), hafd.live_stage() ])
    create + app_register_table(...)            # app tables, fork-managed
    create app processing functions

# loop (forever)
while True:
    with transaction:
        CALL hive.app_next_iteration(CTX, blocks_range)   # -> (first, last) or (NULL,NULL)
        if blocks_range is (None,None): continue
        process blocks [first..last]  via context views -> app tables
```

---

## 2. Creating a context

`hive.app_create_context` (`app_api.sql:15`):

```sql
app_create_context(_name, _schema, _is_forking BOOLEAN = TRUE, _is_attached BOOLEAN = TRUE)
-- overload (app_api.sql:50): (_name, _schema, _stages hafd.application_stages, _is_forking BOOLEAN = TRUE)
```

- It starts the context at **block before genesis** (the app processes from block 1), with
  the current `fork_id` (none in the lite schema) and the head irreversible block (`app_api.sql:32-42`).
- Then it builds the context's views (`app_create_views_for_contexts`, `app_api.sql:44`) and
  logs `CREATED`.
- `_is_forking` chooses whether the context rewinds on forks (forced FALSE in lite mode,
  `app_api.sql:27-30`,`:62-65`); `_is_attached` whether it starts attached (the `_stages`
  overload always creates it detached, `app_api.sql:75`).

After creating the context, an app `app_register_table`s its tables (part 02) so they get
shadow tables (full schema only) and, while the context is attached and forking, rewind triggers
(`context_rewind/register_table.sql:284-285`, `:453-456`; since 1.28.10 only for a forking
context, at 1.28.6 for any attached one).

---

## 3. The consume loop

Two entry points return a `hive.blocks_range`; `app_next_iteration` adds the stages (section 4)
on top of `app_next_block`:

| API | Form | `app_api.sql` / `loop.sql` |
|-----|------|----------------------------|
| `hive.app_next_block(contexts, _wait BOOLEAN = TRUE, _block_limit INT = NULL)`, `hive.app_next_block(context)` | FUNCTION -> `blocks_range` | `app_api.sql:202`,`:228` |
| `hive.app_next_iteration(context(s), blocks_range OUT, _override_max_batch, _limit, _wait BOOLEAN = TRUE)` | PROCEDURE (used in the example) | `application_loop/loop.sql:306`,`:585` |

`_wait` and `_block_limit` exist since 1.28.8: `_wait => FALSE` returns at once instead of waiting
for a block (below); `_block_limit` is the highest block to deliver, and NULL lets `app_next_block`
compute it with `hive.app_block_limit` (`app_registry.sql:323-338`).

`app_next_block` (`app_api.sql:202-226`) takes the contexts compaction gate (since 1.28.10,
`hive.app_enter_contexts_gate()`, `application_loop/loop.sql:284-294`: a shared advisory lock held
until the transaction ends, which hived takes exclusively to compact `hafd.contexts`, `hived_api.sql:1216-1228`),
computes the block limit and calls `hive.app_find_next_block` (`app_api_impl.sql:831-870`; since
1.28.10, at 1.28.6 these steps were the body of `app_next_block`):
1. `app_check_contexts_synchronized` - all contexts must match on their block, `is_attached`, `events_id`, `is_forking` (outside the lite schema) and the loop batch fields, or it raises "Contexts % are not synchronized" (`app_api_impl.sql:840`; `app_api.sql:1016-1058`).
2. **`UPDATE hafd.contexts SET last_active_at = NOW()`** (`app_api_impl.sql:843-845`) - marks the app alive
   so the dead-app detector won't auto-detach it.
3. It registers the contexts' pending custom_json type index requests (since 1.28.10,
   `app_api_impl.sql:847`) and returns NULL for a paused application (since 1.28.8, after 1 s
   with `_wait`; `app_api_impl.sql:849-854`).
4. Reads the sync state, then routes to **`app_next_block_forking_app`** vs
   **`app_next_block_non_forking_app`** (`app_api_impl.sql:861-867`): the forking path runs only when the
   context is forking, not in lite mode, either sync is `LIVE` or pruning is off, and (since 1.28.10)
   `hive.is_instance_ready()` holds or the contexts are attached - otherwise the cheaper non-forking path.

Each call returns the next `(first_block, last_block)` to process, or NULL / `(NULL, NULL)` when
there is nothing to process at that moment: no new block yet; a fork was just rewound
(`app_api_impl.sql:629-641`; part 05, section "The fork switch"); since 1.28.8 the application
is paused or a dependency has not committed the next block; since 1.28.10 a context that consumes
hived's operation stage (`hive.app_attach_staged_operations`) is held back to a 10,000-block chunk
boundary while hived's stager holds the stage and HAF is not `LIVE` (`app_registry.sql:323-338`,
`operation_stage.sql:236-255`).
`hive.app_attach_staged_operations( _context, _first_block, _last_block )` returns a temporary view,
`pg_temp.staged_operations_<context>`, over the operations of every type in that range (`id`, `block_num`,
`trx_in_block`, `op_pos`, `op_type_id`, `custom_json_type_id`, `body_value`, `created_at`), or NULL when a
10,000-block chunk covering the range is missing or cannot be vouched for: the app then reads
`hafd.operations` itself. Read the view in the calling transaction only: its chunks are locked against
their drop until that transaction ends, and the next call drops the view and whatever depends on it. Only
a role that can act as the context's owner may call it, and the call makes the context a consumer of the
stage (`operation_stage.sql:416-510`).
`app_next_iteration` also returns NULL while HAF is not ready (section 4) or once `_limit` is reached
(`application_loop/loop.sql:372-377`), and, without waiting or committing, when the next block of the
batch it is working through is above the irreversible head HAF has written so far
(`application_loop/loop.sql:355`, `:535-540`). The loop just retries. The app reads the range from its
context views and writes to its tables, all in one transaction.

**Waiting for a block** (since 1.28.8; at 1.28.6 the call slept up to 1.5 s instead):
`app_next_iteration` runs `LISTEN haf_new_block; LISTEN haf_new_irreversible;`
(`application_loop/loop.sql:335-336`); hived's `hive.push_block` notifies `haf_new_block`, and
`hive.push_block_lite` and `hive.set_irreversible` notify `haf_new_irreversible`
(`hived_api.sql:90`,`:137`,`:167`,`:213`). With `_wait` and no block, `hive.app_wait_for_new_block`
(since 1.28.10; `app_api_impl.sql:887-904`) waits in `hive.wait_for_new_block( 4000 )` until a notification (then
another 0.25 s) or for 4 s, or sleeps 0.25 s when a block limit applies (dependency progress sends
no notification); per its comment, a notification wakes the wait only once the session's LISTEN is
committed (`wait_for_new_block.sql:1-9`). `_wait => FALSE` returns at once, for drivers that idle on
their own connection until a notification arrives. On a pruning node during replay or P2P sync every
context takes the non-forking path (`app_api_impl.sql:861-867`), which instead polls every 10 ms for
up to 1.5 s and then returns NULL (`app_api_impl.sql:778-822`).

`app_next_iteration` (`application_loop/loop.sql:306-583`) issues COMMITs only when the caller's
transaction already has a transaction id at the call (`application_loop/loop.sql:326`), as in an
eternal `CALL main()` loop: it then commits the previous iteration first, since 1.28.8 also commits
its `last_active_at` heartbeat at once (`application_loop/loop.sql:343-370`), and since 1.28.10
commits before each of its waits (paused 1 s, HAF not ready 0.5 s, dependency-gated 0.25 s, no block;
the short poll on a pruning node during replay or P2P sync stays in the transaction, `app_api_impl.sql:778-783`),
running the block wait it deferred from `app_next_block` after that COMMIT
(`application_loop/loop.sql:493-511`). Called first in the caller's own transaction block, as in the
example, it commits nothing and waits inside that transaction.

---

## 4. The stages state machine

Stages let one app process **fast when behind, carefully when live**.

`hafd.application_stage` (`application_loop/stages.sql:8`):

| Field | Meaning |
|-------|---------|
| `name` | stage name |
| `min_head_block_distance` | minimum distance-to-head at which this stage applies |
| `blocks_limit_in_group` | max blocks returned per iteration in this stage |
| `processing_alarm_threshold` | warn (a `SLOW_PROCESSING` context event) when the time since the previous `app_next_iteration` call reaches it; since 1.28.8 only with `_wait` (`application_loop/loop.sql:428-439`). Inferred from the code and PostgreSQL semantics, not run: the time is measured with `NOW()`, the start time of the transaction the call runs in (`application_loop/loop.sql:313`, `:351-358`); the test `__lead_context_state IS NOT NULL` (`application_loop/loop.sql:434`) holds for a composite only when all its fields are set, while `last_shadow_vacuum_block` stays NULL until the first live-sync shadow vacuum (`application_loop/loop.sql:246-275`), so the alarm cannot fire before that and never on the lite schema |

Built-ins: `hafd.live_stage()` = `('live', 0, 1, '3 seconds')` (`application_loop/stages.sql:15`) -
at head, **one block at a time**; `hafd.wait_for_haf_stage()` = distance `INT_MAX`
(`application_loop/stages.sql:26`) - park until HAF has data. An app supplies an **array** of
stages (`hafd.application_stages`, `application_loop/stages.sql:42`); the example
uses `ARRAY[ hive.stage('MASSIVE',2,100), hafd.live_stage() ]` - i.e. when >= 2 blocks
behind, batch up to 100 blocks; once at head, 1 block per iteration. `hive.stage(name, distance, limit)` defaults
`processing_alarm_threshold` to `'5 seconds'` (`application_loop/stages_functions.sql:124-128`).

While HAF is not ready for the group, `app_next_iteration` parks it in `wait_for_haf` and returns
NULL (after 0.5 s with `_wait`; `application_loop/loop.sql:399-411`); the helpers behind
`app_next_block` wait for the same readiness (`app_api_impl.sql:768`,`:798`). Ready means
`hive.is_instance_ready()`: events exist and, unless pruning is enabled, every index listed for
context 0 in `hafd.indexes_constraints` is created (`app_api_impl.sql:2-23`). Since 1.28.10 a group
whose contexts all opted in with `hive.app_context_set_early_block_processing` (`app_api.sql:927-945`)
is ready as soon as the context-0 indexes with `massive_sync_class = 'keep'` exist, so that per the
function comments it can process irreversible blocks while hived still replays with
`psql-massive-index-policy=keep-monotonic`; the custom setting `hive.index_phase_app_holdback` (unset
by default) can hold such a group back (`app_api_impl.sql:25-50`,`:89-125`).

A context without stages (the `app_create_context` overload without `_stages`) gets
`hive.default_stages()` = `ARRAY[ hive.stage('MASSIVE_PROCESSING', 100, 1000), hafd.live_stage() ]`,
stored with a NOTICE by its first `app_next_iteration` (since 1.28.10; `application_loop/loop.sql:418-423`;
`application_loop/stages_functions.sql:143-152`,`:180-197`). `hive.app_context_set_stages( _contexts, _stages )`
(`application_loop/stages_functions.sql:154-177`) replaces the stages after checking them: unique
names and distances, a live stage present (`application_loop/stages_functions.sql:1-34`).

The chosen stage and batch live in `hafd.application_loop_state` (`application_loop/stages.sql:44`):
`current_stage`, `end_block_range`, `size_of_blocks_batch`, `current_batch_end`,
`last_analyze_distance_to_head_block`, `last_shadow_vacuum_block`. `loop.sql` drives it -
`analyze_stages` picks the stage for the current distance, `is_stages_analyze_required`
re-analyzes when the app falls behind (so a stalled app drops back to MASSIVE), and
`app_next_iteration` returns the next batch (`application_loop/loop.sql:62-90`,`:92-112`,`:306`).
The distance is taken from the lead context's `current_block_num` to a head that depends on the sync
state (`hive.get_current_stage`, `application_loop/stages_functions.sql:82-92`): HAF's irreversible head
(`hafd.hive_state.consistent_block`) when the state is `LIVE`, otherwise an estimated head, the consistent
block plus the seconds since its timestamp divided by 3 (`hive.get_estimated_hive_head_block`,
`application_loop/loop.sql:200-216`), never the newest block HAF has written. The stage with the largest
`min_head_block_distance` not above the distance wins (`application_loop/stages_functions.sql:94-119`); at a
distance of 0 or less, a context already on reversible blocks, it is always the live stage
(`application_loop/stages_functions.sql:38-60`, `application_loop/stages_functions.sql:74-80`). So
while HAF is still catching up, a context that has processed everything HAF holds stays in its massive
stage as long as the estimate puts it that far behind.
Since 1.28.10, when no block is delivered, `hive.update_stages_at_head`
(`application_loop/loop.sql:120-137`) re-selects the stage once HAF is `LIVE` and the lead context
has reached HAF's irreversible head and, when the stage changes, attaches or detaches the contexts
to match. Since 1.28.8 `last_shadow_vacuum_block` is written by `hive.app_perform_maintenance( _contexts )`
(`application_loop/loop.sql:246-280`): in the live stage, outside the lite schema, every 1200 blocks
it VACUUM FULLs the lead context's shadow tables (`hive.vacuum_shadow_table`) and records the lead
context's block; `app_next_iteration` runs it after its first COMMIT, and a driver that owns the
transaction calls it after committing (`application_loop/loop.sql:238-245`,`:343-346`).

> So batch sizing is automatic: the same loop bulk-syncs history and then settles into
> per-block live processing, switching purely on distance to head.

---

## 5. Context lifecycle

| Operation | API | Effect |
|-----------|-----|--------|
| Attach / detach | `app_context_attach` / `app_context_detach` (`app_api.sql:240`,`:324`) | detach rewinds the context to its irreversible block, drops its tables' rewind triggers and gives it irreversible-only views (`context_rewind/rewind_api.sql:201-247`, `app_api.sql:333-343`); attach re-creates its context views (part 04, section "The per-context views") and, for a forking context, the rewind triggers, at the context's current block, which must not be above HAF's irreversible head (`app_api.sql:259-269`,`:281-285`) |
| Set forking mode | `app_context_set_forking` / `app_context_set_non_forking` (`app_api.sql:419`,`:360`) | whether it rewinds on forks; re-attaches the context and, since 1.28.12, rebuilds its views (below) |
| Irreversible head | `app_get_irreversible_block(context)` (`app_api.sql:578`) | the context's irreversible block if it is forking, else the highest block in `hafd.blocks`; the zero-argument overload (`app_api.sql:564`) returns HAF's irreversible head `hafd.hive_state.consistent_block` (since 1.28.10, 0 while that table has no row) |
| Reset / remove | `app_reset_data` / `app_remove_context` (`app_api.sql:109`,`:85`) | wipe / delete (`app_reset_data(name)` removes the context if it exists, then runs `DROP SCHEMA IF EXISTS <name> CASCADE` on the schema named like the context, whether or not that is the context's own schema, `app_api.sql:116-120`); since 1.28.8 removing a context also takes it out of its registered application, unregistering the application when it was its last context (`context_rewind/rewind_api.sql:118`, `app_registry.sql:360-393`) |

**Switching the forking mode rebuilds the context's views** (since 1.28.12). Each `hive.create_*_view` adds its
reversible part only if the context is forking when the view is built (`blocks_views_for_contexts.sql:221`, `:393`,
`blocks_views_for_contexts.sql:606`). Both switch functions detach and re-attach the context through the internal `hive.context_detach` /
`hive.context_attach`, which touch no view, and end with `hive.create_context_views` (`app_api.sql:399-401`,
`app_api.sql:461-464`; `blocks_views_for_contexts.sql:1199-1220`), as context creation and `app_context_attach` do
(`app_api.sql:9`, `:284`); `app_context_detach` builds irreversible-only views instead (`:333-343`). Replacing a view
takes an `ACCESS EXCLUSIVE` lock on it until the caller's transaction ends, and queries on the views wait for it:
commit soon after the switch (`src/hive_fork_manager/Readme.md:1356-1358`, `src/hive_fork_manager/Readme.md:1370-1372`). When every context of the
call already has the requested mode, both functions return without doing anything (`app_api.sql:367-370`, `:430-433`).

At 1.28.11 both functions left the views as they were built: a context switched to forking showed no reversible block,
so a block the app processed while it was still reversible looked empty, with no error. An update to 1.28.12 does not
repair such a context (it rebuilds only views of an outdated shape, `update.sql:601-645`), nor does a second call of
the switch: `app_context_detach` + `app_context_attach` rebuild the views, and the blocks the app recorded as empty
need processing again.

**Massive-sync pattern** (`app_api.sql:32-33`): an app may **detach** its context, bulk-load
history with direct inserts (no per-block fork overhead), then **re-attach** at the last
synced block and continue live. This is why a context starts pre-genesis and tracks its own
block cursor.

**Dead-app auto-detach**: because `app_next_block` and `app_next_iteration` stamp
`last_active_at`, an app that stops calling them is detected and auto-detached
(`hive.proc_perform_dead_app_contexts_auto_detach`, `hived_api.sql:1092`: it detaches attached
contexts not stamped for 4 hours by default and does nothing until `hive.is_instance_ready()`
holds, `hived_api.sql:1102-1105`), so a dead app's reversible data and triggers don't pin the
whole database. HAF's SQL does not schedule the procedure itself: the HAF Docker image's
entrypoint registers a pg_cron job that calls it every 30 minutes (`docker/cron_jobs.sql:2`,
loaded by `enable_pg_cron`, `docker/docker_entrypoint.sh:167-174`, run at start, `:205`); a
database set up without that job needs its own schedule. The CI job `dead_app_auto_detach`
tests it.

---

## 6. Reading block data

Within a returned range, the app queries its context's **auto-views**
(`{context_schema}.{blocks|transactions|operations|...}_view`, part 02) - which transparently
merge reversible + irreversible rows for that context's fork position (forking context; part 04,
section "The per-context views") - and writes results
to its registered tables. The example reads `applications.blocks_view` (`hive_fork_app.py:29`).
View internals and the per-operation data are part 04.

---

## 7. Notable findings

1. **One loop, auto-scaling batches.** Stages turn distance-to-head into batch size; the
   same code path does massive history sync and live per-block processing
   (`stages.sql`, `loop.sql`).
2. **`app_next_block` and `app_next_iteration` are the heartbeat.** Both return work and stamp
   `last_active_at` (`app_api_impl.sql:843-845`, `application_loop/loop.sql:357-359`); not calling
   them is how HAF knows an app died.
3. **Forking vs non-forking is chosen per call** (`app_api_impl.sql:861-867`) - a non-forking or
   lite-mode context skips the fork machinery entirely (cheaper, no rewind); since 1.28.10 a
   detached forking group also takes the non-forking path while HAF is not ready.
4. **Detach-massive-sync-reattach** is the supported fast-bootstrap path for a new app, and
   the reason contexts start pre-genesis.
5. **`(NULL, NULL)` means "nothing to process yet"**, not an error - for example no new block, a
   fork rewind, or since 1.28.8 a paused or dependency-gated application (all cases: section 3);
   the loop simply retries. With `_wait` (the default) a live app spends the time between
   3-second blocks waiting inside the call for hived's notification (4 s timeout).

---

## 8. Code References

| Topic | File:line |
|-------|-----------|
| app_create_context (+ stages overload) | `app_api.sql:15-48`,`:50` |
| app_next_block / app_find_next_block (forking/non-forking routing) | `app_api.sql:202-226`; `app_api_impl.sql:831-870`,`:861-867` |
| last_active_at stamp | `app_api_impl.sql:843-845`; `application_loop/loop.sql:357-359` |
| waiting for a block (LISTEN / NOTIFY) | `app_api_impl.sql:887-904`; `application_loop/loop.sql:335-336`; `hived_api.sql:90`,`:213` |
| app_next_iteration + loop logic | `application_loop/loop.sql:306-583` (`analyze_stages` `:62-90`, `update_stages_at_head` `:120-137`, `get_current_stage_name` `:218-235`, `app_perform_maintenance` `:246-280`) |
| application_stage + built-in stages | `application_loop/stages.sql:8`,`:15`,`:26` |
| application_stages / application_loop_state | `application_loop/stages.sql:42`,`:44` |
| default stages / app_context_set_stages | `application_loop/stages_functions.sql:143-197` |
| application registry (register, dependency, pause, block limit) | `app_registry.sql:16-76`,`:172-211`,`:230-272`,`:288-338`; `applications.sql:21-51` |
| attach / detach / forking mode | `app_api.sql:240`,`:324`,`:419`,`:360` |
| Example app (setup + loop) | `doc/examples/hive_fork_app.py:53-93` (stages at `:59`) |

---

## 9. Open Questions (for later parts / zoom)

- **`app_next_iteration` internals** - the exact stage-analysis / batch-end arithmetic in
  `loop.sql` (`analyze_stages`, `app_next_iteration`) is a zoom candidate.
- **The context views** (`blocks_view`/`operations_view`/...) and the per-operation/column
  data they expose - part 04.
- **What "forking path" does on a fork** (`app_next_block_forking_app` -> rewind) - part 05.
- **Non-SQL app tooling** - the in-repo Python helpers are `src/applications/utils/` (an abstract
  app class over `hive.app_next_block` with context detach / attach, `src/applications/utils/haf_base.py:35`,
  and the SQL it runs), used by the example apps in `doc/applications/`; since 1.28.10 they read the
  current block with `hive.app_get_current_block_num` (`src/applications/utils/haf_sql.py:22`), and
  they still call `hive.app_context_detached_save_block_num` / `hive.app_context_detached_get_block_num`
  (`src/applications/utils/haf_sql.py:19-20`), which `src/hive_fork_manager/` does not define. The
  Readme names a reference driver, `haf_app_driver.py`, shipped with the `psql` client image
  (`src/hive_fork_manager/Readme.md:208`); no such file is in the HAF tree. Whether a supported app
  SDK exists outside HAF is open.
