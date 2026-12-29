# Wax Part 02 - Operations Surface (Protobuf)

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`), bundling hive submodule `4cab7374f`, whose
`libraries/protocol` is the one of hived `1.28.11`, the release the hive-core pages describe.
**Scope:** how wax represents the Hive operations - the protobuf `operation` oneof,
which operations wax actually exposes, the proto-generation pipeline, and how you
build/push an operation in TypeScript and Python. This part does **not** re-document
each operation's fields/semantics - that is the hive-core KB's job
(`reference/operations.md`, `research/hive-core/findings/02-operations-catalog.md`);
here we cross-reference it.

Paths are wax-repo-relative unless prefixed `hive:` (the bundled hive submodule at
`4cab7374f`, read from the pinned source).

---

## 1. Operations are protobuf - one canonical oneof

Wax does not hand-define operations. They come from the **`operation` protobuf oneof**
in the hive source: `hive:libraries/protocol/proto/operation.proto`. It is `proto2`
(`hive:.../proto/operation.proto:1`), `package hive.protocol.buffers`, and its `oneof value`
(`hive:.../proto/operation.proto:103-197`) has a numbered field for 91 of the 93 operations
(section 2 names the two that have none):

```proto
oneof value {
    vote     vote_operation     = 1  [json_name = "vote_operation"];
    comment  comment_operation  = 2  [json_name = "comment_operation"];
    transfer transfer_operation = 3  [json_name = "transfer_operation"];
    ...
}
```

This oneof is a **direct mirror of hive-core's `operation` `static_variant`**
(`hive:libraries/protocol/include/hive/protocol/operations.hpp:15-125`). For a regular
operation the proto field number equals the C++ static_variant index **+ 1** (proto is
1-based, C++ is 0-based: `vote` is C++ index 0 / proto field 1). The virtual operations
follow at C++ index 50 but start at proto field 100, so their offset is **50**
(`fill_convert_request` is C++ index 50 / proto field 100). A header comment makes the
ordering consensus-critical:

> `hive:.../proto/operation.proto:99-100`: "NOTE: do not change the order of any operations
> prior to the virtual operations or it will trigger a hardfork."

Each field also carries `[json_name = "<name>_operation"]`. That json_name is the key of
the **proto shape**: a vote is `{"vote_operation": {...}}`. The JSON/API transport (the
HF26 form) carries the same name as a `type` value instead:
`{"type": "vote_operation", "value": {...}}` (`hive:libraries/protocol/misc_utilities.cpp:80-95`).
The core rewrites one shape into the other (`core/proto_converter.hpp:160-196`,
`core/api_converter.hpp:156-192`; serialization detail in part 03, API in part 06).

---

## 2. The proto operation surface: 48 regular + 43 virtual = 91

The oneof splits at field 100:

- **Broadcastable (regular) operations**: fields **1-50**, but with **two gaps at
  36 and 39** (`hive:.../proto/operation.proto:104-151`). So **48** regular operations are
  actually present (1-35 contiguous, then 37-38, then 40-50). At 2.0.2 there are 47:
  field 38 is a third gap.
- **Virtual operations**: fields **100-142**, contiguous = **43**
  (`hive:.../proto/operation.proto:153-196`). Matches hive-core's 43 virtual exactly.

Total proto operations: **91**, versus hive-core's **93** (50 regular + 43 virtual;
see `reference/operations.md`). The 2-operation difference is entirely in the regular
band, and is fully explained.

### The 2 missing regular operations

In the regular band the proto field number = C++ index + 1, so the gaps map exactly onto
hive-core static_variant slots (index comments at
`hive:libraries/protocol/include/hive/protocol/operations.hpp:60-63`):

| Proto gap | hive-core index | Operation | Why wax omits it |
|-----------|-----------------|-----------|------------------|
| 36 | 35 | `custom_binary` | Deliberately disabled - the proto exists only as `hive:.../proto/custom_binary.proto.disabled` (the `.disabled` suffix excludes it from generation). |
| 39 | 38 | `set_reset_account` | Never-used placeholder "in case we need to add new operation" (`hive:libraries/protocol/include/hive/protocol/hive_operations.hpp:879-882`); its `validate()` always fails (`hive:libraries/protocol/hive_operations.cpp:808-811`). No `.proto` at all. |

These two still occupy slots in hive-core's `static_variant` (so they count toward
the canonical 50) - the index must be preserved for serialization stability - but they
have no protobuf, so wax has neither a type nor a oneof field for them.
Verified: `ls .../proto | grep -iE "reset_account|custom_binary"` returns only
`custom_binary.proto.disabled`.

### `delegate_rc`: field 38, since 2.1.0

At 2.0.2 C++ index 37 is `reset_account_operation`, a second never-used placeholder
without a proto. The hive bundled since 2.1.0 has `delegate_rc_operation` in that slot
(`hive:libraries/protocol/include/hive/protocol/operations.hpp:62`,
`hive:.../proto/operation.proto:140`), and wax exports its type like any other
(`ts/wasm/lib/detailed/protocol.ts:46`, `python/wax/wax/proto/operations.py:49`):

- Fields: `from`, `delegatees`, `max_rc` (a string) and `extensions` in TypeScript
  (`ts/protobuf_patterns/proto/delegate_rc.d.ts:14-26`). In Python the first one is
  `from_account`, the proto name, and `max_rc` is an int
  (`python/wax/protobuf_patterns/delegate_rc_pb2.pyi:51-58`).
- It can be pushed, and a well-formed one passes `tx.validate()`, but a node accepts it as a
  regular operation only from HF29 (`HIVE_HARDFORK_1_29_DELEGATE_RC_OPERATION`, inactive on
  mainnet). Until then send an RC delegation as the `"rc"` custom_json, which wax's
  `ResourceCreditsOperation` builder still emits (part 07). Its rules, and when account
  history shows one before HF29: hive-core Part 02, section RC Delegation Operation.
- The operation visitors have a hook for it: optional in TypeScript
  (`ts/wasm/lib/detailed/visitor.ts:69`), an abstract method in Python's
  `AbstractOperationVisitor` (`python/wax/wax/wax_visitor.py:225-227`). A direct Python
  subclass written for 2.0.x therefore cannot be instantiated until it adds `delegate_rc`;
  `OperationVisitor` has an empty default (`python/wax/wax/wax_visitor.py:389-390`).

### SMT operations: none in the bundled hive since 2.1.0

At 2.0.2 the bundled `static_variant` has a block of SMT ops (`claim_reward_balance2`,
`smt_setup`, `smt_setup_emissions`, `smt_set_setup_parameters`,
`smt_set_runtime_parameters`, `smt_create`, `smt_contribute`) after index 49, guarded by
`#ifdef HIVE_ENABLE_SMT` and off by default. Since 2.1.0 the bundled hive has no SMT
operation: the virtual operations follow index 49 directly
(`hive:libraries/protocol/include/hive/protocol/operations.hpp:74-80`). Only wax's own
forward declaration of the variant keeps the guarded block
(`core/operations_fwd.hpp:70-80`, `:194-206`), and no build defines the macro. No SMT op has
a proto at either release, so nothing changes in wax's surface.

