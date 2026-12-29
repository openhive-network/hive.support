# Hivemind: Architecture & Deployment (cheat sheet)

Anchor `1.28.12` (`d280197685`); runs on HAF `1.28.12`
(`8fde41c10a`), the HAF KB's anchor. Depth: findings part 01. Paths are
hivemind-repo-relative.

## Dataflow

```
hived -> HAF (haf_block_log)                                [HAF KB]
           |  hive.app_next_iteration('hivemind_app')       Python: hive sync
           v
       hivemind_app schema (posts/votes/follows/...)
           |  hivemind_endpoints.* (PL/pgSQL)
           v
       PostgREST port 8080  <-  openresty rewriter port 80  <-  clients
```

## CLI (`hive`, default mode `sync`; `mocker` = test-data injector)

| Mode | Effect |
|------|--------|
| `build_schema` | Create schemas + tables + runtime SQL, no sync; on an installed database whose recorded table-schema digest differs from the code's, also applies the table upgrade (`hive/db/db_state.py:355-362`) |
| `upgrade_schema` | Run upgrade scripts, then build runtime SQL |
| `sync` | The consume loop; refuses to start (exit 1) while the recorded table-schema digest differs (`hive/db/db_state.py:341-344`, `hive/indexer/sync.py:107-111`) |
| `status` | DbState status dump |
| `completion` | Bash completion file |
| `server` | REMOVED - raises (use container `server` -> start_postgrest.sh) |

