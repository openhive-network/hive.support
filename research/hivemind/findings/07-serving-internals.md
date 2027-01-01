# Hivemind Part 07 - Serving Internals (errors, utilities, REST, search, hive.*)

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`).
**Scope:** the layers under and beside the JSON-RPC namespaces - the
exception/error contract, the parse/validate utility belt, profiles,
notification rendering, the `hive.*` introspection methods, `search-api`
(BM25/ParadeDB + the plpython preprocessor), and the native REST surface with
its OpenAPI self-description. Completes the findings series (parts 05-06 cover
the namespaces themselves).

Paths are hivemind-repo-relative against `workspace/hivemind/d280197685/`;
`utilities/` = `hive/db/sql_scripts/postgrest/utilities/`,
`endpoints/` = `hive/db/sql_scripts/endpoints/`.

---

## Summary

Errors are raised as JSON-encoded strings that `home()` re-parses into JSON-RPC
error objects, and the important ones carry a fabricated hived-style
`assert_exception` payload so wax-family clients parse hivemind failures exactly
like node failures; the 21 REST wrapper endpoints re-raise them as plain PostgREST
errors without that payload (a JSON-RPC helper error inside a custom REST endpoint
arrives whole, Key Discovery 1). A small utility belt (parse_*, valid_*, json_date,
rep_log10) gives every endpoint identical coercion rules. Besides JSON-RPC,
hivemind serves real REST: 32 GET endpoints at 1.28.12 (2 at 1.28.6, 5 at
1.28.8) with PostgREST-native signatures, 21 of them wrappers that run a
JSON-RPC method through `dispatch`, five setting HTTP Cache-Control (the
account-operations endpoint by irreversibility), and an OpenAPI document served
from a dynamically (re)generated no-argument `home()` overload whose REST call
examples take their host from the `custom.swagger_url` GUC, which `hive` always
sets to the placeholder `{hivemind-host}`. `search-api.find_text` and
`find_similar` (each with a `_v2` form) require ParadeDB; `find_text`
translates user queries to BM25 syntax in plpython.

---

## Key Discoveries

### 1. The error contract: JSON-in-SQLERRM, wax-compatible hived masquerade
- **What**: `raise_exception(code, message, data, id)` RAISEs
  `{"code":..,"message":..,"data":..}` as TEXT (with a `' :' -> ':'` spacing
  normalization); `home()` catches and re-parses it (part 01). 24 functions
  (the builder, two raise bases, 21 wrappers) cover the error taxonomy; 15
  wrappers (method-not-found, parameter and argument validation,
  account/permlink validation, non-existing post, category/tag/community, etc.)
  attach `build_hived_error_data` - a fake `assert_exception` structure (code 10,
  stack frame, `assertion_expression`, a hardcoded `assert_hash` per wrapper)
  labeled "WAX-compatible" in-source; the deleted-post error (-31999
  `Invalid parameters` with a string `data`) does not. Unknown methods return
  JSON-RPC code **-32602** (the invalid-params code, not -32601) with message
  `Assert Exception:unknown method: <api>.<method>`: since 1.28.10 every router
  names the method that way (e.g. `bridge.get_postz`), where at 1.28.6 the
  bridge, tags_api, database_api, hive and search-api routers glued their prefix
  on without a dot (`bridge_apiget_postz`). The one exception is an unknown API
  namespace: `dispatch.sql:39` -> `raise_api_not_found_exception` -> plain
  **-32601** `Api not found <api>` with no fabricated data (`exceptions.sql:114-125`).
  Malformed requests get no payload either: -32600 "Invalid JSON-RPC" (a `jsonrpc`
  other than "2.0", a short `call` envelope) and "params not a list"
  (`postgrest/home.sql:21,49`; `utilities/validate_json_arguments.sql:33`; builder
  `utilities/exceptions.sql:128-136`), and `home()` answers a missing or null `id`, a
  missing `method` or (outside the parameterless whitelist) missing `params` with a
  bare-string `error`: "id required", "no method
  passed", "this method requires parameters" (`postgrest/home.sql:26,31,41`).
  REST (since 1.28.10): a wrapper endpoint catches the JSON-RPC error and
  re-raises it through `raise_rest_exception` as a plain PostgREST error - the
  JSON-RPC `message` as message, a string `data` as detail, an object `data`
  (the assert payload) dropped; HTTP 400 per the in-code comment. Error texts
  name the JSON-RPC arguments, not the REST parameters (`rest_page_size`
  reports a bad `page-size` as `Assert Exception:limit = N outside valid range [lo:hi]`,
  `tests/api_tests/hivemind/tavern/rest_api_negative/get_reblogs/page_size_negative.pat.json:5`). The
  custom REST endpoints raise their own plain messages; a JSON-RPC helper
  error raised inside one (e.g. an unknown observer on `/blog/reblogs`)
  reaches PostgREST as its whole JSON text.
- **Where**: `utilities/exceptions.sql:3-36` (hived masquerade), `:39-62`
  (raise base + spacing hack), `utilities/exceptions.sql:90-112` (method-not-found);
  `utilities/get_api_method.sql:184,225,250,273,300` (dotted names);
  parser side `postgrest/home.sql:63-76`; REST side
  `utilities/rest_json_rpc_call.sql:4-46`, `:103-122` (`rest_page_size`), test
  pattern `tests/api_tests/hivemind/tavern/rest_api_negative/get_post/post_not_found.pat.json:2`.
- **Impact**: the payload has the layout of hived's assert errors - deliberate, for
  wax/beem error handling - but differs from a real one: hived sends an assert as
  -32002 or -32003 and never -32602 (hive-core KB
  `research/hive-core/findings/10-api-layer.md`, the JSON-RPC error code table), and
  hivemind's stack frame has an empty file, method and format, line 0, `data.category`
  `hivemind` and a fixed `assert_hash` string per wrapper (`utilities/exceptions.sql:3-36`); the -32602-for-unknown-methods convention is a faithful port, not a
  bug. REST callers get PostgREST error objects instead (the REST tests expect
  `code` `P0001`, not -32602), from the wrappers without the assert payload.

### 2. GET / serves OpenAPI: a second, zero-argument home() overload
- **What**: `endpoints/endpoint_schema.sql` holds the OpenAPI 3.1.0 document
  (title Hivemind, version stamped at image build - part 01) and, at deploy
  time, EXECUTEs a dynamically-built
  `CREATE OR REPLACE FUNCTION hivemind_endpoints.home() RETURNS json` (declared
  STABLE since 1.28.10) whose
  body embeds that document with `current_setting('custom.swagger_url')`
  substituted as the host of each path's REST call example (the GUC set in
  `DbState.initialize`, part 02, from the module constant
  `SWAGGER_URL = '{hivemind-host}'`; the `--swagger-url` option is parsed but
  never applied).
  At 1.28.12 the document has 32 paths, all GET, and 35 component schemas (2
  and 7 at 1.28.6); its `servers` URL is the relative `/hivemind-api`. With
  `PGRST_DB_ROOT_SPEC=home` (image ENV, part 01), PostgREST serves GET / from
  the no-arg overload (the spec) while POST / dispatches JSON-RPC through
  `home(JSON)` - one name, two overloads, two protocols. Through the rewriter
  (part 01 section 10.1) the catch-all rule turns GET `/` into `/rpc/home`, and
  since 1.28.10 the rewriter forwards that GET as a POST with an empty form body
  (`docker/hivemind_nginx.conf.template:63-82`); which overload PostgREST then
  runs was not verified.
- **Where**: `endpoints/endpoint_schema.sql:1-3183` (spec + dynamic create
  at 24-37 and 3174-3180); `Dockerfile:145`; `hive/db/db_state.py:367`;
  `hive/conf.py:17`, `:340-346`.
- **Impact**: the API is self-describing (the REST call examples read
  `https://{hivemind-host}/hivemind-api/...` on every deployment, since the
  substituted value is always the placeholder); any tooling that resolves
  PostgREST root specs gets an OpenAPI 3.1.0 document for the REST subset (whose
  `tags[0].description` is null, `endpoints/endpoint_schema.sql:55-56`, where the
  specification expects a string; not run through a validator).

