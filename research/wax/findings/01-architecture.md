# Wax Part 01 - Architecture & Entry Points

**Anchor:** wax `2.1.0` (`6ec4f0b3cbd5134a0f6174a1a61bf17240235c31`).
**Scope:** the overall shape of the library - how the shared C++ protocol core is
bound into TypeScript (WASM), Python (Cython) and, since 2.1.0, Rust (cxx), the public
entry points, and the
`base` (offline) vs `chain` (online) split. Deeper method-by-method behavior is left
to parts 02-07.

All paths are relative to the wax repo root; the prefix `hive:` marks the bundled hive
submodule (`4cab7374f`). Citations are `file:line` against the
pinned worktree `workspace/wax/6ec4f0b3cb/`.

---

## 1. Three-layer architecture

Wax is one C++ protocol core exposed through three language bindings. The same C++
class (`cpp::foundation`) is compiled to WebAssembly via Emscripten for the
TypeScript package, to a native `.so` via Cython for the Python package and, since
2.1.0, to a native static library behind a cxx bridge for the Rust crate
(`ts/wasm/src/CMakeLists.txt:56-63`, `python/wax/CMakeLists.txt:88-98`,
`rust/wax/CMakeLists.txt:54-61`).

```
                 hive submodule (libraries/protocol, libraries/fc)
                                     |
                          core/  (shared C++)
                       cpp::foundation  +  proto/api converters
                       /                                    \
         Emscripten / WASM                              Cython / .so
                 |                                            |
   ts/  @hiveio/wax                              python/  hiveio-wax
   WaxBaseApi -> HiveChainApi                    WaxBaseApi -> HiveChainApi
                 |                                            |
   createWaxFoundation()/createHiveChain()   create_wax_foundation()/create_hive_chain()

   (since 2.1.0 also: cxx bridge -> rust/  hiveio-wax, WaxFoundation and HiveChain)
```

- The C++ layer "is tightly integrated to hive submodule and is mostly using
  libraries/protocol and libraries/fc" (per the repo's own `CLAUDE.md`). It holds
  the real protocol logic: serialization, signing math, asset/economics math,
  authority verification.
- Each language layer is a thin object-oriented wrapper that marshals
  JSON/proto across the binding boundary and presents an idiomatic API.
- The TypeScript and Python APIs are deliberately **structurally identical** at the top
  (`WaxBaseApi` -> `HiveChainApi`), but diverge in transport and packaging details
  (section 6).
- The Rust binding (`rust/`, new in 2.1.0) has three crates: `hiveio-wax`, named like the
  PyPI package but used as `wax` in code (`rust/wax/Cargo.toml:22-23`), `hiveio-wax-macros`
  and `hiveio-wax-signers-beekeeper`. There is no 2.1.0 of them on crates.io (looked up
  2026-12-29: the first two exist there up to the pre-release `2.0.3-rc0`, the signer only as the
  placeholder `0.0.0`); the README says to depend on them by path or git
  (`rust/README.md:25-26`). Its two entry points are synchronous and have the Python names, `create_hive_chain` returns a `Result`, and
  `HiveChain` contains a `WaxFoundation` and dereferences to it instead of extending it
  (`rust/wax/src/base.rs:43-48`, `rust/wax/src/chain.rs:42-47`,
  `rust/wax/src/chain/hive_chain.rs:37-38`, `:195-201`).

Note a design principle of the TS package, stated in the repo `CLAUDE.md`: "minimal size
of finally produced NPM package". The WASM ships as a file of its own (`-sSINGLE_FILE=0`,
`ts/wasm/src/wasm_project.cmake:60`), which `index.ts` has to locate in every environment
(section 4).

---

## 2. Shared C++ core (`core/foundation`)

`class foundation` (`core/foundation.hpp:76`) is the "Common base providing functionality
independent on JSON format being used for parameter transport" (`foundation.hpp:75`).
Every binding calls into it through one derived class, which adds the methods that take
host-language objects:

- TypeScript: `foundation_wasm` (`ts/wasm/src/foundation_wasm.hpp:13`), bound with embind
  under the name `protocol_foundation` (`ts/wasm/src/wasm_interface.cpp:159-251`). The
  WASM does not bind `cpp_collect_signing_keys`, `cpp_minimize_required_signatures`,
  `cpp_deserialize_hive_tx` and, since 2.1.0, `cpp_suggest_brain_key`. It is also compiled
  without hive's virtual operations (`HIVE_PROTOCOL_SKIP_VOPS`,
  `ts/wasm/src/CMakeLists.txt:35`), so TypeScript cannot make a C++ handle from one.
