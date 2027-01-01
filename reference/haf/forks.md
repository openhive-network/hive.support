# HAF Reference - Forks & Reversibility

How HAF reverts an app's derived data on a fork switch, with no app-side fork code. Deep
detail: `findings/05-forks-reversibility.md`. Paths relative to
`src/hive_fork_manager/context_rewind/`; `hived_api.sql` and `app_api.sql` are in `src/hive_fork_manager/`.

Applies only to **forking** contexts: non-forking/lite contexts get no capture triggers
(since 1.28.10 also when a table is registered while the context is attached) and are never
rewound; in the full schema their tables still get the shadow table and revert functions below
(the lite schema creates none of it, `register_table.sql:233-271`).

## The undo log (set up at `app_register_table`)

`app_register_table` adds a `hive_rowid` column (outside the lite schema) and makes the table
inherit the context's base table; DDL event triggers then run `hive.register_table` for every table that inherits it, so a
`CREATE TABLE ... INHERITS (<schema>.<context>)` is registered too, without that call
(`app_api.sql:521-550`; `event_triggers.sql:188-224`; `findings/05-forks-reversibility.md`,
section "2. Registration: shadow table + triggers + revert functions"). Per registered table, HAF
creates:

| Thing | What | File |
|-------|------|------|
| **Shadow table** | `CREATE TABLE hafd.<shadow> AS TABLE <origin> WITH NO DATA` (since 1.28.8; no rows copied) + `hive_block_num` + `hive_operation_type` + `hive_operation_id` (bigserial) | `register_table.sql:123-126` (`create_shadow_table`, `register_table.sql:105`) |
| **Capture triggers** | statement-level `AFTER INSERT/UPDATE/DELETE` using transition tables (`NEW/OLD TABLE`) + `BEFORE TRUNCATE`; installed only on an attached forking context (`register_table` checks the forking mode since 1.28.10) | `triggers.sql:23`, `triggers.sql:34`, `triggers.sql:45`, `triggers.sql:56`; installed at `register_table.sql:453-456`, `detach_table.sql:98-101` |
| **Revert functions** | `<schema>_<table>_revert_insert/_delete/_update` | `register_table.sql` (`create_revert_functions`) |

As the app modifies its tables, the triggers batch-record each change (block + op type +
old/new data) into the shadow table.

A table with a foreign key that is not `DEFERRABLE` is refused, for every context and in the lite
schema too (`register_table.sql:229`, `event_triggers.sql:16-31`). Later, in the full schema, adding,
dropping or retyping a column of a registered table fails while its shadow table holds rows (detach
the context first, which empties it), and `hive_rowid` cannot be dropped (`event_triggers.sql:127-143`).

## The rewind (`back_from_fork.sql`)

1. hived switches forks -> outside lite mode `hive.back_from_fork` records a `hafd.fork` row
   (`block_num` = `block_num_before_fork`) + enqueues a `BACK_FROM_FORK` event whose
   `block_num` is that row's id (`hived_api.sql:50-55`).
2. The forking context consumes that event -> `context_back_from_fork(ctx, block_num_before_fork)`
   (`rewind_api.sql`) -> `back_from_fork_one_table(...)` per registered table.
3. Replay the shadow **in reverse**:
   ```sql
   FOR st IN (shadow WHERE hive_block_num > block_num_before_fork
                     ORDER BY hive_operation_id DESC)
     CASE st.hive_operation_type
       WHEN 'INSERT' THEN ..._revert_insert(st.hive_rowid)      -- delete it
       WHEN 'DELETE' THEN ..._revert_delete(st.hive_operation_id) -- re-insert from shadow
       WHEN 'UPDATE' THEN ..._revert_update(...)                  -- restore old values
   DELETE FROM shadow WHERE hive_block_num > block_num_before_fork;
   ```
   The app's tables get their pre-fork rows back (sequences, such as the one behind
   `hive_rowid`, are not rewound; `register_table.sql:301-306`); processing resumes on the new
   branch.

Detaching a forking context (`app_context_detach`) runs the same rewind down to the context's
irreversible block, then deletes the remaining undo records and drops the triggers
(`rewind_api.sql:223-235`).

## Bounding the log

You can never fork below an irreversible block, so when a block becomes irreversible:
- its reversible rows move to the irreversible tables (when hived deletes the reversible rows:
  `findings/02-fork-manager-schema.md`, section
  "Core data tables: the irreversible / reversible split"), and
- `remove_obsolete_operations(shadow, irreversible_block)` (`irreversible.sql:1-55`) drops the
  shadow undo records at/below it; outside the lite schema each context runs it whenever its
  app's `app_next_block` call sets the context's irreversible block (`rewind_api.sql:320-327`)
  and on detach. Since 1.28.8 it then also `TRUNCATE`s the shadow table when no row is left,
  its file is larger than 1 MiB and the caller may truncate it (`irreversible.sql:41-52`).

So the undo log's rows stay bounded to the reversible window (~last-irreversible distance); the
`TRUNCATE` also gives the disk space of an emptied, oversized shadow table back.

## Why it matters

- **Generic** - any app table whose foreign keys are `DEFERRABLE` becomes fork-safe by registration;
  zero app fork code.
- **Cheap capture** - statement-level triggers + transition tables record once per statement,
  not per row (matters for statements that change many rows; `hive.app_next_iteration` keeps a
  context detached, so without triggers, until its live stage and a ready instance: `findings/05-forks-reversibility.md`,
  section "6. Notable findings").
- **Event-driven** - each forking context runs its fork rewind independently when it reaches the
  `BACK_FROM_FORK` event (a detach also rewinds it to its irreversible block).
