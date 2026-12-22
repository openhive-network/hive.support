# Verification Report

- Topic: `hive-core`
- Pinned: `1.28.11` (`523aafd5cd153c2a078a49df757f2387a2cad404`)
- Previous anchor: `1.28.8` (`274384a8adddf54b69965a7fd43d8eb0ddda7701`)
- Run: 2026-12-08 to 2026-12-22
- Method:
  1. The pass started at 1.28.10 and was retargeted to 1.28.11 when that release was tagged
     (2026-12-21). Line shift by script: every citation into code that is byte-identical between
     the two tags was renumbered mechanically, first 1.28.8 -> 1.28.10 (4314 numbers, 29 KB files)
     and then 1.28.10 -> 1.28.11 (184 numbers, 13 files), and checked: the cited lines at the old
     tag are identical to the computed lines at the new one.
  2. A delta analysis of the code diff (seven areas for 1.28.8 -> 1.28.10, one for
     1.28.10 -> 1.28.11) listed what each KB file had to change.
  3. Rework per part, on Opus, from a worklist: ranges into changed code re-derived, citations
     without an attributable file resolved, broken ranges fixed, and the text brought in line with
     the release (each change logged with old text, new text and evidence). Parts 01-07 were
     reworked at 1.28.10 and then swept to 1.28.11 (two agents, audited as one change set); parts
     08-17, 00 and the reference layer were reworked from 1.28.8 to 1.28.11 directly.
  4. Independent audit per part, on Opus, with isolated inputs: citation slices that each carry
     planted wrong rows, and content audits of the part's changes that each carry one planted
     false claim. Every finding was checked by hand in the source before an edit.
  5. The same rework and audit for the reference layer, the hive-core rules, the evals and the
     metadata.
  6. A final scan of every citation in the KB that resolves to hive-core, and a hand reading of
     the citations the scanner parses only in part.
- HF29 is defined since 1.28.8 and inactive on mainnet (mainnet builds support HF28 only); at
  1.28.11 it has eleven switches, five since 1.28.8 and six since 1.28.10. The KB describes each
  switch once, in Part 01, and refers to that text elsewhere.
- Version labels: "since 1.28.10" means absent at the 1.28.8 release and present at 1.28.10 and
  at 1.28.11; there is no 1.28.9 release, only the deployed release candidate 1.28.9-rc2, which
  may already have some of these changes. A 1.28.11 mainnet build reports version 1.28.10
  (`HIVE_BLOCKCHAIN_VERSION`, `protocol/config.hpp:139`).

## What changed 1.28.8 -> 1.28.11

656 files (+106306/-13702); C++ sources, headers and hardfork files outside the tests 231 files
(+23974/-3682); submodules `libraries/fc`, `libraries/appbase` and `libraries/vendor/rocksdb`
moved. 1.28.8 is an ancestor of 1.28.11, but the 1.28.10 line was developed apart from the 1.28.8
release branch (5748 commits between the tags), so the pass worked from the code diff, with commit
messages as leads only. Of this, 1.28.10 -> 1.28.11 is 44 files (+760/-259) and a new fc commit, with
no consensus or P2P protocol change. The operation set keeps its size (50 + 43; slot 37 is
`delegate_rc_operation` instead of the never-used `reset_account_operation` placeholder), the API
method set is unchanged (196 methods in 18 plugins and 2 in `jsonrpc`), and the state has 40 object
types (39 at 1.28.8). The areas that changed KB text:

