# Hivemind Part 01 - Architecture & Deployment

**Anchor:** hivemind `1.28.12` (`d280197685af736c192ecaec52da423100939cec`, 2026-12-24, tagged
2026-12-27); re-anchored from `1.28.11` (`b3353882bb`, the same commit as `1.28.10`).
**HAF alignment:** runs on HAF `1.28.12` (`8fde41c10a`), the release the HAF KB is anchored
to, which embeds hived `f3165499e`, one commit after `1.28.11` (`523aafd5cd`, the hive-core
KB's anchor) and without protocol changes.
Protocol semantics (operations, payouts, ...) are the hive-core KB's job; HAF context
mechanics (stages, views, `app_next_iteration`) are the HAF KB's job - this part
cross-references both.

**Scope:** the overall shape of hivemind - components, entry points, Docker images,
database installation (roles/schemas/settings), the HAF context, the sync loop's
skeleton, the serving path (PostgREST + nginx rewriter), and build/CI. Deep detail on
schema, sync internals, operation semantics, and the API namespaces is parts 02-07.

Paths are hivemind-repo-relative, against the pinned worktree
`workspace/hivemind/d280197685/`.

---

## 1. What hivemind is

Hivemind is a **HAF application** that maintains Hive's *social* state - posts,
votes, follows, reblogs, communities, notifications, account profiles - and serves
the social APIs used by frontends (denser, condenser, wallets). It explicitly does
NOT cover wallets/orders/keys/account-history (`README.md:32-34` points those at
hived; account-history REST is delegated to HAfAH, section 10.4).

Two halves (`README.md:45-81`):

1. **Indexer** - Python package `hive/` (`setup.cfg:47-50` console script `hive`).
   Runs the HAF consume loop against an existing HAF database and fills the
   `hivemind_app` schema. Only **irreversible** blocks: the HAF context is created
   non-forking (`hive/indexer/hive_db/haf_functions.py:65-66`).
2. **Server** - pure **PL/pgSQL**. PostgREST exposes the `hivemind_endpoints`
   schema; an nginx/openresty "rewriter" in front converts the legacy JSON-RPC
   surface, and 32 REST GET paths, to PostgREST `/rpc/*` calls (section 10). The old
   Python API server is
   gone: `hive server` raises `"server mode is not longer supported - postgrest
   server is used instead"` (`hive/conf.py:395-398`).

The repo's own architecture claim, "a transformation from a traditional Python application
to a HAF-based system written entirely in PL/pgSQL" (`README.md:85-91`), is visible in the numbers: 248 `.sql` files vs 175 `.py` files at
the anchor (under `hive/`: 173 vs 60; 81 of the `.py` files are tests), and even
massive-sync block processing is SQL - the Python side orchestrates it and still merges post
bodies from their diff patches (`PostDataCache`, `hive/indexer/blocks.py:275-278`; section 9).

```
  hived -> HAF (haf_block_log DB)                       [HAF KB]
              |
              |  hive.app_next_iteration('hivemind_app')      Python indexer
              v                                               (hive sync)
          hivemind_app schema  (tables: posts/votes/follows/...)
              |
              |  SQL functions (hivemind_endpoints.*)         PL/pgSQL server
              v
          PostgREST port 8080  <-  openresty rewriter port 80  <-  JSON-RPC / REST clients
```

---

## 2. Version anchor & versioning machinery

- Build backend: setuptools + **versioningit** (`pyproject.toml:1-7`). In a git checkout
  the version is derived from git tags matching `v*` or `[0-9]*`; in a tree without `.git`
  it is the fixed `archive-tag` `v2.0.0dev1`, with a revision of forty zeros
  (`pyproject.toml:10-16`, `[tool.versioningit.vcs]`; `scripts/versioningit_vcs.py:18-38`).
  The manifest holds no release version.
- At build, versioningit writes `hive/_version.py` with `__version__`,
  `__git_revision__`, `__git_revision_date__` (`pyproject.toml:21-30`,
  `[tool.versioningit.write]`). `hive/version.py:1-21` exports these as `VERSION`,
  `GIT_REVISION`, `GIT_DATE`; the revision and the date come from the environment
  variables `HIVEMIND_GIT_REVISION` / `HIVEMIND_GIT_DATE` when those are set
  (`hive/version.py:10-21`). Consequence: a plain source checkout has no
  `hive/_version.py` - the package is importable only after `pip install` /
  the Docker build generates it.
- The running instance stamps its version into the DB: `hive_state` gets
  `hivemind_git_rev/git_date/version` at schema creation
  (`hive/db/schema.py:145-148`) and refreshed on every `setup_runtime_code`
  (`hive/db/schema.py:389-410`).

**Lineages** (repo forensics, not code; local clone fetched 2026-12-29): final tags
(`1.28.4`, `1.28.5`, `1.28.6`, `1.28.8`) live on the curated `master` lineage
(`release/1.28.6` points at `1.28.6`, an ancestor of `1.28.8`). The anchor commit (tag
`1.28.12`) is `develop`'s head in that clone, six commits after the commit that `1.28.10`
and `1.28.11` tag, on a history that diverged from that lineage: neither `1.28.6` nor `1.28.8` is its ancestor (its common ancestor with
`1.28.6` dates from 2022-12-20). Alpha/rc tags are scattered: `1.28.6-rc14` and
`1.28.8-rc12` are ancestors of the anchor, `1.28.6-rc13` and `1.28.8-rc1` are not.
`master` is `a4abbaa65` ("Make master the 1.28.12 release"), a merge of `1.28.12` and the
previous `master` with the tree of `1.28.12`. GitLab release *objects* stopped at `1.27.10` at the
1.28.6 pass (not re-checked).

---

## 3. Repository layout (verified)

| Path | Content |
|------|---------|
| `hive/` | The Python package: `cli.py` (mode router), `conf.py` (configargparse), `db/` (adapter, schema builder, `sql_scripts/`), `indexer/` (sync loop + per-domain processors), `utils/` |
| `hive/db/sql_scripts/` | All SQL: indexer-side functions at top level (`massive_sync.sql`, `follow_ops.sql`, `hive_post_operations.sql`, views, ...), `schema/` (DDL), `postgrest/` (the server: `load_order.sql` (its load order, section 7.3), `home.sql`, `utilities/`, `bridge_api/`, `condenser_api/`, `database_api/`, `hive_api/`, `search-api/`), `endpoints/` (REST + OpenAPI), `upgrade/` |
| `docker/` | `docker_entrypoint.sh` (instance image), `rewriter_entrypoint.sh` + `hivemind_nginx.conf.template` (rewriter image), `block-processing-healthcheck.sh`, compose files for sync/test |
| `scripts/` | `setup_postgres.sh`, `install_app.sh`(+`.sql`), `uninstall_app.sh`, `start_postgrest.sh`, `openapi_rewrite.sh` (writes `rewrite_rules.conf`), `versioningit_vcs.py` (section 2), `ci/` (incl. `build.sh`), `ci-helpers/`, mock helpers |
| `rewrite_rules.conf` | The 33 nginx rewrite rules - 32 REST paths and the JSON-RPC catch-all (repo root; generated from the endpoint files, `scripts/openapi_rewrite.sh:25-63,132-138`; copied into the rewriter image) |
| `hafah/`, `reputation_tracker/`, `tests/tests_api/` | Git submodules (section 4) |
| `mock_data/` | Mock blocks/vops injected into a 5M-block HAF for tests |
| `tests/` | Tavern (YAML) API tests + Python unit tests |
| `alembic.ini` | **Vestigial** - no `alembic/` directory is tracked at the anchor; upgrades use raw SQL (`hive/db/sql_scripts/upgrade/`, section 7.4) |
| `Dockerfile`, `Dockerfile.rewriter` | The two images (section 6) |

---

## 4. Components & submodules

`.gitmodules` at the anchor defines exactly three submodules: `tests/tests_api`,
`reputation_tracker`, `hafah` (`.gitmodules:1-9`). Gitlink pointers at the anchor:
`hafah` = `4eee96d710`, `reputation_tracker` = `1d66314fc8` (at 1.28.6 `19c53e29c5`,
HAfAH `release/1.28.6`, and `5103d71a98`, `release/1.28.6`); the pointers
are the same at 1.28.11, and which release branches they belong to was not checked (no clone of those repositories here).

**There is NO `haf` submodule at 1.28.12** (nor at 1.28.6; there was at 1.28.4 - its
tag commit still lists one). Instead:

- CI detects the HAF *image* dynamically: "Upstream Image Detection (No
  Submodules Required)" via the `find_haf_image` job (`.gitlab-ci.yml:121-131,439-441`).
