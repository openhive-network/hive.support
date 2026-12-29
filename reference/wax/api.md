# Wax Reference - Entry Points & Chain/API Client

Quick reference for constructing wax and talking to a node. Deep detail:
`findings/01-architecture.md`, `findings/06-chain-api-client.md`.

## Entry points

| | TypeScript (`@hiveio/wax`) | Python (`hiveio-wax`) |
|--|----------------------------|------------------------|
| Offline (build/sign/validate) | `await createWaxFoundation(opts?)` -> `IWaxBaseInterface` | `create_wax_foundation(opts?)` -> `IWaxBaseInterface` |
| Online (above + API/broadcast) | `await createHiveChain(opts?)` -> `IHiveChainInterface` | `create_hive_chain(opts?)` -> `IHiveChainInterface` |

- TS construction is **async** (WASM load); Python is **sync** (Cython `.so`), but a Python chain's
  `create_transaction()`, `broadcast()` and API calls are coroutines (`_private/chain_api.py:122-133`).
- `HiveChainApi` **extends** `WaxBaseApi` - the chain is a superset of the foundation.
- **Rust** (since 2.1.0; crates `hiveio-wax`, used as `wax`, `hiveio-wax-macros` and
  `hiveio-wax-signers-beekeeper`, no 2.1.0 on crates.io as of 2026-12-29) has both functions under the
  Python names, also sync. There `chain.extend::<Api>()` returns the API object, not a new chain,
  interceptors are creation options, and a hived error is `WaxChainError::JsonRpc { code, message }`
  (`chain/extend.rs:40-49`, `chain/options.rs:31-38`, `chain/error.rs:12-14`).

### Options (defaults)

| Option | Default | Notes |
|--------|---------|-------|
| `chainId` | `beeab0de00..00` (mainnet) | binds the sig digest; set for testnet/mirrornet |
| `apiEndpoint` (TS) | `https://api.hive.blog` | JSON-RPC endpoint (`chain.api`) |
| `restApiEndpoint` (TS) | `https://api.syncad.com` | REST endpoint (`chain.restApi`) |
| `apiTimeout` (TS) | `2000` ms | per-request timeout; `0` turns it off |
| `enableLogs` (TS, since 2.1.0) | `true` | `false` silences all console output of the WASM module (`lib/detailed/base.ts:14-17`) |
| `endpoint_url` (Python) | `https://api.hive.blog` | single endpoint (Python has no separate REST caller); the only other option is `chain_id` (`wax_options.py:29-33`) |
| `waxApiCaller` (TS) | undefined | your application's name for the `x-wax-api-caller` header, not a transport hook (`request_helper.ts:58-66`) |

## Calling the API (TypeScript)

`chain.api` (JSON-RPC) and `chain.restApi` (REST) are typed Proxies - property access
builds the method path, the call issues the request:

```ts
const dgpo = await chain.api.database_api.get_dynamic_global_properties({});
const acc  = await chain.api.database_api.find_accounts({ accounts: ["alice"] });
```

Start every call from `chain.api` or `chain.restApi`, as here. An API kept in a variable
(`const db = chain.api.database_api`) is good for one call only: the path it collected is cleared when
that call ends, so the next one is sent without the API's name (`api_caller.ts:209-216`).

| Surface | Transport | Default predefined |
|---------|-----------|--------------------|
| `chain.api.*` | JSON-RPC (POST, `{jsonrpc,method,params,id}`) | curated subset: `account_by_key_api`, `database_api`, `network_broadcast_api`, `block_api`, `rc_api` |
| `chain.restApi.*` | REST (GET, path+query) | **none** - `HiveRestApiTypes = {}`; add via `extendRest` |

- **Not all 198 hived methods are predefined** - reach for `extend` (or condenser_api
  via extension) for the rest. At run time any `api.method` path is sent; `extend<T>()` adds the types
  (`api_caller.ts:175-194`; `chain_api.ts:68-73`).
- hived **error responses become typed `Wax*` exceptions** via the core: an assertion becomes
  `WaxAssertionError` or a subclass (since 2.1.0 e.g. `WaxInsufficientBalanceError`; at 2.0.2
  `WaxProtocolAssertionError` or `WaxChainAssertionError`), any other `error.data` a plain `WaxError`,
  both with a `WaxChainApiError` (request and response data) as the `cause`. `WaxChainApiError` itself is
  thrown for a reply with neither a `result` nor an `error` object with `data` (`chain_api.ts:78-100`; all
  classes: `findings/01-architecture.md`, section "WasmManager: lifecycle and error translation").
- A **failed HTTP request**, JSON-RPC or REST, throws a subclass of `WaxRequestError` with `request` and
  `response`: `WaxNon_2XX_3XX_ResponseCodeError` (status outside 200-399, whatever the body),
  `WaxMalformedJsonError`, `WaxRequestTimeoutError`, `WaxRequestAbortedByUser` or `WaxUnknownRequestError`
  (network, CORS). At 2.0.2 the first two arrived only as the `cause` of the last
  (`request_helper.ts:75-106`).