### 3. REST responses set HTTP cache headers by irreversibility
- **What**: `hivemind_endpoints.get_ops_by_account` (the `/accounts/{a}/
  operations` REST endpoint) sets PostgREST response headers via
  `set_config('response.headers', ...)`: `Cache-Control: public,
  max-age=31536000` (1 year) when the requested range's end (`to-block`, as
  HAF's `hive.convert_to_blocks_range` resolves it) is set and at or below HAF's
  irreversible block (`hive.app_get_irreversible_block()`), else `max-age=2` -
  so every request without `to-block`, whose range end stays NULL, gets 2 s. It
  then delegates to
  `hafah_backend.get_ops_by_account` passing the observer's muted list with
  mode `'exclude'`; page numbering is REVERSED (external page N maps to
  internal `total - N + 1`; first call passes NULL to get the newest page) -
  explained in a long in-file comment. Four more REST functions set
  Cache-Control at 1.28.12: `public, max-age=2` for
  `/accounts/{a}/pending-author-rewards` and `/pending-curation-rewards` (since
  1.28.8) and for `/version` (since 1.28.10), `public, max-age=0` for
  `/sync-status` (since 1.28.8); no other REST function, `/blog/reblogs`
  included, sets headers, and the rewriter adds no cache header.
- **Where**: `endpoints/accounts/get_ops_by_account.sql:181-200` (headers
  181-185, hafah call 189-199), paging comment 202-212;
  `endpoints/accounts/get_account_pending_author_rewards.sql:90`,
  `endpoints/accounts/get_account_pending_curation_rewards.sql:69`,
  `endpoints/other/get_version.sql:59`, `endpoints/other/get_sync_status.sql:59`;
  sibling `endpoints/blog/get_reblogs.sql:89-97` shows the PostgREST-native
  signature style (hyphenated named args `"start-author"`, `"page-size"`,
  `RETURNS SETOF hivemind_endpoints.reblog_status`).
