# Verification Report

- Topic: `wax`
- Pinned: `2.1.0` (`6ec4f0b3cbd5134a0f6174a1a61bf17240235c31`)
- Previous anchor: `2.0.2` (`c9c4918a845f59ebd97fff1316d00c91827df623`)
- Run: 2026-12-29
- Method:
  1. 2.0.2 is an ancestor of 2.1.0 (501 commits). The pass worked from the code diff (828 files,
     +129954/-7774; the Rust binding and the examples are 104528 of the added lines).
     Line shift by script: every citation into code that is byte-identical in both releases was
     renumbered mechanically (292 numbers in 9 KB files) and checked.
  2. A delta analysis of the code diff in five areas (the C++ core; TypeScript; the signer
     packages and packaging; Python; Rust) listed what each KB file had to change.
  3. Rework per part, on Opus, from a worklist: ranges into changed code re-derived, citations
     without an attributable file resolved, and the text brought in line with the release (each
     change logged with old text, new text and evidence; every "since 2.1.0" checked in both
     trees).
  4. Independent audit per part, on Opus, with isolated inputs: citation slices that each carry
     planted wrong rows, and content audits of the part's changes that each carry one planted
     false claim. Every finding was checked by hand in the source before an edit.
  5. The same rework for the reference layer, the wax rules, the evals, the research README and
     the metadata, audited together as one change set with the findings fixes made after the part
     audits.
  6. A final scan of every citation in the KB that resolves to wax or to its bundled hive.
- wax 2.1.0 bundles hive `4cab7374f`. Its `libraries/protocol`, `libraries/chain`, `libraries/fc`
  and `libraries/schema` are identical to those of hived 1.28.11 (`523aafd5cd`, the hive-core KB's
  anchor), so protocol facts are cross-referenced to that KB. "Since 2.1.0" means absent at 2.0.2
  and present at 2.1.0.
- Package versions come from the registries, looked up on 2026-12-29: npm and PyPI carry 2.1.0;
  crates.io has no 2.1.0 of the Rust crates.

## What changed 2.0.2 -> 2.1.0

| Area | What the KB now says | Parts |
|------|----------------------|-------|
| Bindings | a third binding, Rust (three crates), over the same C++ core; what it shares with TypeScript and Python and where it differs | 01-07 |
| Operations | 91 of the 93 protocol operations (48 regular, 43 virtual; 90 at 2.0.2): `delegate_rc` got its own type; nodes accept it from HF29 on | 02, 03, 07 |
| Errors | TypeScript names assertion errors by what failed (account name, asset, permlink, fee, balance) instead of by protocol or chain, and fills the values into the message; Python raises typed errors for API calls too | 01, 06 |
| Signing | `Transaction.sign()` is gone in TypeScript; `signTransaction` waits for the encryption of marked texts before it signs; the encryption calls are async | 03, 05 |
| Keys | `suggestBrainKey()` is async and loads its word list from a separate file | 01, 05 |
| Transactions | the recurrent transfer extension is also read in its array form; `addSignature()` fixes the expiration; Python takes the time in UTC; `validate()` accepts `executions: 1` and a native `delegate_rc`, which nodes refuse until HF29 | 03, 07 |
| Assets | `calculateDelegableHp` and `calculateDelegableHpForAccount` | 04 |
| API client | an HTTP error status is `servererror` for the health checker; Python chain objects share one caller and close it (`with`, `async with`); how a Python extension declares its APIs | 06 |

## Per-part results

"Ranges" is the number of cited line ranges in the part that the final scan resolves to wax and to
its bundled hive, all unchanged at 2.1.0. "Re-derived" counts the worklist rows that were not a
plain confirmation. "Content changes" counts the logged changes of text, those after the audit
included. "Planted" counts the planted wrong rows and planted false claims the audit caught.
"Fixed after audit" counts the changes made after the part's audit.