- Python: `cpp::protocol` (`python/wax/cpython_interface.hpp:14`), declared to Cython in
  `python/wax/cpp_python_bridge.pxd:197-297`.
- Rust (since 2.1.0): `rust_protocol` (`rust/wax/src/core/inc/rust_protocol.hpp:34`),
  behind the cxx bridge in `rust/wax/src/core.rs:51-52`.

### Handle objects

The core does not pass raw C++ `signed_transaction`/`operation` objects across the
language boundary. Instead it hands back opaque **handles**:

- `hive_transaction_handle` (`foundation.hpp:45-61`) - owns a
  `std::unique_ptr<hive_tx, wax_tx_ptr_deleter>` where `hive_tx =
  hive::protocol::signed_transaction` (`foundation.hpp:33`).
- `hive_operation_handle` (`foundation.hpp:63-67`) - owns a `hive_op =
  hive::protocol::operation` (`foundation.hpp:34`).

`hive_transaction_handle` carries `static unsigned int instance_count` /
`max_instance_count` (`foundation.hpp:59-60`), surfaced via
`cpp_report_transaction_handle_stats()` (`foundation.hpp:125`) - i.e. the core tracks
live transaction handles, a leak/lifetime diagnostic that matters for the long-lived
WASM instances on the TS side (section 4).

### The authority-provider callback bridge

`IAccountAuthorityProvider` (`foundation.hpp:21-31`) is a pure-virtual interface the
binding layer **implements in the host language** and passes back into C++ so the C++
authority-verification algorithm can pull account authorities and witness keys on
demand:

- `getAuthority(account_name, authorityRole)` -> optional `wax_authority` (`foundation.hpp:26`)
- `getWitnessPublicKey(witness_name)` -> optional public key (`foundation.hpp:28`)

It is consumed by `cpp_trace_authority_verification(...)` (`foundation.hpp:255-258`).
TypeScript implements it through an embind wrapper (`ts/wasm/src/wasm_interface.cpp:11-25`)
and Rust through a C++ adapter (`rust/wax/src/core/cpp/rust_protocol.cpp:114-141`); the
Python bridge declares it (`python/wax/cpp_python_bridge.pxd:192-195`) but has no
implementation.
This inversion (C++ calling back up into the host language) is the key integration
mechanism and recurs in signing-key collection (part 05), where Python and Rust pass a
callback to `cpp_collect_signing_keys` (`python/wax/cython_modules_authority.pyx:45-61`,
`rust/wax/src/core/cpp/rust_protocol.cpp:374-383`).

### Method surface (categories)

The `foundation` public methods (`foundation.hpp:81-289`), grouped - each group but the
last maps to a later part:

| Category | Representative methods | Part |
|----------|------------------------|------|
| Keys / crypto | `cpp_calculate_public_key`, `cpp_generate_private_key`, `cpp_suggest_brain_key`, `cpp_suggest_brain_key_from_word_list` (since 2.1.0; the one TypeScript uses), `cpp_get_public_key_from_signature`, WIF conversions | 05 |
| Protocol config | `cpp_get_hive_protocol_config(chain_id)` -> map of constants | 05 |
| Assets | `cpp_general_asset`, `cpp_hive`, `cpp_hbd`, `cpp_vests`, `cpp_asset_value`, `cpp_asset_symbol` | 04 |
| Economics math | `cpp_calculate_hp_apr`, `cpp_hbd_to_hive`, `cpp_hive_to_hbd`, `cpp_vests_to_hp`, `cpp_hp_to_vests`, `cpp_calculate_inflation_rate_for_block`, `cpp_estimate_hive_collateral`, `cpp_evaluate_hbd_interest` | 04 |
| Manabar | `cpp_calculate_manabar_full_regeneration_time`, `cpp_calculate_current_manabar_value` | 04 |
| TaPoS | `cpp_get_tapos_data(block_id)` -> `ref_block_data` | 03 |
| Operation handle | `cpp_op_validate`, `cpp_op_to_binary`, `cpp_op_to_json`, `cpp_op_required_authorities`, `cpp_op_impacted_accounts` | 02/03 |
| Transaction handle | `cpp_tx_add_operation`, `cpp_tx_set_expiration`, `cpp_tx_add_signature`, `cpp_tx_sig_digest`, `cpp_tx_id`, `cpp_tx_to_binary`, `cpp_tx_validate`, `cpp_tx_signature_keys` | 03 |
| Signing helpers | `cpp_collect_signing_keys`, `cpp_minimize_required_signatures`, `cpp_trace_authority_verification` | 05 |
| Memo crypto | `cpp_crypto_memo_from_string`, `cpp_crypto_memo_dump_string`, `cpp_check_memo_for_private_keys` | 05 |
| Witness props | `cpp_serialize_witness_set_properties`, `cpp_deserialize_witness_set_properties` | 07 |
| Validation | `cpp_is_valid_account_name` | none; `reference/wax/api.md`, section Misc base methods |