- The few HAF helper *scripts* hivemind needs (`create_haf_app_role.sh`,
  `common.sh`, `run_with_reconnect.sh`) are fetched at image build from
  `hive/common-ci-configuration` (`Dockerfile:160-163`); `setup_postgres.sh:14-29`
  looks for the role script in the image path, then a dev `../haf` submodule path
  (backwards compat), then falls back to `curl` from common-ci-configuration
  `develop`.

Why the other two apps are bundled:

- **reputation_tracker** - hard dependency of the server (reputation data).
  `install_app.sql:2-14` *asserts* the reptracker schema exists before hivemind
  installs; `install_app.sh:76-78` grants `reptracker_owner`/`reptracker_user` to
  `hivemind`. Default schema `reptracker_app`, overridable via
  `--reptracker-schema-name` (`hive/conf.py:332-338`, `install_app.sh:31,45-47`).
- **HAfAH** - backs hivemind's REST account-operations endpoint:
  `hivemind_endpoints.get_ops_by_account` calls `hafah_backend.*`
  (`hive/db/sql_scripts/endpoints/accounts/get_ops_by_account.sql:170-178`); the two
  pending-rewards REST endpoints resolve their account with `hafah_backend.get_account_id`
  (`endpoints/accounts/get_account_pending_author_rewards.sql:82`,
  `endpoints/accounts/get_account_pending_curation_rewards.sql:63`).
  `install_app.sh:80-82` grants `hafah_owner` to `hivemind` and `hafah_user` to
  `hivemind_user` **unconditionally** (with `ON_ERROR_STOP=on`) - i.e. hivemind
  cannot be installed into a HAF database that lacks HAfAH's roles.
- The instance image ships both apps under `/home/hivemind/app/`
  (`Dockerfile:167-168`) so `setup --with-apps` can install them
  (`docker/docker_entrypoint.sh:128-139`) - used by CI/test setups; production
  (haf_api_node) installs them as separate services.

---

## 5. Entry points & run modes

Console scripts (`setup.cfg:47-50`):

| Command | Target | Purpose |
|---------|--------|---------|
| `hive` | `hive.cli:run` | Mode router (below) |
| `mocker` | `hive.indexer.mocking.populate_haf_with_mocked_data:main` | Inject mock blocks/vops into HAF (testing) |

`hive` modes (`hive/cli.py:120-166`; default mode is `sync`, `hive/conf.py:107`):

| Mode | What it does |
|------|--------------|
| `build_schema` | `SyncHiveDb(enter_sync=False, upgrade_schema=False).build_database_schema()` - creates schema + runtime SQL, no sync (`hive/cli.py:122-133`); on an installed database whose recorded table-schema digest differs from the code's it also applies the table upgrade (`hive/db/db_state.py:355-362`; section 7.4) |
| `upgrade_schema` | Same but runs the upgrade scripts first (`hive/cli.py:135-146`; section 7.4) |
| `sync` | The consume loop (`hive/cli.py:148-158`; section 9); refuses to start, exit code 1, while the database's recorded table-schema digest differs from the code's (`hive/db/db_state.py:341-344`, `hive/indexer/sync.py:107-111`) |
| `status` | Prints `DbState.status()` (`hive/cli.py:160-163`) |
| `completion` | Generates a bash-completion file (`hive/cli.py:97-99`, `hive/conf.py:442-458`) |
| `server` | **Removed** - raises in `Conf.init_argparse` (`hive/conf.py:395-398`) |

Key options (`hive/conf.py:99-346`): `--database-url` (env `DATABASE_URL`),
`--test-max-block` (stop sync at block N, then finalize indexes),
`--community-start-block` (default **37500000**, `hive/conf.py:303`),
`--reptracker-schema-name` (default `reptracker_app`), `--max-workers` (default 6;
parsed, read by no code) /
`--max-batch` (default None -> HAF stage decides), `--prometheus-port` (optional
Prometheus daemon, `hive/cli.py:93`), mock data paths for tests
(`hive/conf.py:290-302`). Massive-sync options, none at 1.28.6, each also read from its
env var (the name upper-cased, `_` for `-`; `hive/conf.py:125-227`; what they do is part 03):
`--massive-sync-batch-blocks` (default 10000, the MASSIVE_WITHOUT_INDEXES batch, section
8), `--massive-sync-pipelined` (default true), `--massive-vote-workers` /
`--massive-post-workers` / `--massive-payout-workers` (default 4 each),
`--catch-up-fk-drop-blocks` (default 50000), `--vacuum-workers` / `--finalization-workers`
(default 4), `--compaction-horizon-wait` (default: no limit), `--post-live-compaction`
(default true), `--votes-order-maintenance-work-mem` (default `1GB`),
`--massive-sync-prefetch-work-mem` (default `256MB`); debug:
`--test-pipeline-kill POINT:BLOCK` (`hive/conf.py:247-263`).

