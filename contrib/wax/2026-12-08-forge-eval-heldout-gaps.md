# Held-out eval items the wax KB cannot answer (four additions)

- **Topic**: wax
- **Type**: addition
- **Affects**: reference/wax/ and research/wax/findings/ (the parts named per item); evals/wax.json
- **Source**: the evidence lines of each eval item below, at the topic's anchor

## Description

The 2026-12-08 evals v2 run measured the KB on held-out items written from the source without the KB.
On these items an agent reading only the KB could not answer, because the KB does not state the fact
(each was checked by grepping the KB); the answers are in the items, verified in source and audited.
Add each fact to the part that owns the area, with its citation; the item stays in the set so the
addition is measured.

- **WAX-E011**: In wax for TypeScript, what amounts do chain.hive(1) and chain.hiveCoins(2.0005) create, and what does chain.waxify`${chain.hive(1)}` print?
  Fact: chain.hive() is a deprecated alias of hiveSatoshis(), so chain.hive(1) is 1 satoshi, i.e. 0.001 HIVE (amount "1", precision 3), which the default formatter prints as "0.001 HIVE" (amount plus token name, number formatted with the runtime locale, e.g. en-US). hiveCoins() keeps only the first 3 fractional digits, so 2.0005 becomes amount "2000" (2.000 HIVE): truncated, not rounded, and no error.
  Source: ts/wasm/lib/detailed/base_api.ts:214-225, ts/wasm/lib/detailed/base_api.ts:235-249, ts/wasm/lib/detailed/base_api.ts:331-339, ts/wasm/lib/detailed/interfaces.ts:756-769, ts/wasm/lib/detailed/interfaces.ts:801-816, core/foundation.cpp:65-74, core/foundation.cpp:115-118, core/foundation.cpp:257-286, hive:libraries/protocol/asset.cpp:428-448, hive:libraries/protocol/asset.cpp:463-477, ts/wasm/lib/detailed/formatters/base.ts:4-14, ts/wasm/lib/detailed/formatters/base.ts:76-80, ts/wasm/lib/detailed/formatters/types.ts:21-47, ts/wasm/lib/detailed/formatters/default_formatters.ts:13-31, ts/wasm/lib/detailed/formatters/waxify.ts:60-85, ts/wasm/__tests__/detailed/formatters.ts:219-225
- **WAX-E013**: In wax for TypeScript, which error class does a chain.api call reject with when the node does not answer before the request timeout, and which when it answers with HTTP status 502?
  Fact: A timeout rejects with WaxRequestTimeoutError. A status outside 200-399 is raised inside the request helper as WaxNon_2XX_3XX_ResponseCodeError but re-wrapped by its catch block, so the call rejects with WaxUnknownRequestError ("Unknown request error caught (possible network or CORS error)"); its cause is the WaxNon_2XX_3XX_ResponseCodeError when the 502 body is empty or JSON, and a WaxMalformedJsonError when the body is not JSON (for example an HTML error page), because the body is parsed before the status is checked.
  Source: ts/wasm/lib/detailed/util/request_helper.ts:53-58, ts/wasm/lib/detailed/util/request_helper.ts:64-74, ts/wasm/lib/detailed/util/request_helper.ts:76-92, ts/wasm/lib/detailed/util/api_caller.ts:133-145, ts/wasm/lib/detailed/healthchecker/errors.ts:26-60, ts/wasm/lib/detailed/errors.ts:5-11
- **WAX-E014**: I create a post with BlogPostOperation in wax for TypeScript and pass beneficiaries [{ account: 'zed', weight: 1000 }, { account: 'alice', weight: 500 }]. Does wax sort them for me?
  Fact: No. The builder appends the beneficiaries in the given order to the comment_payout_beneficiaries extension of the comment_options operation it emits after the comment operation, and the protocol requires ascending account order, so transaction validation (tx.validate(), which addSignature() and sign() run first) throws "Beneficiaries must be specified in sorted order (account ascending)".
  Source: ts/wasm/lib/detailed/complex_operations/comment.ts:88-92, ts/wasm/lib/detailed/complex_operations/comment.ts:149-169, ts/wasm/lib/detailed/complex_operations/comment.ts:236-238, ts/wasm/lib/detailed/complex_operations/comment.ts:292-310, ts/wasm/lib/detailed/complex_operations/comment.ts:336-345, ts/wasm/lib/detailed/transaction.ts:335-337, ts/wasm/lib/detailed/transaction.ts:386-405, ts/wasm/lib/detailed/extensions/signatures/extension_helpers.ts:7-14, core/foundation.cpp:1224-1231, hive:libraries/protocol/transaction.cpp:40-45, hive:libraries/protocol/hive_operations.cpp:151-170
- **WAX-E016**: How does wax derive keys in getPrivateKeyFromPassword(account, role, password) and in suggestBrainKey()?
  Fact: getPrivateKeyFromPassword uses sha256 of the plain concatenation account + role + password (no separator; the role string is used verbatim and not validated) as the private key and returns wifPrivateKey and associatedPublicKey. suggestBrainKey() picks 16 dictionary words, normalizes them to upper case with single spaces, derives the private key as sha256(sha512(brainKey + " 0")) and returns brainKey, wifPrivateKey and associatedPublicKey.
  Source: ts/wasm/lib/detailed/base_api.ts:461-478, ts/wasm/lib/detailed/interfaces.ts:904-927, core/foundation.cpp:296-308, core/foundation.cpp:362-377, hive:libraries/protocol/key_utils.cpp:5-16, hive:libraries/protocol/key_utils.cpp:18-82, hive:libraries/protocol/key_utils.cpp:84-113

## Evidence

The source lines listed per item (verified at the anchor by the item's writer, an independent
content auditor and the run's two graders).