A notable design point: `cpp_op_to_binary` / `cpp_op_binary` / `cpp_tx_to_binary` /
`cpp_tx_id` all take a `bool use_hf26_serialization` (`foundation.hpp:268-281`), so the
core can emit either legacy or HF26 wire formats on demand - relevant to part 03.

### Transport converters

`foundation` is transport-agnostic; the code that reads and rewrites host-language
objects lives beside it, in templates over the object wrapper of a binding:

- `core/val_protocol.hpp` (`from_jsval` / `val_protocol_visitor`,
  `val_protocol.hpp:43-93`) fills the C++ operation or transaction from a host object, in
  the proto shape or in the API shape (`is_protobuf`).
- `core/proto_converter.hpp` (`to_proto_converter` / `to_proto_visitor`,
  `proto_converter.hpp:14-21`) rewrites a host object in place from the API shape
  (`{type, value}`, HF26 JSON) to the proto shape (`{vote_operation: {...}}`), and
  `core/api_converter.hpp` (`to_api_visitor`, `api_converter.hpp:20-25`) does the reverse.
  Both follow the fc reflection of the C++ types but fill no C++ object.

In TypeScript `Transaction.fromApi()` converts with `to_proto_visitor` and `toApiJson()`
with `to_api_visitor` (`ts/wasm/lib/detailed/transaction.ts:140`, `:152`;
`ts/wasm/src/foundation_wasm.cpp:60-75`). How an operation becomes a C++ handle is in
part 02, section Building and pushing an operation - TypeScript.

---

## 3. Public entry points (both languages)

Wax has exactly two construction entry points per language, mirroring the
offline/online split:

| Concept | TypeScript | Python |
|---------|------------|--------|
| Offline foundation (build/sign/validate, no network) | `createWaxFoundation(options?)` -> `IWaxBaseInterface` | `create_wax_foundation(options?)` -> `IWaxBaseInterface` |
| Online chain (the above + API calls/broadcast) | `createHiveChain(options?)` -> `IHiveChainInterface` | `create_hive_chain(options?)` -> `IHiveChainInterface` |

- TS: `ts/wasm/lib/index.ts:82` (`createWaxFoundation`), `:67` (`createHiveChain`).
- Python: `python/wax/wax/wax_factory.py:10` (`create_wax_foundation`),
  `wax_factory.py:20` (`create_hive_chain`).

`HiveChainApi` **is a** `WaxBaseApi` in both languages (TS `chain_api.ts:36`
`extends WaxBaseApi`; Python `chain_api.py:31` inherits `WaxBaseApi`), so everything
the offline foundation can do, the online chain can do too - the chain object just
adds endpoints and network methods.

---

## 4. TypeScript binding (Emscripten / WASM)

### Entry module and WASM loading

`ts/wasm/lib/index.ts` is the package entry. It re-exports the implementation
(`export * from "./detailed/index.js"`, `ts/wasm/lib/index.ts:3`) and owns the
environment-specific WASM loading via `getModuleExt()` (`ts/wasm/lib/index.ts:10-56`). That
function has distinct branches for:

- Vite client (`import.meta.client`, or `import.meta.env` without `SSR`) with a
  string-concatenation hack against TypeScript and Rollup errors
  (`ts/wasm/lib/index.ts:11-22`),
- Node / non-browser (`ts/wasm/lib/index.ts:25-30`),
- webpack/parcel with `new URL(..., import.meta.url)` and a base64 `data:` inline
  fallback that decodes the WASM to a `Uint8Array` (`ts/wasm/lib/index.ts:34-55`).