Config precedence: CLI arg > ENV var > `./hive.conf` (configargparse,
`hive/conf.py:99-103`). DB access is psycopg2 (`hive/db/adapter.py:1-18`) - the
SQLAlchemy mentions in `README.md:94` and stray comments (`hive/indexer/sync.py:266`,
`hive/db/schema.py:246`) are leftovers; `adapter.py` converts SA-style `:param`
bindings to psycopg2 format itself (`hive/db/adapter.py:22-29`).

---

## 6. Docker images & container commands

Two images are released (registry `registry.gitlab.syncad.com/hive/hivemind` /
mirrored at `registry.hive.blog/hivemind` for haf_api_node, `.gitlab-ci.yml:1248-1252`):

### 6.1 `instance` (Dockerfile)

Multi-stage (`Dockerfile:5-106`): `pure_postgrest` (PostgREST binary from
`common-ci-configuration/postgrest` at pinned commit `4091089666...`, which is
upstream `postgrest/postgrest:v12.0.2` - verified in that repo's
`Dockerfile.postgrest`) -> `runtime-build` (base `python:3.14-slim-bookworm`,
`Dockerfile:13`; users `haf_admin` uid 4000, `Dockerfile:50`, and `hivemind` uid 1000,
`Dockerfile:54`) -> `runtime` (`FROM ${RUNTIME_IMAGE}`, default `runtime-build`,
`Dockerfile:9,63`) -> `ci-base-image` ->
`builder` (runs `scripts/ci/build.sh`, section 11) -> `instance`.

The instance stage ships: the venv + wheel (`Dockerfile:154-155`),
`docker_entrypoint.sh` + healthcheck (`Dockerfile:156-157`), `scripts/` as
`/home/hivemind/app` (`Dockerfile:158`), fetched HAF helper scripts
(`Dockerfile:160-163`), mock data (`Dockerfile:164-165`), and the two bundled apps
(`Dockerfile:167-168`). `STOPSIGNAL SIGINT` (`Dockerfile:173`) - sync shuts down
via the custom signal handlers. `ENV USE_POSTGREST=1` (`Dockerfile:140-141`) is
vestigial - nothing references it.

Entrypoint commands (`docker/docker_entrypoint.sh:172-204`):

| Command | Effect |
|---------|--------|
| `setup` / `install_app` | `setup_postgres.sh` -> (if `--with-apps`: install reptracker + hafah) -> `install_app.sh` -> (if `--add-mocks`: `ci/add-mocks-to-db.sh`) -> `hive build_schema` (or `upgrade_schema` if `--upgrade-schema`) (`docker_entrypoint.sh:118-158`) |
| `sync` | Optionally run setup first (`--install-app`), record startup time for the healthcheck, then `exec hive sync ...` (`docker_entrypoint.sh:182-195`) |
| `server` | `exec app/start_postgrest.sh` (`docker_entrypoint.sh:109-115,196-199`) |
| `uninstall_app` | `uninstall_app.sh` (+ bundled apps if `--with-apps`) (`docker_entrypoint.sh:160-169`) |

With `LOG_FILE` (alias `LOG_PATH`) set, the entrypoint tees its standard output and error
into that file, appending (`docker/docker_entrypoint.sh:8-14`; since 1.28.10: at 1.28.6 and
1.28.8 `LOG_PATH` received only the output of `hive` and PostgREST, overwriting the file).

