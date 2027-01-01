# Hivemind Part 05 - The bridge API (36 methods)

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`).
**Scope:** the `bridge.*` namespace - the modern frontend API (denser, condenser
"bridge" mode). Router branch -> SQL function mapping, the shared parameter
pipeline, the bridge post object, per-method parameters/defaults/behavior.
Legacy namespaces and the vote engine `list_votes` are part 06; the
dispatcher/error/utility layer in full depth (get_profiles internals,
exceptions) is part 07.

Paths are hivemind-repo-relative against `workspace/hivemind/d280197685/`;
`bridge_api/` = `hive/db/sql_scripts/postgrest/bridge_api/`,
`utilities/` = `hive/db/sql_scripts/postgrest/utilities/`.

---

## Summary

`get_bridge_method` routes 36 method names (`utilities/get_api_method.sql:100-189`;
25 at 1.28.6, the other 11 since 1.28.10); 29 map 1:1 to
`hivemind_endpoints.bridge_api_*` functions, the five `_v2` names call the
get_post / get_account_posts / get_account_posts_by_tag / get_ranked_posts /
get_discussion functions in votes mode 1 (Discovery 4), `normalize_post` is an
inline alias of `get_post`, and `list_muted_reasons_enum` returns a static map.
Every endpoint follows the same shape: `validate_json_arguments` (typed,
order-aware) -> `parse_*_argument_from_json` + `valid_*` normalizers ->
`find_account_id`/`find_comment_id` resolution -> a SQL body that assembles JSONB,
usually through `create_bridge_post_object`. Post-list methods share a 20-post
default limit governed by a database GUC, and observer-aware mute filtering plus
`muted_reasons_filter` masks thread through the big list methods.
Since 1.28.10, when the setting `hivemind.lite_intercept` reads `on`, the
dispatcher first offers every call to `lite_posts.intercept` (a function hivemind
does not install) and returns its non-NULL result without reaching this router
(part 01, section 10.3 The JSON-RPC dispatcher).

---

## Key Discoveries

### 1. One validator for every method - ordered-JSON positional mapping
- **What**: `validate_json_arguments(_given_args, _expected_args JSON,
  _min_args_number, _special_errors)` accepts an object OR a positional array;
  arrays are mapped to names using the KEY ORDER of `_expected_args` (deliberately
  `JSON`, not `JSONB` - "because it preserve ordering"); a 1-element array holding
  an object is unwrapped; the legacy `call` envelope (part 01 dispatcher) enforces
  `_min_args_number` as minimum positional arity; too many positionals always
  fail. Type checks are lenient for `number` (accepts number/string/null/array -
  downstream `valid_number` finishes the job) and exact-or-null otherwise (since
  1.28.10 an expected type may list `|`-separated alternatives, any of which
  passes, e.g. `"string|array"`; only `bridge.query_json_metadata` uses them), with
  per-parameter custom error messages. "Unexpected keyword" (named after the first
  unknown key) is raised only when at least `_min_args_number` other keys were
  supplied - known keys and any further unknown key count
  (`utilities/validate_json_arguments.sql:84-94,106`) - explicitly mimicking the
  old Python error ordering (comment in-file).
- **Where**: `utilities/validate_json_arguments.sql:2-111` (ordering comment 2,
  call-arity 58-60, mapping loop 70-76, python-mimicry comment 86-87, type
  check 96-97).
- **Impact**: JSON-RPC positional calls only work because of the declared key
  order in each endpoint - reordering keys in an `_expected_args` literal is a
  breaking API change that no schema diff would show.
  A `_v2` name (since 1.28.10) has its own literal: in get_ranked_posts /
  get_account_posts / get_account_posts_by_tag `top_votes` comes before
  `truncate_body`, so positional arguments from that position on bind
  differently from the v1 name (`bridge_api/bridge_api_get_ranked_posts.sql:19`);
  in get_post / get_discussion it is appended last.

### 2. Post-list limits are operator-tunable via a GUC
- **What**: `get_max_posts_per_call_limit()` reads
  `current_setting('hivemind_app.max_posts_per_call')`, default 20. Ranked and
  account-post endpoints validate `limit` against `[1, max]` with default
  `least(20, max)`; `valid_number` raises `<name> = N outside valid range
  [lo:hi]` on an out-of-range value, it never clamps (`utilities/valid_number.sql`).
  Since 1.28.10 a NULL bound prints as empty (`truncate_body = -1 outside valid
  range [0:]`, `utilities/valid_number.sql:23-28`). `bridge.get_discussion` is
  capped apart from the GUC: since 1.28.10 `get_max_discussion_posts_limit()`
  returns a fixed 4000 posts per thread, not a setting (a literal `LIMIT 2000`
  at 1.28.6).
- **Where**: `utilities/api_limits.sql:1-8`; usage e.g.
  `bridge_api/bridge_api_get_ranked_posts.sql:21-23`; discussion cap
  `utilities/api_limits.sql:10-16`.
- **Impact**: a node operator can raise/lower page sizes per deployment
  (`ALTER DATABASE ... SET hivemind_app.max_posts_per_call`) without code
  changes - not documented anywhere else in the repo.

### 3. get_ranked_posts is a 6x4 matrix of specialized functions
- **What**: sorts `trending | hot | created | payout | payout_comments | muted`
  x scopes: no tag/`all` -> `get_all_*`; tag=`my` -> `*_for_observer_communities`
  (observer REQUIRED only in this case); tag is a community name ->
  `get_ranked_posts_for_communities` (sort passed as enum); otherwise ->
  `*_for_tag`. 24 concrete functions + the community dispatcher live in a
  2565-line utility file (2383 at 1.28.6), next to 4 page helpers since 1.28.10
  (`get_community_pinned_page`, `get_trending_tag_page`, `get_hot_tag_page`,
  `get_created_tag_page`). `muted_reasons_filter` (array of enum ints) becomes a
  bitmask filter. Since 1.28.10 every cell receives the endpoint's
  `truncate_body` (full bodies at 1.28.6) and the votes mode (Discovery 4).
- **Where**: dispatch `bridge_api/bridge_api_get_ranked_posts.sql:18-97`
  (observer requirement 36-40, sort list 55-63); functions
  `utilities/get_ranked_posts.sql:5-2565`.
- **Impact**: behavior differences between scopes (pinned handling, mute rules,
  community-role gating) are per-function, not parametric - part 07/ future
  zooms should treat each cell independently when verifying subtle behavior.

### 4. The bridge post object - shared response shape with computed moderation
- **What**: `create_bridge_post_object(observer, row, truncate, reblogged_by,
  set_is_pinned, update_reblogs, replies, votes_mode, top_votes)` (the last two
  since 1.28.10, both default 0) builds every post payload:
  `stats.hide = is_hidden`, `stats.total_votes` (the per-post counter to use
  instead of `active_votes.length`), `stats.gray = is_grayed OR is_muted OR role_id = -2`; `stats.flag_weight` is a
  "cheap log10, stake-based flag weight" from downvote rshares (in-code: "1 =
  approx $400 of downvoting stake; 2 = $4,000"); `blacklists` gains synthetic
  `reputation-0`/`reputation-1` markers below rep thresholds; paid-out posts
  split `curator_payout_value` (parsed with `ASSERT currency = 'HBD'`) from
  author value, pending posts put the whole sum in `pending_payout_value`;
  replies get `parent_author`/`parent_permlink` and a `'RE: ' || root_title`
  title; `stats.muted_reasons`, an array of reason numbers left out when empty,
  decodes the stored bitmask PLUS runtime bits 3
  (`MUTED_REPUTATION` when grayed) and 4 (`MUTED_ROLE_COMMUNITY` when role -2);
  `active_votes` is fetched via `list_votes` with a hardcoded 1000 cap ("in
  python code it was hardcoded") only in votes mode 0, the mode of every name
  that exists at 1.28.6; votes mode 1 (the five `_v2` names and
  `bridge.get_posts`, since 1.28.10) has no `active_votes` key and sets
  `observer_vote` = `{rshares, percent}` of the observer's own `hive_votes` row
  (JSON null without an observer or without a row) plus, only when
  `top_votes` > 0, `top_votes` = up to that many `{voter, rshares, percent}` ordered by
  `abs(rshares)` descending then voter id, observer-muted voters left out (`[]`
  when none); `community`/`author_role`/`author_title`
  appear only when the post is in a community (role defaults to `guest`).
- **Where**: `utilities/create_bridge_post_object.sql:2-174` (gray 55-60,
  flag_weight 62-65, rep blacklists 102-107, payout split 130-141, RE: title
  143-147, muted_reasons 149-162, votes 74-100 with mode 0 at 75-77).
- **Impact**: this is the contract every bridge post method shares; the
  runtime-computed reason bits mean `stats.muted_reasons` is NOT simply the
  stored `hive_posts.muted_reasons` column (part 02).

### 5. Notification reads trust the write-time filtering; unread goes to raw HAF blocks
- **What**: `account_notifications`: `min_score` default 25 (0-100), `limit`
  1-100 default 100, `last_id` exclusive descending pagination, 90-day floor;
  since 1.28.10 two optional filters, `type` (array of notification type names;
  absent, null or `[]` = all; a non-string or unknown element raises `unknown
  notification type: <elem>`) and `community` (a name that must exist; '' = all;
  keeps notifications whose stored community is that name, whose post is in that
  community, or that have neither a post nor a community), and an entry gains a
  `community` key (the stored community, else the post's) when non-empty;
  message text via `get_notify_message`, url preference
  post -> community -> src -> dst; mention counts computed lazily only for
  type 16. `unread_notifications` resolves `lastread_at` to a block by scanning
  **`hive.blocks_view`** directly - the comment says "very important for
  performance (originally it was a hivemind_app_blocks_view)" - then counts
  cache rows above that block and `min_score` (default 25).
- **Where**: `bridge_api/bridge_api_account_notifications.sql:18-129` (filters
  37-44, 98-105; `community` key 60-63, 74); type-name parser
  `utilities/notifications.sql:36-69`;
  `bridge_api/bridge_api_unread_notifications.sql:15-51` (blocks_view comment
  33); `post_notifications` is the same pattern keyed by post (without the
  `type`/`community` filters).
- **Impact**: all threshold/mute semantics were already applied at write time
  (part 04, Discovery 6) - the API layer only filters by score/window/pagination
  (plus, since 1.28.10, the `type`/`community` filters of account_notifications).
  The raw-`hive.blocks_view` shortcut is one of only two places the JSON-RPC API
  bypasses the app's own context views (cross-check when HAF changes view shapes;
  the REST `/sync-status` endpoint reads HAF's tables directly,
  `hive/db/sql_scripts/endpoints/other/get_sync_status.sql:71`).

### 6. Two router-level quirks: normalize_post and does_user_follow_any_lists
- **What**: `normalize_post` never validates its input - the router extracts
  `params.post.author/permlink` and calls `get_post` ("according to python code,
  there are no checks"). `does_user_follow_any_lists` - despite the name -
  checks ONLY `follow_blacklisted` (an EXISTS on blacklist-follows; muted-list
  follows are not consulted).
- **Where**: `utilities/get_api_method.sql:156-158`;
  `bridge_api/bridge_api_does_user_follow_any_lists.sql:14-21`.
- **Impact**: faithful ports of old Python behavior, but both are traps for
  API consumers assuming the names describe the semantics.

---

## Method catalog

Defaults/ranges from each endpoint's `valid_number` calls (out-of-range raises, no clamping); "min" = the
validator's `_min_args_number` (legacy-`call` arity + unexpected-arg threshold,
Discovery 1). MPC = `max_posts_per_call` GUC (default 20).

| Method | Params (required bold) | Limits/defaults | Notes |
|--------|------------------------|-----------------|-------|
| get_ranked_posts | **sort**, start_author, start_permlink, limit, tag, observer, muted_reasons_filter, truncate_body | limit d=min(20,MPC), max MPC; truncate_body d=0 (full body), min 0 | Discovery 3; observer required iff tag='my'; truncate_body since 1.28.10 |
| get_account_posts | **sort**, **account**, start_author, start_permlink, limit, observer, truncate_body, include_own, community | same | sorts: blog, comments, feed, posts, replies, payout (`bridge_api_get_account_posts.sql:81-89`); `blog` (the account's own top-level posts and its reblogs) leaves out every post that belongs to a community unless the account itself reblogged it (`utilities/get_account_posts.sql:20-57`), a filter condenser's `get_discussions_by_blog` does not apply to the same list (it passes the bridge flag as false, `condenser_api/condenser_api_get_discussions_by_blog_or_feed.sql:55-56`), so list an account's community posts with `posts`; since 1.28.10 `include_own` (feed only; true adds the account's own blog entries to its feed) and `community` (posts and comments only; a community that must exist, '' = no filter) raise "got an unexpected keyword argument" with any other sort (`bridge_api_get_account_posts.sql:63-79`); a `replies` start post only bounds the page: the switch to its parent's author runs for condenser callers, not for bridge (`utilities/get_account_posts.sql:462-468`); `truncate_body` since 1.28.10 |
| get_account_posts_by_tag | **account**, **tag**, start_author, start_permlink, limit, observer, truncate_body (min 2) | same | separate method + single utility fn (`utilities/get_account_posts_by_tag.sql:2`); `truncate_body` since 1.28.10 |
| get_post | **author**, **permlink**, observer | - | canonical single post via `get_post_view_by_id` (part 02) |
| get_posts | **posts** (1-100 `[author, permlink]` string pairs), observer, top_votes (min 1) | top_votes d=0 [0,10]; not bound by MPC | since 1.28.10; an array in request order with, per pair, the `get_post_v2` object (votes mode 1, full body) or JSON null where the pair has no live post (`bridge_api_get_posts.sql:17-101`) |
| normalize_post | post{author,permlink} | - | unvalidated alias (Discovery 6) |
| get_discussion | **author**, **permlink**, observer, muted_reasons_filter | at most 4000 posts (Discovery 2) | returns an OBJECT keyed `author/permlink` (`bridge_api_get_discussion.sql:94-97`), each with a `replies` array of `author/permlink` strings (`:26-47`); the thread is cut at 4000 posts in post-id order (2000 at 1.28.6) and, since 1.28.10, a cut leaves each kept post's `replies` listing only keys present (`:140-162`); with an observer, the walk skips every post whose author the observer muted, directly or through a followed mute list, and with it everything below that post (`{}` when it is the requested post); neither this nor the cut is marked in the response (`:19-33`, `:94-97`, `:154-164`; `hive/db/sql_scripts/hive_muted_accounts_by_id_view.sql:1-12`) |
| get_post_header | **author**, **permlink** | - | minimal header (author/permlink/category/depth) |
| get_ranked_posts_v2, get_account_posts_v2, get_account_posts_by_tag_v2, get_post_v2, get_discussion_v2 | the counterpart's params + top_votes | top_votes d=0 [0,10]; others as the counterpart | since 1.28.10; the counterpart's function in votes mode 1 (Discovery 4; `utilities/get_api_method.sql:116-117`, `:124-125`, `:128-129`, `:136-137`, `:150-151`); a v1 name does not accept `top_votes`; key order differs (Discovery 1) |
| list_votes | **author**, **permlink**, start, limit, observer (min 2) | limit d=100 [1,1000] | since 1.28.10; votes of one live post by voter id after `start` (an account that must exist; exclusive), observer-muted voters left out, as `{voter, rshares, percent, weight, time, reputation}` with `rep_log10` reputation; the last voter of a page is the next `start` (`bridge_api_list_votes.sql:14-41`; `utilities/list_votes.sql:62-69`, `:104-111`) |
| get_profile / get_profiles | **account** / **accounts[]**, observer | accounts[] max 1000 | get_profile = get_profiles([a])[0] (`bridge_api_get_profile.sql:15-20`); more than 1000 accounts raise (`utilities/get_profiles.sql:52-54`); since 1.28.10 an empty `accounts` returns `[]` (`:60-62`) and `id` is the HAF account id (Shared utility layer) |
| query_json_metadata | **key** (string, or list of strings = JSON path), **value** (string, number or boolean), type, last, limit (min 2) | limit d=100 [1,100] | since 1.28.10; names of accounts after `last` (an account that must exist), in account-id order, whose `posting_json_metadata` (type "posting") or `json_metadata` ("active"; default both) parses as JSON and holds the value at the path, compared as a JSON string and also as a number or boolean when the text is numeric or `true`/`false` (`bridge_api_query_json_metadata.sql:19-83`; `utilities/json_metadata_matches.sql:15-20`) |
| get_relationship_between_accounts | **account1**, **account2**, observer, debug (min 4) | - | 5 EXISTS booleans over the 5 follow tables (`utilities/relationship_between_accounts.sql:17-22`, through that helper since 1.28.10); an `observer` must exist but does not change the result, and `debug` is never read (`bridge_api_get_relationship_between_accounts.sql:30-38`) |
| get_follow_list | **observer**, follow_type | - | follow_type: blacklisted / follow_blacklist / muted / follow_muted (`bridge_api_get_follow_list.sql:23-40`); the `WHEN NULL` branch written as the default never matches in this PL/pgSQL simple CASE, so an absent follow_type raises "Unsupported follow_type" [inferred from PL/pgSQL semantics, not executed]; follow_blacklist / follow_muted entries carry the followed account's profile `blacklist_description` / `muted_list_description` (`:42-72`), blacklisted / muted entries empty strings (`:74-93`) |
| does_user_follow_any_lists | **observer** | - | follow_blacklisted only (Discovery 6) |
| account_notifications | **account**, min_score, last_id, limit, type, community | score d=25 [0,100]; limit d=100 [1,100] | Discovery 5; `type` and `community` since 1.28.10 |
| post_notifications | **author**, **permlink**, min_score, last_id, limit | same | per-post variant |
| unread_notifications | **account**, min_score | score d=25 | lastread -> block via raw hive.blocks_view |
| get_community | **name**, observer | - | community + team (roles >= mod, ORDER role DESC) |
| get_community_context | **name**, **account** | - | subscription/role/title for one account |
| list_communities | last, limit, query, sort, observer (min 0) | limit d=100 [1,100] | paged community list with text query |
| list_subscribers | **community**, last, limit | limit d=100 [1,100] | ORDER BY subscriber name ASC (`bridge_api_list_subscribers.sql:46`) |
| list_all_subscriptions | **account** | - | account's communities + own role/title |
| list_community_roles | **community**, last, limit | limit d=50 [1,1000] | paged role list |
| get_community_moderation_log | **community**, action_type, last_id, limit (min 1) | limit d=100 [1,1000] | since 1.28.10; the community's moderation-log entries `{id, action, actor, target_account, target_post_author, target_post_permlink, old_value, new_value, notes, date}`, optionally of one action (`bridge_api_get_community_moderation_log.sql:17-78`) |
| get_account_moderation_stats | **account**, community, last_id, limit (min 1) | same | since 1.28.10; `{account, stats, actions}` over the entries targeting the account (in `community` when given): `stats` counts all of them (times_muted, times_unmuted, times_flagged, posts_pinned, posts_unpinned, role_changes, title_changes) and is not paged, `actions` pages `{id, action, community, community_title, actor, date, notes}` (`bridge_api_get_account_moderation_stats.sql:54-93`) |
| get_moderator_activity | **account** (the actor), community, last_id, limit (min 1) | same | since 1.28.10; the entries the account performed, `{id, action, community, community_title, target_account, target_post_author, target_post_permlink, old_value, new_value, notes, date}` (`bridge_api_get_moderator_activity.sql:52-81`) |
| list_pop_communities | limit (min 0) | d=25 [1,25] | rank by new subscriptions (`bridge_api_list_pop_communities.sql:21-38`) |
| get_trending_topics | limit, observer (min 2) | d=10 [1,25] | community ranks + fallback tag list (`bridge_api_get_trending_topics.sql:36-47`) |
| get_payout_stats | limit (min 0) | d=250 [1,250] | reads `payout_stats_view` matview (part 02) joined to communities |
| list_muted_reasons_enum | (none) | - | static `get_muted_reason_map()` (part 02 bitmask) |

(36 total: 29 names that map 1:1 to an endpoint function, with
get_profile/get_profiles counted separately, + the five `_v2` names +
normalize_post + list_muted_reasons_enum; 25 at 1.28.6.)

The three moderation-log methods (since 1.28.10) read
`hivemind_app.hive_moderation_log`, which the sync fills when a setRole,
setUserTitle, mutePost, unmutePost, pinPost, unpinPost or flagPost op succeeds
(writer: part 04, section Communities; table: part 02, section 1. Core tables).
Actions 1-7 are named set_role / set_title / mute_post / unmute_post / pin_post /
unpin_post / flag_post, and an unknown `action_type` raises `invalid moderation
action type: X` (`utilities/moderation_log.sql:1-44`). All three page newest
first by `(created_at, id)` from `last_id` (an id with no row raises `last_id N
does not exist`) and return ids as text.

## Shared utility layer (as used here; full depth part 07)

- **Resolution**: `find_account_id(name, must_exist)` /
  `find_comment_id(author, permlink, must_exist)` - post ids resolved with
  `counter_deleted = 0`; `valid_account`, `valid_permlink`, `valid_tag`,
  `valid_number`/`valid_bigint` (default + range + name in error),
  `check_community` (name shape test) gate every input.
  `find_account_id` returns -1 (0 at 1.28.6) for an empty or absent name, and
  for an unknown one when `must_exist` is false (`utilities/find_account_id.sql:11-19`).
  Since 1.28.10 hivemind's account ids are HAF's account ids (part 02, section
  1.3 Accounts), so the `id` of get_profile(s) and every list ordered by account
  id (`active_votes`, list_votes, query_json_metadata) follow HAF ids. A hivemind
  database created by 1.28.6 (or 1.28.8; both keep a `hive_accounts.haf_id`
  column) that holds accounts cannot be upgraded in place: the upgrade raises "... a full resync is
  required (uninstall hivemind and sync it again)"
  (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`).