The public `createHiveChain` / `createWaxFoundation` here just resolve the WASM
location, then delegate to the `detailed/` constructors (`ts/wasm/lib/index.ts:67-86`).

Since 2.1.0 the package ships the brain key word list as a separate file,
`build_wasm/brain_key_words.js`, which a bundler has to emit as well: `suggestBrainKey()`
imports it on demand and rejects with a `WaxError` if the import fails
(`base_api.ts:463-471`; part 05, section Key derivation and recovery).

### WasmManager: lifecycle and error translation

`WasmManager` (`ts/wasm/lib/detailed/util/wasm_errors.ts:14`) owns the module instance:

- Module load: the `module` getter runs the Emscripten factory and keeps the module in
  `this.mainModule` (`wasm_errors.ts:81-95`). It has no early return for a cached module, so
  a second read would load another one and replace the first; the library reads it once per
  manager (`ts/wasm/lib/detailed/base.ts:24`, `chain.ts:25`).
- `safeWasmCall<T>(fn)` (`wasm_errors.ts:66-77`) wraps the library's calls into WASM; on
  throw it restores the Emscripten stack pointer it read before the call (since 2.1.0) and
  routes to `handleWasmStdException`.
- `handleWasmStdException` (`wasm_errors.ts:17-64`) maps C++ exception types to typed JS
  errors. Since 2.1.0 a C++ exception leaves the WASM as a JS `Error` with the C++ type
  name in `cppExceptionName` and the C++ text in `message` (`core/utils.cpp:161-167`,
  `wasm_errors.ts:26-29`); 2.0.2 read both with Emscripten's `getExceptionMessage(e)`,
  which the 2.1.0 build does not export:
  - `cpp::wax_chain_assertion` / `wax_protocol_assertion` / `wax_api_assertion` /
    `wax_unknown_assertion` / `wax_assertion` -> an assertion class from the table below,
    picked by `resolveException` (`wasm_errors.ts:31-47`)
  - `cpp::wax_private_key_leak` -> `WaxPrivateKeyLeakDetectedException` (`wasm_errors.ts:48-52`;
    its properties are `matchingPublicKey`, `account` and `authorityRole`,
    `ts/wasm/lib/detailed/errors.ts:149-150`) - the runtime guard behind
    `cpp_check_memo_for_private_keys` (part 05)
  - anything else, and an assertion payload that is not a complete fc assertion
    (`wasm_errors.ts:40-45`) -> generic `WaxError` (`wasm_errors.ts:56-63`); an error that
    is already a `WaxError` is rethrown as it is (`wasm_errors.ts:18-20`).

Since 2.1.0 the assertion classes are named by what failed (`error_resolver.ts:27-74`).
2.0.2 had `WaxProtocolAssertionError` and `WaxChainAssertionError`, named by where the check
is; neither exists at 2.1.0.

| Category | Subject type | Class |
|----------|--------------|-------|
| `protocol` or `chain` | `account_name` | `WaxInvalidAccountNameError` |
| `protocol` or `chain` | `asset` | `WaxInvalidAssetError` |
| `protocol` or `chain` | `permlink` | `WaxInvalidPermlinkError` (the bundled hive gives its own permlink checks the type `string`, `hive:libraries/protocol/include/hive/protocol/validation.hpp:111-115`) |
| `chain` | `fee` | `WaxInvalidFeeError` |
| `chain` | `balance` | `WaxInsufficientBalanceError` |
| `protocol` or `chain` | any other, or no subject | `WaxAssertionError`, the base class of the others |
| another or none | any | `WaxUnhandledAssertionError` |

All of them carry `category`, `subjectType`, `subject`, `assertHash` and the parsed payload
`raw` (`ts/wasm/lib/detailed/errors.ts:31-57`; at 2.0.2 `assertionHash` and `assertionData`).
Their `message` is a sentence such as `[Protocol Error] ...` since 2.1.0 and no longer the JSON
of the exception (`cxx_exception_data.ts:72-88`); the failed expression is in
`raw.extension.assertion_expression`.
The class follows the assertion macro that hive uses, so it can cover more than its name
says: `WaxInvalidAccountNameError` is also raised for unsorted beneficiaries
(`hive:libraries/protocol/hive_operations.cpp:175`), `WaxInsufficientBalanceError` also for
too little voting power (`hive:libraries/chain/hive_evaluator_social.cpp:694-703`).

