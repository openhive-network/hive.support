# Wax Part 06 - Chain / API Client

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`).
**Scope:** the online side - `HiveChainApi`: how `chain.api.*` / `chain.restApi.*` calls
work, the predefined API surface and how to `extend` it, `broadcast`, endpoints /
interceptors / `waxApiCaller`, and the standalone health checker. Builds on part 01
(`createHiveChain`, options/endpoints), part 03 (`createTransaction`, TaPoS cache,
`broadcast` endpoint) and part 05 (on-chain authority verification).

---

## 1. Two callers: JSON-RPC and REST

`HiveChainApi extends WaxBaseApi` (`chain_api.ts:36`) adds two independent
`ApiCaller`s (part 01 established these are distinct endpoints):

| Accessor | Caller | Endpoint (default) | HTTP | Envelope |
|----------|--------|--------------------|------|----------|
| `chain.api` (`chain_api.ts:41-43`) | `jsonRpcApiCaller` (`:45`) | `apiEndpoint` = `api.hive.blog` | POST | JSON-RPC `{jsonrpc, method, params, id}` |
| `chain.restApi` (`chain_api.ts:37-39`) | `restApiCaller` (`:46`) | `restApiEndpoint` = `api.syncad.com` | GET | REST path + query/body |

Both are built in the constructor (`chain_api.ts:63`,`:102`) with their type registry,
default method, an endpoint-propagation callback, and `config.waxApiCaller`. The
JSON-RPC caller additionally gets static request/response rewriters (section 3).

---

## 2. The call mechanism (`ApiCaller` + Proxy)

`chain.api` / `chain.restApi` return a `Proxy` from `ApiCaller.createApiCaller()`
(`util/api_caller.ts:102`). The pattern `chain.api.database_api.get_dynamic_global_properties({...})`
works like this:

1. **Property access builds the path.** Each `.database_api`, `.get_dynamic_global_properties`
   hits the Proxy `get` trap (`api_caller.ts:162-191`), which looks the name up in the
   type registry (`getRestTypeFromPath`), pushes it onto `callFn.paths` / `realPaths`,
   and records any per-method `method`/`urlPath` override (`:178-191`).
2. **Calling issues the request** via `callFn` (`api_caller.ts:104-154`):
   - REST path = `/` + paths joined, with `{braced}` URL params substituted from the
     request object (`api_caller.ts:105-118`); GET/DELETE put remaining fields in a query
     string, others in the body (`api_caller.ts:120-127`).
   - Builds `requestData { method, responseType, endpoint, timeout, url, data, waxApiCaller,
     paths, apiCallerId }` (`:133-143`) and runs the request through the **4-layer interceptor
     chain** (`:145`): `staticRequestInterceptor -> requestInterceptor -> request() ->
     responseInterceptor -> staticResponseInterceptor`.
   - Returns `data.response`; missing-but-required result throws `WaxChainApiError`
     (`api_caller.ts:148-151`).
3. **The collected path belongs to one caller object** and is cleared when a call made through
   it ends (`api_caller.ts:155-160`,`:209-216`); every read of `chain.api` or `chain.restApi`
   returns a new caller (`chain_api.ts:37-43`). So start each call from there. An object kept in
   a variable, `const db = chain.api.database_api`, is good for one call: a later
   `db.find_accounts(...)` goes out as the method `find_accounts`, and hived rejects a name that
   is not `api.method` (`hive:libraries/plugins/json_rpc/json_rpc_plugin.cpp:378-385`).

So the API surface is a typed Proxy tree, not a hand-written client - the request shape
is derived from the accessed path plus the registry entry.

---

## 3. JSON-RPC envelope and typed API errors

The JSON-RPC caller's **static** interceptors (`chain_api.ts:68-100`) do the
RPC-specific work:

- **Request rewrite** (`chain_api.ts:68-77`): replace the body with
  `{ jsonrpc: "2.0", method: paths.join('.'), params: <data>, id: 1 }` and clear the URL
  (POST to the endpoint root). So `database_api.get_dynamic_global_properties` becomes the
  dotted RPC method.
- **Response rewrite** (`chain_api.ts:78-100`): if the response has `result`, unwrap to it;
  if it has an `error` with `data`, call
  `cpp_transform_api_error_response_into_exception(error.data)` (`foundation.hpp:126`) to
  turn the hived error into a **typed Wax exception** whose `cause` is a `WaxChainApiError`
  with the request and the response; otherwise throw a `WaxChainApiError` itself
  (`Invalid response from chain API`).

So chain-API errors get the same typed-exception treatment as WASM assertion errors
(part 01) - a hived error response is repackaged into a recognizable `Wax*` error.

Since 2.1.0 the class is `WaxAssertionError` or a subclass, most of them named after what
failed, e.g. `WaxInvalidAccountNameError` or `WaxInsufficientBalanceError`
(`error_resolver.ts:58-74`; mapping in part 01, section WasmManager: lifecycle and error
translation); at 2.0.2 it was `WaxProtocolAssertionError`, `WaxChainAssertionError` or
`WaxAssertionError`. An `error.data` that is no assertion, such as a plain string, gives a
plain `WaxError` at both releases (`core/foundation.cpp:626-663`).

**A failed HTTP request never gets to the response rewrite.** Both callers send through
`RequestHelper.request()`, one call of the global `fetch` (`request_helper.ts:61-66`). A
failure rejects with a subclass of `WaxRequestError`, which carries `request` and
`response` (`healthchecker/errors.ts:26-66`), chosen in `request_helper.ts:75-106`:

- `WaxNon_2XX_3XX_ResponseCodeError`: a status outside 200-399, whatever the body is,
- `WaxMalformedJsonError`: a status of 200-399 with a non-empty body that is not JSON,
- `WaxRequestTimeoutError` and `WaxRequestAbortedByUser`,
- `WaxUnknownRequestError`: no usable reply, such as a network or CORS error.

At 2.0.2 the first two arrived only as the `cause` of a `WaxUnknownRequestError`.

---

## 4. Predefined API surface and extending it

`chain_api_data.ts` defines the registries:

- `HiveApiTypes` (`chain_api_data.ts:16-73`) - a **curated JSON-RPC subset**, strongly typed
  (Request/Response per method): `account_by_key_api` (get_key_references),
  `database_api` (find_accounts, find_witnesses, get_dynamic_global_properties,
  get_witness_schedule, verify_authority), `network_broadcast_api`
  (broadcast_transaction), `block_api` (get_block / _header / _range), `rc_api`
  (find_rc_accounts). This is **not** the full hived API (198 methods; see
  `reference/api.md`) - just what wax needs plus common calls.
- `HiveRestApiTypes` (`:12-14`) is **`{}`** - REST has **no** predefined methods. The
  REST surface (HAF apps: block explorer, balance tracker, ...) is entirely
  app-supplied via `extendRest`.

**Ready-made definitions.** wax's README lists separate npm packages with generated definitions
(`ts/README.md:94-106`): `@hiveio/wax-api-jsonrpc` (hived's JSON-RPC API) and, for REST,
`@hiveio/wax-api-hafbe`, `-hafah`, `-balance-tracker` and `-reputation-tracker`, all with npm
`latest` 1.28.11 of 2026-12-17 (their versions follow hived's, not wax's). The default export of a
package goes into `extend()` or `extendRest()`, for example
`(await createHiveChain()).extendRest(WaxExtendedData)` [READMEs of the npm packages, read
2026-12-29]. `@hiveio/wax-spec-generator` generates such definitions.

Extending (both return a new, type-extended chain instance):

- `extend<YourApi>(data?)` (`chain_api.ts:155`) merges custom JSON-RPC method
  definitions into `jsonRpcApiCaller.localTypes`; type is `HiveChainApi & TWaxExtended<...>`.
- `extendRest<YourRestApi>(data?)` (`chain_api.ts:170`) does the same for REST - this is
  the **primary** way to call HAF REST endpoints.
- By its declared type `extend<YourApi>()` without an argument drops earlier extensions, both
  JSON-RPC and REST: it returns `TWaxExtended<YourApi>`, where `extend(data)` and `extendRest(data?)`
  pass `this` (`detailed/interfaces.ts:1308`,`:1318`,`:1326`). The new chain still has the methods
  (`chain_api.ts:63`,`:102`), so call it before the others, or cast [read in the typings, not compiled].
- `withProxy(requestInterceptor, responseInterceptor)` (`chain_api.ts:122-130`) returns an
  extended instance whose callers run your interceptors - used for logging, request
  rewriting (including the endpoint), or changing a response. `IHiveChainInterface`, the
  type `createHiveChain` returns, does not declare it (`detailed/interfaces.ts:1243-1367`),
  so TypeScript code needs a cast.
- **Originator propagation**: an extended instance keeps a link to its `originator`
  (`chain_api.ts:57`). The endpoint of an API or method set on the extension propagates back through
  `setEndpointUrlForPath` to every chain it was extended from (`chain_api.ts:63-66`,`:102-104`), the
  chain-wide `endpointUrl` only to the chain it was directly made from (`chain_api.ts:132-137`).
  An endpoint set on the base
  later does not reach the extension, which copied the endpoints when it was created
  (`chain_api.ts:63`,`:102`,`:155-162`).

---

## 5. Broadcast

`broadcast(tx)` (`chain_api.ts:110-120`):

1. `const toBroadcast = "toApiJson" in tx ? tx.toApiJson() : tx` - convert the transaction
   to **API-JSON shape** (the proto->api conversion from part 03).
2. `if ("performOnChainVerification" in tx) await tx.performOnChainVerification()` - for an
   `OnlineTransaction`, run its API-backed checks before sending (part 03, section 9): the
   private-key leak check and the existence of the accounts an `account_update2` names. It
   also rejects when an account that it looks up for the leak check does not exist
   (`online_transaction.ts:127-129`, `chain_api.ts:215-226`). It
   verifies no signature or authority; the authority trace is the separate
   `generateAuthorityVerificationTrace()` (part 05), which `broadcast` does not call.
3. `await this.api.network_broadcast_api.broadcast_transaction({ max_block_age: -1, ... })`
   - the actual JSON-RPC broadcast. `broadcast()` ignores the reply and resolves to nothing. It
   sends one request and does not retry, and neither does the request helper
   (`request_helper.ts:33-111`): resolving means that the node took the transaction, not that it is
   in a block (for that ask `transaction_status_api.find_transaction`, `reference/api.md`).

So broadcasting is shape-conversion + optional on-chain pre-check + the RPC call.

---

## 6. Endpoints, timeout, and `waxApiCaller`

- `endpointUrl` get/set (`chain_api.ts:132-141`) controls the JSON-RPC endpoint.
  Setting it on an extended chain also changes the chain it was made from (section 4). `apiTimeout` defaults to 2000 ms (part 01); a request that
  takes longer is aborted, `0` turns the timeout off (`request_helper.ts:45-48`).
- **Per-path endpoint overrides**: setting `endpointUrl` on an API or a method of the Proxy,
  e.g. `chain.api.database_api.endpointUrl = url` (`api_caller.ts:195-208`), calls
  `ApiCaller.setEndpointUrlForPath(path, url)` (`api_caller.ts:63`) and lets it target a
  different node than the default. `chain.restApi` has the same setter.
- `waxApiCaller` (`config.waxApiCaller`, threaded into every `requestData` as
  `waxApiCaller`) names the calling application: when it is set, every JSON-RPC and REST
  request carries it in the `x-wax-api-caller` header (`request_helper.ts:58-59`,
  `detailed/interfaces.ts:137-146`). It does not change the transport, which is always the
  global `fetch` (`request_helper.ts:61`).
- TaPoS reference data is cached ~3 s (`acquireChainReferenceData`, part 03) to back
  `createTransaction`.

---

## 7. Health checker (endpoint selection)

`ts/wasm/lib/detailed/healthchecker/` is a **standalone** utility (not auto-wired into a
chain) for picking/monitoring endpoints. `HealthChecker` + `HiveEndpoint`
(`healthchecker/healthchecker.ts`, `endpoint.ts`) probe candidate nodes and turn the class
of a failure (`healthchecker/errors.ts`) into a `reason` (`endpoint.ts:146-155`):

- `WaxRequestTimeoutError` -> `timeout`,
- `WaxNon_2XX_3XX_ResponseCodeError` -> `servererror`,
- `WaxRequestAbortedByUser` -> `userabort`,
- `WaxHealthCheckerValidatorFailedError` -> `validationerror`,
- anything else -> `other`.

A node that answers with an HTTP error status gives `servererror` since 2.1.0; at 2.0.2 it
gave `other`, because the error arrived wrapped (section 3). A custom **validator** can reject a
syntactically-OK-but-stale node.

The checker never changes a chain's endpoint itself. It emits events, so an app can fail over to
a healthy node and feed the result back via `endpointUrl`, of the chain or of one API (section 6):

- `newup`, `newdown`: only for URLs passed to `hc.subscribe(url)`; registering a node is not
  enough (`healthchecker.ts:339-354`). Both mark a change between two checks
  (`endpoint.ts:139-142`,`:163-166`): a node that has been down since its first check gives no
  `newdown`, and one that stays down gives no second one. The state is kept per registered call, so a
  node that goes down can give one `newdown` for each call registered on it (`endpoint.ts:79-80`).
- `error`: every failed check (`endpoint.ts:117-126`). Always add a listener for it
  (`healthchecker.ts:333-334`).
- `newbest`: another node took the first place; `data`: the scored list after each round
  (`healthchecker.ts:409-412`,`:442-444`).
- `validationerror`: the validator rejected an answer; an `error` follows (`healthchecker.ts:234-244`).

---

## 8. Python parallel

Python models the API as **collections**, not a Proxy tree:

- `HiveChainApi(..., api_collection)` (`_private/chain_api.py:31-74`) takes a collection
  class, by default `WaxApiCollection`, and creates its APIs on a
  `WaxApiCaller(api_collection, endpoint_url)` (`_private/chain_api.py:60-68`). The default
  collection has `database_api`, `network_broadcast_api` and `rc_api`
  (`wax/api/collection.py:43-51`).
- `extends(new_api)` (`_private/chain_api.py:80-92`) combines API collection classes and
  returns a new chain typed over the merged collection (the analogue of TS `extend`). Since
  2.1.0 every API class that a collection assigns in `__init__` or lists in its `_API_MAP`
  is instantiated, and one of the same name replaces that of the default collection
  (`_private/api/api_caller.py:25-47`). At 2.0.2 only the first `_API_MAP` found on the
  joined class was used, so an API class assigned in `__init__` was not instantiated.
- **Shared connection since 2.1.0**: the new chain sends through the `WaxApiCaller` of the
  chain it extends (`_private/chain_api.py:64-71`,`:90-92`). An `endpoint_url` set on either
  one applies to both (in TS a change on the base does not reach the extension, section 4),
  and only the original chain closes the connection, by `teardown()`, `async_teardown()`,
  `aclose()` or the end of a `with` / `async with` block (`_private/chain_api.py:102-120`,
  `wax/interfaces.py:700`). At 2.0.2 each `extends()` made a caller of its own, and setting
  `endpoint_url` changed one chain only.
- **Single `endpoint_url`** (`_private/chain_api.py:94-100`) - no separate predefined REST
  caller (consistent with part 01); REST/HAF access is via the supplied collection, and
  `extend_rest()` only calls `extends()` (`_private/chain_api.py:149-152`).
- **Errors since 2.1.0**: a structured hived assertion in the reply is raised as
  `WaxAssertionError` or a subclass named as in TS (section 3), any other communication error
  (connection refused, API not found, another JSON-RPC error) as `WaxCommunicationError`,
  both with the beekeepy exception as `__cause__` (`_private/api/api_caller.py:116-131`,
  `_private/api/rules.py:56-79`,`:98-106`). Response rules in Python do this, not the core
  function of section 3, and there is no `WaxChainApiError`. At 2.0.2 the beekeepy
  exceptions reached the caller.
- `await chain.broadcast(tx)` runs `perform_on_chain_verification()` first for an online transaction,
  serializes it with the same C++ core (`transaction.to_api()`) and sends it through the typed API
  model (`_private/chain_api.py:127-133`). Other calls use the typed models of the `hiveio_api`
  package and do not touch the core. The verification has no `account_update2` check
  (`_private/online_transaction.py:52-120`), and it reports missing accounts only when none of the
  looked-up ones exists (`_private/chain_api.py:178-198`).

So both languages: a typed, extensible API client over the same core; TS uses a
Proxy + dual JSON-RPC/REST callers, Python uses class-based collections + a single
endpoint.

**Rust (since 2.1.0).** The repository has a third binding in `rust/`: the crates
`hiveio-wax` (library name `wax`; the foundation and the chain client), `hiveio-wax-macros`
(the `#[hive_api]` attribute that declares an API) and `hiveio-wax-signers-beekeeper` (a
signer); there is no 2.1.0 of them on crates.io yet (part 01, section 1). Its chain client predefines the same JSON-RPC methods as
TypeScript, but `chain.extend::<Api>()` returns the API object and not a new chain
(`rust/wax/src/chain/extend.rs:40-49`), interceptors are set only in the options at creation
(`rust/wax/src/chain/options.rs:31-38`), and a hived error is
`WaxChainError::JsonRpc { code, message }`, without the classes of section 3
(`rust/wax/src/chain/error.rs:12-14`).