- **Impact**: a page whose block range ends at or below the irreversible block is
  marked cacheable for a year straight from the database function
  (`endpoints/accounts/get_ops_by_account.sql:181-185`), although with `observer-name`
  the page also leaves out that observer's currently muted accounts
  (`endpoints/accounts/get_ops_by_account.sql:187-198`), a list that can change - the only long-lived cache hivemind sets (the
  other four headers are 0-2 s); also the concrete consumer of the HAfAH
  coupling (parts 01/04), beside the two pending-reward endpoints, which
  resolve their account through `hafah_backend.get_account_id`.

### 4. search-api is ParadeDB-only, with a plpython query compiler
- **What**: `search_api.find_text(pattern, sort, author?, start_*, limit,
  observer, truncate_body)` - sorts `relevance` (via `paradedb.score`, ties by
  post id descending) or `created` (post id descending); `limit` defaults to
  `least(20, max_posts_per_call)` within [1, `max_posts_per_call`] (the
  `hivemind_app.max_posts_per_call` GUC, part 05); raises
  "Full-text search is not available (pg_search extension
  not installed)" when the extension is absent; the BM25 query must match the
  partial-index predicate (`is_top_level_post`). Each result is a bridge post object
  (`search-api/find_text.sql:243`; `search-api/find_similar.sql:100`, both
  `create_bridge_post_object`), so `author_reputation` is on the `rep_log10` scale.
  Since 1.28.10 the start post
  (`start_author`/`start_permlink`) is an exclusive keyset over all matches in
  the sort order, and a start post the search would not return (no match for
  the pattern or the `author` filter, or not top-level) raises -32602 "Assert
  Exception:start post does not match the search pattern"; `find_text_v2` takes
  the same arguments plus `top_votes` [0,10] (default 0, placed before
  `truncate_body`) and returns vote-free post objects (`observer_vote`,
  optional `top_votes`; part 05). Also since 1.28.10,
  `find_similar(author, permlink, limit, observer, truncate_body)` and
  `find_similar_v2` (plus `top_votes`) return up to `limit` (same default and
  range) top-level posts ranked by pg_search `more_like_this` over the title
  and body of the given live post (score, then post id, descending), without
  that post and without authors the observer muted; `[]` when the post is not
  top-level; no paging arguments; the same pg_search error. Both search methods
  accept any `truncate_body` (no bound, `search-api/find_text.sql:60-63`,
  `search-api/find_similar.sql:48-51`; the bridge post lists require >= 0), and a
  negative value reaches `left(_row.body, n)` (`utilities/create_bridge_post_object.sql:35`),
  which in PostgreSQL drops the last |n| characters [not run].
  User patterns are compiled by
  `preprocess_search_query` - a **plpython3u SECURITY DEFINER** function
  (installed by the admin, part 02) that tokenizes quoted phrases, `+`/`-`
  must/must-not prefixes, `title:`/`body:` field prefixes, repairs unclosed
  quotes, and defaults to searching both fields. At 1.28.12 it lowercases
  plain words, `+`/`-` terms and unquoted field values and backslash-escapes
  every ASCII punctuation character in them; quoted phrases escape `\` and
  `"`, and inside a standalone quoted phrase a backslash takes the next character
  literally (`utilities/preprocess_search_query.sql:81-84`; a `title:"..."` or `body:"..."`
  value keeps a backslash as a character, `utilities/preprocess_search_query.sql:118-135`); a term, phrase or field value without a letter, digit or Unicode
  So symbol is dropped, and a pattern with nothing left makes `find_text`
  return `[]`.
