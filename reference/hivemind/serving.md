# Hivemind: Serving Internals (cheat sheet)

Anchor `1.28.11` (`b3353882bb`, the same commit as 1.28.10). Depth: findings
part 07 (+ 05 for the validator, 01 for the rewriter). SQL under
`postgrest/` (`home.sql`, `utilities/`) and `endpoints/`.

## Request flow

```
POST / (or any path no REST rule matches) -> rewriter -> /rpc/home -> home(JSON)
  -> jsonrpc '2.0' or absent; id, method required (params required unless whitelisted)
  -> legacy 'call' envelope unwrap (["api","method",[params]])
  -> dispatch(api, method, params) [-> lite_posts.intercept first when
     hivemind.lite_intercept = on] -> per-namespace router -> endpoint fn
GET  / (PostgREST direct) -> home() (no-arg overload = OpenAPI document)
GET  32 REST routes -> rewriter -> /rpc/<fn> (as a form POST) -> REST function
     (21 of them wrap a JSON-RPC method: rest_json_rpc_call -> dispatch, as above;
      a 22nd, /posts/{a}/{p}/replies, calls bridge.get_discussion the same way, through
      rest_post_call, and pages the result itself)
```

33 rewrite rules (`rewrite_rules.conf:1-98`): 32 REST GET routes at 1.28.11 (2
at 1.28.6, 5 at 1.28.8) and the catch-all to `/rpc/home`. They match path
prefixes whatever the HTTP method, so `home` gets only paths outside the 32
prefixes, such as `/` [inferred from the rules]. Since 1.28.10 the rewriter
forwards a GET to `/rpc/*` as a POST whose form body carries the query
parameters, except PostgREST's reserved names (`select`, `columns`,
`on_conflict`, names whose last dot-separated part is `limit`, `offset`,
`order`, `and` or `or`), which stay in the query string
(`docker/hivemind_nginx.conf.template:42-61`): GET `/` thus reaches PostgREST
as a POST to `/rpc/home` with an empty body, and which `home` overload answers
it was not verified (part 01, section 10.1). Since 1.28.10 the response carries
the request `id` with its JSON type (a string at 1.28.6; `home.sql:24-27`).
Routes and parameters: part 07, REST surface recap.

Parameterless-methods whitelist (home.sql): `call`, `hive.db_head_state`,
`condenser.get_trending_tags`, `bridge.list_pop_communities`,
`bridge.get_payout_stats`, `bridge.get_trending_topics`,
`bridge.list_muted_reasons_enum` - none of the 14 methods added since 1.28.10.
`dispatch` routes no `condenser` namespace: `condenser.get_trending_tags` gets
-32601 "Api not found condenser", and `condenser_api.get_trending_tags`
without `params` gets "this method requires parameters" (`home.sql:36-43`;
part 06, Cross-references to existing parts).

## The validator (`validate_json_arguments`)

- Accepts object OR positional array; positional args map to names via the
  **key order** of the expected-args literal (JSON, not JSONB - order is the
  contract). A 1-element array holding an object unwraps.
- `_min_args_number`: minimum arity for legacy-`call` arrays + the threshold
  for raising "unexpected keyword" (mimics old Python error ordering).
- Types: `number` leniently accepts number/string/null/array (finished by
  `valid_number`); others exact-or-null, or since 1.28.10 any type of a `|`
  list (`"string|array"`; declared only by `bridge.query_json_metadata`,
  `utilities/validate_json_arguments.sql:96-97`); per-param custom error messages.

## Error contract

- Functions RAISE a JSON string `{"code","message"[,"data"]}`; `home()`
  re-parses SQLERRM into the JSON-RPC error object.
- Prominent errors (15 of the 21 error wrappers) attach
  `build_hived_error_data`: a fabricated hived `assert_exception` (code 10,
  fake stack frame, a hardcoded `assert_hash` per wrapper, seven values in
  all) - "WAX-compatible" so client libs parse hivemind errors like node
  errors (the layout; hived sends its own asserts as -32002 or -32003, part 07,
  Key Discovery 1). The deleted-post error (-31999 `Invalid parameters`, string
  `data`) attaches none (`utilities/exceptions.sql:187-203`).
- Unknown method in a known api => JSON-RPC code **-32602** with
  `Assert Exception:unknown method: <api>.<method>` (deliberately not -32601;
  since 1.28.10 every router names it so, e.g. `bridge.get_postz`, where at
  1.28.6 bridge, tags_api, database_api, hive and search-api glued a prefix on
  without a dot, `bridge_apiget_postz`;
  `utilities/get_api_method.sql:59,92,184,225,250,273,300`). Unknown api
  namespace => plain **-32601** `Api not found <api>` with no fabricated data
  (`utilities/dispatch.sql:39`, `exceptions.sql:114-125`).
