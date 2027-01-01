# Hivemind Reference (social API layer)

Compact lookup layer for **hivemind** - the HAF app that maintains Hive's social
state (posts, votes, follows, communities, notifications) and serves the social
APIs (`bridge`, `condenser_api`, ...). Depth lives in
`../../research/hivemind/findings/` (8 parts, fully `file:line`-cited).

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`, tagged
2026-12-27; merged into `master` by `a4abbaa65` with the same tree). It is `1.28.11`
(`b3353882bb`, the same commit as `1.28.10`) plus a flat retry of foreign-key changes and a
new connection from the rewriter to PostgREST: the SQL, so the schema, the indexing
functions and the API, is the same. Runs on **HAF 1.28.12** (`8fde41c10a`, the HAF KB
anchor), which embeds hived one commit after `1.28.11` (`523aafd5cd`, the hive-core KB
anchor), without protocol changes.
Version is git-tag-driven (versioningit). The release commit is on `develop`,
whose history diverged from 1.28.6's: neither `1.28.6` nor `1.28.8` (final tags
of the `master` lineage) is its ancestor; rc tags are scattered
(findings part 01, section 2).

## Quick Lookup

| I need to know... | Doc |
|-------------------|-----|
| Components, CLI, Docker images, install/roles, HAF context, config | [architecture.md](architecture.md) |
| Tables, views, indexes, FKs, id encodings, enums | [schema.md](schema.md) |
| Sync loop, massive/live pipelines, crash safety, finalization | [sync.md](sync.md) |
| Which op does what to which table (op map + domain semantics) | [operations.md](operations.md) |
| API methods: all namespaces, params, limits, response objects | [api.md](api.md) |
| Dispatcher, errors, validator, utilities, REST/OpenAPI, search | [serving.md](serving.md) |

## Key Numbers

- **2 halves**: Python indexer (fills `hivemind_app`) + pure PL/pgSQL server
  (PostgREST serves `hivemind_endpoints`; openresty rewriter in front).
- **Irreversible-only**: non-forking HAF context `hivemind_app`.
- **2 stage sets**, applied at every `hive sync` start: an initial sync (until
  its first finalization completes) runs `MASSIVE_WITHOUT_INDEXES` (>= 101
  blocks behind), then `live`; a catch-up runs `MASSIVE_WITHOUT_INDEXES`
  (>= 2,000,000), `MASSIVE_WITH_INDEXES` (>= 101), `live`. Batches: 10,000
  blocks in `MASSIVE_WITHOUT_INDEXES` (default of `--massive-sync-batch-blocks`),
  1000 in `MASSIVE_WITH_INDEXES` (1.28.6: one set, 201600 / 101, 1000-block
  batches).
- **23 core tables** + 9 LOGGED marker/state + 17 UNLOGGED staging tables (+ 4
  Stage B handoff relations); **52 secondary indexes** (46 HAF-registered for
  massive-sync drop/restore); **13 FKs** (all DEFERRABLE NOT VALID).
- **86 JSON-RPC method branches** in 7 namespaces: bridge 36, condenser_api 23
  (2 stubs), tags_api 11 (1 stub), follow_api 7, database_api 3, hive 2,
  search-api 4 (72 at 1.28.6: bridge 25, search-api 1) - plus **32 REST GET
  endpoints** (2 at 1.28.6) and a GET-/ OpenAPI document.
- **3 schemas** (`hivemind_app`, `hivemind_endpoints`,
  `hivemind_postgrest_utilities`), **2 roles** (`hivemind` owner/sync/anon,
  `hivemind_user` query).
- Python **>= 3.14** (image ships 3.14); **PostgREST v12.0.2** per the README (the
  image is pinned by commit, findings part 01); `plpython3u`
  REQUIRED; ParadeDB `pg_search` optional (BM25 search).
- Community support starts at block **37,500,000** (default
  `--community-start-block`).
- Notifications: **90-day** retention/window; vote notifications need
  rshares >= 10e9 AND value >= 0.02 HBD; scores 0-100, default min_score 25.
- Page sizes: `hivemind_app.max_posts_per_call` GUC, default **20**;
  `bridge.get_discussion` returns at most **4000** posts per thread (fixed in
  code; 2000 at 1.28.6). Votes: at most **1000** of a post's votes in any
  response (the cap of the embedded `active_votes`); the `_v2` methods (since
  1.28.10) embed no vote list (`observer_vote`, up to 10 `top_votes`), and
  `bridge.list_votes` and REST `/posts/{author}/{permlink}/votes` page past
  1000.

## Important Non-Obvious Facts

**Deployment / installation**
- `hive server` is REMOVED (raises; PostgREST replaced it). The container
  `server` command runs `start_postgrest.sh`.
- `install_app.sh` hard-requires **HAfAH roles** (unconditional grants) and
  asserts the **reputation_tracker schema** exists. Install order: HAF ->
  reptracker -> hivemind indexer -> server.
- Install sets database-wide `join_collapse_limit`/`from_collapse_limit` = 16
  and **disables JIT**; the upgrade script ASSERTS these and aborts otherwise.
- **No in-place upgrade from 1.28.6** (or 1.28.8): the table upgrade first
  refuses a `hive_accounts` with a `haf_id` column and rows - "a full resync
  is required" (uninstall, sync again) - as account ids are HAF's since
  1.28.10. `hive sync` exits 1 while the recorded table-schema digest is
  missing or differs from the code's; `build_schema` applies the pending table
  upgrade (findings part 01, section 7.4).
- On an initial sync (with superuser) hivemind runs `ALTER SYSTEM SET
  fsync=off, full_page_writes=off` on entering `MASSIVE_WITHOUT_INDEXES` -
  **cluster-wide**, persisted in postgresql.auto.conf, restored at the live
  transition and by the stop handler.
- Massive sync keeps the tables LOGGED (since 1.28.10); tables an older
  hivemind left UNLOGGED are SET LOGGED before the index restore. Only while
  one remains does the startup check run (a PostgreSQL crash truncates
  UNLOGGED tables): HAF context ahead + no `hive_accounts` row id 0 (the
  seeded `miners` at 1.28.12) -> truncate, reseed, resync from 0.
- The repo's own README/CLAUDE.md are stale at the anchor: no `haf` submodule
  exists, no SQLAlchemy (psycopg2 only), Python is >= 3.14 not 3.10.
- Manual `docker build` without `--build-arg COMMON_CI_REF=...` fetches HAF
  helper scripts from common-ci-configuration `develop` (moving target).

**Data model / indexer**
- The whole SQL API (views + functions) is **redeployed on every indexer
  start**; the reptracker schema binds via `search_path` at CREATE time - but
  ONE reference hardcodes `reptracker_app.` (in `reputation_score()`, which
  every reputation-scored notification writer calls, mentions included), so with a
  custom `--reptracker-schema-name` the runtime code fails to install unless a
  `reptracker_app` schema also exists, whose values the scores then read
  [inferred: the SQL function's body is checked at creation] (upstream-worthy).
- Reputation is never stored in hivemind - it joins from reputation_tracker
  on `hive_accounts.id`, which is HAF's account id since 1.28.10 (-1 means "no
  account"; 1.28.6 used 0 and kept HAF's id in a `haf_id` column).
  (`Reputations.flush` exists but has NO callers.)
- Post identity includes `counter_deleted` (permlink reuse after delete);
  always filter `counter_deleted = 0` (the `live_*` views do).
- `effective_comment_vote` rshares are scaled **x1,000,000 before block
  905693** (early-chain denomination).
- The BM25 index is NOT HAF-registered (the reason its registration note
  gives, a pg_search MetaPage blocking UNLOGGED conversion, dates from older
  versions) - dropped by hivemind only when an initial sync drops the indexes,
  built at the start of finalization when missing.
- `nai_currency_map` seeds VESTS with the protocol's precision **6** (since
  1.28.8; 3 at 1.28.6); no `to_nai` caller converts VESTS (only HBD paths).
- `hive_state.hivemind_git_date` is TIMESTAMP on fresh installs but
  TIMESTAMPTZ where the upgrade script adds the column (type drift).

**API behavior**
- JSON-RPC positional params map to names via the **key order** of each
  endpoint's expected-args literal (deliberately JSON, not JSONB) - key order
  IS the API contract; a `_v2` name has its own literal (`top_votes` before
  `truncate_body` in `get_ranked_posts_v2`), so its positions differ.
- JSON-RPC errors masquerade as hived `assert_exception` payloads
  ("WAX-compatible"), except the deleted-post error -31999, the -32600 format
  errors and the bare-string replies "id required", "no method passed" and "this
  method requires parameters" (findings part 07); unknown methods return
  code **-32602** (not -32601) with
  `Assert Exception:unknown method: <api>.<method>`; only an unknown API
  namespace returns -32601 `Api not found <api>`. The REST endpoints that wrap
  JSON-RPC methods re-raise their errors as plain PostgREST errors, without
  that payload.
- `stats.muted_reasons` in responses is an array of reason numbers, e.g. `[0, 3]`,
  left out when empty: the bits set in the stored bitmask (0-2) PLUS the
  runtime-computed 3 (`MUTED_REPUTATION`) and 4 (`MUTED_ROLE_COMMUNITY`).
- Two reputation formulas: display `rep_log10` = `GREATEST(log10|rep|-9,0)*sign*9+25`
  (0 and any |rep| below 10^9 -> 25, rounded to 2 decimals; the floor of log10 plus the
  fractional log10 of the first four significant digits);
  notification scores use `*7.5+25`. Condenser post objects return RAW
  reputation; bridge objects return `rep_log10`.
- Condenser's ranked dispatch detects communities by the `hive-` name prefix
  and has **no community branch for payout sorts** (falls through to per-tag) -
  a real bridge-vs-condenser divergence.
- `bridge.does_user_follow_any_lists` checks ONLY `follow_blacklisted`;
  `bridge.normalize_post` does zero validation (both faithful Python ports).
- `json_date` renders NULL/infinity as sentinel `1969-12-31T23:59:59`.
- With PostgREST's root spec `home`, GET / serves the **OpenAPI document**
  from a dynamically-recreated no-arg `home()` overload (STABLE since 1.28.10;
  the `custom.swagger_url` GUC baked in is always the placeholder
  `{hivemind-host}`, as `--swagger-url` is never applied); POST / is JSON-RPC
  via `home(JSON)`. Through the rewriter, GET `/` reaches PostgREST as a form
  POST to `/rpc/home` (since 1.28.10); which overload answers is not verified.
- The REST ops endpoint sets `Cache-Control: max-age=31536000` when the
  request's `to-block` resolves to a block at or below HAF's irreversible
  block (else, and always without `to-block`, `max-age=2`) - CDN-cacheable
  history; `/version` and the two pending-reward endpoints set 2 s,
  `/sync-status` 0.
- `search-api.find_text`, and since 1.28.10 `find_similar` and the `_v2` form
  of each, require `pg_search`; `find_text` patterns are compiled to
  ParadeDB syntax by a plpython3u SECURITY DEFINER function, which lowercases
  terms, backslash-escapes ASCII punctuation and drops terms without a letter,
  digit or Unicode So symbol (a pattern with nothing left returns `[]`);
  `find_similar` compiles no user text.
- Only the `follow`, `reblog`, `community`, `notify` custom_json ids are
  interpreted (staged by their `custom_json_type_id` in
  `hafd.custom_json_types`; since 1.28.10 hivemind requests no custom_json
  index).

**L1 consistency (findings part 08 - hivemind vs hive-core)**
- **vop 80 (`account_created`) is not staged** - a LATENT gap: accounts
  created purely by hardfork code would be missing from `hive_accounts`.
  Harmless on mainnet today (both treasury names, `steem.dao` and
  `hive.fund`, were pre-registered as ordinary accounts months before their
  hardforks - verified empirically, production profiles/follows work), but
  it bites on fresh chains (testnet/mirrornet) and for any future
  hardfork-created account.
- Social custom_jsons signed with ACTIVE authority are valid on L1, but the
  processor of each such operation skips them (it requires exactly one posting
  auth and no active auth).
- bridge's `author_payout_value` = payout - curator, which INCLUDES the
  beneficiary cut (the vop's misnamed `total_payout_value` is actually
  author-only; hivemind's `payout` reconstruction is correct). Condenser
  objects have no `author_payout_value` and write the same difference into
  `total_payout_value` for a paid-out post, whether or not the method adds the
  get_content extras (findings part 08, Key Discovery 5).
- Nothing writes `hive_posts.is_declined`: no release from 1.24.0 to 1.28.12
  has a writer (the posts cache table before the 2020 rewrite had one). Since
  1.28.8 two pending-rewards REST endpoints read it, in branches that never
  fire. It is always FALSE - anyone querying the column directly gets silently
  wrong data. Infer payout-decline from `max_accepted_payout = '0.000 HBD'`;
  note that declined posts still rank: in the payout sorts by pending payouts
  that are never paid, in trending and hot by votes and age like any post.
- All real-op timestamps (created_at/updated_at/last_update) are the previous
  block's time - 3 s before their block, more after a missed slot (deliberate
  old-Python compat); vop-derived times are exact.
- Verified-exact L1 constants: pre-905693 rshares x1e6 = the HF1 vesting
  split; safe-cashout block 10629455 = HF17; comment_payout_update's
  final-only emission; cumulative pre-HF19 reward vops (last-writer is
  correct); ECV fires for unvotes too.

## Findings map (depth)

| Part | File |
|------|------|
| 01 Architecture & deployment | `../../research/hivemind/findings/01-architecture-deployment.md` |
| 02 Schema & data model | `.../02-schema-data-model.md` |
| 03 Sync internals | `.../03-sync-internals.md` |
| 04 Operation semantics | `.../04-operation-semantics.md` |
| 05 Bridge API | `.../05-bridge-api.md` |
| 06 Legacy namespaces | `.../06-legacy-apis.md` |
| 07 Serving internals | `.../07-serving-internals.md` |
| 08 L1 consistency cross-check | `.../08-l1-consistency.md` |