- **Where**: `postgrest/search-api/find_text.sql:1-318` (availability check
  71-75, start-post check 124-150, `paradedb.score` statements 136-238);
  `postgrest/search-api/find_similar.sql:1-164`;
  `utilities/preprocess_search_query.sql:4-193` (escaping 14-39).
- **Impact**: the only methods whose availability depends on an optional
  extension (`find_text`, `find_similar`, their `_v2` forms and the REST
  `/search/posts` and `/posts/{a}/{p}/similar` that call them; deployments
  without ParadeDB have a working API minus search); `find_text`'s `pattern`
  is also the only user-input path into plpython.

### 5. hive.* is deployment introspection straight from bookkeeping tables
- **What**: `hive.get_info` returns hivemind_version/git rev/git date (from
  `hive_state`), `database_head_block` (context head via `get_head_state`),
  and patch level (date/revision/`database_schema_version` = level);
  `hive.db_head_state` returns `db_head_block`, `db_head_time`, `db_head_age`
  (now minus head-block epoch). Both ignore their params, but only
  `hive.db_head_state` is on the home() whitelist of methods that may omit
  `params`: `hive.get_info` without `params` gets the error "this method
  requires parameters" (`postgrest/home.sql:36-42`; part 01). REST twins: GET
  `/version` (since 1.28.10) returns `hivemind_version`, `hivemind_git_rev`,
  `hivemind_git_date` and `database_schema_version` (the highest
  `hive_db_patch_level.level`); GET `/sync-status` (since 1.28.8) returns
  `last_block_num` (`hafd.contexts.current_block_num` of `hivemind_app`) and
  `last_block_time` (through HAF's `hive.get_app_current_block_age`, null at
  block 0), and raises SQLSTATE 55000 "HAF instance is not ready (massive sync
  in progress)" while `hive.is_instance_ready()` is false (HAF readiness: HAF
  part 03, section 4 "The stages state machine"). Both REST twins take no
  parameter.
- **Where**: `postgrest/hive_api/hive_api_get_info.sql:2-36`;
  `hive_api/hive_api_db_head_state.sql:1-19`;
  `endpoints/other/get_version.sql:51-72`;
  `endpoints/other/get_sync_status.sql:49-92`.
- **Impact**: the standard health/monitoring surface (haf_api_node health
  checks and the README curl example use `hive.get_info`); ties the version
  stamping chain (part 01 section 2) to a queryable endpoint.

---

## The utility belt (used by every namespace)

- **Parsing** (`utilities/parse_argument_from_json.sql:4-185`):
  `parse_argument_from_json` (text; optional-vs-required),
  `parse_integer_/parse_bigint_argument_from_json` (accept JSON numbers OR
  numeric strings; a float must have a zero fractional part, else it raises;
  NULL passthrough),
  `parse_integer_array_argument_from_json` (an array of at most 5 JSON numbers).
- **Validation** (`utilities/valid_*.sql`): `valid_account`, `valid_permlink`,
  `valid_tag`, `valid_community`, `valid_date`, `valid_offset`, `valid_limit`,
  `valid_number`/`valid_bigint` (default + [min,max] + parameter name in the
  error), `valid_accounts` (arrays). Resolution: `find_account_id`,
  `find_comment_id` (live posts only), `find_category_id`, `find_tag_id`,
  `find_community_id`, `find_subscription_id`. `find_account_id` returns -1,
  the "no account" id (0 at 1.28.6), for an empty or NULL name and, without
  the check, for an unknown one; with the check an unknown name raises
  "Account <name> does not exist" (`utilities/find_account_id.sql:11-19`).
  Since 1.28.10 hivemind's account ids are HAF's account ids (part 02, section
  1.3 "Accounts"), and a database created by 1.28.6 or 1.28.8, which numbered
  accounts itself, cannot be upgraded in place: the upgrade raises "a full
  resync is required" (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`;
  part 02, section 7 "Upgrade machinery").