Rust has no such classes. A failed `tx.validate()` returns the exception of the C++ core as
`WaxError::Cxx(String)` (`rust/wax/src/base/error.rs:12-13`,`:112-116`;
`rust/wax/src/base/transaction.rs:138-143`); the enum also declares `Assertion`, `ChainAssertion` and
`ProtocolAssertion` (`rust/wax/src/base/error.rs:24-31`), but nothing at 2.1.0 creates them. For a
failed assertion the string is the JSON of the exception: `assert_hash`,
`extension.assertion_expression` and, when the check is one of hive's typed assertions, `category` in
`stack[0].data` (`rust/wax/tests/detailed/hive_assertion.rs:39-65`). In Rust that is always `protocol`:
the rules that write `chain` are in `libraries/chain`, which the binding does not link
(`rust/wax/CMakeLists.txt:51`,`:75`). A plain `FC_ASSERT`, which wax's own checks use, has no `category`
(`core/foundation.cpp:811`).

> **Finding (verified, low severity):** As of 2.1.0 `WasmManager` translates
> exceptions but has **no WASM heap-corruption recovery path**. It caches
> `mainModule` (`wasm_errors.ts:87`) and never resets it; a module that has hit
> `memory access out of bounds` / `unreachable` / `RuntimeError` stays poisoned for
> the life of the API object built on it and of the objects made from that one with
> `extend()`, `extendRest()`, `extendConfig()` or `withProxy()`, which share the module
> (`chain_api.ts:122-183`); the stack pointer restore of `safeWasmCall` does not reset it.
> The caller sees a generic `WaxError` with the `RuntimeError` as its `cause`
> (`wasm_errors.ts:63`), and only a new `createWaxFoundation()` / `createHiveChain()` call
> loads a fresh module. Recovery (detect WASM error -> drop cached instance -> rebuild
> on next call) is implemented by *consumers* such as denser, not by wax itself. Any
> long-lived service embedding `@hiveio/wax` must own that reset. (See the documented
> denser WASM-memory-corruption fix.)

### API classes and defaults

`createWaxFoundation` (`ts/wasm/lib/detailed/base.ts:20-29`) merges options over
`DEFAULT_WAX_OPTIONS` (`ts/wasm/lib/detailed/base.ts:9-12`: `chainId: "beeab0de...0000"`
and, since 2.1.0, `enableLogs: true`), builds a `WasmManager`, awaits the
module, and returns `new WaxBaseApi(...)`
(`ts/wasm/lib/detailed/base.ts:26`; class at `base_api.ts:42`, `implements IWaxBaseInterface`).
With `enableLogs: false` the module gets empty `print` and `printErr` functions, so none
of its output, hive's log lines included, reaches the console
(`ts/wasm/lib/detailed/base.ts:14-17`, `ts/wasm/lib/detailed/interfaces.ts:178-185`).
`WaxBaseApi` holds the live C++ core as `this.protocol = new wax.protocol_foundation()`
(`base_api.ts:53`) - the `foundation_wasm` class from section 2 - and every `cpp_*` call
routes through it.

`createHiveChain` (`detailed/chain.ts:21`) does the same over
`DEFAULT_WAX_OPTIONS_CHAIN` (`chain.ts:12-18`), which extends the base defaults with
`apiEndpoint: "https://api.hive.blog"`, `restApiEndpoint: "https://api.syncad.com"`,
`apiTimeout: 2000` ms, and an optional `waxApiCaller` - the value of the
`X-Wax-Api-Caller` request header, which names the calling application
(`ts/wasm/lib/detailed/interfaces.ts:137-146`, `request_helper.ts:58-59`). It returns
`new HiveChainApi(...)` (`chain.ts:27`; class at `chain_api.ts:36`,
`extends WaxBaseApi implements IHiveChainInterface`).

The default `chainId` `beeab0de00000000000000000000000000000000000000000000000000000000`
(`lib/detailed/base.ts:10`) is the **Hive mainnet chain id**, and it is the **literal** 32-byte
value - not a hash. hive-core defines `HIVE_CHAIN_ID =
fc::sha256("beeab0de00...00")` (in the bundled hive,
`hive:libraries/protocol/include/hive/protocol/config.hpp:141`) using the fc::sha256 **hex
constructor**, which fills the 32-byte digest buffer directly from the hex string. So
the id is exactly `beeab0de00..00`. Testnet, by contrast, is a genuine digest:
`fc::sha256::hash("testnet")` (`protocol/config.hpp:72`). Pass a non-default `chainId` for
testnet/mirrornet.

