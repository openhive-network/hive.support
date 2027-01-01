# HAF Part 05 - Forks & Reversibility

**Anchor:** HAF `1.28.12` (`8fde41c10a`).
**Scope:** the mechanism that makes HAF apps fork-safe - the shadow-table undo log, the
triggers that fill it, and the `back_from_fork` rewind that reverts an app's derived data
when `hived` switches forks. The registry rows (`registered_tables`, `triggers`) are part
02; the forking-vs-non-forking app choice is part 03; the reversible/irreversible block
tables and views are part 02/04.

Paths relative to `src/hive_fork_manager/context_rewind/`; `context_rewind/...` paths and the
files outside that folder (`app_api_impl.sql`, `hived_api.sql`, `forks.sql`, `events_queue.sql`)
are relative to `src/hive_fork_manager/`.

---

## 1. The problem and the approach

A HAF app derives its own tables from block data. When `hived` switches forks, the blocks
the app already processed on the losing branch are gone - and so must be the app's derived
rows for them. HAF solves this generically with a **per-table undo log**: every change an
app makes is recorded, and on a fork the changes since the fork point are **replayed in
reverse**. The app writes no fork logic - it just processes blocks forward and HAF rewinds
when needed.

This applies only to **forking** contexts (part 03); non-forking / lite contexts get no
capture triggers and are never rewound (in the full schema their tables still get shadow
tables and revert functions; section 2).

---

## 2. Registration: shadow table + triggers + revert functions

`app_register_table` (part 03) adds a `hive_rowid` column (outside the lite schema,
`app_api.sql:533-540`) and makes the table inherit the
context's base table `<schema>.<context>` (`app_api.sql:521-550`); DDL event triggers on
`CREATE TABLE` and `ALTER TABLE` then run `hive.register_table` for every table that inherits a
context's base table (`context_rewind/event_triggers.sql:77-117`, `:188-209`, `:212-224`), so a
`CREATE TABLE ... INHERITS (<schema>.<context>)` is registered with no `app_register_table` call.
A table with a foreign key that is not `DEFERRABLE` is refused, for every context and in the lite
schema too (`register_table.sql:229`, `event_triggers.sql:16-31`), as a rewind defers all constraints
(`rewind_api.sql:179`).
`hive.register_table` wires three things per app table (`register_table.sql`, `triggers.sql`) in
the full schema; the lite schema creates none of them (`register_table.sql:233-271`):

### Shadow table (the undo log) - `create_shadow_table`

`CREATE TABLE hafd.<shadow> AS TABLE <origin> WITH NO DATA` (same columns, no rows copied;
`WITH NO DATA` since 1.28.8), then augmented (`register_table.sql:123-126`) with:

| Added column | Meaning |
|--------------|---------|
| `hive_block_num INTEGER` | block at which the change happened |
| `hive_operation_type hafd.trigger_operation` | `INSERT` / `DELETE` / `UPDATE` |
| `hive_operation_id BIGSERIAL PRIMARY KEY` | monotonic change sequence (the undo order) |
| (`hive_rowid`) | identifies the affected origin row |

So each shadow row is "to undo change N at block B on this table, do the inverse using
these old/new column values".