Healthcheck (`docker/block-processing-healthcheck.sh:12-33`): healthy if hivemind's
context was active in the last 60s after the container started (its
`hafd.contexts.last_active_at`, `docker/block-processing-healthcheck.sh:31-32`, which HAF's
`hive.app_next_iteration` sets on every call, before it knows whether a block follows:
HAF KB part 02, section "`hafd.contexts`"; the script's comment says "processed a block"),
OR hivemind's head >= HAF's irreversible head (so a stalled HAF doesn't mark hivemind
unhealthy).

### 6.2 `postgrest-rewriter` (Dockerfile.rewriter)

Base `openresty:1.27.1.1-1-alpine` (mirrored), copies
`docker/hivemind_nginx.conf.template` + `rewrite_rules.conf`, entrypoint substitutes
`${REWRITE_LOG}` and `${RESOLVER}` (env `RESOLVER`, default `127.0.0.11`, Docker's embedded
DNS; since 1.28.10) and execs openresty (`Dockerfile.rewriter:1-7`,
`docker/rewriter_entrypoint.sh:4-17`). Listens on port 80 (default_server, `backlog=4096` since 1.28.12, nginx's default being 511
per the template comment; `docker/hivemind_nginx.conf.template:38-40`), proxies to
`hivemind-postgrest-server` port 8080 and serves a bare HTTP 204 health endpoint on port 81
`/health` (`docker/hivemind_nginx.conf.template:159-165`).

**The connection to PostgREST** (since 1.28.12): `proxy_pass http://postgrest` goes to an
`upstream` whose Lua balancer connects to an address looked up at request time
(`docker/hivemind_nginx.conf.template:24-35,148`).

- The name `hivemind-postgrest-server` is hardcoded in the template (the compose/network
  service name). Lua code sends the DNS query to the servers in `RESOLVER` (`ip` or
  `ip:port`, several separated by spaces), IPv4 (A) first and IPv6 (AAAA) only when that gives
  no address, and picks one of the addresses at random; it does not read `/etc/hosts`. An
  installation outside Docker may put an IP address in place of the name
  (`docker/hivemind_nginx.conf.template:84-144`; `README.md:509-511`). In the image the entrypoint
  writes `nginx.conf` from the template at every start (`docker/rewriter_entrypoint.sh:13-14`), so
  such a change belongs in the template there.
- The addresses are kept 10 s in a dictionary the workers share, so a recreated PostgREST
  container is reached again without a restart of nginx. When a later lookup fails, the last
  known addresses are used; with none known the request gets a 502.
- Idle HTTP/1.1 connections to PostgREST are reused: at most 64 per worker, each closed after
  20 s idle, before PostgREST's own 30 s (template comment).
- At 1.28.11 `proxy_pass` took the upstream from a variable, resolved through nginx's
  `resolver ${RESOLVER} valid=10s`, and no connection was kept.

### 6.3 Deployment pairing

Recommended path is haf_api_node (`README.md:200-237`): `HIVE_API_NODE_VERSION`
selects hivemind + rewriter images (haf_api_node `hivemind.yaml` uses
`${HIVEMIND_IMAGE:-${HIVE_API_NODE_REGISTRY:-registry.hive.blog}/hivemind}:${HIVEMIND_VERSION:-${HIVE_API_NODE_VERSION}}`).
Install order is strict: **HAF -> reputation_tracker -> hivemind indexer**, server
last (`README.md:162-168`). Manual container sequence: `setup` (admin URL) -> `sync`
(app URL) -> `server` + rewriter (`README.md:293-312`).

---

## 7. Database installation: roles, schemas, settings

### 7.1 Roles (`scripts/setup_postgres.sh`)

- `hivemind` - the HAF app role, created via HAF's `create_haf_app_role.sh`
  (`setup_postgres.sh:100`). Owns the schemas; runs sync; is PostgREST's anon role.
- `hivemind_user` - query role, created with `--base-group=hive_applications_group`
  (`setup_postgres.sh:101`).
- Grants: `GRANT hivemind TO haf_admin`; `GRANT hivemind_user TO hivemind`
  (`setup_postgres.sh:48-53`).
- Optional `--statement-timeout` sets `statement_timeout` on `hivemind_user`
  (`setup_postgres.sh:107-110`); always resets
  `query_supervisor.limits_enabled` for `hivemind_user` (`setup_postgres.sh:111`;
  query supervisor is a HAF-side mechanism - HAF KB).

### 7.2 Database-level settings (`scripts/install_app.sql`)

Run by `install_app.sh:74` as admin, after asserting reputation_tracker is
installed (`install_app.sql:2-14`):

- `join_collapse_limit = 16`, `from_collapse_limit = 16` (database-wide,
  `install_app.sql:22-23`),
- `GRANT CREATE ON DATABASE ... TO hivemind` (`install_app.sql:24`),
- **JIT disabled** database-wide (`jit TO False`, `install_app.sql:26-29`).

Then cross-app grants (section 4): reptracker (`install_app.sh:76-78`) and hafah
(`install_app.sh:80-82`).

### 7.3 Schema creation (`hive build_schema` -> `hive/db/schema.py`)

`setup()` (`hive/db/schema.py:172-255`), admin + app connections:

- Creates the 3 schemas owned by `hivemind`: `hivemind_app`,
  `hivemind_endpoints`, `hivemind_postgrest_utilities`
  (`hive/db/schema.py:176-178`; `hivemind_app` and the owner `hivemind` are constants,
  `hive/conf.py:15,18`).
- Extensions: **`plpython3u` required** (superuser-created,
  `hive/db/schema.py:187-189`) - used by the search-query preprocessor executed as
  admin (`hive/db/schema.py:253,258-265`, re-created by every upgrade too, `:433-434`;
  `postgrest/utilities/preprocess_search_query.sql`). **`pg_search` (ParadeDB)
  optional** (`hive/db/schema.py:180-185`), created with `CASCADE` (pg_search >= 0.25
  needs the vector extension; `hive/db/schema.py:50-60`): if present, a **BM25 index** is created
  on `hive_post_data(title, body)` restricted to top-level posts
  (`hive/db/schema.py:102-109,211-212`), with an `is_top_level_post()` helper created as a
  dummy before DDL and replaced with the real implementation after
  (`hive/db/schema.py:193-205,112-127,215`). If absent, BM25 full-text search is
  disabled with a warning. Every start re-checks what search needs (the pg_search package,
  its preload, the extension, `is_top_level_post`, the index and its validity) and reports
  whether full-text search is usable (`hive/db/schema.py:63-99`,
  `hive/db/db_state.py:364,373-394`).
- Creates the HAF context (section 8), then DDL from
  `sql_scripts/schema/create_tables.sql` (`hive/db/schema.py:207-209`), registers
  indexes with HAF for managed drop/restore during massive sync
  (`register_indexes.sql` via `hive.app_register_index_dependency`,
  `hive/db/schema.py:217-219` - HAF KB), FKs (`create_foreign_keys.sql`,
  `hive/db/schema.py:222`), extended statistics (`hive/db/schema.py:34-47`),
  autovacuum thresholds (insert thresholds too, on six append-mostly tables) and
  fillfactors (`hive/db/schema.py:480-531`), seed data (`hive/db/schema.py:134-169`:
  `hive_state` with `last_completed_block_num` = 1; id-0 sentinel rows of permlinks,
  categories and tags; the `''` account at id -1, author of the sentinel post 0;
  `miners`, `null`, `temp`, `initminer` at ids 0-3, HAF's ids of these genesis accounts per
  the code comment (on a mainnet hived build; part 08, Key Discovery 9); sentinel post 0), a patch-level table (`hive/db/schema.py:236-244`),
  and last the table-schema digest (section 7.4; `hive/db/schema.py:255,471-477`).
- Account ids are HAF's (since 1.28.10): `hive_accounts.id` is HAF's account id
  (`hafd.accounts.id`), taken when the account's creating op is processed, and -1 means
  "no account" (`find_account_id` returns it for an empty name, and for an unknown name
  unless its `_check` argument is true, when it raises "Account ... does not exist"); at 1.28.6
  hivemind numbered accounts itself, HAF's id in a `haf_id` column, and 0 meant "no
  account" (`hive/db/sql_scripts/schema/create_tables.sql:6`,
  `hive/db/sql_scripts/massive_sync.sql:1148-1156`,
  `hive/db/sql_scripts/utility_functions.sql:52-59`; part 02, section "1.3 Accounts").
- `setup_runtime_code()` (`hive/db/schema.py:294-334`), run at every start of
  `build_schema`, `upgrade_schema` and `sync` (`hive/db/db_state.py:366-368`), then executes,
  one session at a time across hivemind processes (advisory lock,
  `hive/db/schema.py:275-291`), an ordered list of 163 SQL scripts: 33 indexer scripts (SQL
  functions, views) followed by the 130 `\ir` entries of `postgrest/load_order.sql`, the
  entire PostgREST API surface (`hive/db/schema.py:268-272`;
  `hive/db/sql_scripts/postgrest/load_order.sql:15-144`). `load_order.sql` maps the
  server code except `utilities/preprocess_search_query.sql`, which needs the admin role and
  is installed by `setup()` (`load_order.sql:12-13`); parts 05-07 follow it. The load ends by registering
  hivemind in HAF's application registry (section 8; `hive/db/schema.py:412-416`).

### 7.4 Upgrade & uninstall

