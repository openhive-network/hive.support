# Held-out eval items the hivemind KB cannot answer (three additions)

- **Topic**: hivemind
- **Type**: addition
- **Affects**: research/hivemind/findings/05-bridge-api.md (get_account_posts, the blog sort),
  research/hivemind/findings/06-legacy-apis.md (get_following / get_followers),
  research/hivemind/findings/04-operation-semantics.md (community registration and the start block),
  reference/hivemind/api.md, reference/hivemind/operations.md; evals/hivemind.json
- **Source**: the evidence lines of each eval item below, at the anchor 1.28.11 (`b3353882bb`)

## Description

The 2026-12-22 hivemind eval run measured the KB on 10 new held-out items written from the 1.28.11
source without the KB. On these three an agent reading only the KB could not answer, because the KB
does not state the fact (checked by grepping the KB at the published revision and at the branch with
the contrib digest); the answers are in the items, verified in source and audited. Add each fact to
the part that owns the area, with its citation; the item stays in the set so the addition is measured.
On HM-E013 the gap cost an answer: without the KB the model gave the right behaviour, with the KB it
found no such filter described and would not confirm it.

- **HM-E013**: On a profile page I call bridge.get_account_posts with sort=blog for a user. Their ordinary posts and their reblogs appear, but the posts they published in communities are missing. Is that expected, and how do I list the user's own community posts?
  Fact (the part the KB lacks): for sort=blog the bridge reads the account's blog (its feed-cache rows:
  its own top-level posts and its reblogs) but leaves out every post that belongs to a community unless
  the account itself reblogged it; condenser_api.get_discussions_by_blog calls the same function with
  the bridge flag off and applies no such filter. sort=posts lists all of the account's top-level
  posts, community ones included.
  Source: hive/db/sql_scripts/postgrest/utilities/get_account_posts.sql:20-57,
  hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_discussions_by_blog_or_feed.sql:55-56
- **HM-E015**: To export everyone a heavy curator follows, I page follow_api.get_following with type blog and limit 1000, passing the last account name of each page as start. The account follows about 25,000 accounts. Will paging eventually return all of them?
  Fact (the part the KB lacks): each get_following call first takes at most 10,000 of the account's
  follow rows (and at most 10,000 mute rows for type ignore), with no ORDER BY, and only then applies
  start (exclusive: names greater than start) and sorts by name, so for an account with more than
  10,000 follows paging cannot be relied on to list them all; condenser_api.get_following and REST
  GET /accounts/{account-name}/following call the same function. get_followers has no such cap.
  Source: hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_following.sql:24-60,
  hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_followers.sql:20-66
- **HM-E022**: We run hivemind on a private testnet. The account hive-100001 was created at block 12,000, but bridge.list_communities is empty and posts with parent_permlink hive-100001 get no community. Should we set --community-start-block=0?
  Fact (the part the KB lacks): community registration runs only when the start block is greater than
  0 (`IF _community_support_start_block > 0`), so --community-start-block=0 skips it altogether; an
  account is registered only when its creation block is after the start block, at the time hivemind
  processes that block. A testnet needs a positive start block below the creation block (for example
  1), set before hivemind syncs it.
  Source: hive/db/sql_scripts/massive_sync.sql:1159-1163, hive/db/sql_scripts/massive_sync.sql:1178-1203,
  hive/conf.py:303

Also, item wording (no fact changes): HM-E012's expected answer says rep_log10 "reaches -65.00 and
115.00 over the bigint range". That is right, but three of the run's four graders (and an item
auditor before them) evaluated the formula only at the bigint limits, where it gives 114.68 and
-64.68, and flagged the item. The extremes are reached just below 10^18 and -10^18, where the float8
digit count rounds up to 18 while the first four digits are 999 (for example 999999999999999900 gives
115.00). Saying where they are reached would let a reader check the values by hand.

## Evidence

The source lines listed per item (verified at the anchor by the item's writer, an independent content
auditor and the run's two graders; re-read by the maintainer for this note:
`get_account_posts.sql:20-57`, `condenser_api_get_discussions_by_blog_or_feed.sql:55-56`,
`condenser_api_get_following.sql:24-60`,
`condenser_api_get_followers.sql:20-66`, `massive_sync.sql:1159-1163,1178-1203`; HM-E012 recomputed in
IEEE double arithmetic from `rep_log10.sql:9-19`).
