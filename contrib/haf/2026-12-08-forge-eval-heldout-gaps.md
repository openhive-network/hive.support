# Held-out eval items the HAF KB cannot answer (five additions)

- **Topic**: haf
- **Type**: addition
- **Affects**: reference/haf/ and research/haf/findings/ (the parts named per item); evals/haf.json
- **Source**: the evidence lines of each eval item below, at the topic's anchor

## Description

The 2026-12-08 evals v2 run measured the KB on held-out items written from the source without the KB.
On these items an agent reading only the KB could not answer, because the KB does not state the fact
(each was checked by grepping the KB); the answers are in the items, verified in source and audited.
Add each fact to the part that owns the area, with its citation; the item stays in the set so the
addition is measured.

- **HAF-E010**: I run the HAF sql_serializer with both psql-track-account-range and psql-track-operations set. Is an operation stored when it matches either filter, and what happens to blocks, transactions and accounts that have no matching operation?
  Fact: The filters are combined with AND: an operation is stored only if its type passes psql-track-operations (and psql-track-body-operations, if set) and at least one account it impacts lies in a tracked account range. Every block is still written to hafd.blocks and every account to hafd.accounts, but a transaction is written only if at least one of its operations was stored.
  Source: src/sql_serializer/blockchain_data_filter.cpp:10-31, src/sql_serializer/filter_collector.cpp:9-39, src/sql_serializer/accounts_collector.cpp:85-122, src/sql_serializer/accounts_collector.cpp:156-172, src/sql_serializer/sql_serializer.cpp:728-763, src/sql_serializer/sql_serializer.cpp:777-810, src/sql_serializer/sql_serializer.cpp:844-854, src/sql_serializer/sql_serializer.cpp:969-972, src/sql_serializer/sql_serializer.cpp:1023-1028, tests/integration/replay/patterns/accounts_operations_filtered/config.ini:36-41, tests/integration/replay/patterns/accounts_operations_filtered/haf_rows_count.json:1-10, tests/integration/replay/patterns/accounts_filtered/haf_rows_count.json:1-10, tests/integration/replay/patterns/operations_filtered/haf_rows_count.json:1-10
- **HAF-E011**: With HAF account and operation filters enabled, can I treat account_op_seq_no in account_operations as a gap-free 0..N-1 numbering of the rows stored for each account?
  Fact: No. account_op_seq_no comes from a per-account counter that starts at 0 and is incremented for every operation impacting the account, whether or not a row is written; with filters a row is written only for a tracked account and an accepted operation, so the stored values keep the unfiltered numbering and can have gaps.
  Source: src/sql_serializer/include/hive/plugins/sql_serializer/sql_serializer_objects.hpp:279-284, src/sql_serializer/accounts_collector.cpp:124-149, src/sql_serializer/accounts_collector.cpp:164-167, src/sql_serializer/include/hive/plugins/sql_serializer/accounts_collector.h:14-24, src/sql_serializer/include/hive/plugins/sql_serializer/accounts_collector.h:49-79, src/sql_serializer/sql_serializer.cpp:728-729, src/hive_fork_manager/irreversible_blocks.sql:138-148
- **HAF-E014**: When defining stages for hive.app_next_iteration, what exactly is the built-in live stage, and what processing-alarm threshold does a stage created with hive.stage() get if I do not pass one?
  Fact: hafd.live_stage() (also available as hive.live_stage()) is the stage ('live', min_head_block_distance 0, blocks_limit_in_group 1, processing_alarm_threshold '3 seconds'), so live processing advances one block per iteration. hive.stage(name, distance, limit) defaults processing_alarm_threshold to '5 seconds'.
  Source: src/hive_fork_manager/application_loop/stages.sql:4-24, src/hive_fork_manager/types/operation/compatibility_with_old_haf_apps.sql:9-18, src/hive_fork_manager/application_loop/stages_functions.sql:124-142, src/hive_fork_manager/application_loop/loop.sql:62-72, src/hive_fork_manager/application_loop/loop.sql:229-237, src/hive_fork_manager/application_loop/loop.sql:260-268, src/hive_fork_manager/application_loop/contexts_log.sql:3-23, src/hive_fork_manager/application_loop/contexts_log_api.sql:44-63
- **HAF-E015**: In HAF 1.28.6, which columns of hafd.operations and of the operations views hold an operation's content, what JSON shape do they have, and is there still a binary operation body column?
  Fact: hafd.operations stores the operation in body_value (JSONB), which holds only the operation's value object; the operations views add body = {"type": <hafd.operation_types name without the 'hive::protocol::' prefix>, "value": body_value} next to body_value and custom_json_type_id. There is no binary body column, and block_num is not stored but computed in the views from the 64-bit id with hafd.operation_id_to_block_num(id).
  Source: src/hive_fork_manager/irreversible_blocks.sql:100-109, src/sql_serializer/tables_descriptions.cpp:84-101, src/hive_fork_manager/blocks_views_for_contexts.sql:537-546, src/hive_fork_manager/blocks_views_for_contexts.sql:663-676, src/hive_fork_manager/block_views_for_head_block.sql:229-238
- **HAF-E016**: I synced a HAF database with psql-prune-blocks=10000 and now want full history. Can I restart hived on the same database with pruning switched off (psql-prune-blocks=0)?
  Fact: No. At startup the sql_serializer passes the psql-prune-blocks value to hive.connect, whose assertion rejects a value of 0 when the database is already marked as pruned (hafd.hive_state.pruning > 0), stating that it cannot initialize as non-pruned because the existing database is pruned (drop/recreate the database or run in pruned mode). The pruned rows were deleted (blocks, transactions, operations and account_operations of blocks at least psql-prune-blocks below the slowest context's current block, or below the newest block when no context exists), so full history needs a new database and a full sync.
  Source: src/sql_serializer/sql_serializer.cpp:976, src/sql_serializer/sql_serializer.cpp:1010, src/sql_serializer/sql_serializer.cpp:559-578, src/hive_fork_manager/hived_api.sql:469-480, src/hive_fork_manager/hived_api.sql:551-561, src/hive_fork_manager/pruning/prune_irreversible_blocks.sql:1-13, src/hive_fork_manager/pruning/prune_irreversible_blocks.sql:44-116

## Evidence

The source lines listed per item (verified at the anchor by the item's writer, an independent
content auditor and the run's two graders).
