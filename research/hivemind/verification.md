# Verification Report

- Topic: `hivemind`
- Pinned: `1.28.11` (`b3353882bb714566669902e0344a52ec3d878cff`)
- Previous anchor: `1.28.6` (`cab9e328bfd5bd9da2d228d68db75b07b7ae8f93`)
- Run: 2026-12-22
- Method:
  1. 1.28.6 is not an ancestor of 1.28.11 (merge base `4b03dd2441`, 1917 commits between the
     tags; 1.28.10 is the same commit as 1.28.11): the release line was developed apart, so the
     pass worked from the code diff, with commit messages as leads only. Line shift by script:
     every citation into code that is byte-identical between the two tags was renumbered
     mechanically (279 numbers of 167 ranges in 11 KB files) and checked.
  2. A delta analysis of the code diff in eight areas (deployment, configuration and the HAF
     context; schema; sync; operation semantics; the bridge API; the legacy namespaces and
     search; serving; the REST endpoints) listed what each KB file had to change.
  3. Rework per part, on Opus, from a worklist: ranges into changed code re-derived, citations
     without an attributable file resolved, unparseable citations rewritten with their file, and
     the text brought in line with the release (each change logged with old text, new text and
     evidence; every "since" label checked at the 1.28.8 release and the 1.28.10 tag).
  4. Independent audit per part, on Opus, with isolated inputs: citation slices that each carry
     planted wrong rows, and content audits of the part's changes that each carry one planted
     false claim. Every finding was checked by hand in the source before an edit.
  5. The same rework for the reference layer, the hivemind rules, the evals, the research README
     and the metadata, audited together as one change set with the findings fixes made while the
     reference layer was reworked.
  6. A final scan of every citation in the KB that resolves to hivemind, and of the hived and HAF
     citations in the hivemind files, and a hand reading of the citations the scanner does not
     parse.