> **KB note:** `reference/constants.md`, section Testnet Overrides, has both ids and the
> same distinction between the hex constructor and the `::hash()` method.

### Pluggable signers (extension packages)

The TS core is signer-agnostic. Signing providers ship as separate sub-packages under
`ts/packages/`: `signers-beekeeper`, `signers-keychain`, `signers-metamask`,
`signers-peakvault`, and `signers-external`. They plug into the transaction-signing
flow rather than being bundled into core (keeps the core package small). Detailed in
part 05.

---

## 5. Python binding (Cython / single `.so`)

### One shared object, many Cython sub-modules

The Python package compiles multiple Cython sources
(`python/wax/cython_modules_*.pyx`) into a **single `.so`**. `wax/__init__.py` does two
load-time fixups before the public API is importable:

1. **Symlink restoration** (`wax/__init__.py:12-51`): wheels drop symlinks to the main
   `.so`, so `_restore_symlinks()` recreates them from a `_symlinks.json` manifest at
   first import (falling back to file copy on platforms without symlink permission,
   `python/wax/wax/__init__.py:38-45`).
2. **Cython sub-module aliasing** (`wax/__init__.py:53-89`): because the sub-modules
   `cimport` each other by short name, they are imported and registered in
   `sys.modules` under bare names **in dependency order** -
   `cython_modules_common` -> `cython_modules_handles` -> `cython_modules_validation`
   -> `cython_modules_transactions` -> then the `cpp_python_bridge` facade. The
   comment stresses this interleaving "is required and cannot be reorganized"
   (`wax/__init__.py:71-73`).

### Two import paths for the bridge functions

Public functions come from two places (`wax/__init__.py:91-183`):

- `_private.cython_wrappers` (`wax/__init__.py:96-138`) - wrappers for functions that take
  `str` parameters, needed for "Cython 3.1.3 compatibility" with subclasses of builtin
  types (`wax/__init__.py:95`). E.g. `serialize_transaction`, `calculate_sig_digest`,
  `validate_operation`, `collect_signing_keys`.
- `cpp_python_bridge` directly (`wax/__init__.py:141-183`) - functions without `str`
  params, imported raw. E.g. `hive`/`hbd`/`vests`, the economics calculators,
  `create_wax_operation`, `create_wax_transaction`, `op_*` and most `tx_*`.

The `*_proto_*` functions (e.g. `validate_proto_operation`) work on JSON text in the proto
shape, their plain counterparts (`validate_operation`) on JSON text in the API shape
(`python/wax/cython_modules_proto.pyx:41-47`,
`python/wax/cython_modules_validation.pyx:35-41`; both shapes: section 2).

Since 2.1.0 the functions report a failure by raising: `wax_error_boundary` re-raises any
exception as `WaxError` or a subclass
(`python/wax/wax/exceptions/wax_specialised_errors.py:353-363`), and a `python_result` that a
function returns always has the status `ok` (`python/wax/_decorators.pxi:56-70`). An
assertion becomes the class of the same name as in the table of section 4
(`python/wax/wax/exceptions/wax_specialised_errors.py:160-170`, `:258-269`). At 2.0.2 the
functions that return a `python_result` reported an assertion there, with the status `fail`.
Only `handle_deserialize_transaction` and `handle_deserialize_operation` have no such
boundary (`python/wax/cython_modules_handles.pyx:77-84`). Errors of API calls: part 06,
section Python parallel.

### Factories and API classes

`wax_factory.py` builds the same two objects as TS, lazily importing the
implementation from `wax._private`:

- `create_wax_foundation(options?)` -> `WaxBaseApi(chain_id, _private=True)`
  (`wax_factory.py:10-17`; class `_private/base_api.py:72`, `WaxBaseApi(IWaxBaseInterface)`).
- `create_hive_chain(options?)` -> `HiveChainApi(chain_id, endpoint_url, _private=True)`
  (`wax_factory.py:20-29`; class `_private/chain_api.py:31`,
  `HiveChainApi(IHiveChainInterface, WaxBaseApi, Generic[ApiCollectionT])`).