- 24 functions in `utilities/exceptions.sql` - the builder, two raise bases
  and 21 wrappers (validation, deleted
  post, nonexistent account/category/tag, array-length, unexpected-keyword...).
- REST (since 1.28.10): a wrapper endpoint re-raises the JSON-RPC error through
  `raise_rest_exception` as a plain PostgREST error - the JSON-RPC `message`
  (`Assert Exception:` prefix included) as message, a string `data` as detail,
  an object `data` (the assert payload) dropped; HTTP 400 per the in-code
  comment, `code` `P0001` in the REST tests; the texts name the JSON-RPC
  arguments (`limit` for `page-size`) (`utilities/rest_json_rpc_call.sql:4-46`).
  The custom REST endpoints raise their own messages; a JSON-RPC helper error
  inside one reaches PostgREST as its whole JSON text.

## Utility belt

| Helper | Behavior |
|--------|----------|
| parse_argument_from_json / parse_integer_ / parse_bigint_ / parse_integer_array_ | optional-vs-required; numeric strings accepted; a float with a fractional part raises (not floored); arrays of at most 5 JSON numbers |
| valid_account/permlink/tag/community/date/offset/limit; valid_number/bigint | normalization + range + parameter name in the error |
| find_account_id / find_comment_id / find_category_id / find_tag_id / find_community_id | resolution (comments: live posts only; accounts: -1, the "no account" id (0 at 1.28.6), for an empty or NULL name and, unchecked, an unknown one) |
| json_date | NULL / 'infinity' / 9999-12-31 -> sentinel **1969-12-31T23:59:59** |
| rep_log10 | display reputation `GREATEST(log10-9,0)*sign*9+25` (0 -> 25, ROUND 2; the floor of log10 plus the fractional log10 of the first four significant digits; -65.00..115.00, not capped at 100; float8 edges near powers of ten, findings part 07) - contrast notification scores `*7.5+25` |
| json_stringify_numeric | bigint fields: a JSON number within +-(2^53-1), else a JSON string |
| get_notify_type_from_id / get_notify_message / parse_notify_type_ids_from_json | type names 1-17 (since 1.28.10 from the array `get_notify_type_names()`); `<src>/<dst>/<payload>` templates; a mention reads `mentioned you`, `... and 1 other` or `... and N others` (since 1.28.8); the parser reads the `type` filter of `bridge.account_notifications` (since 1.28.10) |
| get_muted_accounts_list | the `muted_id`s of `muted_accounts_by_id_view`: direct mutes + the mutes of followed mute lists (one level); only caller the REST ops exclusion (list methods read the view themselves) |
| get_profiles / extract_profile_metadata | profile objects; `metadata.profile` from posting_json_metadata, or from json_metadata when that is empty, not JSON or under 3 characters (one source, not merged); at most 1000 names, `[]` for none (since 1.28.10), a missing account raises -32602 |

Sources at 1.28.11: `utilities/parse_argument_from_json.sql:66-70,117-121,162-177`,
`utilities/find_account_id.sql:11-19`, `utilities/rep_log10.sql:1-22`,
`hive/db/sql_scripts/utility_functions.sql:160-171`,
`utilities/notifications.sql:1-34,36-69,71-143`,
`utilities/get_muted_accounts_list.sql:2-20`,
`hive/db/sql_scripts/hive_muted_accounts_by_id_view.sql:2-12`,
`utilities/get_profiles.sql:51-85`, `utilities/extract_profile_metadata.sql:13-34`.

Account ids: since 1.28.10 `hive_accounts.id` is HAF's account id (so are the
profile `id`s), and -1 is the "no account" id; a database created by 1.28.6 or
1.28.8, which numbered accounts itself (`haf_id`), cannot be upgraded in place:
the upgrade raises "a full resync is required"
(`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`; part 02, Key
Discovery 2 and section 7 Upgrade machinery).

## GUCs (operator/deploy knobs)

| GUC | Purpose |
|-----|---------|
| hivemind_app.max_posts_per_call | post-list page cap, default 20 (ALTER DATABASE ... SET) |
| custom.swagger_url | host of the OpenAPI REST call examples; `hive` always sets it to the placeholder `{hivemind-host}` (`--swagger-url` is parsed but never applied) |
| response.headers | Cache-Control set by five REST fns: the ops fn max-age=31536000 when its `to-block` resolves at or below HAF's irreversible block, else 2 (no `to-block` -> 2); pending-author/curation rewards (since 1.28.8) and `/version` (since 1.28.10) 2; `/sync-status` (since 1.28.8) 0 |
| hivemind.lite_intercept | since 1.28.10: `on` makes `dispatch` offer every call (REST wrappers included) to `lite_posts.intercept`, a function hivemind does not install, and return its non-NULL result; hivemind never sets it (per the PostgREST README the lite_posts installer does, with ALTER DATABASE ... SET) |