- `hive upgrade_schema` runs `upgrade/upgrade_table_schema.sql`,
  `upgrade/upgrade_runtime_migration.sql`, `postgres_handle_view_changes.sql` as
  admin, then re-creates the admin-owned runtime code (`preprocess_search_query.sql`)
  (`hive/db/schema.py:419-434`), then `VACUUM FULL VERBOSE ANALYZE` only if a
  `hive_db_vacuum_needed` row requests it (`hive/db/schema.py:438-446`), and last records
  the table-schema digest (`hive/db/schema.py:448`). Container
  flow: `--upgrade-schema` (`docker_entrypoint.sh:74-77,151-157`;
  `README.md:318-331`).
- The digest (since 1.28.10) is the SHA-256 of `upgrade/upgrade_table_schema.sql` and
  `upgrade/upgrade_runtime_migration.sql`, the one row of `hivemind_app.hive_table_schema`
  (`hive/db/schema.py:451-477`). At every start a database whose recorded digest differs
  from the code's, or that records none, is behind: `sync` refuses to start and
  `build_schema` applies the upgrade too (section 5; `hive/db/db_state.py:341-362`).
- **No in-place upgrade from 1.28.6.** `upgrade_table_schema.sql` first raises "...: a full
  resync is required (uninstall hivemind and sync it again)" when `hive_accounts` has a
  `haf_id` column and any row (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:1-11`).
  A database set up by hivemind 1.28.6 (or 1.28.8) has the column and, once seeded, the seed
  accounts (section 7.3), so 1.28.6 -> 1.28.12 is an uninstall and a full sync; only an
  old-format `hive_accounts` with no rows passes the refusal, and the upgrade then drops
  `haf_id` and takes HAF's ids (`hive/db/sql_scripts/upgrade/upgrade_table_schema.sql:41-55`). The refusal
  runs before any other upgrade step, so a refused upgrade changes nothing (comment
  `upgrade_table_schema.sql:1-3`; `hive/db/schema.py:422-427`).
- `upgrade_runtime_migration.sql` also rewrites an existing context's stages (section 8).
- `uninstall_app.sh:61-66`: `hive.app_remove_context('hivemind_app')`, `DROP
  SCHEMA hivemind_app CASCADE`, `DROP OWNED BY hivemind CASCADE`, `DROP ROLE
  hivemind`.

---

## 8. HAF integration: context & stages

`prepare_app_context` (`hive/indexer/hive_db/haf_functions.py:57-79`), run by `setup()`
on a database without the hivemind schema and by the data-loss recovery (section 9;
`hive/db/schema.py:191`, `hive/indexer/sync.py:652`):

- Context name = schema = `hivemind_app`, created **non-forking**
  (`_is_forking => FALSE`) - hivemind consumes only irreversible blocks; on an
  existing context it force-sets non-forking
  (`haf_functions.py:70-72`).
- It opts the context in to HAF's early block processing with
  `hive.app_context_set_early_block_processing` when HAF has that function, else logs a
  warning and goes on (`haf_functions.py:122-142`; since 1.28.10). HAF can then hand the
  context irreversible blocks while hived still replays (HAF >= 1.28.10, hived with
  `psql-massive-index-policy=keep-monotonic`; HAF KB part 03, section "4. The stages
  state machine"); how the loop handles that is in section 9.
- Two stage sets (`haf_functions.py:14-37`). Every `hive sync` start writes the set that
  applies into `hafd.contexts.stages` when it differs (`haf_functions.py:82-119`,
  `hive/indexer/sync.py:115-116,127-130`); a new context gets the initial-sync set, and
  finalization's completion step switches to the catch-up set (`hive/db/db_state.py:1806`):

| Set | Stage | Enter when behind by | Batch size |
|-----|-------|----------------------|-----------|
| initial sync (`hive_state.last_completed_block_num` <= its seed value 1, `hive/db/db_state.py:1153-1166`) | `MASSIVE_WITHOUT_INDEXES` | >= 101 blocks | `--massive-sync-batch-blocks` (default 10000, `hive/conf.py:45`) |
| | `live` (`hive.live_stage()`) | otherwise | 1 |
| catch-up | `MASSIVE_WITHOUT_INDEXES` | >= `MASSIVE_WITHOUT_INDEXES_THRESHOLD_BLOCKS` = 2,000,000 blocks (`hive/conf.py:38`) | `--massive-sync-batch-blocks` (default 10000) |
| | `MASSIVE_WITH_INDEXES` | >= 101 blocks | 1000 |
| | `live` (`hive.live_stage()`) | otherwise | 1 |

  HAF picks the stage whose `min_head_block_distance` the distance reaches (">="; HAF KB
  part 03, section "4. The stages state machine"). At 1.28.6 there was one set: `MASSIVE_WITHOUT_INDEXES` beyond `ONE_WEEK_IN_BLOCKS` =
  201600 blocks, `MASSIVE_WITH_INDEXES` beyond 101, both in 1000-block batches;
  `ONE_WEEK_IN_BLOCKS` is still defined (`hive/conf.py:22`) but read by no module at
  1.28.12. The upgrade rewrites an existing context to the catch-up set with 10000-block
  batches (`hive/db/sql_scripts/upgrade/upgrade_runtime_migration.sql:41-61`).
  (Stage mechanics - distances, the `'20 seconds'` processing-alarm threshold,
  `wait_for_haf` - are HAF KB part 03, section "4. The stages state machine".)

- **custom_json types**: hivemind requests no custom_json type index at 1.28.12 (1.28.6
  called `hive.create_custom_json_type_index` at sync start). The staging load keeps a
  custom_json op (type 18) only when its `custom_json_type_id` is that of `follow`,
  `reblog`, `community` or `notify` in `hafd.custom_json_types`
  (`hive/db/sql_scripts/massive_sync.sql:736-742`) - exactly the custom_json op ids
  hivemind interprets (part 04). (HAF's custom_json index functions, `create_*`
  deprecated since HAF 1.28.10: HAF KB part 04, section "1. Core tables (columns)".)
- Other HAF application calls, none at 1.28.6 (since 1.28.8):
  - registry: each runtime-code load (re)creates `hivemind_app.completed_block_num()` -
    the lower of the context's current block and the block before the first block of any
    batch still in `_batch_queue` - and, when HAF has `hive.app_register`, registers
    application `hivemind` (1.28.8 registered it as `hivemind_app`) with context
    `hivemind_app` and that completed-block function (`haf_functions.py:145-188`; registry
    semantics: HAF KB part 03, section "1. The app model");
  - locks: `hive sync` holds HAF's block-processor locks of `hivemind` and
    `reputation_tracker` for its lifetime (`hive.acquire_app_block_processor_locks`);
    `build_schema` / `upgrade_schema` install only when they get hivemind's install lock
    (`hive.try_acquire_app_install_lock`; `hive/indexer/sync.py:82-97,160-178`);
  - `hive.app_next_iteration` with `_wait => FALSE` and HAF's block notifications
    (section 9).

---

## 9. Sync architecture (skeleton; detail in part 03)

The loop (`hive/indexer/sync.py:184-367`):

1. Every iteration calls `CALL hive.app_next_iteration(ARRAY['hivemind_app'], ...)`
   passing `--test-max-block` as `_limit`, `--max-batch` as
   `_override_max_batch` and `_wait => FALSE` (`sync.py:736-765`), then asks
   `hive.get_current_stage_name('hivemind_app')` (`sync.py:274`). An empty iteration is
   rolled back and the loop idles itself: in `live` it listens for HAF's `haf_new_block` /
   `haf_new_irreversible` notifications, up to 15 s, otherwise it sleeps 0.5 s
   (`sync.py:767-786`; `hive/db/adapter.py:151,167-188`; since 1.28.8; HAF KB part 03,
   section "3. The consume loop").
2. `MASSIVE_WITHOUT_INDEXES`: synchronous_commit off, **WAL safety off** on an initial
   sync only (`fsync`, `full_page_writes` via ALTER SYSTEM, with superuser; gate
   `hive/db/db_state.py:1095-1100`; restored at the live transition and by the stop handler,
   `sync.py:321-322,401,877`), FKs and indexes dropped (HAF-managed), then the
   batch is processed off the main thread: its Stage A (load, accounts, posts, community
   post ops) driven by **a single background thread**
   (`_massive_consume_blocks_thread_pool`, max_workers=1, `sync.py:67,833-853`; its posts
   phase runs on `--massive-post-workers` connections, default 4) and, with
   `--massive-sync-pipelined` (default), its Stage B (votes, payouts, reblogs, follows,
   tags, post data flush, notifications) driven by a second single-thread pool that runs
   the four lanes on a five-thread pool (`hive/indexer/blocks.py:698`), beside the next
   batch's Stage A (`hive/indexer/blocks.py:314-389`; since 1.28.10; part 03, section
   "3. The massive batch pipeline").
3. `MASSIVE_WITH_INDEXES`: synchronous_commit off; FKs dropped only when at least
   `--catch-up-fk-drop-blocks` (default 50000) blocks behind HAF's head, else the batches
   run with them, unless an earlier stage already dropped them: those stay dropped until
   `ensure_fk_are_enabled` restores them (`hive/db/db_state.py:1220-1243`); indexes restored first
   (`sync.py:327-348`).
4. `live`: waits for pending massive work (Stage B included), then, once, rolls back the
   pending context advance, restores synchronous_commit/indexes/WAL, finalizes massive
   sync and restores FKs (`sync.py:349-409`); then per-block
   `Blocks.process_live_block_sql`, whose one transaction also commits the context
   advance (`sync.py:305-316,817-831`). While HAF is not instance-ready (early block
   processing, section 8) finalization runs, but live blocks wait for
   `hive.is_instance_ready()` (`sync.py:279-288,357-359,788-815`).
5. Block processing itself is **pure SQL**: a massive batch runs
   `Blocks.process_multi_sql_pipelined` or `Blocks.process_multi_sql` - "no Python
   dispatch loop" (`sync.py:971-1019`, docstring `sync.py:972`) - whose SQL functions read
   a staging table loaded from the context's `operations_view` (`load_ops_staging`) or
   taken from the rows a background prefetch read from HAF's tables
   (`hive/indexer/blocks.py:559-575`; part 03, Key Discovery 1); the SQL lives in
   `hive/db/sql_scripts/massive_sync.sql`, 5121 lines.

Crash-safety machinery (part 03 will detail):

- In the massive stages a `_batch_queue` row (LOGGED) is inserted in the transaction
  that commits the context advance (`sync.py:311-316`); at restart every row is replayed
  in block order, a batch whose Stage A committed (`stage_a_applied`) by its Stage B only
  (`sync.py:445-481`). Per-phase markers on the row (`posts_applied`,
  `post_data_applied`, `follows_applied`, ...) let a replay reuse the committed phases
  that are not idempotent, beside the idempotency guards (docstring `sync.py:446-457`;
  `hive/db/sql_scripts/massive_sync.sql:11-60`); pipelined, it holds up to two rows.
- **UNLOGGED-table data-loss detection**: massive sync keeps the tables LOGGED (since
  1.28.10); a database an older hivemind left mid massive sync with UNLOGGED tables gets
  them SET LOGGED before the index restore (`hive/db/schema.py:548-602`,
  `hive/db/db_state.py:1335-1340`). Only while such a table remains does the startup
  check run: context ahead of `last_completed_block_num` and no `hive_accounts` row with
  id 0 (at 1.28.12 the seeded `miners`) is taken as UNLOGGED-table data loss; recovery =
  truncate the core tables, `hive_state` and 14 staging and marker tables (part 03, the table of
  failures), remove and recreate the context, reseed, resync from 0 (`sync.py:553-662`).
- Connection hygiene: stale `hivemind_%` backends of the current database are
  terminated at startup (`sync.py:1062-1088`), and live sync asserts after each range
  that no connection name absent from its baseline appeared
  (`sync.py:829-831,1090-1106`).
- Outside massive sync a lost database connection is re-established every 5 s and the
  loop resumes after the last committed block (`sync.py:231-242,411-443`).
- Prometheus metrics broadcast per batch when `--prometheus-port` is set
  (`sync.py:1013`, `hive/cli.py:93`).

---

## 10. Serving path

### 10.1 Request flow

```
client --POST JSON-RPC--> openresty:80 --rewrite--> PostgREST:8080 --SELECT--> SQL
```

`rewrite_rules.conf:1-98` (included by `docker/hivemind_nginx.conf.template:43-44`): 33
rules, tried in file order, each a regex anchored only at the start (a prefix match; the
catch-all `^/(.*)$` takes any path) ending in `break`; a path
segment (`{...}` below, `([^/]+)` in the rule) becomes the query argument `account-name`,
`author` / `permlink`, `name` or `type`:

| Incoming | Rewritten to (`/rpc/...`) |
|----------|--------------|
| `^/version`, `^/sync-status` | `get_version`, `get_sync_status` |
| `^/tags/trending` | `get_trending_tags` |
| `^/posts/{author}/{permlink}/similar`, `^/search/posts` | `search_similar_posts`, `search_posts` |
| `^/communities/{name}/roles`, `.../subscribers`, `^/communities/{name}`, `^/communities` | `get_community_roles`, `get_community_subscribers`, `get_community`, `get_communities` |
| `^/posts/{author}/{permlink}/` + `reblogged-by`, `header`, `discussion`, `votes`, `replies`; `^/posts/{author}/{permlink}`; `^/posts` | `get_post_reblogged_by`, `get_post_header`, `get_post_discussion`, `get_post_votes`, `get_post_replies`; `get_post`; `get_ranked_posts` |
| `^/blog/votes`, `^/blog/reblogs` | `get_votes`, `get_reblogs` |
| `^/accounts/{account-name}/` + `subscriptions`, `follows-any-lists`, `follow-lists/{type}`, `notifications/unread`, `notifications`, `following`, `followers`, `profile`, `posts`, `votes`, `relationships`, `pending-curation-rewards`, `pending-author-rewards`, `operations` | `get_account_subscriptions`, `get_account_follows_any_lists`, `get_account_follow_list`, `get_account_unread_notifications`, `get_account_notifications`, `get_account_following`, `get_account_followers`, `get_account_profile`, `get_account_posts`, `get_account_votes`, `get_account_relationships`, `get_account_pending_curation_rewards`, `get_account_pending_author_rewards`, `get_ops_by_account` |
| everything else (`^/(.*)$`) | `home` (the JSON-RPC dispatcher) |

At 1.28.6 there were three rules: `/blog/reblogs`, `/accounts/{account-name}/operations`
and the catch-all. The rules ignore the HTTP method, so a JSON-RPC POST reaches `home`
only on a path that matches none of the 32 REST prefixes, such as `/` [inferred from the
rules and nginx rewrite semantics]. After the rules, a GET whose URI starts with `/rpc/`
goes upstream as a POST whose `application/x-www-form-urlencoded` body is its query
parameters, except PostgREST's reserved names (`select`, `columns`, `on_conflict`, and names
whose last dot-separated part is `limit`, `offset`, `order`, `and` or `or`), which stay in
the query string; POSTs pass unchanged (`docker/hivemind_nginx.conf.template:50-82`; since
1.28.10). `GET /` is thus rewritten to a POST to `/rpc/home` with an empty form body;
which `home` overload PostgREST then serves was not verified.

### 10.2 PostgREST configuration

`scripts/start_postgrest.sh:52-63` (what `server` runs): schema
`hivemind_endpoints`, anon role `hivemind`, pool 20, acquisition timeout 10s,
admin port 3001 (default; webserver 8080). `PGRST_DB_ROOT_SPEC="home"` is set as
image ENV (`Dockerfile:143-145`) but commented out in the script itself
(`start_postgrest.sh:61`) - in-container the inherited ENV makes `POST /` hit
`home` directly; on bare-host runs only the nginx rewrite provides that mapping.
Note the script's default connection user is `hivemind_user`
(`start_postgrest.sh:8`) but the container's `server` command passes it
`--postgres-url` from `--database-url` or the image's `POSTGRES_URL`, which use the
`hivemind` role in the README's invocation and the image default (`README.md:306`,
`docker_entrypoint.sh:31,45-47,109-115`, `Dockerfile:134-135`).

### 10.3 The JSON-RPC dispatcher

`hivemind_endpoints.home(JSON)` (`hive/db/sql_scripts/postgrest/home.sql:1-79`):
rejects a `jsonrpc` other than '2.0' (a request without one passes, `home.sql:19-22`),
validates `id` / `method`, rejects missing `params` except for
a whitelist of parameterless methods (`home.sql:34-43`), supports the legacy
`call` envelope (`["api", "method", [params]]`, `home.sql:46-58`), splits
`api.method`, and delegates to `hivemind_postgrest_utilities.dispatch`
(`home.sql:61`). Errors: functions raise exceptions whose message is a JSON blob;
`home` converts that into the JSON-RPC `error` object (`home.sql:63-76`). The response
carries the request's `id` with its JSON type (`home.sql:10,24-27`); 1.28.6 read the id as
text (`->>`), so a numeric id came back as a JSON string.

`dispatch` (`postgrest/utilities/dispatch.sql:20-40`) routes 7 namespaces to
per-API routers in `postgrest/utilities/get_api_method.sql`. Before that CASE, when the
setting `hivemind.lite_intercept` is `on`, it offers the call to
`lite_posts.intercept(api, method, params)` and returns that result when it is not NULL
(`dispatch.sql:11-18`; since 1.28.10). Hivemind never sets the setting; per the PostgREST
README the lite_posts installer does (`hive/db/sql_scripts/postgrest/README.md:5-23`).
Counting `WHEN __method_type` branches gives the surface size at the anchor:

| Namespace | Router (`get_api_method.sql`) | Methods |
|-----------|------------------------------|---------|
| `bridge` | `get_bridge_method` (`get_api_method.sql:100`) | 36 |
| `condenser_api` | `get_condenser_api_method` (`get_api_method.sql:2`) | 23 |
| `tags_api` | `get_tags_api_method` (`get_api_method.sql:192`) | 11 |
| `follow_api` | `get_follow_api_method` (`get_api_method.sql:67`) | 7 |
| `database_api` | `get_database_api_method` (`get_api_method.sql:233`) | 3 |
| `hive` | `get_hive_api_method` (`get_api_method.sql:258`) | 2 |
| `search-api` (alias `search_api`) | `get_search_api_method` (`get_api_method.sql:281`) | 4 |

86 branches total (72 at 1.28.6, with bridge 25 and search-api 1; some may be
alias/deprecation stubs - per-method verification is parts 05-07). The `search_api`
underscore alias is accepted beside `search-api`; per the comment, the drone caching
proxy normally folds the underscore form onto the hyphen before a request reaches
hivemind (comment `dispatch.sql:31-34`).

### 10.4 REST surface + OpenAPI

`hive/db/sql_scripts/endpoints/`: `endpoint_schema.sql` (OpenAPI 3.1.0 spec,
`endpoint_schema.sql:2`; `version: 0.0.0-dev` at `endpoint_schema.sql:11` is stamped with
the real version at image build, `Dockerfile:97-102`), `types/operation.sql`, and 32 GET
endpoint functions, one per file under `accounts/` (14), `blog/` (2), `posts/` (7),
`communities/` (4), `search/` (2), `tags/` (1) and `other/` (2) - among them
`hivemind_endpoints.get_ops_by_account`
(`endpoints/accounts/get_ops_by_account.sql:149`, delegating to `hafah_backend.*`,
lines 170-178) and `hivemind_endpoints.get_reblogs`
(`endpoints/blog/get_reblogs.sql:89`), the only two at 1.28.6. They are loaded by
`postgrest/load_order.sql:111-144` and correspond 1:1 to the 32 non-home rewrite rules
(10.1) and to the 32 paths of the OpenAPI document, whose server URL is `/hivemind-api`
(`endpoint_schema.sql:63-67`), a prefix the rewrite rules do not handle: the test
compose strips it in front of them, as per its comment the API node's reverse proxy does
(`docker/docker-compose-test.yml:72-83`). What each endpoint returns is part 07.

Reputation data comes from the reputation_tracker schema (default
`reptracker_app`): the runtime SQL binds it through the search path set from
`--reptracker-schema-name` when it is loaded, at every start (`hive/db/db_state.py:366-368`;
part 02, Key Discovery 1), except `hivemind_app.reputation_score()`, which names
`reptracker_app` itself (`hive/db/sql_scripts/massive_sync.sql:4881-4887`; part 04, Key
Discovery 7).

---

## 11. Build & CI

- In-image build: `scripts/ci/build.sh` creates `/home/hivemind/.hivemind-venv`,
  generates version SQL for the bundled reputation_tracker and hafah (their
  `generate_version_sql` scripts, with the submodule's git dir from the superproject's
  `.git/modules/`, from the submodule's own `.git`, or, in a tree without `.git`, a stub
  holding the commit `.aidev-submodules` records; with none of them the build stops),
  `pip install .`, sanity-imports `hive.signals`, and builds a wheel
  (`scripts/ci/build.sh:8-61`).
- OpenAPI version stamping: the builder rewrites `"version"` fields in
  `endpoint_schema.sql` / `hafah_openapi.sql` with `ARG API_VERSION`
  (`Dockerfile:97-102`).
- PostgREST provenance: pinned `common-ci-configuration` image commit
  (`Dockerfile:5,11`), which wraps upstream `postgrest/postgrest:v12.0.2` - matches
  `README.md:425`'s "requires PostgREST version 12.0.2".
- Note (supply-chain shape, not a bug): the instance image `ADD`s three HAF helper
  scripts from `common-ci-configuration` at **`COMMON_CI_REF=develop`** by default
  (`Dockerfile:114,160-163`), and `setup_postgres.sh:23-28` has a runtime `curl`
  fallback for the role script, also defaulting to `develop`. A manual `docker build`
  without `--build-arg COMMON_CI_REF=...` pulls moving-target scripts.
- CI (`.gitlab-ci.yml`): HAF image detection (section 4), `HAF_CI_MODE: "1"`, app
  sync against a cached 5M-block HAF + injected mocks, to block 5,000,024
  (`.gitlab-ci.yml:453-458,603,608`), Tavern smoketests (a pattern suite per API, negative
  suites for most, the REST suites `rest_api_*`, mock tests; `.gitlab-ci.yml:304-334`), run
  by the `e2e_benchmark_on_postgrest` job of the `benchmark` stage; no job runs the
  `.api-benchmark-script` the file defines (`.gitlab-ci.yml:372,957-959,1272-1274`). The
  repo's `haf_data_preparation` / `haf_app_testing` templates come from
  common-ci-configuration (`.gitlab-ci.yml:46-51`).

---

## 12. Repo docs vs code at the anchor (trust the code)

The in-repo `README.md` and `CLAUDE.md` lag the code; verified discrepancies:

| Doc claim | Reality at 1.28.12 |
|-----------|-------------------|
| "haf/ - HAF project - Git submodule" (`README.md:110`), build steps `cd haf` (`README.md:178-183`) | No `haf` submodule/dir; HAF image found by CI, helper scripts fetched from common-ci-configuration (section 4) |
| "Python 3.10" / "Python 3.10+ required" (`README.md:94,395`; `CLAUDE.md:18`) | `python_requires = >=3.14` (`setup.cfg:10`); image ships Python 3.14 (`Dockerfile:13`) |
| "SqlAlchemy 1.4.49 is used" (`README.md:94`) | psycopg2 only (`hive/db/adapter.py:1-18`; no SQLAlchemy in `setup.cfg:11-22`) |
| `hive server --http-server-port=8080 ...` (`README.md:695-697`) | `server` mode raises - PostgREST replaced it (`hive/conf.py:395-398`); use the container `server` command / `start_postgrest.sh` |
| CLAUDE.md: "cli.py routes (sync, build_schema, status)" (`CLAUDE.md:196`) | Also `upgrade_schema` and `completion` (`hive/cli.py:135,97`) |
| Both massive stages process "1000-block batches" (`README.md:52-62`) | MASSIVE_WITHOUT_INDEXES batches default to 10000 blocks, and an initial sync has no MASSIVE_WITH_INDEXES stage (section 8) |
| A database without the table-upgrade record "runs the (idempotent) table upgrade" at its first `setup` (`README.md:333-339`) | A 1.28.6 or 1.28.8 database has no record, and that upgrade refuses it at its first statement when its `hive_accounts` holds rows: full resync (section 7.4) |

(The repo CLAUDE.md is otherwise a decent orientation doc; its test-setup block
numbers - reptracker to 4,999,979 before hivemind massive-sync end at 5,000,024 -
match `README.md:657-688`.)

---

## 13. Cross-references & open threads for later parts

- **HAF KB**: `app_next_iteration`/stages, `_wait` and the block notifications, early
  block processing, the application registry (part 03 there), managed index
  registration, non-forking contexts, `operations_view`, query supervisor. The
  custom_json index functions are in HAF KB part 04, section "1. Core tables (columns)"
  (`hive.create_custom_json_type_index` deprecated since HAF 1.28.10; hivemind 1.28.12
  calls none of them). HAF's app locks (`hive.acquire_app_block_processor_locks`,
  `hive.try_acquire_app_install_lock`) have no HAF KB entry.
- **hive-core KB**: operation semantics for everything part 04 will map
  (comment/vote/custom_json/delete_comment/... and the payout virtual ops).
- Open threads: exact table set + views (part 02); `massive_sync.sql` internals +
  mocking (part 03); the 4 custom_json domains incl. community start block
  37500000 rationale (part 04); per-method API verification incl. which of the 86
  branches are real vs deprecation stubs, and the 32 REST endpoints (parts 05-07); notification cache +
  `prune_notification_cache` (parts 02/04); the `hive.*` namespace (`get_info`,
  `db_head_state`) and api_limits (part 07).