- **Observer semantics**: optional almost everywhere (`allow_empty => True`);
  when present, list methods add mute filtering and relationship decoration;
  `tag='my'` (ranked) and the two follow-list methods require it (the
  notification methods take `account` or `author`/`permlink`, no `observer`).
- **muted_reasons_filter**: array -> bitmask via `create_muted_reasons_bitmask`
  (part 02) threaded through ranked posts and get_discussion.
- **Profiles**: `get_profiles` + `extract_profile_metadata` merge
  `json_metadata`/`posting_json_metadata` profile objects (used by get_profile/s
  and the follow_blacklist / follow_muted entries of get_follow_list).

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Bridge router (36 branches) | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 100-189 | Method -> function map; `_v2` -> votes mode 1; normalize_post alias |
| Argument validator | hive/db/sql_scripts/postgrest/utilities/validate_json_arguments.sql | 2-111 | Ordered positional mapping; call arity; lenient number; pipe-separated type alternatives |
| Posts-per-call GUC | hive/db/sql_scripts/postgrest/utilities/api_limits.sql | 1-8 | hivemind_app.max_posts_per_call, default 20 |
| Discussion cap | hive/db/sql_scripts/postgrest/utilities/api_limits.sql | 10-16 | get_max_discussion_posts_limit() = 4000, fixed |
| Bridge post object | hive/db/sql_scripts/postgrest/utilities/create_bridge_post_object.sql | 2-174 | Shared shape; gray/flag_weight/muted_reasons; votes modes 0/1 |
| Ranked dispatch | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_ranked_posts.sql | 18-97 | 6 sorts x 4 scopes |
| Ranked sort fns (24+1) | hive/db/sql_scripts/postgrest/utilities/get_ranked_posts.sql | 5-2565 | Per-scope implementations (+4 page helpers) |
| Account posts dispatch | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_account_posts.sql | 23-90 | 6 sorts; include_own/community gates |
| Account posts fns | hive/db/sql_scripts/postgrest/utilities/get_account_posts.sql | 2-620 | blog/comments/feed/posts/replies/payout |
| Account notifications | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_account_notifications.sql | 18-129 | Pagination, msg/url building, type/community filters |
| Notification type filter | hive/db/sql_scripts/postgrest/utilities/notifications.sql | 36-69 | type names -> type ids |
| Unread notifications | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_unread_notifications.sql | 15-51 | lastread -> raw hive.blocks_view |
| Single post | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_post.sql | 16-80 | get_post_view_by_id -> post object |
| Batch post read | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_posts.sql | 17-101 | posts[] -> votes-mode-1 objects or null |
| Discussion tree | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_discussion.sql | 1-167 | get_discussion_thread 1-50; endpoint 52-167: object keyed author/permlink + replies, 4000 cap |
| Votes of one post | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_list_votes.sql | 14-41 | voter-id cursor, bridge_list_votes presentation |
| Relationship | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_relationship_between_accounts.sql | 14-39 | 5 booleans over 5 tables, via the helper |
| Relationship helper | hive/db/sql_scripts/postgrest/utilities/relationship_between_accounts.sql | 1-24 | relationship type + 5 EXISTS |
| Follow list | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_follow_list.sql | 14-99 | 4 follow_type modes |
| does_user_follow_any_lists | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_does_user_follow_any_lists.sql | 14-21 | follow_blacklisted-only EXISTS |
| Metadata query | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_query_json_metadata.sql | 19-83 | key path, value, type, last cursor |
| Metadata match | hive/db/sql_scripts/postgrest/utilities/json_metadata_matches.sql | 9-21 | valid JSON + value at path in values |
| Community group | hive/db/sql_scripts/postgrest/bridge_api/ (8 files) | - | get_community(_context), list_* , trending topics |
| Community moderation log | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_community_moderation_log.sql | 17-78 | per-community entries, (created_at, id) cursor |
| Account moderation stats | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_account_moderation_stats.sql | 20-93 | unpaged stats + paged actions |
| Moderator activity | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_moderator_activity.sql | 18-81 | entries by one actor |
| Moderation action names | hive/db/sql_scripts/postgrest/utilities/moderation_log.sql | 1-44 | ids 1-7 <-> names |
| Payout stats endpoint | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_payout_stats.sql | 14-37 | matview read, limit 250 |
| Profiles | hive/db/sql_scripts/postgrest/bridge_api/bridge_api_get_profile.sql, bridge_api_get_profiles.sql | 12-21, 12-16 | get_profiles delegation |