### Virtual operations are present but not broadcastable

All 43 virtual ops (fields 100-142: `fill_convert_request`, `author_reward`,
`curation_reward`, `producer_reward`, `account_created`, `fill_recurrent_transfer`,
...) have full proto, so there is a type for every operation the chain emits. None of
them can be part of a valid transaction:

- **TypeScript:** the WASM core is compiled without them (`HIVE_PROTOCOL_SKIP_VOPS`,
  `ts/wasm/src/CMakeLists.txt:34-35`), so `pushOperation` of one throws: its name is not in
  the C++ variant (section 4).
- **Python:** the core has them, so `push_operation` takes one, and `validate()`, which
  `sign()` runs first (`python/wax/wax/_private/transaction.py:112-113`), rejects it: "This
  is a virtual operation" (`hive:libraries/protocol/include/hive/protocol/base.hpp:25-29`).

wax's own API types do not refer to these messages: TypeScript's `ApiOperation` is
`{ type: string; value: Record<string, any> }`
(`ts/wasm/lib/detailed/api/types/transaction.ts:3-6`), so typing operations received in
account history is up to the caller. The proto surface is broadcast-superset: 48 you can
build, plus 43 you can only receive.

---

## 3. Proto-generation pipeline

The `.proto` source lives in the hive submodule (`hive:libraries/protocol/proto/`,
100 active `.proto` files at `4cab7374f`: the 91 operations plus nine supporting files -
`asset`, `authority`, `transaction`, `block`, `future_extensions`, `price`,
`legacy_chain_properties`, `recurrent_transfer_extension` and `operation` itself; 99 files
at 2.0.2, without `delegate_rc`). It is compiled per language
(`ts/scripts/compile_proto_ts.sh:16-29`, `python/wax/scripts/compile_proto.sh:25-33`,
`rust/proto_builder/build.rs:15-41`); the TypeScript and Python scripts skip
`block.proto`, which leaves 99 modules each (98 at 2.0.2):