- Hivemind 1.28.11 runs on HAF 1.28.11 (`a3da4ba931`, the HAF KB's anchor), which embeds hived
  1.28.11 (`523aafd5cd`, the hive-core KB's anchor), so protocol and HAF facts are
  cross-referenced to those KBs. Findings part 08's hived citations moved from hived 1.28.7 to
  1.28.11 in this pass. Version labels: "since 1.28.10" means absent at the 1.28.8 release and
  present at 1.28.10 and 1.28.11 (hivemind has no 1.28.7 or 1.28.9 release); "since 1.28.8"
  means absent at 1.28.6 and present at 1.28.8.

## What changed 1.28.6 -> 1.28.11

1172 files (+190257/-49991), most of them tests. The areas that changed KB text:

| Area | What the KB now says | Parts |
|------|----------------------|-------|
| Account ids and upgrades | `hive_accounts.id` is HAF's account id and -1 means "no account" (it was 0); a database created by 1.28.6 or 1.28.8 that holds accounts is refused by the upgrade ("a full resync is required"); `hive sync` refuses a database whose recorded table schema is behind (since 1.28.10) | 01, 02, 03, 04, 05, 06, 08 |
| Sync | two stage sets (initial sync and catch-up, 2,000,000-block threshold); pipelined massive sync (Stage A and Stage B beside the next batch); per-phase replay markers on LOGGED side tables; the HAF context advance committed with the block's work; WAL safety off on an initial sync only; tables kept LOGGED; foreign keys dropped on a catch-up only far from the head; a reordered finalization (since 1.28.10) | 01, 02, 03 |
| Operation semantics | votes and payouts folded per block onto the post version live at the block's end; follows read from the batch staging; reblogs keep the first create after the last delete; a community moderation log; notification scoring deferred during a first sync and rescored, reputation-scored types 11-16; mentions per block (since 1.28.10) | 02, 04 |
| Bridge API | 36 methods (25 at 1.28.6): the vote-free `_v2` forms, `get_posts`, `list_votes`, `query_json_metadata`, the moderation-log methods; `get_discussion` capped at 4000 posts; new parameters (since 1.28.10) | 05 |
| Legacy namespaces | five vote presentations; `database_api.find_comments` in request order; the routers' dotted method names (since 1.28.10) | 06 |
| Serving and search | 32 REST GET endpoints (2 at 1.28.6, 5 at 1.28.8), 21 of them wrappers over JSON-RPC methods; Cache-Control by `to-block`; `find_similar`, keyset paging and the 1.28.11 query compiler (since 1.28.10) | 01, 07 |

## Per-part results

"Ranges" is the number of cited line ranges in the part that the final scan resolves to hivemind
(and, for part 08, to hived and HAF), all unchanged at 1.28.11. "Re-derived" counts the rows of
the rework log marked re-derive, resolve or fix. "Content changes" counts the rework's logged
changes of text. "Planted" counts the planted wrong rows and planted false claims the audit
caught. "Fixed after audit" counts the points checked by hand and corrected after the part's
audit, while the reference layer was reworked, or after the reference-layer audit.

| Part | Ranges | Re-derived | Content changes | Planted (rows, claims) | Fixed after audit | KB commit |
|------|--------|------------|-----------------|------------------------|-------------------|-----------|
| 01 architecture-deployment | 227 | 52 | 70 | 4/4, 2/2 | 16 | `a0a998cc2`, `8ed98075d` |
| 02 schema-data-model | 217 | 59 | 31 | 4/4, 1/1 | 10 | `5df949aeb`, `8ed98075d` |
| 03 sync-internals | 270 | 95 | 73 | 6/6, 2/2 | 13 | `eb2f214a3` |
| 04 operation-semantics | 166 | 43 | 46 | 4/4, 2/2 | 12 | `3dcaeb1c2`, `8ed98075d` |
| 05 bridge-api | 81 | 21 | 38 | 4/4, 1/1 | 6 | `db284e75c`, `8ed98075d` |
| 06 legacy-apis | 77 | 16 | 18 | 4/4, 1/1 | 4 | `16f7b5ae3`, `8ed98075d` |
| 07 serving-internals | 111 | 21 | 37 | 4/4, 2/2 | 11 | `b86646436`, `8ed98075d` |
| 08 l1-consistency | 94 | 14 | 19 | 4/4, 1/1 | 5 | `61eda3960` |
| Reference layer, rules, evals, research README (10 files) and metadata | 173 | 38 | 274 | 4/4, 5/5 | 14 | `8ed98075d` |

The mechanical line shift is `e422e48cf`. Per-change logs, audit rows and audit outputs are kept
with the producer's notes.

## Errors older than 1.28.11

Some corrections were not caused by the release: the reworks and audits found text that was
already wrong at 1.28.6, among them: the healthcheck reads the context's `last_active_at` (set on
every HAF loop call) and compares with ">="; `Db.set_max_connections` never refuses to start;
foreign keys exist on 5 tables and the canonical post record has 62 fields; the trending time
divisor is 240000; the deleted-post error carries no fabricated hived payload and the
`assert_hash` values are shared between wrappers; a float with a fractional part is rejected,
not floored; `get_profiles` raises for a missing account and reads profile metadata from one
source; `get_follow_list` has no working default `follow_type`; `rep_log10` clamps at 25 below
10^9 and takes its logarithm from the first four significant digits; the `active_votes`
presentation returns a numeric percent; `condenser_api.get_trending_tags` without `params` is
refused; HAF enters a stage when the distance reaches its threshold (">="); the view-dependency
helpers and `propagate_muted_parent_for_batch` are never called; deleting a post removes only its
author's feed-cache row; a weight-0 vote has rshares 0 only from HF14 on and the pre-HF20 vote
path returns early on a maximum payout time only from HF12; real-op timestamps are the previous
block's time, not a fixed 3 s before their block.

## Final scan

- 12 KB files carry 1387 line ranges into hivemind. At 1.28.11: 1387 unchanged and attributed
  to one file; 0 broken; 0 unparseable or unattributed. Findings part 08 also carries 26 ranges
  into hived, which resolve at the hive-core anchor `523aafd5cd`, and 3 into HAF, which resolve
  at the HAF anchor `a3da4ba931`.
- Read by hand at 1.28.11 (files the scanner does not parse): 64 citations into `Dockerfile`
  (25), `README.md` and `hive/db/sql_scripts/postgrest/README.md` (20),
  `docker/hivemind_nginx.conf.template` (9), `rewrite_rules.conf` (5), `setup.cfg` (4) and
  `.gitmodules` (1); all correct, two given their full path.

## Limits

- The scan proves that each citation points at the same code it pointed at, or at re-derived
  code, not that the sentence around it is true. Content rests on the per-part reworks and audits;
  an audit is a check, not a proof.
- Nothing in this pass was run on a node or a database; behavior claims come from reading the
  1.28.11 source and its tests, and, for "since" labels, the 1.28.6 and 1.28.8 sources and the
  1.28.10 tag. Statements that rest on PostgreSQL or PostgREST semantics are labelled inferred.
- The HAF 1.28.11 pairing rests on the release line (haf_api_node 1.28.11 runs every image at
  1.28.11); nothing in the hivemind tree names a HAF release. "PostgREST v12.0.2" rests on the
  repository's README and the pinned image's Dockerfile as read in the 1.28.6 pass.
- Open after this pass: which `home` overload PostgREST runs for `GET /` after the rewriter turns
  it into a POST.

## Bottom line

The hivemind KB is re-anchored to `1.28.11` (`b3353882bb`). Every citation into hivemind, and the
hived and HAF citations of the hivemind files, resolves at its anchor; all eight findings parts and
the reference layer were reworked and independently audited on Opus, and every planted error was
caught.