With the full schema, adding, dropping or retyping a column of a registered table fails while its
shadow table holds rows ("Cannot edit structure of registered tables when some rows are not
rewinded"; a detach empties it, section 3); otherwise the shadow table is recreated with the new
columns. `hive_rowid` cannot be dropped (`event_triggers.sql:123-159`; the kinds of `ALTER TABLE`
that count: `src/hive_fork_manager/shared_lib/utilities.cpp:868-889`).
With the lite schema (`hive.enable_lite_schema()`) such a change always fails, with the PostgreSQL error
"zero-length delimited identifier": the shadow table's name is stored as an empty text
(`register_table.sql:233-240`), and the check looks into that table (`event_triggers.sql:127`; tried at
1.28.12). There, change the table before it is registered.

### Triggers - `create_triggers`

**Statement-level triggers, the three `AFTER` ones with transition tables**
(`triggers.sql:23`, `triggers.sql:34`, `triggers.sql:45`, `triggers.sql:56`):

- `AFTER INSERT ... REFERENCING NEW TABLE AS NEW_TABLE FOR EACH STATEMENT`
- `AFTER DELETE ... REFERENCING OLD TABLE AS OLD_TABLE FOR EACH STATEMENT`
- `AFTER UPDATE ... REFERENCING OLD TABLE AS OLD_TABLE FOR EACH STATEMENT`
- `BEFORE TRUNCATE ... FOR EACH STATEMENT`

Statement-level + transition tables means HAF records **all rows changed by a statement in
one shot** (not per-row), recording the data needed to undo it (the inserted rows for an
INSERT, the OLD rows for DELETE/UPDATE) into the shadow with the current block + op type.

`hive.register_table` creates the shadow table, the revert functions and these trigger
functions for every table it registers in the full schema, whatever the context's forking mode
(`register_table.sql:285`, `register_table.sql:321-451`), but installs the triggers only when
the context is attached and (since 1.28.10) forking (`register_table.sql:453-456`); a table
registered before 1.28.10 on an attached non-forking context got the triggers then, and they
stay until the context's next detach (inferred: no update step drops them).
`hive.attach_table` installs them on attach only for a forking context
(`detach_table.sql:98-101`); `hive.detach_table` drops them on detach and refuses while the
shadow table still holds rows (`detach_table.sql:60-66`).

### Revert functions - `create_revert_functions`

Three per table (`register_table.sql`): `hafd.<schema>_<table>_revert_insert(row_id)`
(delete the inserted row), `_revert_delete(operation_id)` (re-insert the deleted row from
the shadow), `_revert_update(operation_id, row_id)` (restore old values from the shadow).

---

## 3. The fork switch: `back_from_fork`

When `hived` switches forks outside lite mode it notifies HAF, which records a `hafd.fork`
row (`block_num` = head after reverting the fork's blocks; part 02) and enqueues a
`BACK_FROM_FORK` event (`hafd.events_queue`, part 02; `hived_api.sql:50-55`). In lite mode
hived connects no fork handler (`livesync_data_dumper.cpp:107-110`): a fork during lite live
sync only drops hived's cached reversible data (`indexation_state.cpp:709-727`), and at start
`hive.connect` deletes the rows above the block hived starts from (blocks with their
transactions, signatures, operations, account operations and applied hardforks) and sets
`hafd.accounts.block_num` to NULL above it (`hived_api.sql:717-735`). The lite branch of
`hive.back_from_fork` does the same (`hived_api.sql:33-48`), but nothing calls that function in
lite mode at 1.28.12 (`hive.connect` calls it only outside lite mode, `hived_api.sql:758`).
When a forking app's context
consumes that event (the forking path of `app_next_block`, part 03),
`context_back_from_fork(context, block_num_before_fork)` (`rewind_api.sql`) runs
`hive.back_from_fork_one_table(...)` for each registered table.

The replay (`back_from_fork.sql`, `back_from_fork_one_table`):

```sql
FOR st IN (... shadow ... WHERE hive_block_num > <block_num_before_fork>
                          ORDER BY hive_operation_id DESC)   -- newest change first
  CASE st.hive_operation_type
    WHEN 'INSERT' THEN ..._revert_insert(st.hive_rowid)
    WHEN 'DELETE' THEN ..._revert_delete(st.hive_operation_id)
    WHEN 'UPDATE' THEN ..._revert_update(st.hive_operation_id, st.hive_rowid)
  END;
DELETE FROM hafd.<shadow> WHERE hive_block_num > <block_num_before_fork>;
```

So: undo every change after the fork point **in reverse order** (`ORDER BY
hive_operation_id DESC`), then clear those undo records. The app's tables get their
pre-fork column values back (sequences such as `hive_rowid` are not rewound), and processing
resumes on the new branch.

Detaching a forking context (`app_context_detach`, part 03) runs the same rewind:
`hive.context_detach` calls `context_back_from_fork` down to the context's irreversible block,
deletes the remaining undo records and drops the triggers (`rewind_api.sql:223-235`).

---

## 4. Irreversibility: promotion + shadow GC

The undo log only needs to cover the **reversible** range - you can never fork below an
irreversible block. So:

- When a block becomes irreversible, its reversible rows are moved into the irreversible
  tables (part 02), and
- `hive.remove_obsolete_operations(shadow_table_name, irreversible_block)` (`irreversible.sql:14-18`)
  **drops the shadow undo records** at/below the irreversible block. Outside the lite schema each
  context runs it on its registered tables whenever the app's `app_next_block` call sets the
  context's irreversible block (`hive.update_irreversible`, `app_api_impl.sql:405-462`, through
  `hive.context_set_irreversible_block`, `rewind_api.sql:320-327`) and when it detaches
  (`rewind_api.sql:225-231`). Since 1.28.8 it then also `TRUNCATE`s the shadow table when no
  row is left, its file is larger than 1 MiB and the caller may truncate it
  (`irreversible.sql:41-52`).

This bounds the undo log's rows to the reversible window (~the last-irreversible distance),
keeping it small; the `TRUNCATE` (since 1.28.8) also returns the disk space of an emptied,
oversized shadow table.

---

## 5. Forking vs non-forking

A **non-forking** (or lite) context gets no capture triggers and is never
rewound (part 03) - cheaper, but the app must either tolerate forks itself or process only
irreversible data. In the full schema its registered tables still get shadow tables and revert
functions, which no trigger fills (section 2); the lite schema creates none.
`app_next_block` picks the forking path (through `hive.app_find_next_block`) only when the
contexts are forking, HAF is not in lite mode, HAF is live or pruning is off and, since 1.28.10,
the instance is ready (`hive.is_instance_ready()`) or the contexts are attached (part 03,
section "The consume loop"; `app_api_impl.sql:861-867`); otherwise the non-forking path. So an
app opts into automatic rewind by being a forking context.

---

## 6. Notable findings

1. **Generic per-table undo log.** Any app table whose foreign keys are `DEFERRABLE` (section 2)
   becomes fork-safe by registration - the
   shadow table + statement triggers record an undo log; no app-specific fork code.
2. **Statement-level triggers + transition tables** make capture cheap (one record op per
   statement, not per row) - important for statements that change many rows. Multi-block
   batches reach the triggers only where an app keeps a forking context attached while it
   catches up (`app_next_block` then gives it whole irreversible ranges,
   `app_api_impl.sql:686-707`): `hive.app_next_iteration` keeps a context detached, so
   without capture triggers, until all its contexts are in the live stage and the instance is
   ready (`application_loop/loop.sql:159-181`).
3. **Reverse replay by `hive_operation_id DESC`** is the whole rewind; correctness comes from
   undoing changes newest-first down to the fork point.
4. **The undo log is self-trimming** - `remove_obsolete_operations` drops irreversible
   entries, so the shadow tables' rows stay bounded to the reversible window; since 1.28.8 it
   also truncates an emptied shadow table whose file is over 1 MiB (section 4).
5. **Rewind is event-driven** - a `BACK_FROM_FORK` event in the queue is what triggers a
   context's fork rewind, so each app rewinds when it reaches that event, independently (a
   detach also rewinds the context to its irreversible block, section 3).