- **Rendering**: `json_date` - NULL / `infinity` / `9999-12-31...` all render
  as the sentinel **`1969-12-31T23:59:59`** (`utilities/json_date.sql:9-13`);
  `rep_log10` - the classic condenser formula (first-4-digits log trick,
  `(GREATEST(log10-9,0) * sign * 9) + 25`, 0 -> 25, ROUND 2)
  (`utilities/rep_log10.sql:1-22`) - note the *9 here vs the *7.5 variant
  used for notification scores (part 04). The logarithm is the floor of a float8
  log10 plus the fractional part of the log10 of the first four significant digits, so
  it can differ from an exact one by 0.01, and near powers of ten the float8 floor can
  round a digit up: 999999999999998 and 999999999999999 display 88.00 where an exact
  computation gives 79.00. The display scale is not bounded by 100: over the bigint
  range the values reach -65.00 and 115.00, the extremes just below 10^18 [computed in
  IEEE double arithmetic, not run on PostgreSQL]; `json_stringify_numeric`
  (`hivemind_app`) for bigint fields: a JSON number within +-(2^53-1), else a
  JSON string (`hive/db/sql_scripts/utility_functions.sql:160-171`).
- **Profiles**: `get_profiles(accounts, observer)` returns id/name/created/
  active/post_count/`rep_log10` reputation/`blacklists` (always `[]`)/
  stats{rank, following, followers}/`metadata.profile`, plus
  `context{followed, muted}` when an observer is given; `id` is
  `hive_accounts.id`, HAF's account id since 1.28.10. `metadata.profile` comes
  from `extract_profile_metadata`: the `profile` object (or the whole object)
  of posting_json_metadata, or of json_metadata when posting_json_metadata is
  empty, not JSON or shorter than 3 characters - one source, not a merge. At
  most 1000 names; since 1.28.10 an empty `accounts` array returns `[]`; any
  nonexistent account makes the call raise -32602 whose message (after
  `Assert Exception:`) is the JSON array of
  `{"<name>": "account does not exist"}` objects; a name given twice also makes
  the count differ, with an empty list of missing names, so the call raises with no
  account named [inferred from the code, not run]
  (`utilities/get_profiles.sql:16-29,51-85,87-105`;
  `utilities/extract_profile_metadata.sql:1-128`). Field rules at 1.28.12
  (`utilities/extract_profile_metadata.sql:36-123`): every field defaults to
  `''`; `name` (ignored when it starts with `@`) is cut to 47 characters plus
  `...` above 50 (since 1.28.10; above 20 at 1.28.6), `about` likewise above
  160, `location` above 30, `blacklist_description` and
  `muted_list_description` above 256; `website` is kept up to 100 characters
  and a non-empty value without `http://`/`https://` gets `https://` (since
  1.28.10; at 1.28.6 `http://`, even on an empty value); `profile_image` and
  `cover_image` are kept only as `http://`/`https://` URLs up to 1024
  characters.
- **Notifications rendering**: `get_notify_type_from_id` (ids 1-17 -> names,
  matching the Python `NotifyType`, part 02; since 1.28.10 it reads them from
  the array `get_notify_type_names()`, position = type id, and still raises
  for an unknown id) and `get_notify_message` -
  template strings with `<src>`/`<dst>`/`<payload>` substitution (e.g.
  `'<src> set your role to <payload>'`; `<comm>` for subscribe); since 1.28.8
  a mention reads `<src> mentioned you`, `... and 1 other` or
  `... and N others` (N = `number_of_mentions` - 1). Since 1.28.10
  `parse_notify_type_ids_from_json` reads the `type` filter of
  `bridge.account_notifications` (part 05): absent, null or `[]` means no
  filter, a non-array raises "invalid <arg> type", an unknown name "unknown
  notification type: <value>"
  (`utilities/notifications.sql:1-34,36-69,71-143`).
- **Misc**: `get_muted_accounts_list(observer)` (the `muted_id`s of
  `muted_accounts_by_id_view`: direct mutes plus the mutes of the accounts
  whose mute list the observer follows, one level; its only caller is the
  REST ops exclusion, which passes the id from `hafah_backend.get_account_id`,
  HAF's account id and since 1.28.10 also hivemind's; list methods read the
  view themselves; `utilities/get_muted_accounts_list.sql:2-20`,
  `hive/db/sql_scripts/hive_muted_accounts_by_id_view.sql:2-12`),
  `get_number_of_mentions_in_post`,
  `check_community`/`valid_community`, `is_superuser`
  (`hive/db/sql_scripts/is_superuser.sql`, used by the `--log_explain_queries`
  guard, part 01).

