# Wax Reference - Transaction Lifecycle

Build -> sign -> broadcast, at a glance. Deep detail:
`findings/03-transaction-lifecycle.md`.

## End-to-end (TypeScript)

```ts
const chain = await createHiveChain();
const tx = await chain.createTransaction();            // head block -> TaPoS; expiration "+1m"
tx.pushOperation({ transfer_operation: { from, to, amount, memo } });
const provider = await BeekeeperProvider.for(chain, wallet, "alice", "active"); // with a role: Promise
await provider.signTransaction(tx);                     // encrypt-then-sign, appends signature
await chain.broadcast(tx);
```

Python: `chain = create_hive_chain()` -> `tx = await chain.create_transaction()` -> `tx.push_operation(...)`
-> `await tx.sign(wallet, key)` -> `await chain.broadcast(tx)` (`chain_api.py:122-133`).

Rust (since 2.1.0; crates `hiveio-wax`, `hiveio-wax-macros`, `hiveio-wax-signers-beekeeper`): the
expiration is resolved at creation, and `tx.sign(&signer, public_key)` does not encrypt marked texts
(`rust/wax/src/base/foundation.rs:1070-1099`; `rust/wax/src/base/transaction.rs:308-319`).

## Stages

| Stage | TS surface | Core call |
|-------|-----------|-----------|
| Create (online) | `chain.createTransaction(expiration?)` | head block cached ~3 s for TaPoS |
| Create (offline) | `wax.createTransactionWithTaPoS(blockId, expiration?)` / `wax.createTransactionFromJson(json)`, also `...FromProto`, `...FromLegacyJson` (`detailed/interfaces.ts:1072-1111`); the `Transaction` class is not exported | `cpp_create_transaction_handle` |
| TaPoS | from a block id | `cpp_get_tapos_data` -> `{ ref_block_num, ref_block_prefix }` |
| Expiration | default `"+1m"`; applied **once** at first flush (accepted forms: Gotchas) | `cpp_tx_set_expiration` |
| Build | `tx.pushOperation(...)`; does not validate; if it throws, discard the tx (-> [operations.md](operations.md), Building & pushing) | `cpp_create_operation_handle` + `cpp_tx_add_operation` |
| Sig digest | `tx.sigDigest` (binds chainId) / `tx.legacy_sigDigest` | `cpp_tx_sig_digest(h, chainId, hf26)` |
| Sign | `provider.signTransaction(tx)` (preferred) / `tx.addSignature(sig)` | `cpp_tx_add_signature` |
| Validate | `tx.validate()` (offline; `tx.addSignature()` runs it first); API-backed checks: async `performOnChainVerification()` on `OnlineTransaction` | `cpp_tx_validate` |
| Id | `tx.id` / `tx.legacy_id` | `cpp_tx_id(h, hf26)` |
| Broadcast | `chain.broadcast(tx)`: one request, no retry; when it resolves, the tx need not be in a block yet (-> [api.md](api.md), Broadcast) | `network_broadcast_api.broadcast_transaction` |

## Serialization forms

Four forms: HF26 and legacy, each as JSON and binary.

| Method | Output |
|--------|--------|
| `tx.toApi()` / `tx.toString()` | HF26 JSON string, also called API shape: operations are `{ "type": "vote_operation", "value": {...} }` |
| `tx.toBinaryForm(strip?)` | HF26 binary (hex) |
| `tx.toApiJson()` | HF26 JSON as an object; a small 64-bit integer stays as the operation holds it (a string in the TypeScript types), while `toApi()` writes a number |
| `tx.toLegacyApi()` | legacy `["op_name", {...}]` JSON |
| `tx.legacy_binaryViewMetadata.binary` | legacy binary (hex), only through the binary view (`tx.binaryViewMetadata` is the HF26 one) |

`use_hf26_serialization` is a per-call boolean, not a global mode.

Python: `to_api_json()` returns the same string as `to_api()`, `to_dict()` the object and `to_string()`
proto-shape JSON (`_private/transaction.py:122-150`).

## Gotchas

- **Expiration locks at first serialize/sign**, not construction - on mainnet, holding a built tx does
  not burn its window early. What locks it: every serialization, the digest, id and `transaction`
  getters and, since 2.1.0, `addSignature()` (`detailed/transaction.ts:168-172`,`:396-404`); in Python
  also `validate()` (`_private/transaction.py:108-110`).
- **Expiration forms**: relative with a leading `+` (`"+90s"`, `"+30m"`, `"+1h"`), where any ending
  but `m` and `h` means **seconds**: `"+1d"` is one second. Any other string is an absolute UTC time,
  a number is ms since the epoch (`expiration_parser.ts:3-8`,`:21-50`). Python takes a `timedelta` or a
  timezone-aware `datetime` (`base_api.py:352-357`). Chain limits: `../constants.md`, entries
  `HIVE_MAX_TIME_UNTIL_SIGNATURE_EXPIRATION` and `HIVE_MAX_TIME_UNTIL_EXPIRATION`; the one hour in the
  doc comment of `createTransaction` is outdated (`detailed/interfaces.ts:1261`). For the longest lifetime use
  `"+23h"`: `"+24h"` counts from the local clock on mainnet and can exceed the node's limit, which counts
  from its head block time, when the transaction is sent at once (findings part 03, section 4).
- **TypeScript has no `Transaction.sign()` since 2.1.0** (deprecated at 2.0.2; the package README still
  calls it, `ts/README.md:182`, `ts/README.md:211`) - use the signer's `signTransaction`, or `sigDigest` +
  `addSignature`. The latter does not encrypt: texts marked with `startEncrypt` go out readable, so let a
  signer that supports encryption sign such a transaction (-> [signing.md](signing.md), Memo
  encryption). Python and Rust keep `sign()`.
- **Mainnet expiration uses local realtime** (avoids API-node clock skew); test chains use
  the head block time that `createTransaction()` read, so there a held tx does burn its window. A tx
  made offline counts from the local clock on every chain (`detailed/transaction.ts:66-70`,
  `base_api.ts:316-318`). Python at 2.0.2 read the host's local time as UTC [inferred from the code].
- The JS/Python proto array and the C++ handle are kept in sync by the methods of `tx`; only
  `performOperationEncryption()` and `decrypt()` rebuild the handle (`detailed/transaction.ts:225`,`:386`).
  In TypeScript an edit of the object that `tx.transaction` returns reaches `toApiJson()` and `broadcast()`,
  but not the digest, the id or the other serializations: add operations with `pushOperation`.
- **Passing `validate()` is not acceptance**: since 2.1.0 it passes a native `delegate_rc` and a recurrent
  transfer with `executions: 1` (`hive:libraries/protocol/hive_operations.cpp:776-797`,`:836-855`); the
  chain rejects both at least until HF29 (their entries in `../operations.md`).

## Inspection

`tx.impactedAccounts`, `tx.requiredAuthorities` (-> [signing.md](signing.md)),
`tx.signatureKeys` (recover signers), `tx.isSigned()`, `tx.transaction` (proto value).