| Target | Generator | Output | Committed? |
|--------|-----------|--------|-----------|
| TypeScript | `ts-proto` | TypeScript sources in `ts/wasm/lib/proto/`, which `tsc` compiles to `ts/wasm/dist/lib/proto/*.js` + `*.d.ts` | No - git-ignored, generated at build (absent in a clean checkout) |
| TypeScript (drift guard) | - | `ts/protobuf_patterns/proto/*.js` + `*.d.ts` | **Yes** - pattern copies tracking expected output |
| Python | `grpcio-tools` | `python/wax/wax/_private/proto/*_pb2.py` + `*.pyi` (+ `*_pb2_grpc.py`) | No - git-ignored, deleted and regenerated at build. The tree still tracks an old copy, the same at both releases: 98 `*_pb2.py` modules, without `delegate_rc` |
| Python (drift guard) | - | `python/wax/protobuf_patterns/*_pb2.py` + `*.pyi` (+ `*_pb2_grpc.py`) | **Yes** - pattern copies tracking expected output |
| Rust (since 2.1.0) | `prost-build` + `pbjson-build` | `rust/wax/proto/hive.protocol.buffers.rs` + `hive.protocol.buffers.serde.rs` | **Yes** - only the descriptor set `hive.protocol.buffers.bin` next to them is git-ignored |

So the actual shipped surface is inspectable without a build: read the pattern files of
either language (`ts/protobuf_patterns/proto/`, `python/wax/protobuf_patterns/`), not the
tracked copy in `python/wax/wax/_private/proto/`, which lacks `delegate_rc`. The
pattern files exist to detect drift between the checked-in expectation and freshly
generated output (CI compares them).

---

## 4. Building and pushing an operation - TypeScript

### The operation types

`ts/wasm/lib/detailed/protocol.ts` is the single re-export point for "only the
protobuf definitions" (`lib/detailed/protocol.ts:1`): the `operation` oneof itself
(`lib/detailed/protocol.ts:5`), `transaction`, supporting types (`asset`, `authority`,
`future_extensions`, `price`, `legacy_chain_properties`), and **every** operation type
- regular and virtual (`account_create`, `comment_options`, `author_reward`,
`curation_reward`, ...). A proto `operation` value is a oneof: an object with exactly
one `*_operation` field set.

### Two ways to push

`Transaction.pushOperation(op: operation | OperationBase): this`
(`transaction.ts:257`) accepts either form and is chainable:

1. **Raw proto operation** - an object with one oneof field:
   ```ts
   tx.pushOperation({ vote_operation: { voter, author, permlink, weight } });
   ```
   Goes straight to `pushOperationWithHandle` (`transaction.ts:260-261`). It has to be the
   proto shape: the API shape `{ type, value }` (section 1) throws in the conversion.

2. **High-level builder** - an `OperationBase` (`operation_base.ts:8`), whose
   `finalize(sink): Iterable<operation>` (`operation_base.ts:9`) emits one or more raw
   proto operations. `pushOperation` detects it by `"finalize" in op`
   (`transaction.ts:258`) and routes to `produceOperations`, which calls
   `finalize(this)` and pushes each produced op (`transaction.ts:248-255`). These
   builders live in `complex_operations/` and `hive_apps_operations/` (part 07).

### What pushOperationWithHandle does (the dual representation)

`pushOperationWithHandle(op)` (`transaction.ts:242-246`) keeps **two** synchronized
representations of the transaction:

```ts
this.target.operations.push(op);                                   // JS-side proto array
const opHandle = ...cpp_create_operation_handle(op, true);         // proto -> C++ handle
...cpp_tx_add_operation(this.txHandle, opHandle);                  // append to C++ tx handle
```

- `this.target` is the JS-side proto `transaction` (its `operations[]` array).
- `cpp_create_operation_handle(op, true)` crosses into the WASM core: it converts the
  proto operation object into a `hive_operation_handle` (the C++ `operation` from part
  01). The conversion looks the object's key up among the operation names of the C++
  variant, throws when it is not there, and fills the fields by name
  (`ts/wasm/src/foundation_wasm.cpp:26-39`, `core/val_protocol.hpp:43-86`); proto field
  numbers play no part. This is the proto-aware entry on the exposed `protocol_foundation`
  (`this.api.protocol`, established in part 01), distinct from the transport-agnostic
  base `foundation`.
- `cpp_tx_add_operation(txHandle, opHandle)` appends it to the C++ transaction handle
  (`foundation.hpp:274`).
