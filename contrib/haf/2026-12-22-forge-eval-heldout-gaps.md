# Held-out eval items the HAF KB cannot answer (three additions)

- **Topic**: haf
- **Type**: addition
- **Affects**: research/haf/findings/03-app-development.md (4. The stages state machine; the operation stage),
  research/haf/findings/06-indexing-internals.md or 01-architecture-dataflow.md (sync states and their options),
  reference/haf/apps.md, reference/haf/internals.md; evals/haf.json
- **Source**: the evidence lines of each eval item below, at the anchor 1.28.11 (`a3da4ba931`)

## Description

The 2026-12-22 HAF eval run measured the KB on 10 new held-out items written from the 1.28.11 source
without the KB. On these three an agent reading only the KB could not answer, because the KB does not
state the fact (checked by grepping the KB); the answers are in the items, verified in source and
audited. Add each fact to the part that owns the area, with its citation; the item stays in the set so
the addition is measured.

- **HAF-E022**: My HAF node is not live yet and my context, with stages MASSIVE(100, 1000) plus live, is within a few blocks of the newest block HAF has written. Will it switch to the live stage now?
  Fact (the part the KB lacks): the distance that selects a stage is measured from the context's
  `current_block_num` to an estimated head block, HAF's consistent block plus the seconds elapsed since
  that block's timestamp divided by 3 (`hive.get_estimated_hive_head_block`), not to the newest block HAF
  has stored; the stage with the largest `min_head_block_distance` not above that distance is chosen.
  Source: src/hive_fork_manager/application_loop/loop.sql:200-216, src/hive_fork_manager/application_loop/stages_functions.sql:82-119
- **HAF-E025**: After every restart my HAF node enters P2P sync before it goes live. Is that expected, and what do psql-livesync-threshold's unit and default change about it?
  Fact (the part the KB lacks): every start sets `hafd.hive_state.state` to START; at the first block of a
  start without replay HAF goes straight to LIVE only if the head block is younger than
  `psql-livesync-threshold` * 3 s (or hived has already signalled the end of syncing), otherwise it
  enters P2P and goes LIVE at hived's end-of-syncing signal; the option counts 3-second block intervals
  and defaults to 0.
  Source: src/sql_serializer/sql_serializer.cpp:1068, src/sql_serializer/indexation_state.cpp:306-355
- **HAF-E027**: In my app's massive-sync loop I call hive.app_attach_staged_operations(ctx, first, last). What does it return, how long may I use the result, and what must the loop do when the range is not staged?
  Fact (the part the KB lacks): it returns a temporary view `pg_temp.staged_operations_<context>` over the
  operations of blocks first..last, to be read only in the calling transaction, or NULL when a
  10,000-block chunk covering the range is missing or cannot be vouched for (then the app reads
  `hafd.operations` itself); the call also makes the context a consumer of the stage until it enters
  its live stage.
  Source: src/hive_fork_manager/operation_stage.sql:414-508

## Evidence

The source lines listed per item (verified at the anchor by the item's writer, an independent content
auditor and the run's two graders; re-read by the maintainer for this note where the run's adjudication
needed it: `loop.sql:200-212`, `stages_functions.sql:102-119`, `sql_serializer.cpp:1068`,
`indexation_state.cpp:352-355`).
