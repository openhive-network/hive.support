# Wax Part 03 - Transaction Lifecycle

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`).
**Scope:** the full life of a transaction in wax - create -> set TaPoS -> set
expiration -> add operations -> serialize -> sign -> get id -> broadcast. Operation
building is part 02; the signer providers are part 05; the chain/API plumbing and
`broadcast` internals are part 06. The cross-language picture is TS-first with the
Python parallel in section 10, which also names where the Rust binding differs.

Central file: `ts/wasm/lib/detailed/transaction.ts` (the `Transaction` class).

---

## 1. Lifecycle at a glance

```
create ── TaPoS ── (default expiration "+1m") ── pushOperation* ──┐
                                                                  │ build (lazy)
   broadcast ◄── sign ◄── sigDigest ◄── serialize ◄── flush ◄─────┘
   (part 06)    addSig    (per chainId)  (4 forms)   applyExpiration (once)
```

Throughout, wax holds the transaction in **two synchronized representations** (as with
operations in part 02): the JS-side proto `transaction` (`this.target`) and the C++
`hive_transaction_handle` (`this.txHandle`). Its methods update both; digest, id,
signing and every serialization except `toApiJson()` (section 6) run on the C++ handle.

---

## 2. Creating a transaction

### Offline

Applications use the factories of a foundation or chain object: `createTransactionWithTaPoS`,
`createTransactionFromProto`, `createTransactionFromJson` and `createTransactionFromLegacyJson`
(`ts/wasm/lib/detailed/interfaces.ts:1072-1111`, `base_api.ts:297-318`). The `Transaction` class
behind them is not exported from the package (`ts/wasm/lib/detailed/index.ts:13`).

`new Transaction(api, transactionOptions)` (`transaction.ts:62`). Options either carry a
ready proto transaction (`protoTransaction`, used by `fromApi`) or a TaPoS block id:

- With `protoTransaction` (`transaction.ts:72-77`): clone it and build the C++ handle
  via `cpp_create_transaction_handle(target, true)`.
- Otherwise (`transaction.ts:79-89`): compute TaPoS from `taposBlockId`, then build
  `target = { ref_block_num, ref_block_prefix, expiration:'', extensions:[],
  operations:[], signatures:[] }` and the C++ handle.

`Transaction.fromApi(api, data)` (`transaction.ts:137-143`) parses an API/JSON
transaction, runs `cpp_tx_api_to_proto(obj)` to convert API-shape -> proto, and wraps
it as a `protoTransaction`.

`createTransactionFromLegacyJson(data)` (`base_api.ts:305-310`) converts legacy JSON to
HF26 JSON (`cpp_legacy_tx_to_json`) and passes it to `fromApi`. Since 2.1.0 it also reads
a recurrent transfer extension in the array form that `toLegacyApi()` writes,
`[1, {"pair_id": N}]`
(`hive:libraries/protocol/include/hive/protocol/hive_operations.hpp:1113-1129`).

### Online

`HiveChainApi.createTransaction(expirationTime?)` (`chain_api.ts:185-188`):

```ts
const { headBlockTime, headBlockId } = await this.acquireChainReferenceData(3000);
return new OnlineTransaction(this, { headBlockTime, taposBlockId: headBlockId, expirationTime });
```

`acquireChainReferenceData` reads `database_api.get_dynamic_global_properties()` for
`head_block_id` + `time` and caches them in `taposCache` (`chain_api.ts:48`,`:194-195`)
for the liveness window (3000 ms; cf. Python `TAPOS_LIVENESS = 3000`,
`_private/chain_api.py:32`). So `createTransaction` calls made one after another reuse
one head block. Calls started together on an expired cache each fetch, because the cache is
written only after the reply (`chain_api.ts:194-195`). The returned `OnlineTransaction` adds API-backed
validation (section 9).

---

## 3. TaPoS

`taposRefer(hex)` (`transaction.ts:56-58`) calls `cpp_get_tapos_data(blockId)`
(`foundation.hpp:147`), returning `{ ref_block_num, ref_block_prefix }` derived from a
block id - the standard Hive Transaction-as-Proof-of-Stake reference (low 16 bits of the
block number + the second 4-byte word of the block id; see the hive-core consensus KB). The
block id used is the chain head at create time (online) or a caller-supplied id
(offline). TaPoS plus expiration is what bounds a transaction to a recent fork and a
short validity window.

---

## 4. Expiration (lazy, locked once)

The expiration is **not** fixed at construction. The field defaults to the relative
string `"+1m"` (`transaction.ts:63`); the absolute value is computed the first time the
transaction is flushed:

- `flushTransaction()` (`transaction.ts:168-172`) applies expiration only if
  `target.expiration` is still empty - "Sign can be called before build, so ensure that
  we are applying the expiration time only once". Every serialization and the digest, id
  and `transaction` getters call it first; since 2.1.0 `addSignature()` calls it too
  (section 7). `validate()` does not; in Python it does (`_private/transaction.py:108-110`).
- `applyExpiration()` (`transaction.ts:347-352`): `calculateExpiration(this.expirationTime,
  this.chainHeadBlockTime)` -> ISO string trimmed to Hive's format
  (`toISOString().slice(0, -5)`, dropping the milliseconds and `Z`) -> `cpp_tx_set_expiration(txHandle, ...)`
  (`foundation.hpp:276`).

**Reference-time subtlety** (`transaction.ts:66-70`): for **mainnet** (`chainId ===`
the default), `chainHeadBlockTime` is left undefined so `calculateExpiration` uses
real/local time - the source comment notes this "eliminate[s] potential API node time
[skew]". For **non-mainnet** chains it uses the supplied `headBlockTime`, easing
testnet/mirrornet prototyping. Net effect: on mainnet, `"+1m"` means one minute from
when you first serialize/sign, by local clock. On other chains a transaction made by
`createTransaction()` counts from the head block time read at its creation (section 2),
however late the first flush is. A transaction made with `createTransactionWithTaPoS()` has no head
block time and counts from the local clock on every chain (`base_api.ts:316-318`).

**Accepted forms** (`ts/wasm/lib/detailed/util/expiration_parser.ts:3-8`,`:21-50`):

- A string that begins with `+` is relative: the first whole number in it, in hours when the
  string ends with `h`, in minutes when it ends with `m`, and **in seconds with any other ending**.
  So `"+45"` and `"+45s"` are 45 seconds, and `"+1d"` is one second, not one day. Without a number
  it throws a `WaxError`.
- Any other string is an absolute time, read as UTC with or without the `Z`.
- A number is milliseconds since the epoch, a `Date` is taken as it is.

How far ahead a node accepts an expiration is a chain rule: up to 24 hours in the field since
HF28, with a runtime cap of one hour (`reference/constants.md`, entries
`HIVE_MAX_TIME_UNTIL_SIGNATURE_EXPIRATION` and `HIVE_MAX_TIME_UNTIL_EXPIRATION`); the wax doc comment
still gives one hour as the limit (`ts/wasm/lib/detailed/interfaces.ts:1261`). The node counts from its head
block time (`hive:libraries/chain/database.cpp:2788-2795`), wax on mainnet from the local clock, which is
usually a few seconds ahead of it: a `"+24h"` transaction sent at once can be refused as too far in the
future, `"+23h"` leaves room [inferred from the code].

---

## 5. Build operations

`pushOperation(op | OperationBase)` appends to both representations
(`cpp_create_operation_handle` + `cpp_tx_add_operation`) - fully covered in part 02. The
JS `target.operations[]` and the C++ handle stay in step unless the push throws; then start a new
transaction (part 02, section 4).

---

## 6. Serialization (four forms: HF26 and legacy, each as JSON and binary)

All flush first (locking expiration). The `use_hf26_serialization` boolean from part 01
selects HF26 vs legacy wire format per call:

| Method | Core call | Output |
|--------|-----------|--------|
| `toString()` / `toApi()` (`detailed/transaction.ts:174-178`,`:145-147`) | `cpp_tx_to_json` | HF26 JSON string |
| `toBinaryForm(strip?)` (`detailed/transaction.ts:156-160`) | `cpp_tx_to_binary(h, true, strip)` | HF26 binary, hex |
| `toApiJson()` (`detailed/transaction.ts:149-154`) | `cpp_tx_proto_to_api(tx)` | HF26 JSON as an object (`ApiTransaction`) |
| `toLegacyApi()` (`detailed/transaction.ts:162-166`) | `cpp_tx_to_legacy_json` | legacy `["op_name", {...}]` JSON |
| `binaryViewMetadata` / `legacy_binaryViewMetadata` (`detailed/transaction.ts:110-127`) | `cpp_tx_binary(h, isHf26, strip)` | HF26 or legacy `binary` (hex) + `offsets`, a tree that maps the bytes to the fields (`detailed/interfaces.ts:32-61`) |

So there are two parallel format families, HF26 and legacy, each with JSON and binary;
the legacy binary comes only with the binary view. HF26 JSON is one form, also called API
shape (part 06, section "API-shape vs proto-shape"): operations are
`{ "type": "vote_operation", "value": {...} }` (`api/types/transaction.ts:3-6`). `toApi()`
is just `toString()` and returns the string that the core writes from the C++ handle
(`foundation.cpp:1082-1092`); `toApiJson()` returns an object converted from a copy of
`target` (`foundation_wasm.cpp:60-67`). Details can differ: `toApi()` writes a small 64-bit
integer as a number, while `toApiJson()` keeps the type held in `target`, which is a string when the
operation follows the TypeScript types (`ts/packages/signers-peakvault/src/index.ts:27-39`). The proto shape
(`{ "vote_operation": {...} }`) is that of `target`, which the `transaction` getter returns.

---

## 7. Signing

### The digest

`sigDigest` (`transaction.ts:266-270`) = `cpp_tx_sig_digest(txHandle, this.chainId, true)`
(`foundation.hpp:285`); `legacy_sigDigest` (`detailed/transaction.ts:272-276`) passes
`false`. The digest binds
the **chain id** (replay protection across mainnet / testnet / mirrornet) and the
serialization mode. You sign this digest, not the transaction bytes directly.

### Preferred flow: digest -> external sign -> addSignature

1. read `tx.sigDigest`,
2. sign it with a key (a signer/wallet provider, part 05),
3. `tx.addSignature(sig)` (`detailed/transaction.ts:396-404`): `validate()`, then
   `flushTransaction()` (since 2.1.0), then `signWithHandle`.

`signWithHandle(sig)` (`detailed/transaction.ts:391-394`) pushes to `target.signatures[]` **and**
`cpp_tx_add_signature(txHandle, sig)` (`foundation.hpp:275`) - dual representation again.

> **Trap:** this manual flow does not encrypt. Texts marked with `startEncrypt` are encrypted only by
> `performOperationEncryption(provider)`, and only the `signTransaction` of a signer that supports
> encryption calls it (`extensions/signatures/extension_helpers.ts:28-32`), so let such a signer sign
> the transaction. If you have to use `sigDigest` + `addSignature`, run
> `await tx.performOperationEncryption(provider)` before you read `sigDigest` (its doc comment reserves
> it for encryption providers, `interfaces.ts:330-337`, but it is in the published typings); otherwise
> the marked texts are signed and broadcast readable, without an error.

### The all-in-one `sign()` (removed)

`Transaction.sign(provider, publicKey)`, marked `@deprecated` at 2.0.2, does not exist
since 2.1.0: neither the class nor its interfaces declare it
(`ts/wasm/lib/detailed/interfaces.ts:199-486`), although the package README still calls it
in two examples (`ts/README.md:182`, `ts/README.md:211`). Sign with a signer's `signTransaction(tx)`
(part 05) or with the digest and `addSignature` as above.

### Inspecting signatures

- `signatureKeys` / `legacy_signatureKeys` (`detailed/transaction.ts:129-135`) ->
  `cpp_tx_signature_keys(h, chainId, isHf26)` recovers the public keys that produced the
  current signatures.
- `isSigned()` (`detailed/transaction.ts:406-408`) = `target.signatures.length > 0`.

---

## 8. Id and inspection

- `id` / `legacy_id` (`detailed/transaction.ts:278-288`) -> `cpp_tx_id(txHandle, true|false)`
  (`foundation.hpp:280`).
- `impactedAccounts` (`detailed/transaction.ts:92-99`) -> `cpp_tx_impacted_accounts`.
- `requiredAuthorities` (`detailed/transaction.ts:290-341`) -> the active/posting/owner sets
  needed to sign, plus `other`: the authorities that an operation names directly, such as those of
  `recover_account` (detailed in part 05).
- `transaction` getter (`detailed/transaction.ts:410-414`) -> the finalized proto `target`.

---

## 9. Validation and broadcast

- `validate()` (`transaction.ts:343`) -> `cpp_tx_validate` (`foundation.hpp:289`):
  offline structural/protocol validation. In TypeScript only `addSignature` calls it. Since
  2.1.0 it also accepts a native `delegate_rc` operation and a recurrent transfer with
  `executions: 1` (2.0.2 wanted at least 2)
  (`hive:libraries/protocol/hive_operations.cpp:776-797`,`:836-855`); the chain rejects both
  at least until HF29 (`reference/operations.md`, entries delegate_rc_operation and
  recurrent_transfer_operation).
- `OnlineTransaction` (`online_transaction.ts:163-264`) inherits `validate()` unchanged. Its own
  `performOnChainVerification()` (`online_transaction.ts:215-221`) runs the internal visitor
  `OnChainOperationValidator` (`online_transaction.ts:27-158`), whose per-operation hooks
  (`transfer_operation`, `account_update2_operation`, ...) and async `validate(operations)`
  (`online_transaction.ts:36-45`) perform the **API-backed** checks the offline validator
  cannot: the private-key leak check and whether the accounts they look up exist (part 06,
  section "Broadcast").
- **Broadcast** (lifecycle endpoint, part 06): `HiveChainApi.broadcast(tx)`
  (`chain_api.ts:110`) accepts `ApiTransaction | ITransaction | IOnlineTransaction` and
  calls `network_broadcast_api.broadcast_transaction(...)` (`chain_api.ts:116`).

---

## 10. Python parallel

`python/wax/wax/_private/transaction.py` mirrors the TS class over the same C++ core:

| Stage | TypeScript | Python |
|-------|------------|--------|
| sig digest | `get sigDigest` -> `cpp_tx_sig_digest(h, chainId, true)` (`detailed/transaction.ts:266-270`) | `sig_digest` -> `tx_sig_digest(h, chain_id, use_hf26_serialization=True)` (`_private/transaction.py:86-88`) |
| sign | no `sign()` since 2.1.0; a signer's `signTransaction(tx)` (part 05) | `async sign(wallet, public_key)` -> `validate()`, `wallet.sign_digest(sig_digest, key)`, `add_signature(sig)` (`_private/transaction.py:112-115`) |
| add signature | `addSignature(sig)`: validates, flushes, appends (`detailed/transaction.ts:396-404`) | `add_signature(sig)`: only appends (`_private/transaction.py:117-120`) |
| serialize | `toBinaryForm` / `toApi` / `toApiJson` (`detailed/transaction.ts:145-160`) | `to_binary_form` / `to_api` / `to_api_json` (`_private/transaction.py:126-150`); `to_api_json` returns the same string as `to_api`, `to_dict` the object, `to_string` proto-shape JSON (`_private/transaction.py:122-124`) |
| expiration | lazy `applyExpiration` -> `cpp_tx_set_expiration` (`detailed/transaction.ts:347-352`) | lazy `_apply_expiration` -> `tx_set_expiration(h, target.expiration)` (`_private/transaction.py:176-183`) |
| signer recovery | `signatureKeys` | `signature_keys` -> `tx_signature_keys(h, chain_id, use_hf26_serialization=True)` (`_private/transaction.py:99-101`) |

Both default expiration to a relative window, lock it once, and keep proto + C++ handle
in sync. (Python `sign` takes an unlocked beekeeper wallet directly; TS routes signing
through a provider/signer - part 05.)

On mainnet Python counts the window from the host clock too
(`_private/online_transaction.py:130-136`), in UTC since 2.1.0 (`HiveDateTime.now()` of
`hiveio_api`,
`hive:libraries/plugins/apis/api_generation/python_api_package/hiveio_api_template/fields/hive_datetime.py:157-160`).
At 2.0.2 it took the host's local time as if it were UTC, so on a host not set to UTC the
expiration was off by the UTC offset [inferred from the code].

Python takes the expiration as a `timedelta` or a `datetime` with a time zone. A `datetime` becomes
the time left from the moment the transaction is created (`_private/base_api.py:306-311`,`:352-357`)
and is added to the reference time at the first flush (`_private/transaction.py:176-183`), so on
mainnet a transaction that is held before that expires as much later than the given time
[inferred from the code].

Since 2.1.0 wax also has a Rust binding over the same core: the crates `hiveio-wax`,
`hiveio-wax-macros` and `hiveio-wax-signers-beekeeper` (`rust/README.md:16-22`). It resolves
the expiration when the transaction is created, not at a later flush
(`rust/wax/src/base/foundation.rs:706-726`,`:1070-1099`), and signs with
`tx.sign(&provider, public_key)`, which validates but encrypts no memos, while its
`add_signature` only appends (`rust/wax/src/base/transaction.rs:308-319`,`:112-120`).

---

## 11. Notable findings

1. **Expiration is locked at first flush, not construction** (`transaction.ts:168-172`).
   The relative default `"+1m"` is resolved when you first serialize/sign, so on mainnet
   holding a built transaction that nothing has flushed yet does not consume its validity
   window early. On other chains the window of an online transaction runs from the head
   block time read at creation (section 4), and in Rust the expiration is always
   fixed at creation (section 10).
2. **Mainnet vs non-mainnet expiration reference** (`transaction.ts:66-70`): mainnet uses
   local realtime (avoids API-node clock skew); test chains use the head block time.
   A subtle correctness/UX distinction baked into the constructor. Python and Rust follow
   the same rule (`_private/online_transaction.py:130-136`,
   `rust/wax/src/base/foundation.rs:1080-1085`).
3. **Dual representation, rebuilt in two places only.** `performOperationEncryption()` and `decrypt()`
   rebuild the C++ handle from `target` (`detailed/transaction.ts:225`,`:386`). Nothing else does: if
   you change the object that the `transaction` getter returns, `toApiJson()` and `broadcast()` see
   the change, but the digest, the id, `toApi()` and the binary forms do not. Add operations with
   `pushOperation`.
4. **`sigDigest` binds `chainId`** - the same operations sign to different digests on
   mainnet/testnet/mirrornet, which is the cross-chain replay guard.
5. **TypeScript has no `sign()` since 2.1.0** (deprecated at 2.0.2; section 7), reflecting
   the move to pluggable signers: use a signer's `signTransaction(tx)` (part 05) or
   `sigDigest` + `addSignature`. Python and Rust keep `sign()` (section 10).
6. **TaPoS head block is cached ~3s** (`chain_api.ts:48`,`:194-195`), so
   transactions created one after another within that time share one reference block.

---

## 12. Code References

| Topic | File:line |
|-------|-----------|
| Transaction class | `ts/wasm/lib/detailed/transaction.ts:48` |
| Constructor (TaPoS, expiration, handle) | `transaction.ts:62-90` |
| TaPoS (`cpp_get_tapos_data`) | `transaction.ts:56-58`; `core/foundation.hpp:147` |
| Online createTransaction + TaPoS cache | `ts/wasm/lib/detailed/chain_api.ts:185-188`,`:48`,`:194-195` |
| fromApi | `transaction.ts:137-143` |
| flushTransaction / applyExpiration | `transaction.ts:168-172`,`:347-352`; `foundation.hpp:276` |
| Serialization (4 forms) | `detailed/transaction.ts:145-166`,`:174-178`,`:110-127` |
| sigDigest / legacy_sigDigest | `transaction.ts:266-276`; `foundation.hpp:285` |
| addSignature / signWithHandle (no `sign()` since 2.1.0) | `detailed/transaction.ts:396-404`,`:391-394`; `foundation.hpp:275` |
| signatureKeys / isSigned | `transaction.ts:129-135`,`:406-408` |
| id / legacy_id | `transaction.ts:278-288`; `foundation.hpp:280` |
| validate | `transaction.ts:343`; `foundation.hpp:289` |
| broadcast (endpoint) | `chain_api.ts:110-116` |
| Python transaction | `python/wax/wax/_private/transaction.py:51-195` |

---

## 13. Open Questions (for later parts / zoom)

- **`startEncrypt` / `performOperationEncryption` / `decrypt`.** Memo encryption
  (`detailed/transaction.ts:180-240`), which a signer's `signTransaction` awaits before it
  signs, and memo decryption (`detailed/transaction.ts:354-389`) belong to part 05.
- **`requiredAuthorities` computation** (`detailed/transaction.ts:290-341`) and the
  collect-signing-keys / minimize-signatures flow - part 05.
- **HF26 vs legacy digest difference.** Why two digests exist and when a caller needs
  the legacy one (pre-HF26 nodes/tools) - a part-05/06 detail.