- If the conversion throws, the operation is already in `this.target` but not in the C++ handle, and
  the two no longer match: discard that transaction and build a new one. Python converts first, so an
  operation that fails to convert is in neither; the operations that a builder gave before it stay
  (`_private/transaction.py:152-169`).

`pushOperation` does not validate the operation: hived's `validate()` rules run in
`tx.validate()`, which TypeScript's `addSignature()` (part 03, section 9) and Python's `sign()` call
first; Python's `add_signature()` does not (`_private/transaction.py:112-120`).

These WASM calls are wrapped in `wasmManager.safeWasmCall(...)` (part 01) so C++
assertion failures surface as typed `Wax*` errors. From here, signing/serialization
operate on the C++ `txHandle` (part 03), except `toApiJson()`, which converts a copy of
`this.target` (`detailed/transaction.ts:149-154`).

---

## 5. Building and pushing an operation - Python

Python mirrors the TS model closely (for operations the shared C++ core is the same, except that
only the WASM build leaves out the virtual ones, section 2):

- Operation types are the `_pb2` modules generated at build into
  `python/wax/wax/_private/proto/` (section 3), one per operation. `wax.proto.operations`
  re-exports `operation`, all regular operations and three virtual ones
  (`collateralized_convert_immediate_conversion`, `effective_comment_vote`,
  `escrow_rejected`; `python/wax/wax/proto/operations.py:61-114`).
- `Transaction` (`python/wax/wax/_private/transaction.py:51`, `class Transaction(ITransaction)`)
  turns the pushed message into a oneof **dict** and creates the C++ handle:
  ```python
  op_handle = create_wax_operation({operation_name + "_operation": dict_default_op}, is_protobuf=True)  # transaction.py:157
  ```
  i.e. the same `{"<name>_operation": {...}}` oneof shape as TS, via
  `create_wax_operation(..., is_protobuf=True)` (from `cpp_python_bridge`, part 01).
- `push_operation(operation) -> Self` (`transaction.py:161`) is the chainable public
  API. It takes the operation's protobuf message, e.g. `vote(...)`, or an `OperationBase`
  (`python/wax/wax/models/operations.py:9`), not the dict and not the `operation` wrapper:
  the operation name comes from the class of the message (`_private/transaction.py:153`). The fields
  `from` and `to` of an operation are `from_account` and `to_account` in the message, the proto names
  (`hive:libraries/protocol/proto/transfer.proto:17`, `:20`), also in Rust; TypeScript has `from` and
  `to`.
- `OnlineTransaction(Transaction, IOnlineTransaction)`
  (`online_transaction.py:123`) adds `perform_on_chain_verification()` (`:139-143`);
  broadcasting is `HiveChainApi.broadcast()` (`chain_api.py:127-133`, part 06). Both are
  coroutines.

So both languages converge on: build a proto oneof (an object that the caller writes in
TS, a dict that wax makes from the message in Python) -> create a C++ op handle -> append
to the C++ transaction handle.

The Rust binding, new in 2.1.0 (crates `hiveio-wax`, `hiveio-wax-macros` and
`hiveio-wax-signers-beekeeper`, part 01), makes the handle in a call of its own:
`tx.push_operation(chain.create_operation(Value::VoteOperation(Vote { .. })))`, where
`Value` is the generated oneof enum (`rust/wax/src/base/foundation.rs:768-776`,
`rust/wax/src/base/transaction.rs:78-87`). Its builders do not go through `push_operation`
but through `push_complex_operation` (`rust/wax/src/base/transaction.rs:89-109`).

---

## 6. TS vs Python (operations surface)

| Aspect | TypeScript | Python |
|--------|------------|--------|
| Operation type source | `ts/wasm/lib/proto/` (generated by ts-proto; re-exported via `protocol.ts`) | `_private/proto/*_pb2` (generated by grpcio-tools; re-exported via `wax.proto.operations`, of the virtual ones only three) |
| Operation value shape | proto object `{ vote_operation: {...} }` | protobuf message `vote(...)`; wax makes the dict `{"vote_operation": {...}}` from it |
| Push API | `tx.pushOperation(op | OperationBase)` -> `this` (`transaction.ts:257`) | `tx.push_operation(op)` -> `Self` (`transaction.py:161`) |
| proto -> C++ handle | `cpp_create_operation_handle(op, true)` (`transaction.ts:244`) | `create_wax_operation(dict, is_protobuf=True)` (`transaction.py:157`) |
| High-level builders | `OperationBase.finalize()` (`operation_base.ts`); `complex_operations/` and `hive_apps_operations/` | the same two families, but no comment, reply or legacy vote builder (part 07, section Python parallel) |