Table-schema digest (since 1.28.10): the SHA-256 of `upgrade/upgrade_table_schema.sql` and
`upgrade/upgrade_runtime_migration.sql`, recorded in `hivemind_app.hive_table_schema` by
`setup()` and by the upgrade; a database recording another digest, or none, is behind
(`hive/db/schema.py:451-477`, `hive/db/db_state.py:341-362`). **No in-place upgrade from
1.28.6**: at 1.28.12 account ids are HAF's account ids and -1 means "no account" (1.28.6
numbered accounts itself, HAF's id in `haf_id`, 0 = "no account"; findings part 02, section
"1.3 Accounts"), and the table upgrade first raises "... a full resync is required (uninstall
hivemind and sync it again)" when `hive_accounts` has a `haf_id` column and rows, as every
database set up by 1.28.6 (or 1.28.8) has (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`):
1.28.6 -> 1.28.12 is an uninstall and a full sync.

Key options (CLI > ENV > `./hive.conf`): `--database-url` (`DATABASE_URL`),
`--test-max-block` (stop + finalize indexes), `--community-start-block`
(d=37500000; 0 registers no community, a testnet needs a small positive value), `--reptracker-schema-name` (d=`reptracker_app`), `--max-batch`
(d=NULL -> stage decides), `--max-workers` (d=6; parsed, read by no code), `--prometheus-port`,
`--log_explain_queries` (superuser only), mock paths
(`MOCK_BLOCK_DATA_PATH`/`MOCK_VOPS_DATA_PATH`). DB layer: psycopg2 (SA-style
`:param` converted internally). Source: `hive/conf.py`, `hive/cli.py`.

Massive-sync options (since 1.28.10; env var = the name upper-cased, `_` for `-`;
`hive/conf.py:125-227`; what they do: findings part 03): `--massive-sync-batch-blocks`
(d=10000, the `MASSIVE_WITHOUT_INDEXES` batch), `--massive-sync-pipelined` (d=true),
`--massive-vote-workers` / `--massive-post-workers` / `--massive-payout-workers` (d=4 each),
`--catch-up-fk-drop-blocks` (d=50000), `--vacuum-workers` / `--finalization-workers` (d=4),
`--compaction-horizon-wait` (d=no limit), `--post-live-compaction` (d=true),
`--votes-order-maintenance-work-mem` (d=`1GB`), `--massive-sync-prefetch-work-mem`
(d=`256MB`, work_mem floor of the operations prefetch load); debug:
`--test-pipeline-kill POINT:BLOCK` (`hive/conf.py:247-263`).

## Docker images

| Image | Contents |
|-------|----------|
| `instance` | python:3.14-slim-bookworm base (stage `runtime-build`; the `runtime` stage is `FROM ${RUNTIME_IMAGE}`, default `runtime-build`, since 1.28.10; `Dockerfile:9,13,63`), uid-4000 `haf_admin` and uid-1000 `hivemind` users (`Dockerfile:50,54`), venv+wheel, PostgREST binary from the common-ci-configuration image pinned by commit (`Dockerfile:5,11`; v12.0.2 per the README and that image's Dockerfile as read in the 1.28.6 pass), scripts as `/home/hivemind/app`, mock data, bundled reptracker+hafah apps; `STOPSIGNAL SIGINT` |
| `postgrest-rewriter` | openresty 1.27.1.1-1-alpine + `hivemind_nginx.conf.template` + `rewrite_rules.conf`; port 80 proxy -> `hivemind-postgrest-server:8080` (hardcoded name, looked up at request time through the DNS servers in env `RESOLVER` (since 1.28.10), default `127.0.0.11`, Docker's embedded DNS, never `/etc/hosts`; an address is kept 10 s, the last known one while DNS fails; since 1.28.12 idle connections to PostgREST are reused, at most 64 per worker), port 81 `/health` -> 204 (`Dockerfile.rewriter:1-7`, `docker/rewriter_entrypoint.sh:4-17`, `docker/hivemind_nginx.conf.template:24-35,84-148,159-165`) |

Entrypoint commands (`docker_entrypoint.sh`): `setup`/`install_app`
(setup_postgres -> [--with-apps: reptracker+hafah] -> install_app ->
[--add-mocks] -> `hive build_schema`|`upgrade_schema`), `sync`
(optional `--install-app` first; writes healthcheck start marker), `server`
(exec start_postgrest.sh), `uninstall_app`. With `LOG_FILE` (alias `LOG_PATH`) set, the
entrypoint also logs to that file, appending (since 1.28.10;
`docker/docker_entrypoint.sh:8-14`). Healthcheck
(`docker/block-processing-healthcheck.sh:12-33`): the context's `hafd.contexts.last_active_at`
within the last 60 s and after the container start (HAF updates it on `app_next_iteration`
and other context calls, not per processed block: HAF KB part 02, section "`hafd.contexts`")
OR head >= HAF irreversible head (`hafd.hive_state.consistent_block`).

Deployment: haf_api_node (`HIVE_API_NODE_VERSION` selects both images).
Order: **HAF -> reputation_tracker -> hivemind indexer -> server + rewriter**.

## Roles, schemas, database settings

| Item | Value |
|------|-------|
| Roles | `hivemind` (HAF app role; schema owner; sync; PostgREST anon), `hivemind_user` (query; base group `hive_applications_group`; optional `--statement-timeout`) |
| Schemas | `hivemind_app` (data), `hivemind_endpoints` (API), `hivemind_postgrest_utilities` (helpers) - all owned by `hivemind` |
| DB settings at install | `join_collapse_limit`=16, `from_collapse_limit`=16, `jit`=off (database-wide; upgrade ASSERTS them), `GRANT CREATE ON DATABASE` to hivemind |
| Extensions | `plpython3u` REQUIRED (search preprocessor); `pg_search` optional (BM25; created with `CASCADE` since 1.28.8, `hive/db/schema.py:50-60`; every start logs whether full-text search is usable, since 1.28.10, `hive/db/schema.py:63-99`, `hive/db/db_state.py:364,373-394`) |
| Cross-app grants | reptracker_owner+user -> hivemind; hafah_owner -> hivemind, hafah_user -> hivemind_user (UNCONDITIONAL - HAfAH must exist) |
| Uninstall | `hive.app_remove_context` + DROP SCHEMA hivemind_app CASCADE + DROP OWNED BY/ROLE hivemind |

## HAF integration

- Context `hivemind_app` = schema name; **non-forking** (irreversible only).
  `prepare_app_context` creates it so (an existing context it sets non-forking) and opts it
  in to HAF's early block processing when HAF has `hive.app_context_set_early_block_processing`
  (since 1.28.10; HAF >= 1.28.10 with hived's `psql-massive-index-policy=keep-monotonic`:
  HAF KB part 03, section "4. The stages state machine"). It runs when `setup()` creates the
  schema and in the data-loss recovery, not at every start
  (`hive/indexer/hive_db/haf_functions.py:57-79,122-142`; `hive/db/schema.py:191`,
  `hive/indexer/sync.py:652`).
- Stages, two sets (`hive/indexer/hive_db/haf_functions.py:14-37`): initial sync =
  `MASSIVE_WITHOUT_INDEXES` (>= 101 behind, batch `--massive-sync-batch-blocks`, d=10000),
  `live`; catch-up = `MASSIVE_WITHOUT_INDEXES` (>= 2,000,000 behind, batch d=10000),
  `MASSIVE_WITH_INDEXES` (>= 101, batch 1000), `live` - plus HAF's `wait_for_haf` (">=" and
  stage mechanics: HAF KB part 03, section "4. The stages state machine"). A new context gets
  the initial set; every `hive sync` start writes the set that applies, initial while
  `hive_state.last_completed_block_num` <= 1, when it differs
  (`hive/indexer/sync.py:115-116,127-130`, `hive/db/db_state.py:1153-1166`); finalization's
  completion step switches to the catch-up set (`hive/db/db_state.py:1806`) and the upgrade
  rewrites an existing context to it
  (`hive/db/sql_scripts/upgrade/upgrade_runtime_migration.sql:41-61`). At 1.28.6: one set,
  `MASSIVE_WITHOUT_INDEXES` at 201600 blocks, `MASSIVE_WITH_INDEXES` at 101, both batch 1000.
- No custom_json type index is requested (1.28.6 and 1.28.8 called
  `hive.create_custom_json_type_index` at sync start); the staging load keeps a custom_json op
  only when its `custom_json_type_id` is that of `follow`, `reblog`, `community` or `notify`
  in `hafd.custom_json_types` (`hive/db/sql_scripts/massive_sync.sql:736-742`). HAF's
  custom_json index functions: HAF KB part 04, section "1. Core tables (columns)".
- 46 indexes registered via `hive.app_register_index_dependency`
  (`hive/db/sql_scripts/schema/register_indexes.sql:6-67`; 41 at 1.28.6); FKs via
  `hive.app_save_and_drop_foreign_keys`/`app_restore_foreign_keys`.
- Since 1.28.8 (none at 1.28.6): each runtime-code load registers hivemind in HAF's
  application registry when HAF has `hive.app_register`, at 1.28.12 as application
  `hivemind` with context `hivemind_app` and completed-block function
  `hivemind_app.completed_block_num()` (`hive/indexer/hive_db/haf_functions.py:145-188`;
  registry: HAF KB part 03, section "1. The app model"); `hive sync` holds HAF's
  block-processor locks of `hivemind` and `reputation_tracker` for its lifetime, and
  `build_schema` / `upgrade_schema` install only under hivemind's install lock
  (`hive/indexer/sync.py:82-97`); `hive.app_next_iteration` runs with `_wait => FALSE` and
  an empty iteration idles on the client, in `live` on HAF's block notifications
  (`hive/indexer/sync.py:736-786`).

## Serving path

`rewrite_rules.conf:1-98`: 33 rules (3 at 1.28.6), generated from the endpoint files
(`scripts/openapi_rewrite.sh:25-63,132-138`), tried in file order, each a regex anchored
only at the start (a prefix match) ending in `break`; a path segment becomes the query
argument `account-name`, `author` / `permlink`, `name` or `type`:

| Route (rewriter port 80) | Target (`/rpc/...`) |
|----------------------|--------|
| `^/version`, `^/sync-status` | `get_version`, `get_sync_status` |
| `^/tags/trending` | `get_trending_tags` |
| `^/posts/{author}/{permlink}/similar`, `^/search/posts` | `search_similar_posts`, `search_posts` |
| `^/communities/{name}/roles`, `.../subscribers`, `^/communities/{name}`, `^/communities` | `get_community_roles`, `get_community_subscribers`, `get_community`, `get_communities` |
| `^/posts/{author}/{permlink}/` + `reblogged-by`, `header`, `discussion`, `votes`, `replies`; `^/posts/{author}/{permlink}`; `^/posts` | `get_post_reblogged_by`, `get_post_header`, `get_post_discussion`, `get_post_votes`, `get_post_replies`; `get_post`; `get_ranked_posts` |
| `^/blog/votes`, `^/blog/reblogs` | `get_votes`, `get_reblogs` |
| `^/accounts/{account-name}/` + `subscriptions`, `follows-any-lists`, `follow-lists/{type}`, `notifications/unread`, `notifications`, `following`, `followers`, `profile`, `posts`, `votes`, `relationships`, `pending-curation-rewards`, `pending-author-rewards`, `operations` | `get_account_subscriptions`, `get_account_follows_any_lists`, `get_account_follow_list`, `get_account_unread_notifications`, `get_account_notifications`, `get_account_following`, `get_account_followers`, `get_account_profile`, `get_account_posts`, `get_account_votes`, `get_account_relationships`, `get_account_pending_curation_rewards`, `get_account_pending_author_rewards`, `get_ops_by_account` |
| everything else (`^/(.*)$`) | `home` (JSON-RPC) |

At 1.28.6 only `^/blog/reblogs`, `^/accounts/{account-name}/operations` and the catch-all.
The rules ignore the HTTP method, so a JSON-RPC POST reaches `home` only on a path that
matches no REST prefix, such as `/` [inferred from the rules]. After the rules, a GET whose
URI starts with `/rpc/` goes upstream as a POST whose form-encoded body is its query
parameters, except PostgREST's reserved names (`select`, `columns`, `on_conflict`, and
names whose last dot-separated part is `limit`, `offset`, `order`, `and` or `or`), which stay
in the query string (since 1.28.10; `docker/hivemind_nginx.conf.template:50-82`). The OpenAPI
document's server URL `/hivemind-api` is a prefix the rules do not handle: the test compose
strips it in front of them, as per its comment the API node's reverse proxy does
(`docker/docker-compose-test.yml:72-83`).

PostgREST env (`start_postgrest.sh` / image ENV): schema `hivemind_endpoints`,
anon role `hivemind`, pool 20, admin port 3001, `PGRST_DB_ROOT_SPEC=home`
(image ENV; GET / = OpenAPI when PostgREST is called directly; through the rewriter, `GET /`
reaches it as a POST to `/rpc/home` with an empty form body, and which `home` overload then
answers was not verified). Version stamped into the OpenAPI at image build.

## Gotchas (see hub README for the full list)

- No `haf` submodule at 1.28.12 (nor at 1.28.6) - CI finds the HAF image; helper scripts are
  fetched from common-ci-configuration (default ref `develop` - pin for
  reproducible manual builds).
- `hive_state` carries version/git-rev stamps; `hive.get_info` exposes them. The git
  revision and date come from `HIVEMIND_GIT_REVISION` / `HIVEMIND_GIT_DATE` when those are
  set (since 1.28.10; `hive/version.py:10-21`).
- In-repo README/CLAUDE.md lag reality (haf submodule, SQLAlchemy, py3.10,
  `hive server`, 1000-block massive batches, the upgrade note) - findings part 01 section
  12 ("Repo docs vs code at the anchor") has the discrepancy table.