6. **Opt-in cost** - only forking contexts pay for capture triggers and undo records (in the
   full schema a non-forking context's tables still get shadow tables, which no trigger fills);
   analytics apps over irreversible data can skip it entirely.

---

## 7. Code References

| Topic | File:line |
|-------|-----------|
| Shadow table DDL | `context_rewind/register_table.sql:123-126` (`create_shadow_table`) |
| Revert functions | `context_rewind/register_table.sql` (`create_revert_functions`, `*_revert_insert/delete/update`) |
| Capture triggers (statement-level) | `context_rewind/triggers.sql:23`, `context_rewind/triggers.sql:34`, `context_rewind/triggers.sql:45`, `context_rewind/triggers.sql:56` (`create_triggers`); installed at `context_rewind/register_table.sql:453-456`, `context_rewind/detach_table.sql:98-101` |
| Rewind replay | `context_rewind/back_from_fork.sql` (`back_from_fork_one_table`; revert dispatch + `ORDER BY hive_operation_id DESC` + shadow cleanup) |
| Per-row revert ops | per-table `hafd.<schema>_<table>_revert_insert` / `_revert_delete` / `_revert_update`, created by `create_revert_functions` (`context_rewind/register_table.sql:1-72`); the generic `hive.revert_*` in `context_rewind/back_from_fork.sql` have no caller |
| Shadow GC at irreversible | `context_rewind/irreversible.sql:1-55` (`remove_obsolete_operations`; `TRUNCATE` at `context_rewind/irreversible.sql:41-52`) |
| Context rewind API | `context_rewind/rewind_api.sql` (`context_back_from_fork`, `context_detach`, ...) |
| fork table / BACK_FROM_FORK event | `forks.sql:1`; `events_queue.sql` (part 02) |

---

## 8. Open Questions (for later parts / zoom)

- **`hafd.trigger_operation`** and the exact trigger procedure bodies (how OLD/NEW transition
  rows are written into the shadow) - a zoom candidate.
- **State-provider rewind** - whether `accounts`/`metadata` (part 04) use the same
  shadow mechanism or a dedicated path.
- **Multi-table ordering** - whether cross-table referential consistency during rewind needs
  a global order (vs per-table `hive_operation_id`).
- **`detach_table` / `event_triggers.sql`** - the DDL-event handling that keeps the registry
  consistent when apps alter tables.
- **Interaction with massive-sync** - how the undo log behaves when reindex flushes mark data
  implicitly irreversible (part 06).