The `_private=True` keyword is a guard steering callers to the factory functions
rather than constructing the API classes directly.

---

## 6. TS vs Python divergences (entry-point level)

| Aspect | TypeScript (`@hiveio/wax`) | Python (`hiveio-wax`) |
|--------|----------------------------|-----------------------|
| Binding | Emscripten WASM, loaded async (`createX` returns a `Promise`) | Cython native `.so`, imported synchronously (`create_x` returns directly) |
| Construction | async (`await createHiveChain()`) | sync (`create_hive_chain()`) |
| Online endpoints | **two**: `apiEndpoint` (JSON-RPC, default `api.hive.blog`) + `restApiEndpoint` (default `api.syncad.com`) (`chain.ts:14-15`; routed to separate `JSON_RPC`/`REST` callers at `chain_api.ts:29-46`,`:63`,`:102`) | **one**: `endpoint_url` (default `api.hive.blog`; `wax_factory.py:27`, `chain_api.py:37`, `_private/core/constants.py:15`); `extend_rest()` only calls `extends()` (`chain_api.py:149-152`) |
| Chain generic | `HiveChainApi` non-generic | `HiveChainApi` is `Generic[ApiCollectionT]` (`chain_api.py:31`) |
| Error model | typed `Wax*` errors via `WasmManager` and `error_resolver.ts` (section 4) | since 2.1.0 the same assertion class names, raised by `wax_error_boundary` (`exceptions/`, section 5) |
| Packaging quirk | env-specific WASM locating in `index.ts` | single-`.so` symlink restore + Cython sub-module aliasing (`__init__.py`) |
| Runtime | Node.js `>=24` in `engines` (`ts/package.json:112-114`; at 2.0.2 `^20.11` or `>= 21.2`) | Python `>=3.12,<4` (`python/wax/pyproject.toml:37`), wheels for CPython 3.12 and 3.14 (`.gitlab-ci.yml:264-266`), as at 2.0.2 |
| PyPI/npm release | npm `@hiveio/wax` 2.1.0 (this anchor) | PyPI `hiveio-wax` 2.1.0, the same tag |

Published `version` is a build-time placeholder in both (`ts/package.json`
`0.0.1-LastGitTagPlaceholder...`; `python/wax/wax/__init__.py:211` `__version__ = "0.0.0"`)
and in the Rust manifests (`0.0.0`, `rust/wax/Cargo.toml:3`); CI injects
the real version from the git tag (see README versioning note). Both packages
of the table were published as 2.1.0 on 2026-12-17 and are the newest release there (npm `latest`
and PyPI, looked up 2026-12-29).

---

## 7. Entry-point cheat-sheet

```ts
// TypeScript (@hiveio/wax) - async
import { createWaxFoundation, createHiveChain } from "@hiveio/wax";
const wax   = await createWaxFoundation();                 // offline
const chain = await createHiveChain({ apiEndpoint, restApiEndpoint, chainId });
```

```python
# Python (hiveio-wax) - sync
from wax import WaxChainOptions, create_wax_foundation, create_hive_chain
wax   = create_wax_foundation()                            # offline
chain = create_hive_chain(WaxChainOptions(endpoint_url=...))
```

- Use `*WaxFoundation` for pure offline work (build/serialize/sign/validate); no
  network is touched.
- Use `*HiveChain` when you also need API reads or to broadcast; it is a superset.

---

## 8. Notable findings

1. **No WASM corruption recovery in wax core (verified).** `WasmManager` caches the
   module and never resets it; heap-corruption recovery is the embedder's job
   (section 4). Worth a KB cross-link from the denser WASM-corruption note.
2. **C++-calls-up-into-the-host-language is the central bridge mechanism.**
   `IAccountAuthorityProvider` (`foundation.hpp:21`; TypeScript and Rust) and the
   `retrieve_authorities_cb` in `cpp_collect_signing_keys` (`foundation.hpp:286`; Python
   and Rust) invert control so authority
   data is fetched lazily from the host language. Signing is not a pure C++ black box.
3. **Transaction-handle instance counting** (`foundation.hpp:59-60`, `:125`) is a built-in
   lifetime diagnostic - useful when hunting leaks in long-lived WASM instances.
