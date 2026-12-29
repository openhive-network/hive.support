# Wax Reference - Navigation Guide

Compact, source-verified quick-lookup for **wax**, the Hive client library. Anchored to
wax `2.1.0` (`6ec4f0b3cb`, npm `latest` on 2026-12-29), **TypeScript-first** (Python noted
where it diverges, Rust in outline). For deep analysis with `file:line` citations, see
`../../research/wax/findings/`.

Wax documents the **client** surface (build / sign / broadcast / API). For the protocol
itself (operations semantics, consensus, economics) use the hive-core reference
(`../operations.md`, `../economics.md`, ...). Bundled protocol code: that of hived 1.28.11.

## Quick Lookup

| I need to know... | Read |
|-------------------|------|
| Entry points, options, the chain client, API calls, `extend` | [api.md](api.md) |
| How operations are modeled & built (`pushOperation`, builders) | [operations.md](operations.md) |
| The transaction lifecycle (TaPoS, expiration, serialize, sign) | [transactions.md](transactions.md) |
| Assets (HIVE/HBD/VESTS), conversions, the `waxify` formatter | [assets.md](assets.md) |
| Signing, signer packages, authorities, keys, memo encryption | [signing.md](signing.md) |

## Key Numbers

- **2 entry points per language**: `createWaxFoundation` (offline) / `createHiveChain`
  (online); Python and Rust `create_wax_foundation` / `create_hive_chain`.
- **91 operations** in wax's proto = **48 regular + 43 virtual** (hive-core has 93;
  wax omits `custom_binary`, `set_reset_account`); 47 + 43 at 2.0.2, which lacks `delegate_rc`.
- **3 native assets**: HIVE (`@@000000021`, prec 3), HBD (`@@000000013`, prec 3),
  VESTS (`@@000000037`, prec 6).
- **Default chain id**: Hive mainnet `beeab0de00..00` (literal). Default endpoints:
  `api.hive.blog` (JSON-RPC); not in Python: `api.syncad.com` (REST), 2000 ms timeout.
- **5 signer packages**, in the same version as wax: beekeeper, keychain, metamask, peakvault,
  external (Google Drive wallet). A sixth, hb-auth, is built elsewhere (`signing.md`).
- **4 serialization forms**: HF26 and legacy, each as JSON and binary ("API shape" = HF26 JSON).
- **Runtimes**: Node.js >= 24 since 2.1.0 (`engines` of the npm package); Python >= 3.12.

## Important Non-Obvious Facts

- **`NaiAsset.amount` is a string** of smallest units, not a number - precision-safe;
  treating it as a JS number is a bug risk. `hiveCoins` / `hbdCoins` / `vestsCoins` cut extra
  decimals off: `hiveCoins(4.35 * 100)` is 434.999 HIVE (`assets.md`, Building).
- **`waxify` is TypeScript-only** - Python has assets/conversions but no formatter; since 2.1.0
  `str()` of a `hiveio-api` `Asset` gives text like `1.001 HIVE` (`assets.md`, waxify formatter).
- **REST API surface is empty by default** (`HiveRestApiTypes = {}`); HAF/REST endpoints
  come in via `extendRest`, from your own definitions or the `@hiveio/wax-api-*` packages (`api.md`,
  Extending). Only a curated JSON-RPC subset is predefined.
- **TypeScript has no `Transaction.sign()` since 2.1.0** (deprecated at 2.0.2; Python and Rust
  have one) - use a signer's `signTransaction(tx)`, or `sigDigest` + `addSignature`, which does
  not encrypt texts marked with `startEncrypt` (`transactions.md`, Gotchas).
- **Expiration is locked lazily, once** - the default `"+1m"` resolves at first
  serialize/sign, not at construction. Mainnet uses local realtime; test chains use the head
  block time read at creation. In TypeScript any ending but `m` and `h` means seconds: `"+1d"` is
  one second (`transactions.md`, Gotchas).
- **`sigDigest` binds the chain id** - the cross-chain (mainnet/testnet/mirrornet) replay
  guard.
- **`broadcast()` resolves when the node accepted the transaction**, not when it is in a block;
  in TypeScript it sends one request and does not retry (`api.md`, Broadcast).
- **No WASM heap-corruption recovery in wax core** - `WasmManager` caches the instance and
  never resets it; long-lived embedders (e.g. denser) must reset on corruption themselves.
- **hived API errors become typed `Wax*` exceptions**, not raw HTTP errors - in TypeScript via
  the C++ core, in Python since 2.1.0. The 2.1.0 classes are named by what failed, e.g.
  `WaxInvalidAccountNameError` (`api.md`, Calling the API).
- **Only `"rc"` among the app `custom_json` ids is chain-interpreted**; `follow` /
  `community` are hivemind/social-layer conventions the chain stores verbatim.
- **A node rejects native `delegate_rc` (new in 2.1.0) before HF29**, inactive on mainnet; use
  the `"rc"` custom_json until then (hive-core Part 02, section RC Delegation Operation).
- **Asynchronous since 2.1.0** (TypeScript): `wax.encrypt()`, `wax.decrypt()`, `tx.decrypt()`,
  `suggestBrainKey()` and the methods of `ISignatureProvider` (`signing.md`).
- **Rust binding, new in 2.1.0**: crates `hiveio-wax` (`wax` in code), `hiveio-wax-macros` and
  `hiveio-wax-signers-beekeeper`, no 2.1.0 on crates.io on 2026-12-29. It fixes the expiration at
  creation and returns a hived error as `WaxChainError::JsonRpc`, not as a typed class.
- **Version is git-tag-driven** - the manifest version is a build placeholder; CI injects
  it from the tag. The public line is `2.x` (npm and PyPI 2.1.0, 2026-12-17); tags such as
  `1.28.8` or `1.29.0-rc2` name the hived release they bundle and are not the public release.

## Architecture in one line

One shared C++ `core/foundation` compiled per binding - to WASM (TypeScript `@hiveio/wax`), to
a native `.so` (Python `hiveio-wax`) and, since 2.1.0, to a native static library (Rust
`hiveio-wax`). TypeScript and Python have an identical `WaxBaseApi -> HiveChainApi` class
hierarchy; the Rust `HiveChain` contains a `WaxFoundation`. See [api.md](api.md) and
`findings/01-architecture.md`.

## Found an error?

Write a contribution file in `contrib/` (any topic dir) - see `../../CONTRIBUTING.md`.