Sources at 1.28.11: `hive/conf.py:17,340-346`, `hive/db/db_state.py:364`;
`endpoints/accounts/get_ops_by_account.sql:181-185`,
`endpoints/accounts/get_account_pending_author_rewards.sql:90`,
`endpoints/accounts/get_account_pending_curation_rewards.sql:69`,
`endpoints/other/get_version.sql:59`, `endpoints/other/get_sync_status.sql:59`;
`utilities/dispatch.sql:11-18`, `hive/db/sql_scripts/postgrest/README.md:5-23`.

## OpenAPI self-description

`endpoints/endpoint_schema.sql` EXECUTEs a dynamic
`CREATE OR REPLACE FUNCTION hivemind_endpoints.home() RETURNS json` (STABLE
since 1.28.10) embedding the OpenAPI 3.1.0 document with `custom.swagger_url`
substituted as the host of each path's REST call example
(`endpoints/endpoint_schema.sql:24-37,3174-3180`); with
`PGRST_DB_ROOT_SPEC=home`, GET / serves it while POST / hits `home(JSON)` -
one name, two overloads, two protocols (through the rewriter GET / arrives as
a POST to `/rpc/home`, see Request flow). Spec version stamped at image build.
At 1.28.11 the document has 32 paths, all GET, and 35 component schemas (2 and
7 at 1.28.6); its `servers` URL is the relative `/hivemind-api`.

## search pipeline

`find_text` -> gate on `pg_search` extension (raises if absent) ->
`preprocess_search_query` (plpython3u SECURITY DEFINER: quoted phrases, +/-,
title:/body: fields, unclosed-quote repair; at 1.28.11 words, +/- terms and
unquoted field values are lowercased and every ASCII punctuation character in
them backslash-escaped, phrases escape `\` and `"` (a standalone phrase takes
the character after a `\` literally), a term without a letter, digit or So
symbol is dropped, and nothing left -> `[]`;
`utilities/preprocess_search_query.sql:14-39`) -> BM25 query on the partial
top-level-posts index; sort `relevance` = `paradedb.score` (ties: post id
desc), `created` = post id desc. Since 1.28.10 `start_author`/`start_permlink`
are an exclusive keyset over all matches, and a start post that misses the
pattern, the `author` filter or the top-level condition raises -32602 "start
post does not match the search pattern"
(`postgrest/search-api/find_text.sql:124-150`).

`find_similar(author, permlink, limit, observer, truncate_body)` (since
1.28.10): same gate -> `[]` unless the given live post is top-level ->
pg_search `more_like_this` over its title and body -> without the post itself
and the observer's muted authors -> up to `limit` bridge post objects (score,
then post id, desc); no paging, no query compiler
(`postgrest/search-api/find_similar.sql:53-61,81-96`). Since 1.28.10 both
methods have a `_v2` form (+ `top_votes` [0,10] before `truncate_body`,
vote-free post objects; part 05).

## Cross-app touchpoints at serve time

- Reputation: reptracker tables via the `hive_accounts_view` join on
  `hive_accounts.id`, HAF's account id since 1.28.10 (`haf_id` at 1.28.6;
  `hive/db/sql_scripts/hive_accounts_view.sql:18`) - one hardcoded
  `reptracker_app.` ref left in the scoring paths, `reputation_score()` (two at
  1.28.6; `hive/db/sql_scripts/massive_sync.sql:4881-4887`; part 04, Key
  Discovery 7).
- Account history: `hafah_backend.get_ops_by_account` behind the REST ops
  endpoint (muted-exclusion, reversed paging); `hafah_backend.get_account_id`
  also resolves the account of the two pending-reward endpoints (since 1.28.8;
  `endpoints/accounts/get_account_pending_author_rewards.sql:82`,
  `endpoints/accounts/get_account_pending_curation_rewards.sql:63`).
- HAF: `hivemind_app.blocks_view`/`context_data_view` for head state;
  `unread_notifications` reads RAW `hive.blocks_view` for the lastread block
  (documented perf choice). REST: the ops endpoint resolves its range with
  `hive.convert_to_blocks_range` and compares the end with
  `hive.app_get_irreversible_block()` for its cache header
  (`endpoints/accounts/get_ops_by_account.sql:169,181`); `/sync-status` (since
  1.28.8) reads `hafd.contexts` and `hive.get_app_current_block_age`, and
  raises SQLSTATE 55000 while `hive.is_instance_ready()` is false
  (`endpoints/other/get_sync_status.sql:66-71,87`; HAF part 03, section 4 The
  stages state machine).