---

## 7. Notable findings

1. **wax's regular surface is 48, not 50** (47 at 2.0.2) - it omits `custom_binary` (proto
   disabled) and `set_reset_account` (never-used placeholder). Code that enumerates
   "all operations" off wax's proto will be 2 short of hive-core's regular count by
   design, and it includes `delegate_rc`, which a node accepts as a regular operation only
   from HF29. (Verified, section 2.)
2. **The proto oneof is consensus-ordered.** Regular field numbers are pinned to the C++
   `static_variant` index (+1) and must not be reordered before the virtual band
   (`hive:.../proto/operation.proto:99-100`). A gap can be filled later: hive gave the
   never-used slot 37 to a new operation, so field 38 is a gap at 2.0.2 and `delegate_rc`
   since 2.1.0. The gaps left are 36 and 39.
3. **Virtual ops are first-class in proto** (fields 100-142) but receive-only - types for
   operations read from the chain, not for `pushOperation`. TypeScript's C++ core is even
   compiled without them (section 2).
4. **Two synchronized transaction representations.** wax maintains both a JS/Python
   proto `operations[]` array and a C++ transaction handle, updated together on every
   push that succeeds (`detailed/transaction.ts:242-246`; section 4). Serialization/signing use the C++ handle,
   except TypeScript's `toApiJson()` (`detailed/transaction.ts:149-154`) and Python's
   `to_string()` (`_private/transaction.py:122-124`), which read the proto side.
5. **json_name = operation name, not the HF26 shape.** Each oneof field's `json_name`
   (`<name>_operation`) is the key of the proto shape and the `type` value of the HF26/API
   shape (section 1); the legacy array form (`["vote", {...}]`) is produced
   separately (part 03 serialization).

---

## 8. Code References

| Topic | File:line |
|-------|-----------|
| Canonical operation oneof | `hive:libraries/protocol/proto/operation.proto:103-197` |
| Consensus-order warning | `hive:.../proto/operation.proto:99-100` |
| Regular ops 1-50 (gaps 36/39) | `hive:.../proto/operation.proto:104-151` |
| Virtual ops 100-142 | `hive:.../proto/operation.proto:153-196` |
| C++ static_variant (index comments) | `hive:libraries/protocol/include/hive/protocol/operations.hpp:15-125` |
| custom_binary disabled | `hive:.../proto/custom_binary.proto.disabled` |
| delegate_rc message (since 2.1.0) | `hive:libraries/protocol/proto/delegate_rc.proto:17-30` |
| WASM core without virtual ops | `ts/wasm/src/CMakeLists.txt:34-35` |
| Operation JSON, HF26 and legacy | `hive:libraries/protocol/misc_utilities.cpp:80-95` |
| proto object -> C++ operation | `core/val_protocol.hpp:43-86` |
| TS proto re-exports | `ts/wasm/lib/detailed/protocol.ts:1-106` |
| TS pushOperation | `ts/wasm/lib/detailed/transaction.ts:257-264` |
| TS push internals (dual rep) | `ts/wasm/lib/detailed/transaction.ts:242-246` |
| TS OperationBase | `ts/wasm/lib/detailed/operation_base.ts:8-10` |
| TS committed proto patterns | `ts/protobuf_patterns/proto/` |
| Python committed proto patterns | `python/wax/protobuf_patterns/` (99 `*_pb2.py` modules; the build generates `python/wax/wax/_private/proto/`) |
| Python Transaction + build | `python/wax/wax/_private/transaction.py:51`, `:157`, `:161` |
| Python OnlineTransaction | `python/wax/wax/_private/online_transaction.py:123` |

---

## 9. Open Questions (for later parts / zoom)

- **proto -> C++ conversion internals.** The conversion into C++ objects is
  `core/val_protocol.hpp` (section 4). `proto_converter` / `api_converter` (part 01) do not
  fill a C++ operation: they rewrite an object in place between the API and the proto shape.
  How `void_t` / `future_extensions` map is untraced.
- **HF26 vs legacy serialization selection.** How a built operation becomes HF26 or legacy binary
  (the `use_hf26_serialization` boolean from part 01) or legacy-array JSON (a function of its own,
  `cpp_tx_to_legacy_json`, `core/foundation.hpp:277`) is part 03.
- **api_to_proto / proto_to_api.** The Python `__init__` exposes `api_to_proto`,
  `proto_to_api`, `proto_to_legacy_api`; the API-shape vs proto-shape distinction (and
  why both exist) belongs to part 06.