## REST surface recap (with parts 01/04)

32 GET routes at 1.28.12 (2 at 1.28.6; 5 at 1.28.8, which added `/sync-status`
and the two pending-reward routes), one function per file under
`endpoints/{accounts,blog,posts,communities,search,tags,other}/`, 1:1 with the
32 REST rules ahead of the catch-all in `rewrite_rules.conf:1-98` (prefix
regexes tried in order; the catch-all to `/rpc/home` is rule 33,
`rewrite_rules.conf:97`) and with the 32 OpenAPI paths.
Parameters are hyphenated (`page-size`, `start-author`, `truncate-body`). 21
routes are wrappers that pass their parameters to a JSON-RPC method through
`dispatch` (`utilities/rest_json_rpc_call.sql:30-101`): an absent parameter is
an absent argument, the method's defaults and ranges apply, `page-size` is its
`limit`, and a list comes back one row per element, so that PostgREST's own
`limit`/`offset` still trim it (per the in-code comment; the rewriter's GET
handling is part 01 section 10.1). The seven post routes take
`votes=full|summary|none` (default `full`; `summary` and `none` call the `_v2`
method, `summary` with `top_votes` 10). `/accounts/{account}/posts` passes `community` but
not `include_own` (`endpoints/accounts/get_account_posts.sql:118-145`); no route passes
`muted_reasons_filter` (`endpoints/posts/get_ranked_posts.sql:114-139`,
`endpoints/posts/get_post_discussion.sql:82-96`); the two vote routes return the
`database_api` presentation with observer -1, so no mute filter
(`endpoints/posts/get_post_votes.sql:109-117`, `endpoints/accounts/get_account_votes.sql:140-148`).
Rows are since 1.28.10 unless marked:

| Route (rewriter) | Function | Notes |
|------------------|----------|-------|
| GET `/accounts/{account}/operations` | `hivemind_endpoints.get_ops_by_account` | at 1.28.6 too; hafah delegation; muted-exclusion; reversed paging; irreversibility cache headers (Discovery 3) |
| GET `/blog/reblogs` (at 1.28.6 too), `/blog/votes` | `get_reblogs`, `get_votes` | native named args: `sort`, `tag`, `observer` (required), `page-size` (default 20, at most `max_posts_per_call`, out of range raises), `start-author`/`start-permlink`; the posts of one ranked feed page (`utilities/ranked_posts_overlay.sql:14-188`) without the observer's muted authors, in feed order; rows `reblog_status` (author, permlink, reblogged) or `vote_status` (author, permlink, voted, vote_percent), types at `endpoints/types/operation.sql:134-139,167-173` |
| GET `/version`, `/sync-status` (the latter since 1.28.8) | `get_version`, `get_sync_status` | REST twins of `hive.*` (Discovery 5) |
| GET `/accounts/{account}/pending-author-rewards`, `/pending-curation-rewards` (both since 1.28.8) | `get_account_pending_author_rewards`, `get_account_pending_curation_rewards` | HBD-denominated reward bases (liquid, vesting, direct), not payouts: of the account's unpaid, undeleted posts (author, beneficiaries, curators), or of its votes on such posts updated within 8 days of hivemind's head block; the HF21 50% curation share is hardcoded (hive-core KB `reference/economics.md`, section "Post Payout Calculation"); account through `hafah_backend.get_account_id` |
| GET `/accounts/{account}/relationships` | `get_account_relationships` | `accounts` = up to 100 comma-separated names; one row per distinct name, in listed order, with the five booleans of `bridge.get_relationship_between_accounts` |
| GET `/accounts/{account}/votes`, `/posts/{author}/{permlink}/votes` | `get_account_votes`, `get_post_votes` | own SQL over `list_votes`: the account's votes newest first (cursor `before` + `start-author`/`start-permlink`), or a post's votes by voter id after `start-voter`; `page-size` default 20, at most 1000 |
| GET `/posts/{author}/{permlink}/replies` | `get_post_replies` | every reply of the thread at any depth, from `bridge.get_discussion` (whose thread cap and, with an `observer`, mute filter apply, part 05), by `created` then author/permlink; keyset `start-author`/`start-permlink`; `page-size` default `least(20, max_posts_per_call)`, at most `max_posts_per_call` |
| GET `/accounts/{account}/...`: `profile`, `followers`, `following`, `follow-lists/{type}`, `follows-any-lists`, `subscriptions`, `notifications`, `notifications/unread`, `posts` | `get_account_profile`, `get_account_followers`, ... | wrappers of `bridge.get_profile`, `condenser_api.get_followers`/`get_following`, `bridge.get_follow_list`, `bridge.does_user_follow_any_lists`, `bridge.list_all_subscriptions`, `bridge.account_notifications`, `bridge.unread_notifications`, `bridge.get_account_posts` |
| GET `/posts`, `/posts/{author}/{permlink}`, `.../discussion`, `.../header`, `.../reblogged-by` | `get_ranked_posts`, `get_post`, `get_post_discussion`, `get_post_header`, `get_post_reblogged_by` | wrappers of `bridge.get_ranked_posts`, `bridge.get_post`, `bridge.get_discussion`, `bridge.get_post_header`, `condenser_api.get_reblogged_by` |
| GET `/communities`, `/communities/{name}`, `.../subscribers`, `.../roles` | `get_communities`, `get_community`, `get_community_subscribers`, `get_community_roles` | wrappers of `bridge.list_communities`, `bridge.get_community`, `bridge.list_subscribers`, `bridge.list_community_roles` |
| GET `/search/posts`, `/posts/{author}/{permlink}/similar` | `search_posts`, `search_similar_posts` | wrappers of `search-api.find_text` (`q` = `pattern`) and `search-api.find_similar` (Discovery 4) |
| GET `/tags/trending` | `get_trending_tags` | wrapper of `bridge.get_trending_topics`, not of `condenser_api.get_trending_tags` |
| GET `/` (root spec) | `hivemind_endpoints.home()` (no-arg) | at 1.28.6 too; the OpenAPI document (Discovery 2) |
| POST `/` -> `/rpc/home` | `hivemind_endpoints.home(JSON)` | at 1.28.6 too; the JSON-RPC dispatcher (part 01) |