## Cross-references to existing parts

- **Part 02**: `get_post_view_by_id_return_t` (the row get_post and get_posts select; the
  ranked and account post lists, get_discussion and search read
  `get_full_post_view_by_id`, the same fields plus the observer's blacklist `source`), `payout_stats_view`, muted-reasons bitmask + `get_muted_reason_map`,
  notification snowflake ids (`last_id` pagination works because ids sort by
  time), `rep_log10`/`is_grayed` threshold; since 1.28.10 the
  `hive_moderation_log` table and HAF account ids.
- **Part 04**: write-time notification thresholds and mute filtering these
  endpoints rely on; community types/roles behind `author_role`; the follow
  tables behind relationship/follow-list methods; the community ops that write
  `hive_moderation_log`.
- **Part 06**: the vote engine `list_votes` (presentations, cases) behind
  `active_votes` and bridge.list_votes.
- **Part 01**: the dispatcher whitelist of parameterless methods includes
  `bridge.list_pop_communities`, `bridge.get_payout_stats`,
  `bridge.get_trending_topics`, `bridge.list_muted_reasons_enum` (home.sql:36-43);
  none of the 11 names added since 1.28.10 is in it, so they require `params`.

## Open Questions (parts 06/07 or future zooms)

- `get_profiles`/`extract_profile_metadata` field mapping - part 07 (the
  `list_votes` internals are part 06, Key Discovery 3).
- Per-cell verification of the 24 ranked-sort functions (pinned-post injection,
  observer mute application differences) - future zoom if needed.
- `get_trending_topics` fallback tag list contents and community-rank window;
  `list_pop_communities` "newsubs" window definition.
- `get_relationship_between_accounts` `debug`: no longer open - it is parsed and
  never read, at 1.28.6 and 1.28.12 (method catalog).