| Area | What the KB now says | Parts |
|------|----------------------|-------|
| Versions and HF29 | a 1.28.11 mainnet build reports 1.28.10, testnet and mirrornet builds 1.29.0; HF29 has eleven switches and a one-time migration | 01, 09, 00 and cross-references |
| Operation 37 | `delegate_rc_operation`, rejected before HF29; on mainnet RC delegation stays the custom_json `"rc"`, and since 1.28.10 each effective one is reported as operation 37 in account history (filter bit 37) | 01, 02, 03, 04, 08, 10, 15 |
| Witness versions | rounds from 2026-11-12T00:00:00Z are tallied by `tally_witness_versions()` | 06, 09 |
| State | the `state_stamp_data_object` (type 39), the state-stamp block extension and RC stamp digests; a state file of 1.28.8 is refused at start (exit code 78) | 05, 06, 08, 13 |
| Block flow and P2P (node policy) | writer queues and a fast-confirm lane, blocks of another branch checked before storage, unchecked blocks, fork switches refused below the last irreversible block, held transactions, block serving bounds, a one-hour ban for a peer that sent a block refused for its producer | 06, 00 |
| Transaction push path (node policy) | a signature-count cap; a price-feed deviation check in `feed_publish` and `witness_set_properties` | 02, 03, 04, 06, 07 |
| Resource Credits (node policy) | the flood level also decides whether a transaction from a peer is relayed at once or held (`rc-flood-relay-percent`) | 08, 15, 06, 00 |
| 1.28.11 implementation changes | custom_json JSON validated by a parser chosen at compile time (same behavior); the queen plugin requests shutdown through the interrupt flag | 03, 06 |
| API | more peer-info keys in `get_connected_peers`; argument checks of the market history methods; one sample config (`contrib/example-exchange-config.ini`) replaces two | 10 |

## Per-part results

"Ranges" is the number of cited line ranges in the part that the final scan resolves to
hive-core, all unchanged at 1.28.11. "Re-derived" counts the rows of the rework log marked
re-derive. "Content changes" counts the rework's logged changes of text. "Planted" counts the
planted wrong rows and planted false claims the audit caught. "Fixed after audit" counts the
points checked by hand and corrected after the audit.

| Part | Ranges | Re-derived | Content changes | Planted (rows, claims) | Fixed after audit | KB commit |
|------|--------|------------|-----------------|------------------------|-------------------|-----------|
| 00 consolidated | 250 | 45 | 41 | 6/6, 2/2 | 8 | `a7b458d82` |
| 01 protocol-foundation | 439 | 47 | 28 | 8/8, 1/1 (a) | 19 | `82bc40294`, `68fffd59b`, `e5e6b6e98`, `431478b2e`, `51f761a14` |
| 02 operations-catalog | 285 | 26 | 31 | 6/6, 1/1 | 6 | `94be42b7b`, `d0f7ff953` |
| 03 operation-validation | 225 | 13 | 22 | 4/4, 1/1 | 4 | `b4624027d` |
| 04 chain-evaluators | 374 | 25 | 35 | 8/8, 1/1 | 5 | `bb0d8a50c` |
| 05 state-objects | 439 | 17 | 39 | 8/8, 2/2 | 12 | `4e770977a` |
| 06 consensus-mechanisms | 648 | 134 | 75 | 12/12, 2/2 | 17 | `9951ab218` |
| 07 economic-model | 577 | 15 | 9 | 10/10, 1/1 | 3 | `a67093e12` |
| Parts 01-07, sweep 1.28.10 -> 1.28.11 | - | - | 42 | 4/4, 2/2 | 5 | `9904c7d6b` |
| 08 resource-credits | 340 | 31 | 25 | 6/6, 1/1 | 2 | `c6438f54f` |
| 09 hardfork-history | 410 | 14 | 23 | 8/8, 1/1 | 7 | `2c1e6b3a3` |
| 10 api-layer | 270 | 9 | 30 | 6/6, 1/1 | 3 | `e746bee34`, `2c75f1228` |
| 11 validate-evaluate-gaps | 194 | 25 | 17 | 4/4, 1/1 | 1 | `2915da24a` |
| 12 recurrent-transfers | 172 | 2 | 7 | 4/4, 1/1 | 0 | `2915da24a` |
| 13 external-storage | 349 | 54 | 28 | 6/6, 1/1 | 8 | `3eb3426ad` |
| 14 delayed-voting | 312 | 10 | 2 | 6/6, 1/1 | 4 | `9d4960823` |
| 15 rc-consensus | 339 | 43 | 26 | 6/6, 1/1 | 4 | `a553df016` |
| 16 escrow-recover-gaps | 164 | 10 | 12 | 4/4, 1/1 | 3 | `78b904826` |
| 17 witness-subsidy | 168 | 12 | 4 | 4/4, 1/1 | 1 | `43cabd26f` |
| Reference layer, rules, evals (12 files) and metadata | 455 | 27 | 100 | 4/4, 3/3 | 2 | `e856bab36`, `e618b5f82` |