---

## 9. API-shape vs proto-shape

Two JSON shapes coexist (part 02/03): the internal **proto** shape and the **API**
shape the nodes speak. The chain client always exchanges the API shape; conversion
happens at the edges via the core - `cpp_tx_api_to_proto` on `Transaction.fromApi`
(inbound) and `cpp_tx_proto_to_api` on `toApiJson` / `broadcast` (outbound). Calls on
`chain.api` take API-shaped objects and return API-shaped responses; the proto form is what
`pushOperation` takes and `tx.transaction` returns (part 02, section Building and pushing an
operation - TypeScript; `detailed/transaction.ts:257-264`,`:410-414`).

---

## 10. Notable findings

1. **REST is empty by default** (`HiveRestApiTypes = {}`, `chain_api_data.ts:12-14`).
   wax predefines only a JSON-RPC subset; HAF/REST endpoints are app-defined via
   `extendRest`. Expect to extend before calling REST.
2. **hived API errors become typed `Wax*` exceptions** - in TypeScript through the C++ core
   (`cpp_transform_api_error_response_into_exception`, `chain_api.ts:88`), in Python since
   2.1.0 through response rules (`_private/api/rules.py:93-106`). An HTTP error status is a
   separate class in TypeScript, `WaxNon_2XX_3XX_ResponseCodeError` (section 3).
