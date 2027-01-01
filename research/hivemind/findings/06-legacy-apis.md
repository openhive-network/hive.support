# Hivemind Part 06 - Legacy API namespaces (condenser, follow, tags, database)

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`).
**Scope:** the four legacy namespaces - `condenser_api` (23 branches),
`follow_api` (7), `tags_api` (11), `database_api` (3): router maps, delegation
structure, the condenser post object vs the bridge object, vote presentation
modes, per-method parameters and quirks. The `hive.*` and `search-api`
namespaces + shared utility internals are part 07.

Paths are hivemind-repo-relative against `workspace/hivemind/d280197685/`;
`condenser_api/` = `hive/db/sql_scripts/postgrest/condenser_api/`,
`utilities/` = `hive/db/sql_scripts/postgrest/utilities/`,
`endpoints/` = `hive/db/sql_scripts/endpoints/`.

---

## Summary

44 router branches, of which 41 are live and 3 are deliberate deprecation stubs
(`condenser_api.get_state`, `condenser_api.get_account_votes`,
`tags_api.get_account_votes`). `follow_api` and `tags_api` own ZERO
implementations - every branch calls a `condenser_api_*` function with behavior
flags; `condenser_api`'s ranked listings in turn reuse the same
`get_ranked_posts`/`get_account_posts` utilities as the bridge API (part 05),
called with `_called_from_bridge_api => False` and a caller-supplied
`truncate_body`. The legacy-vs-bridge differences live in two places: the
response objects (`create_condenser_post_object` vs the bridge object) and small
dispatch differences (community detection, no `muted_reasons_filter`).

---

## Key Discoveries

### 1. Two namespaces are pure delegation; four flags encode all legacy variants
- **What**: `follow_api` routes all 7 methods to `condenser_api_*` functions;
  `tags_api` routes all 10 live methods likewise. The variant behavior is
  carried by boolean flags at the router: `_fat_node_style` (condenser True /
  follow False - response format of get_account_reputations),
  `_get_entries` (get_blog vs get_blog_entries), `_get_replies` +
  `_content_additions` (get_content family; tags_api passes additions=False),
  `_called_from_condenser_api` (followers/following parameter naming).
  Notably `tags_api.get_discussion` is condenser `get_content` WITHOUT
  additions - NOT bridge `get_discussion`. An unknown name sent with `params`
  raises -32602 `Assert Exception:unknown method: <namespace>.<method>`; the
  tags_api and
  database_api routers write the dot since 1.28.10 (`tags_apiget_x` at
  1.28.6; error contract: part 07, Key Discovery 1).
- **Where**: routers `utilities/get_api_method.sql:2-64` (condenser),
  `utilities/get_api_method.sql:67-97` (follow), `:192-230` (tags); unknown
  names `utilities/get_api_method.sql:59,92,225,250`.
- **Impact**: fixing/auditing one condenser function covers up to three
  namespaces; the flags are the complete legacy-variant matrix.

### 2. The condenser post object is materially different from the bridge object
- **What**: `create_condenser_post_object`: `author_reputation` is the RAW
  reputation value (`_row.author_rep`) - the bridge object applies `rep_log10`;
  empty category renders as `'undefined'`; adds `last_update`, `body_length`,
  `root_title`, always parent fields. With `_content_additions` (only
  `condenser_api.get_content/_replies`): adds `author_rewards`,
  `root_author`/`root_permlink`, `allow_*`, `net_votes` (upvotes minus downvotes, not a
  vote count; `hive/db/sql_scripts/update_posts_rshares.sql:26-30`),
  `total_pending_payout_value`, and rshares fields that are ZEROED once paid
  out, with `vote_rshares = FLOOR((rshares + abs_rshares)/2)` when pending;
  without additions (tags_api + list methods): only `net_rshares` and a
  simplified payout block. Payout-string logic mirrors the old Python
  ("afaik in all cases when currency is not HBD, assert is thrown in python
  code").
- **Where**: `utilities/create_condenser_post_object.sql:2-113` (raw rep 35,
  'undefined' 18-21, additions 67-98, vote_rshares 96-97, paidout zeroing
  87-91).
- **Impact**: the same post serialized via bridge and condenser differs in
  a dozen fields including the reputation SCALE - consumers must not mix
  namespaces when comparing values.

### 3. One vote engine, five presentation modes, 1000 caps everywhere
- **What**: `list_votes(observer, post, limit, case, presentation[, voter,
  start_author_id, start_permlink_id, before_last_update, before_vote_id])`
  serves every full vote list (votes mode 1 of the `_v2` methods reads its
  `observer_vote` and `top_votes` from `hive_votes` directly,
  `utilities/create_bridge_post_object.sql:79-98`, part 05): presentations
  `condenser_api` (percent as TEXT,
  reputation, rshares, voter), `database_api` (full row incl. weight,
  num_changes, last_update), `bridge_api` (rshares + voter only),
  `active_votes` (condenser keys with a numeric percent, + time + weight) and,
  since 1.28.10, `bridge_list_votes` (voter, rshares, percent, weight, time,
  `rep_log10` reputation) - the condenser post object's `active_votes` uses the
  `active_votes` presentation with the get_content extras and the `condenser_api` one
  otherwise (`utilities/create_condenser_post_object.sql:43-46`); cases `get_votes_for_posts`,
  `database_list_by_comment_voter`, `database_list_by_voter_comment` (order:
  database_api table below) and, since 1.28.10,
  `bridge_list_by_comment_voter_after` (`bridge.list_votes`, part 05 Method
  catalog; REST `/posts/{a}/{p}/votes`) and `list_by_voter_last_update_before`
  (REST `/accounts/{a}/votes`; both REST routes: part 07, REST surface recap).
  Voter and author ids are HAF's account ids since 1.28.10 (hivemind's own
  serial ids at 1.28.6) and observer -1 means no observer (0 at 1.28.6); the
  upgrade refuses a database built by 1.28.6 ("a full resync is required";
  part 02, 1.3 Accounts and 7. Upgrade machinery). Both post objects (the
  bridge one only in votes mode 0, part 05), `condenser_api.get_active_votes`
  and `database_api.find_votes` hardcode limit 1000; the interactive
  `database_api.list_votes` validates `limit` within [1,1000] (out-of-range
  raises; `valid_number` never clamps).
- **Where**: `utilities/list_votes.sql:1-146` (presentation enum `:2`, case
  enum `list_votes.sql:5`, per-case selection `:37-79`, projections `:87-141`);
  `database_api/database_api_find_votes.sql:32`;
  `condenser_api/condenser_api_get_active_votes.sql:30`;
  `utilities/create_condenser_post_object.sql:43`;
  `utilities/create_bridge_post_object.sql:74-77`;
  `database_api/database_api_list_votes.sql:44,66-71`; new-case callers
  `bridge_api/bridge_api_list_votes.sql:38-41`,
  `endpoints/posts/get_post_votes.sql:113-117`,
  `endpoints/accounts/get_account_votes.sql:144-148`; account ids
  `hive/db/sql_scripts/schema/create_tables.sql:6`,
  `hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`.
- **Impact**: every vote list a hivemind endpoint returns holds at most 1000
  votes; the fixed-1000 lists silently truncate posts with more voters (a
  faithful port of the Python cap, comment in both post-object builders).
  Only cursor methods page past it: `database_api.list_votes` and, since
  1.28.10, `bridge.list_votes` and the REST vote routes.

### 4. Condenser's ranked dispatch is NOT the bridge dispatch
- **What**: `condenser_api_get_discussions_by` (serving
  by_created/hot/trending + post/comment_discussions_by_payout for BOTH
  condenser and tags namespaces): detects communities by `left(_tag, 5) =
  'hive-'` (bridge uses `check_community`), has NO `tag='my'` scope, no
  `muted_reasons_filter`, explicitly rejects `filter_tags` ("not supported"),
  accepts `truncate_body` - and for the two payout sorts there is NO community
  branch at all: `tag='hive-xxx'` + payout falls through to the generic
  per-tag function.
- **Where**: `condenser_api/condenser_api_get_discussion_by.sql:16-88` (community
  checks `condenser_api_get_discussion_by.sql:54,62,70`; payout cases `:75-86`).
- **Impact**: payout-sorted community listings behave differently between
  bridge (`get_ranked_posts_for_communities`) and condenser/tags
  (`*_for_tag`) - a real behavioral divergence to know when comparing outputs.

### 5. follow_api speaks `type`, condenser_api speaks `follow_type`
- **What**: the shared parameter extractor for followers/following picks the
  parameter NAME by caller: `follow_type` (condenser) vs `type` (follow_api),
  default `'blog'`, allowed values only `'blog'` (follows table) and
  `'ignore'` (muted table); limit validated [1,1000] (raises outside), default 1000.
  `get_following` first takes at most 10,000 of the account's follow rows (at most 10,000 mute rows
  for `'ignore'`), in no defined order, and only then applies `start` (exclusive) and sorts by name, so for an
  account that follows more than 10,000 others paging cannot be relied on to list them all
  (`condenser_api/condenser_api_get_following.sql:24-60`); `get_followers` has no such cap
  (`condenser_api/condenser_api_get_followers.sql:20-66`).
  `get_account_reputations` differs in shape: condenser returns a bare array
  of `{account, reputation}`, follow_api wraps `{"reputations": [{name,
  reputation}]}` (raw values, limit 1000).
- **Where**:
  `condenser_api/extract_parameters_for_get_following_and_followers.sql:18-34,23-26`;
  `condenser_api/condenser_api_get_account_reputations.sql:2-49` (comment at 2).
- **Impact**: same data, three wire dialects (bridge relationship methods are
  a fourth) - the KB's reference layer must document per-namespace shapes, not
  just semantics.

---

## Method catalogs

### condenser_api (23 branches; router `get_api_method.sql:2-64`)

| Method | Implementation | Notes |
|--------|----------------|-------|
| get_follow_count | own fn | followers/following counters from `hive_accounts` (`condenser_api_get_follow_count.sql:12-20`) |
| get_reblogged_by | own fn | accounts who reblogged (author, permlink) (`condenser_api_get_reblogged_by.sql:14-35`) |
| get_trending_tags | own fn | per-category stats; limit d=250 max 250 (`condenser_api_get_trending_tags.sql:15-63`) |
| get_account_reputations | shared, `_fat_node_style=True` | Discovery 5 |
| get_blog / get_blog_entries | `condenser_api_get_blog` flag | blog feed incl. reblogs; entries variant returns stubs (ids), not full posts |
| get_content / get_content_replies | `condenser_api_get_content` flags | additions=True; replies capped at 5000 children (`condenser_api_get_content.sql:33-40`) |
| get_followers / get_following | shared + extractor | `follow_type` in {blog, ignore}; limit 1000 |
| get_active_votes | own fn | `list_votes` in `active_votes` presentation |
| get_discussions_by_blog / by_feed | `..._by_blog_or_feed` flag | delegates to `get_account_posts_by_blog/feed` (part 05 utilities) (`condenser_api_get_discussions_by_blog_or_feed.sql:56-58`) |
| get_discussions_by_comments | delegation | -> `get_account_posts_by_comments` (`condenser_api_get_discussions_by_comments.sql:53`) |
| get_replies_by_last_update | delegation | -> `get_account_posts_by_replies` (`condenser_api_get_replies_by_last_update.sql:49`) |
| get_discussions_by_author_before_date | own query | over `live_posts_view` by author (`condenser_api_get_discussion_by_author_before_date.sql:59-108`) |
| get_discussions_by_{created,hot,trending}, get_post/comment_discussions_by_payout | `condenser_api_get_discussions_by` + sort enum | Discovery 4 |
| get_state | **stub** | "condenser_api get state is not supported" (`get_api_method.sql:18-19`) |
| get_account_votes | **stub** | steemitdev deprecation link (`get_api_method.sql:56-57`) |

Common to get_discussions_*, get_post/comment_discussions_by_payout and
get_replies_by_last_update (not get_blog/_entries): limit d=`least(20, MPC)` max MPC (the part-05 GUC),
`truncate_body` (default 0 = no truncation), optional observer.

Since 1.28.10 REST GET routes call three condenser methods through `dispatch`
with null arguments dropped, so the method's defaults and ranges apply
(`utilities/rest_json_rpc_call.sql:40`): `/accounts/{a}/followers` and
`/accounts/{a}/following` (`type` -> `follow_type`, `page-size` -> `limit`,
`start`) and `/posts/{a}/{p}/reblogged-by`; `/tags/trending` serves
`bridge.get_trending_topics`, not `get_trending_tags` (REST: part 07, REST
surface recap) (`endpoints/accounts/get_account_followers.sql:75-76`,
`endpoints/accounts/get_account_following.sql:75-76`,
`endpoints/posts/get_post_reblogged_by.sql:56-57`,
`endpoints/tags/get_trending_tags.sql:60-61`).

### follow_api (7; router `get_api_method.sql:67-97`)

All delegations: get_account_reputations (`_fat_node_style=False`), get_blog,
get_blog_entries, get_follow_count, get_reblogged_by, get_followers,
get_following (`_called_from_condenser_api=False` -> `type` parameter).

### tags_api (11; router `get_api_method.sql:192-230`)

get_content_replies + get_discussion (both -> `get_content`,
`_content_additions=False`), get_discussions_by_blog, by_comments,
by_author_before_date, by_created, by_hot, by_trending,
get_post_discussions_by_payout, get_comment_discussions_by_payout (all the
same condenser fns), get_account_votes (**stub**).

### database_api (3; router `get_api_method.sql:233-255`)

| Method | Behavior |
|--------|----------|
| find_votes | **author** + **permlink** -> `{"votes": [...]}`, database presentation, hardcoded 1000 (`database_api_find_votes.sql:13-32`) |
| list_votes | **start** (3-element array), **limit** [1,1000] (default 1000), **order** `by_comment_voter` (start [author, permlink, voter?]: that post's votes from the start voter on, by voter id) / `by_voter_comment` (start [voter, author?, permlink?]: that voter's votes from the start post on, by the post's (author id, permlink id) since 1.28.10, by post id at 1.28.6); both starts inclusive, a named start post must be live; observer optional (`database_api_list_votes.sql:25-71`; orders `list_votes.sql:45-61`) |
| find_comments | **comments** = array of [author, permlink] pairs, at most 1000 entries (more raise); malformed pairs silently skipped (`CONTINUE WHEN ... <> 'array' OR length <> 2`, or an element that is not a non-empty string); returns database-style post objects, in request order since 1.28.10 (no ORDER BY at 1.28.6); muted posts and pairs naming no live post are left out, and a pair given twice returns its post twice (`database_api_find_comments.sql:18-124`; 1000 check `:27-29`, skips `:32-33`, request order `:40,52,114`) |

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Condenser router (23) | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 2-64 | Map + 2 stubs + flags |
| Follow router (7) | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 67-97 | Pure delegation |
| Tags router (11) | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 192-230 | Pure delegation + stub |
| Database router (3) | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 233-255 | find/list votes, find_comments |
| Condenser post object | hive/db/sql_scripts/postgrest/utilities/create_condenser_post_object.sql | 2-113 | Raw rep; additions matrix |
| Vote engine | hive/db/sql_scripts/postgrest/utilities/list_votes.sql | 1-146 | 5 presentations, 5 cases |
| Ranked dispatch (legacy) | hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_discussion_by.sql | 16-88 | hive- prefix; payout gap |
| Content family | hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_content.sql | 15-137 | additions flag; 5000-reply cap |
| Blog family | hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_blog.sql | 1-173 | get_blog vs entries |
| Followers extractor | hive/db/sql_scripts/postgrest/condenser_api/extract_parameters_for_get_following_and_followers.sql | 18-57 | follow_type vs type; 1000 |
| Reputations dual format | hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_account_reputations.sql | 2-49 | fat-node flag |
| Author-before-date | hive/db/sql_scripts/postgrest/condenser_api/condenser_api_get_discussion_by_author_before_date.sql | 19-112 | Own live_posts_view query |
| database_api fns | hive/db/sql_scripts/postgrest/database_api/*.sql | - | 3 methods (table above) |

## Cross-references to existing parts

- **Part 05**: the shared utilities every legacy list method reuses
  (`utilities/get_ranked_posts.sql` matrix, `utilities/get_account_posts.sql` sorts,
  `validate_json_arguments`, the `max_posts_per_call` GUC), and the bridge
  post object to contrast with Discovery 2.
- **Part 02**: `hive_accounts_view` (raw reputation source), `live_posts_view`,
  the `hive_votes` fields surfaced by the database presentation
  (`num_changes`, `weight`; `list_votes` reads the `hive_votes` table since
  1.28.10, `hive_votes_view` at 1.28.6).
- **Part 04**: vote-merge semantics behind `num_changes`/`is_effective`; the
  follows/muted tables behind followers/following; reblog rows behind
  get_reblogged_by/get_blog.
- **Part 01** (10.3 The JSON-RPC dispatcher): home.sql's parameterless
  whitelist lists `condenser.get_trending_tags`, but `dispatch` routes no
  `condenser` namespace (-32601 "Api not found condenser"), and
  `condenser_api.get_trending_tags` sent without `params` gets "this method
  requires parameters" (`hive/db/sql_scripts/postgrest/home.sql:36-43`;
  `utilities/dispatch.sql:20-40`).
- **Part 07**: the error contract behind the unknown-method error (Key
  Discovery 1) and the REST routes that call condenser methods or list votes
  (REST surface recap).

## Open Questions (part 07 / future zooms)

- Answered: `get_blog_entries` entries are `{blog, entry_id, author,
  permlink, reblogged_on}` and `get_blog` entries `{blog, entry_id, comment,
  reblogged_on}`, `comment` being a condenser object without additions
  (`condenser_api/condenser_api_get_blog.sql:65-114`); the
  `get_reblogged_posts.sql` utility (208 lines at 1.28.6) never served them
  (it selected posts for REST `/blog/reblogs`) and is gone at 1.28.12.
- `json_date()` default epoch rendering (used for cashout/last_payout
  sentinels) - part 07 (utilities).
- Answered: `database_api.find_comments` does not dedupe (a pair given twice
  returns its post twice, at 1.28.6 too), and `LIMIT _comments_amount` is the
  request length, so it never cuts valid results (database_api table above).
- Whether any production consumer still calls the tags_api namespace (drone
  metrics would tell; out of scope for source-only research).