4. **`use_hf26_serialization` is a per-call boolean**, not a global mode
   (`foundation.hpp:268-281`) - wax can produce legacy and HF26 wire forms side by
   side (part 03).

---

## 9. Code References

| Topic | File:line |
|-------|-----------|
| Shared C++ foundation class | `core/foundation.hpp:76` |
| Transaction/operation handles | `core/foundation.hpp:45-67` |
| Handle instance counting | `core/foundation.hpp:59-60`, `:125` |
| IAccountAuthorityProvider bridge | `core/foundation.hpp:21-31`, `:255-258` |
| Class derived from `foundation`, per binding | `ts/wasm/src/foundation_wasm.hpp:13`; `python/wax/cpython_interface.hpp:14`; `rust/wax/src/core/inc/rust_protocol.hpp:34` |
| Host object to C++ object | `core/val_protocol.hpp:43-93` |
| Proto converter, API converter | `core/proto_converter.hpp:14-21`; `core/api_converter.hpp:20-25` |
| TS package entry / WASM loading | `ts/wasm/lib/index.ts:3`, `:10-56` |
| TS createWaxFoundation (public) | `ts/wasm/lib/index.ts:82` |
| TS createHiveChain (public) | `ts/wasm/lib/index.ts:67` |
| TS createWaxFoundation (impl) + defaults | `ts/wasm/lib/detailed/base.ts:9-29` |
| TS createHiveChain (impl) + defaults | `ts/wasm/lib/detailed/chain.ts:12-36` |
| TS WaxBaseApi class | `ts/wasm/lib/detailed/base_api.ts:42` |
| C++ foundation exposed to TS | `ts/wasm/lib/detailed/base_api.ts:53` (`new wax.protocol_foundation()`) |
| TS HiveChainApi class + JSON-RPC/REST callers | `ts/wasm/lib/detailed/chain_api.ts:36`, `:29-46`, `:63` |
| Mainnet chain id (ground truth) | `hive:libraries/protocol/include/hive/protocol/config.hpp:141` (literal), `:72` (testnet hash) |
| TS WasmManager + error translation | `ts/wasm/lib/detailed/util/wasm_errors.ts:14`, `:17-95` |
| TS assertion classes | `ts/wasm/lib/detailed/error_resolver.ts:27-74`; `ts/wasm/lib/detailed/errors.ts:31-130` |
| C++ exception as a JS `Error` | `core/utils.cpp:143-184` |
| TS signer packages | `ts/packages/signers-{beekeeper,external,keychain,metamask,peakvault}` |
| Python public API + load fixups | `python/wax/wax/__init__.py:12-209` |
| Python Cython sub-module aliasing | `python/wax/wax/__init__.py:53-89` |
| Python factories | `python/wax/wax/wax_factory.py:10-29` |
| Python WaxBaseApi class | `python/wax/wax/_private/base_api.py:72` |
| Python HiveChainApi class | `python/wax/wax/_private/chain_api.py:31` |
| Python error boundary + assertion classes | `python/wax/wax/exceptions/wax_specialised_errors.py:353-363`, `:160-170` |
| Rust entry points | `rust/wax/src/base.rs:43-48`; `rust/wax/src/chain.rs:42-47` |

---

## 10. Open Questions (for later parts / zoom)

Answered:

- **How exactly is `cpp::foundation` exposed to each binding?** Through one derived class
  per binding (section 2). TypeScript makes one object of it per API object
  (`base_api.ts:53`), the Cython functions one per call (`cdef protocol obj`, e.g.
  `python/wax/cython_modules_authority.pyx:60`).
- **Proto vs API JSON.** Which converter does what is in section 2 (Transport converters),
  the `*_proto_*` functions of Python are in section 5. Legacy JSON takes neither path: the
  core itself reads and writes it (`cpp_legacy_tx_to_json`, `cpp_tx_to_legacy_json`,
  `foundation.hpp:265`, `:277`; part 03).
- **Python single-endpoint vs TS dual-endpoint.** Python has no separate REST client,
  `extend_rest()` calls go to the same `endpoint_url` (section 6; part 06, section Python
  parallel).
- **`waxApiCaller`** (`chain.ts:17`) is a header value, not an API-caller hook (section 4;
  part 06, section Endpoints, timeout, and `waxApiCaller`).

Open:

- **Rust binding.** Only its place in the architecture and its entry points are covered
  here; its API has no part of its own.