(a) Part 01 also had two targeted re-audits: one of its citations into `protocol/config.hpp`,
written with their path (17 lines; 4/4 planted rows caught, 4 points fixed, counted in the
table), and one of a single Part 01 statement with its citations and one planted claim. The
first run of the second missed 2 of its 4 planted rows; it was redone with fresh auditors and
new plants, which caught all (4/4, 1/1), and its findings were applied in `51f761a14`.

Follow-up commits corrected text in parts already done that a later part's rework or audit showed
to be wrong (`a7b458d82`, `dd9bf89a7`). Per-change logs, audit rows and audit outputs are kept
with the producer's notes.

## Errors older than 1.28.8

Some corrections were not caused by the releases: the reworks and audits found text that was
already wrong at 1.28.8, among them the inflation narrowing period (~21 years), the groups of the
HF23 clear list, the head-block test of the HF21 downvote-mana stall block, the bound of the
recurrent-transfer listing (255 per sender), the per-witness pool that
`process_subsidized_accounts()` also updates, the never-computed
`min_witness_account_subsidy_decay`, the HF26 limit on owner authority updates, the
`USE_FIXED_SIZE` macro, the location of the testnet chain id, when RC delegation removals past
the per-change limit continue, and line ranges that pointed a few lines off.

## Final scan

- 35 KB files carry 6435 line ranges that resolve to hive-core. At 1.28.11: 6434 unchanged and
  attributed to one file; 0 broken; 0 unparseable or unattributed in the hive-core files.
- The one remaining range is a hivemind research citation (`config.hpp:219` in part 08), which
  names two files of that basename. Hivemind part 08 states its own hive-core anchor (1.28.7) and
  its 13 ranges stay for the hivemind pass; the 12 hive-core ranges in the wax KB follow the
  hive-core anchor. All 25 are byte-identical at 1.28.10 and 1.28.11.
- Read by hand at 1.28.11 (config, Dockerfile, template and documentation files, which the
  scanner parses only in part): `libraries/manifest/templates/plugins/mf_plugins.cpp.j2:14-16`;
  `contrib/example-exchange-config.ini:6-26`, `:75-76`; `contrib/config-for-ahnode.ini:43-44`;
  `docker/exchange/config.ini:10-18`; `Dockerfile:204`;
  `libraries/plugins/apis/documentation/Dockerfile:5-12`, `:23-24`;
  `programs/blockchain_converter/README.md:28-33`, `:308-324`; `doc/witness_parameters.md:9`.

## Limits

- The scan proves that each citation points at the same code it pointed at, or at re-derived
  code, not that the sentence around it is true. Content rests on the per-part reworks and audits;
  the content audits read the changes of each part, but an audit is a check, not a proof.
- Nothing in this pass was run on a node; behaviour claims come from reading the 1.28.11 source,
  its unit tests and, for "since" labels, the 1.28.10 and 1.28.8 sources.
- No 1.28.9 tree exists to read: "since 1.28.10" compares 1.28.8 with 1.28.10.

## Bottom line

The hive-core KB is re-anchored to `1.28.11` (`523aafd5cd`). Every citation into hive-core resolves
at 1.28.11, every part and the reference layer were reworked and independently audited on Opus,
and every planted error was caught, one targeted re-audit only in its second run.
