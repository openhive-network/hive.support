# performOnChainVerification() and broadcast() do not verify authorities

- **Topic**: wax
- **Type**: cascade
- **Affects**: reference/rules/wax.md (WAX-006: Rule, Right), reference/wax/api.md (Broadcast),
  reference/wax/signing.md (online verification row), research/wax/findings/05-signing-signers.md
  (3. Required authorities and online verification; summary item 3; code table),
  research/wax/findings/06-chain-api-client.md (5. Broadcast; notable finding 4),
  research/wax/findings/01-architecture.md (line 37, check), evals/wax.json (WAX-E006, corrected)
- **Source**: wax 2.0.2 (`c9c4918a84`), `ts/wasm/lib/detailed/online_transaction.ts`,
  `ts/wasm/lib/detailed/chain_api.ts`, `ts/wasm/lib/detailed/interfaces.ts`

## Description

The KB says that `OnlineTransaction.performOnChainVerification()` runs a recursive, API-backed
authority verification, so that `chain.broadcast(tx)` verifies authorities before sending an
`OnlineTransaction`. At wax 2.0.2 it does not. `performOnChainVerification()` runs
`OnChainOperationValidator.validate()`: the private-key leak prevention check wax documents, an
authority-change check whose collection and processing are empty TODO stubs, and an existence check
(`rc_api.find_rc_accounts`) for the account an `account_update2` updates and the accounts in its new
`account_auths`. The recursive authority trace is a separate public method,
`generateAuthorityVerificationTrace()`, which `broadcast()` does not call. wax's own interface
documentation lists private-key leakage prevention as the only supported check and "new authority
definition validation" as not implemented.

Found by the 2026-12-08 evals v2 content audit. Eval item WAX-E006, written from this KB text, was
corrected from the source in the same change; the KB text waits for the wax pass.

## Evidence

- `online_transaction.ts:215-221`: `performOnChainVerification()` creates an
  `OnChainOperationValidator` and awaits its `validate(operations)`.
- `online_transaction.ts:36-45`: `validate()` runs `processSecurityLeakScannerData()`,
  `processChangedAuthorityData()` and `ensureAccountsExist()`.
- `online_transaction.ts:141-148`: `collectModifiedAuthorityData()` and
  `processChangedAuthorityData()` are TODO stubs.
- `online_transaction.ts:86-90`, `:98-113`, `:149-157`: the accounts of an `account_update2` are
  checked for existence.
- `online_transaction.ts:169-213`: `generateAuthorityVerificationTrace()`, the recursive trace (the
  KB cites `:185-210` of it as what broadcast runs).
- `chain_api.ts:110-120`: `broadcast()` awaits `performOnChainVerification()` when the transaction
  has it, then calls `network_broadcast_api.broadcast_transaction`.
- `interfaces.ts:565-575`: supported checks: private key leakage prevention (done); new authority
  definition validation (not done).
