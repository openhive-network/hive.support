# Held-out eval items the hive-core KB cannot answer (two additions)

- **Topic**: hive-core
- **Type**: addition
- **Affects**: research/hive-core/findings/10-api-layer.md (database_api, account_history_api), reference/api.md; evals/hive-core.json
- **Source**: the evidence lines of each eval item below, at the anchor 1.28.11 (`523aafd5cd`)

## Description

The 2026-12-22 eval run measured the KB on 14 new held-out items written from the 1.28.11 source without
the KB. On these two an agent reading only the KB could not answer, because the KB does not state the
fact (checked by grepping the KB); the answers are in the items, verified in source and audited. Add
each fact to the part that owns the area, with its citation; the item stays in the set so the addition
is measured.

- **HC-E032**: If I call database_api.list_accounts with only start and order and leave out limit, how many accounts do I get back? And what does database_api.find_accounts do with names that do not exist?
  Fact (the part the KB lacks): `find_accounts` takes 1 to 1000 names ("list of accounts to find not
  filled or too big" otherwise) and silently leaves out names that do not exist, so the result can be
  shorter than the request and has no null entries.
  Source: libraries/plugins/apis/database_api/database_api_accounts.cpp:240-254
- **HC-E033**: I only want producer_reward operations. What filter value do I pass to account_history_api.get_account_history and what to account_history_api.enum_virtual_ops, and what are the limits on each call's limit parameter?
  Fact (the part the KB lacks): `enum_virtual_ops` takes one 64-bit `filter` whose bits number the
  virtual operations only, in their own order (`enum_vops_filter`: fill_convert_request_operation =
  0x1, author_reward_operation = 0x2, ..., producer_reward_operation = 0x4000), not the operation-id
  layout of `get_account_history`'s `operation_filter_low`/`_high` (where producer_reward_operation,
  operation 64, is `operation_filter_high` = 0x1). The doc comment on `enum_virtual_ops_args`
  (`account_history_api.hpp:259`) says the bit equals the position in `hive::protocol::operation`,
  which does not match the enum the filter is checked against.
  Source: libraries/plugins/apis/account_history_api/include/hive/plugins/account_history_api/account_history_api.hpp:206-222, libraries/plugins/apis/account_history_api/include/hive/plugins/account_history_api/account_history_api.hpp:259, libraries/plugins/apis/account_history_api/account_history_api.cpp:215-216

## Evidence

The source lines listed per item (verified at the anchor by the item's writer, an independent content
auditor and the run's two graders; re-read by the maintainer for this note).