| Part | Ranges | Re-derived | Content changes | Planted (rows, claims) | Fixed after audit | KB commit |
|------|--------|------------|-----------------|------------------------|-------------------|-----------|
| 01 architecture | 181 | 16 | 47 | 4/4, 1/1 | 10 | `d4cb4a5c4`, `9cd617c0b`, `bc95b3676` |
| 02 operations-surface | 86 | 5 | 27 | 4/4, 1/1 | 9 | `d4cb4a5c4`, `9cd617c0b`, `997da77bb`, `de6aab5c7` |
| 03 transaction-lifecycle | 122 | 24 | 43 | 4/4, 1/1 | 17 | `d4cb4a5c4`, `9cd617c0b`, `1517cdbca`, `2f0fb3c08`, `de6aab5c7`, `bc95b3676` |
| 04 assets-formatters | 148 | 1 | 43 | 4/4, 1/1 | 19 | `d4cb4a5c4`, `9cd617c0b`, `114985b80`, `2f0fb3c08`, `de6aab5c7`, `bc95b3676` |
| 05 signing-signers | 149 | 27 | 45 | 4/4, 1/1 | 13 | `d4cb4a5c4`, `9cd617c0b`, `114985b80`, `1517cdbca`, `de6aab5c7`, `bc95b3676`, `017d7c380` |
| 06 chain-api-client | 121 | 10 | 39 | 4/4, 1/1 | 15 | `d4cb4a5c4`, `9cd617c0b`, `2f0fb3c08`, `fb5b05e0e`, `de6aab5c7`, `bc95b3676` |
| 07 complex-operations | 143 | 0 | 44 | 4/4, 1/1 | 17 | `d4cb4a5c4`, `9cd617c0b`, `114985b80`, `997da77bb`, `de6aab5c7`, `bc95b3676` |
| Reference layer, rules, evals, research README (9 files) and metadata | 405 | 43 | 257 | 8/8, 7/7 | 33 | `9cd617c0b`, `997da77bb`, `2f0fb3c08`, `fb5b05e0e`, `fdd7f7f07`, `de6aab5c7`, `bc95b3676`, `017d7c380` |

The mechanical line shift is `600177110`. Per-change logs, audit rows and audit outputs are kept
with the producer's notes.

## Errors older than 2.1.0

Some corrections were not caused by the release: the reworks and audits found text that was
already wrong at 2.0.2, among them: the HF26 JSON of an operation is `{"type": ..., "value": ...}`,
the form keyed by the operation's name is wax's proto shape; the proto field number of a virtual
operation is not its C++ index plus one; wax has four serialization forms (HF26 and legacy, each as
JSON and binary), `toApiJson()` reads the proto side, not the C++ handle; the second word of the
block id goes into `ref_block_prefix`; `waxApiCaller` is the value of a request header, not a
transport hook; the external signer keeps its keys in an encrypted wallet file on the user's Google
Drive and is not a bring-your-own provider; only the beekeeper signer has the form
`for(chain, wallet, account, role)`; Python has no comment, reply or legacy vote builder; an
`account_update` builder emits `account_update2` only; the apps operations of TypeScript and Python
differ in the spacing and key order of their JSON.

## Final scan

- 14 KB files carry 1355 line ranges into wax and into the hive it bundles. At 2.1.0: all unchanged
  and attributed to one file; 0 broken; 0 unattributed.
- Read by hand at 2.1.0 (files the scanner does not parse): 11 citations into `README.md` files;
  all hold.
- Since this pass the scanner also reads citations into Rust sources and Python stubs (`.rs`,
  `.pyi`).

## Limits

- The scan proves that each citation points at the same code it pointed at, or at re-derived
  code, not that the sentence around it is true. Content rests on the per-part reworks and audits;
  an audit is a check, not a proof.
- Nothing in this pass was run: no package was installed or built. Behavior claims come from
  reading the 2.1.0 source and its tests, and the 2.0.2 source for the "since" labels.
- The Rust binding is described as far as it differs from the other two. It has no part of its own.
- What the Keychain, Peak Vault and MetaMask extensions do with a transaction is outside the wax
  repository and is not covered.

## Bottom line

The wax KB is re-anchored to `2.1.0` (`6ec4f0b3cb`). Every citation into wax and its bundled hive
resolves at that anchor; all seven findings parts and the reference layer were reworked and
independently audited on Opus. The audits read 1408 citation rows (58 of them planted) and 508
statements (18 planted). Every planted error was caught but one, a wrong line range in the slice
that covered the audit fixes; that slice was redone with a new auditor and new planted rows, all
caught. The benchmark at the end of the pass (`evals/results/2026-12-29-claude-opus-5.6-wax.md`)
found four facts missing in the pages; they are in the KB now, and all 28 wax questions pass.