- **Python** since 2.1.0: `WaxAssertionError` or a subclass (same class names), `WaxCommunicationError` for
  any other communication error, both with the beekeepy exception as `__cause__`; no `WaxChainApiError`
  (`_private/api/api_caller.py:116-131`, `_private/api/rules.py:98-106`). At 2.0.2 the beekeepy exceptions
  reached the caller.

- **Rust**: a failed `validate()` returns `WaxError::Cxx(String)`, never the declared `Assertion`,
  `ChainAssertion` or `ProtocolAssertion`. For a failed assertion the string is JSON with `assert_hash` and,
  for hive's typed assertions, the `category` in `stack[0].data`, in Rust always `protocol`
  (`rust/wax/src/base/error.rs:12-31`, `:112-116`; `rust/wax/src/base/transaction.rs:138-143`;
  `rust/wax/tests/detailed/hive_assertion.rs:39-65`).

## Extending

| Call | Effect |
|------|--------|
| `chain.extend<T>(defs?)` | add typed JSON-RPC methods -> new chain of type `TWaxExtended<T, this>`; without `defs` the type is `TWaxExtended<T>`, which drops earlier extensions (the methods stay), so call it first (`detailed/interfaces.ts:1308`, `:1326`) |
| `chain.extendRest<T>(defs?)` | add typed REST methods (the primary way to call HAF) -> new chain |
| `chain.withProxy(reqI, respI)` | new instance with request/response interceptors (log, rewrite, redirect; the request still goes out, through `fetch`); `IHiveChainInterface` does not declare it, so TypeScript needs a cast (`chain_api.ts:122-130`) |
| `chain.endpointUrl = url` | change JSON-RPC endpoint, on an extended chain also that of the chain it was directly made from; a change on the base does not reach the extension (`chain_api.ts:132-137`, `:155-162`) |
| `chain.api.database_api.endpointUrl = url` | endpoint of one API or method, on `chain.restApi` too; reaches every chain it was extended from (`api_caller.ts:195-208`; `chain_api.ts:63-66`) |

Ready-made `defs` are the default export of `@hiveio/wax-api-jsonrpc` (for `extend`) and of
`@hiveio/wax-api-hafbe`, `-hafah`, `-balance-tracker` and `-reputation-tracker` (for `extendRest`); npm
`latest` 1.28.11 on 2026-12-29, a version that follows hived's.

Python: `chain.extends(ApiCollection)` merges class-based API collections (no Proxy) into a new chain;
the default collection has only `database_api`, `network_broadcast_api` and `rc_api`
(`wax/api/collection.py:43-51`). A collection lists its API classes in an `_API_MAP` or, since 2.1.0,
assigns them in `__init__` (`_private/api/api_caller.py:25-47`). Since 2.1.0 the new chain shares the
connection and the `endpoint_url` of the original, and only the original closes the connection:
`teardown()`, `await chain.aclose()` or the end of `with` / `async with`
(`_private/chain_api.py:64-71`, `:90-120`).

## Broadcast

```ts
await chain.broadcast(tx);   // ApiTransaction | ITransaction | IOnlineTransaction
```
Internally: `toApiJson()` (proto->api shape) -> for an `OnlineTransaction`,
`performOnChainVerification()` (the private-key leak check and the existence of the accounts an
`account_update2` names; no signature or authority check; `online_transaction.ts:36-45`, `:215-221`) ->
`network_broadcast_api.broadcast_transaction({ max_block_age: -1, ... })`.

- The verification also rejects when an account that it looks up for the leak check does not exist
  (`online_transaction.ts:127-129`; `chain_api.ts:215-226`).
- TypeScript sends one request, does not retry and ignores the reply: resolving means that the node took
  the transaction, not that it is in a block (`chain_api.ts:110-120`); for that ask
  `transaction_status_api.find_transaction` (`../api.md`).
- Python's `await chain.broadcast(tx)` also verifies an online transaction first, but has no
  `account_update2` check and reports missing accounts only when none of the looked-up ones exists
  (`_private/chain_api.py:127-133`, `:178-198`).

## Health checker

`healthchecker/` is a standalone endpoint-selection utility (probe/score/fail-over);
not auto-wired. Feed a chosen endpoint back via `endpointUrl` / per-path overrides.
An HTTP error status gives the reason `servererror` since 2.1.0, `other` at 2.0.2 (`endpoint.ts:146-155`).
Every failed check gives an `error` event (add a listener). `newup` and `newdown` come only for URLs passed
to `hc.subscribe(url)`, and only when a check changes the state: a node that is down from the start gives
no `newdown` (`healthchecker.ts:339-354`; `endpoint.ts:139-142`, `:163-166`).

## Misc base methods

`isValidAccountName(name)`, `config` (cached protocol constants for the chain: strings compiled into wax,
not read from a node; only `HIVE_CHAIN_ID` follows `chainId`, `core/foundation.cpp:552-586`),
`getVersion()`, `addressPrefix` ("STM").
