# Verification Report

- Topic: `haf`
- Pinned: `1.28.12` (`8fde41c10a3e898ea2dbca6aef2ff55b48b557f2`)
- Previous anchor: `1.28.11` (`a3da4ba931f192194de9af0f42117f4dc79766ba`)
- Run: 2026-12-29
- Method: a small release on top of the full pass of 2026-12-22 (second half of this file).
  1. The code diff between the two tags was read in full: 28 files (+718/-103), 13 commits; `src/`
     12 files. The tag 1.28.11 has one commit that is not in the history of 1.28.12; it changes only
     `.gitlab-ci.yml`.
  2. Line shift by script: every citation into code that is byte-identical in both releases was
     renumbered (455 numbers in 14 KB files) and checked.
  3. The text on changed code rewritten by hand from the diff and the new tests, and every
     statement "at 1.28.11" checked: it stays where it tells the two releases apart and became
     1.28.12 where it named the anchor.
  4. Independent audit of the whole change set, on Opus, with isolated inputs, in three rounds
     (the release's changes, the fixes, the fixes of those): 167 citation rows, 12 of them planted,
     and 128 statements, 4 of them planted; every planted error was caught. Every finding was
     checked by hand in the source before an edit.
  5. A final scan of every citation in the KB that resolves to HAF.
- HAF 1.28.12 embeds hive `f3165499e`, one commit after hived 1.28.11 (`523aafd5cd`, the hive-core
  KB's anchor); hived has no release 1.28.12. That commit lets a plugin end hived with an exit
  code of its own and gives a failed migration of the irreversible state the code 79
  (`programs/hived/main.cpp`, `chain/database.*`, two headers in `utilities/`). It changes nothing
  in `libraries/protocol`, so protocol facts stay cross-referenced to that KB.

## What changed 1.28.11 -> 1.28.12

| Area | What the KB now says | Where |
|------|----------------------|-------|
| Forking mode | `hive.app_context_set_forking` and `_set_non_forking` also rebuild the context's views, locking each until the caller's transaction ends; a context switched at 1.28.11 still needs a detach and attach | part 03, section "Context lifecycle"; `reference/haf/apps.md`; HAF-006; HAF-E028 |
| Exit codes | hived ends with 90 when HAF stops it after a failed database operation and with 91 when it refuses to continue an interrupted massive sync; both were 0. 255 (an exception while hived starts, such as HAF refusing the database) is older and was missing in the KB | part 01, section "Dataflow"; `reference/haf/internals.md`; HAF-E029 |
| Stops | a stop during P2P sync writes only irreversible blocks, as in `LIVE` | the same |

One change of 1.28.12 is not described in the KB: a consumer dropped from the operation stage is
admitted again only when it is two chunks under the cap (one at 1.28.11); the KB does not go into
that mechanism.

## Results of this pass

- Citations: 16 KB files carry 1284 line ranges into HAF, all of them unchanged at 1.28.12 and
  attributed to one file.
- Corrected on the way, wrong or loose at 1.28.11 too: when the first flush of a P2P sync comes (with
  the first notification of an irreversible block numbered 1000 or higher); what the update script
  compares (also the start function of each state provider in use); where the per-context views are
  generated (`blocks_views_for_contexts.sql`, not `app_api.sql`); at 1.28.11 only a switch to forking
  left wrong views behind, a switch to non-forking did not.
- Nothing was run: no node, no database.

---

# The pass of 2026-12-22: 1.28.6 -> 1.28.11

- Anchor then: `1.28.11` (`a3da4ba931f192194de9af0f42117f4dc79766ba`)
- Previous anchor: `1.28.6` (`222c848355efbdf0e4970c5f384b6da7cbfb582e`)
- Run: 2026-12-22
- Method:
  1. 1.28.6 is not an ancestor of 1.28.11 (merge base `c4bc646622`, 2914 commits between the
     tags): the release line was developed apart, so the pass worked from the code diff, with
     commit messages as leads only. Line shift by script: every citation into code that is
     byte-identical between the two tags was renumbered mechanically (270 numbers of 208 ranges
     in 12 KB files) and checked: the cited lines at 1.28.6 are identical to the computed lines at
     1.28.11.
  2. A delta analysis of the code diff in seven areas (application API and loop; the hived-facing
     API and irreversible data; contexts, fork rewind and views; schema, data model and the
     extension update; indexing internals; filtering; packaging) listed what each KB file had to
     change.
  3. Rework per part, on Opus, from a worklist: ranges into changed code re-derived, citations
     without an attributable file resolved, unparseable citations rewritten with their file, and
     the text brought in line with the release (each change logged with old text, new text and
     evidence; every "since" label checked at the 1.28.7, 1.28.8 and 1.28.10 tags).
  4. Independent audit per part, on Opus, with isolated inputs: citation slices that each carry
     planted wrong rows, and a content audit of the part's changes that carries one planted false
     claim. Every finding was checked by hand in the source before an edit.
  5. The same rework for the reference layer, the HAF rules, the evals and the metadata, audited
     together as one change set with the findings fixes made while the reference layer was
     reworked.
  6. A final scan of every citation in the KB that resolves to HAF, and of the hived citations in
     the HAF files, and a hand reading of the citations the scanner does not parse.
- HAF 1.28.11 embeds hived `523aafd5cd` (1.28.11), exactly the hive-core KB's anchor, so protocol
  facts are cross-referenced to that KB. Version labels: "since 1.28.10" means absent at the
  1.28.8 release and present at 1.28.10 and 1.28.11 (HAF has no 1.28.9 release); "since 1.28.8"
  means absent at 1.28.7 and present at 1.28.8.

## What changed 1.28.6 -> 1.28.11

441 files (+38303/-5152); `src/` 131 files (+14313/-2440). The areas that changed KB text:

| Area | What the KB now says | Parts |
|------|----------------------|-------|
| Operation 37 | since 1.28.10 hived reports each effective RC delegation of an "rc" custom_json (blocks from HF26 on) as a `delegate_rc_operation`, stored as an `op_type_id` 37 row with its carrier's `trx_in_block` and `op_pos`, so `op_pos` is not unique within a transaction; filter names and impacted accounts follow | 01, 02, 04, 06, 07; rule HAF-007 |
| Updates | an update keeps `hafd`'s data and migrates its tables in place; the 1.28.11 update script refuses a 1.28.6 database (a new database and a full sync are needed); since 1.28.10 app objects that depend on `hive` are saved and restored | 01, 02, 04; HAF-002 |
| Application registry and loop | the application registry with dependencies and pause (since 1.28.8; health functions and lock-only applications since 1.28.10); waiting for a block on hived's notifications (since 1.28.8); `_wait` and `_block_limit`; when `app_next_iteration` commits; default stages (since 1.28.10) | 01, 02, 03; HAF-005 |
| Contexts and fork rewind | four new `hafd.contexts` columns (since 1.28.10); capture triggers only on attached forking contexts (since 1.28.10); shadow tables created empty and truncated once emptied (since 1.28.8); views that read their bounds through `hive.context_view_horizon_*` (since 1.28.10) | 02, 03, 05; HAF-001, HAF-006 |
| Data model | `hafd.transactions.rc_cost` (since 1.28.8); `hafd.account_operations` partitioned in new databases (since 1.28.10); the `KEYAUTH` state provider removed (since 1.28.10) | 02, 04 |
| Indexing internals | writer queues, batched WAL commits, the massive-sync index policy and the index restore, massive-sync vacuum and pacing, the operation stage, contexts compaction and account-operations reclustering (since 1.28.10) | 06 |
| Filtering | type names without namespace, unknown names skipped, the body-filter match rule, when filtering turns itself off, and what a filtered node still writes | 07 |

## Per-part results

"Ranges" is the number of cited line ranges in the part that the final scan resolves to HAF (and,
for hived files, to the hive-core anchor), all unchanged at 1.28.11. "Re-derived" counts the rows
of the rework log marked re-derive or resolve. "Content changes" counts the rework's logged changes
of text. "Planted" counts the planted wrong rows and planted false claims the audit caught. "Fixed
after audit" counts the points checked by hand and corrected after the part's audit, while the
reference layer was reworked, or after the reference-layer audit.

| Part | Ranges | Re-derived | Content changes | Planted (rows, claims) | Fixed after audit | KB commit |
|------|--------|------------|-----------------|------------------------|-------------------|-----------|
| 01 architecture-dataflow | 98 | 6 | 28 | 4/4, 1/1 | 9 | `a93483a1e`, `1ce42beb0` |
| 02 fork-manager-schema | 145 | 8 | 28 | 4/4, 1/1 | 7 | `6056f6009`, `825daae83`, `1ce42beb0` |
| 03 app-development | 135 | 9 | 32 | 4/4, 1/1 | 7 | `87074daee`, `825daae83`, `1ce42beb0` |
| 04 data-model | 106 | 12 | 21 | 4/4, 1/1 | 2 | `e26f06f00` |
| 05 forks-reversibility | 37 | 3 | 17 | 4/4, 1/1 | 5 | `6cd13b899`, `825daae83` |
| 06 indexing-internals | 118 | 3 | 34 | 4/4, 1/1 | 4 | `8e75c1f9f`, `1ce42beb0` |
| 07 filtering | 72 | 2 | 11 | 4/4, 1/1 | 1 | `5c468957e` |
| Reference layer, rules, evals (8 files) and metadata | 405 | 50 | 117 | 6/6, 3/3 | 18 | `c038166ea` |

The mechanical line shift is `32b82592a`. Per-change logs, audit rows and audit outputs are kept
with the producer's notes.

## Errors older than 1.28.11

Some corrections were not caused by the release: the reworks and audits found text that was
already wrong at 1.28.6, among them: the serializer has one pre-apply operation handler (virtual
operations come through it) and also handles fork switches and failed blocks; massive sync writes
with `COPY`, and P2P sync shares that dumper; which views a context gets and what the views of a
non-forking or detached context read; the views' irreversible bound (the lower of the context's
irreversible and current block); `hafd.context_name` is a domain; which tables are registered for
`pg_dump`; attach and detach are not a pause and a resume; the state of the Python helper
package; account tracking runs hived's impacted-account visitor in the serializer, and a filtered
node still writes every block and every new account; the dead-app detector is scheduled by the
HAF Docker image's pg_cron job, not by HAF's SQL; with pruning the indexer's `VACUUM FULL` also
reaches application shadow tables; the decision to drop indexes on a replay uses an estimate from
the head block's time, not the replay length; a `BACK_FROM_FORK` event carries a fork id; and
`app_reset_data` drops the schema named like the context.

## Final scan

- 15 KB files carry 1117 line ranges into HAF or into the hived it embeds: 1089 into HAF and 28
  into hived files, which resolve at the hive-core anchor `523aafd5cd`, HAF 1.28.11's `hive`
  submodule. At 1.28.11: 1117 unchanged and attributed to one file; 0 broken; 0 unparseable or
  unattributed.
- One of the 1089 is a hivemind research citation (part 08); it resolves at 1.28.11 and stays for
  the hivemind pass.
- Read by hand at 1.28.11 (Markdown and config files the scanner does not parse):
  `src/query_supervisor/README.md:3`, `:18-23`; `src/hive_fork_manager/Readme.md:24-29`, `:25`,
  `:37`, `:42`, `:208`, `:1308-1310`;
  `tests/integration/replay/patterns/accounts_operations_filtered/config.ini:36-41`.

## Limits

- The scan proves that each citation points at the same code it pointed at, or at re-derived
  code, not that the sentence around it is true. Content rests on the per-part reworks and audits;
  an audit is a check, not a proof.
- Nothing in this pass was run on a node or a database; behavior claims come from reading the
  1.28.11 source and its tests, and, for "since" labels, the 1.28.6, 1.28.7, 1.28.8 and 1.28.10
  sources.
- Open after this pass: what `hive.app_next_block` returns for a detached context (the code and
  HAF's own Readme disagree), and whether the processing alarm can fire in a single-transaction
  `CALL` loop.

## Bottom line

The HAF KB is re-anchored to `1.28.11` (`a3da4ba931`). Every citation into HAF, and into the
hived it embeds, resolves at 1.28.11; all seven findings parts and the reference layer were
reworked and independently audited on Opus, and every planted error was caught.