3. **The API client is a typed Proxy, not a hand-written client** - the registry gives the
   methods their types, `extend`/`extendRest` add more, and the request itself is built from
   the accessed path (`api_caller.ts:175-194`).
4. **`broadcast` runs `performOnChainVerification()` first** for `OnlineTransaction`
   (`chain_api.ts:113-114`); it does not verify signatures or authorities (section 5).
5. **Curated, not complete.** Only a subset of hived's 198 methods is predefined;
   reach for `extend` for the rest, `condenser_api` included. At run time any accessed path is sent
   as the method `api.method` (`api_caller.ts:175-194`; `chain_api.ts:68-73`), so for a method
   without a registry entry `extend<T>()` with a type argument alone is enough: it adds the types,
   as wax's own tests do for `condenser_api` (`ts/wasm/__tests__/detailed/mock_base.ts:139-149`).
6. **Interceptors, not a pluggable transport.** `withProxy` can log, rewrite or redirect a
   request and change its response; the request itself always goes through the global
   `fetch` (`request_helper.ts:61`), and `waxApiCaller` is only a header value (section 6).

---

## 11. Code References

| Topic | File:line |
|-------|-----------|
| HiveChainApi + .api / .restApi | `ts/wasm/lib/detailed/chain_api.ts:36-46` |
| Caller construction | `chain_api.ts:63`,`:102` |
| JSON-RPC request/response rewriters | `chain_api.ts:68-100`; `core/foundation.hpp:126` |
| Request transport + HTTP errors | `ts/wasm/lib/detailed/util/request_helper.ts:33-111`; `healthchecker/errors.ts:26-66` |
| broadcast | `chain_api.ts:110-120` |
| withProxy / endpointUrl | `chain_api.ts:122-141` |
| extend / extendRest | `chain_api.ts:155`,`:170` |
| ApiCaller class | `ts/wasm/lib/detailed/util/api_caller.ts:29` |
| createApiCaller + Proxy + callFn | `api_caller.ts:102-191` |
| Interceptor chain | `api_caller.ts:145` |
| Per-path endpoint override | `api_caller.ts:63` |
| API registries (JSON-RPC / REST) | `ts/wasm/lib/detailed/chain_api_data.ts:16-73`,`:12-14` |
| Health checker | `ts/wasm/lib/detailed/healthchecker/{healthchecker,endpoint,errors}.ts` |
| Python chain API + collections + extends | `python/wax/wax/_private/chain_api.py:31-74`,`:80-100` |
| Python API creation + errors | `python/wax/wax/_private/api/api_caller.py:25-47`,`:116-131`; `python/wax/wax/_private/api/rules.py:93-106` |

---

## 12. Open Questions (for later parts / zoom)

- **`extend` type machinery.** `TWaxExtended` / `TWaxRestExtended` /
  `TDeepWaxApiRequestPartial` (the compile-time API typing) is unexplored.
- **HealthChecker scoring/failover policy** - how it ranks endpoints and integrates with
  a running chain is a zoom candidate.
- **REST endpoint examples.** Concrete `extendRest` usage against a HAF app (balance
  tracker / block explorer) would make this part actionable.