`endpoints/types/operation.sql` defines the operation row type used by the ops
endpoint's OpenAPI schema and, at 1.28.12, the row types of the other own-SQL
endpoints (`reblog_status`, `vote_status`, `account_relationship`,
`account_vote`, `post_vote`, `pending_author_rewards`,
`pending_curation_rewards`) plus OpenAPI-only schemas of the JSON-returning
ones (35 component schemas in all; `endpoints/types/operation.sql:1-732`).

---

## Code References

| Component | File | Line | Purpose |
|-----------|------|------|---------|
| Hived-error masquerade | hive/db/sql_scripts/postgrest/utilities/exceptions.sql | 3-36 | assert_exception fabrication, assert_hash |
| Raise base + spacing hack | hive/db/sql_scripts/postgrest/utilities/exceptions.sql | 39-62 | JSON-in-SQLERRM contract |
| Method-not-found (-32602) | hive/db/sql_scripts/postgrest/utilities/exceptions.sql | 90-112 | Code choice + message shape |
| Unknown-method names | hive/db/sql_scripts/postgrest/utilities/get_api_method.sql | 59,92,184,225,250,273,300 | `<api>.<method>` in every router (since 1.28.10) |
| REST error mapping + wrappers | hive/db/sql_scripts/postgrest/utilities/rest_json_rpc_call.sql | 4-122 | raise_rest_exception, call/rows wrappers, `votes` modes, rest_page_size |
| OpenAPI dynamic home() | hive/db/sql_scripts/endpoints/endpoint_schema.sql | 1-3183 | swagger_url GUC substitution; STABLE |
| REST rewrite rules | rewrite_rules.conf | 1-98 | 32 REST prefix rules + the JSON-RPC catch-all |
| REST ops endpoint | hive/db/sql_scripts/endpoints/accounts/get_ops_by_account.sql | 149-215 | Cache headers, hafah call, reversed paging |
| REST reblogs endpoint | hive/db/sql_scripts/endpoints/blog/get_reblogs.sql | 89-117 | Native PostgREST signature |
| REST votes overlay | hive/db/sql_scripts/endpoints/blog/get_votes.sql | 94-123 | `vote_status` rows |
| Ranked-feed overlay | hive/db/sql_scripts/postgrest/utilities/ranked_posts_overlay.sql | 5-188 | Request check + page selection for `/blog/reblogs`, `/blog/votes` |
| REST version | hive/db/sql_scripts/endpoints/other/get_version.sql | 51-72 | Version fields, Cache-Control 2 s |
| REST sync status | hive/db/sql_scripts/endpoints/other/get_sync_status.sql | 49-92 | HAF readiness gate, last block, Cache-Control 0 |
| REST row types | hive/db/sql_scripts/endpoints/types/operation.sql | 1-732 | Composite row types + OpenAPI schemas |
| Search endpoint | hive/db/sql_scripts/postgrest/search-api/find_text.sql | 1-318 | pg_search gate, paradedb.score, keyset, `_v2` |
| Similar-post search | hive/db/sql_scripts/postgrest/search-api/find_similar.sql | 1-164 | more_like_this, pg_search gate |
| Query preprocessor | hive/db/sql_scripts/postgrest/utilities/preprocess_search_query.sql | 4-193 | plpython3u SECURITY DEFINER compiler, escaping |
| hive.get_info / db_head_state | hive/db/sql_scripts/postgrest/hive_api/*.sql | 2-36 / 1-19 | Version + head introspection |
| Parse helpers | hive/db/sql_scripts/postgrest/utilities/parse_argument_from_json.sql | 4-185 | Lenient coercion rules |
| Account resolution | hive/db/sql_scripts/postgrest/utilities/find_account_id.sql | 3-22 | -1 = no account |
| json_date sentinel | hive/db/sql_scripts/postgrest/utilities/json_date.sql | 9-13 | 1969-12-31T23:59:59 |
| rep_log10 | hive/db/sql_scripts/postgrest/utilities/rep_log10.sql | 1-22 | Display reputation formula (*9+25) |
| Profiles | hive/db/sql_scripts/postgrest/utilities/get_profiles.sql | 16-29,51-85,87-105 | Field set; `[]` for an empty list; missing accounts raise |
| Profile metadata | hive/db/sql_scripts/postgrest/utilities/extract_profile_metadata.sql | 1-128 | posting-over-json precedence; field caps |
| Notification rendering | hive/db/sql_scripts/postgrest/utilities/notifications.sql | 1-34,36-69,71-143 | Type names, type filter parser, message templates |
| Muted-accounts list | hive/db/sql_scripts/postgrest/utilities/get_muted_accounts_list.sql | 2-20 | REST ops exclusion |

## Cross-references to existing parts

- **Part 01**: home(JSON) dispatcher + error re-parsing; PGRST_DB_ROOT_SPEC
  and the rewriter routes; the OpenAPI version stamping at image build; the
  rewriter's GET -> form-encoded POST forwarding.
- **Part 02**: `custom.swagger_url` GUC set in `DbState.initialize`; the
  bookkeeping tables `hive.get_info` reads; plpython3u/pg_search extensions;
  HAF account ids and the refused in-place upgrade of an older database.
- **Part 04**: notification score formula (*7.5) vs display `rep_log10` (*9);
  the muted-list semantics behind `get_muted_accounts_list`.
- **Parts 05/06**: every endpoint's use of the parse/valid belt; the vote and
  post objects that consume `json_date`/`rep_log10`/`json_stringify_numeric`;
  the vote-free `_v2` post objects and the methods the REST wrappers call.
- **wax KB**: the hived-error masquerade exists precisely so wax-family error
  parsing works unchanged against hivemind (`reference/wax/api.md` error
  handling). Since wax 2.1.0 the TypeScript client raises such an error as a
  `WaxUnhandledAssertionError` whose `category` is `hivemind`, taken from the frame's data
  (read in the code, not run; research wax Part 01, section WasmManager: lifecycle and
  error translation).

## Open Questions

- `extract_profile_metadata` field-by-field sanitization: mapped at 1.28.12,
  see the Profiles bullet of the utility belt.
- `get_reblogged_posts.sql` (208 lines at 1.28.6) held the `reblog_status`
  type and five functions that selected the posts of `/blog/reblogs` and computed
  their `reblogged` flag (a LEFT JOIN on the reblogs), no blog-entry shaping; it is deleted at 1.28.12, where
  `utilities/ranked_posts_overlay.sql` selects the posts.
- The `assert_hash` constants are hardcoded per wrapper: seven distinct values
  over the 15 wrappers that attach hived-style data (nine share
  `3c4d5e6f7a8b9c0d1e2f`, method-not-found and parameter validation among
  them, `utilities/exceptions.sql:103,152`) - whether any client keys on them
  is unknown (source-only research).
- `response.headers` on `/blog/reblogs`: none at 1.28.12 either; the five
  functions that set Cache-Control are listed in Discovery 3.
