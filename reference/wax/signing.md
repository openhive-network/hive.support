# Wax Reference - Signing, Signers, Authorities, Keys, Memo

Deep detail: `findings/05-signing-signers.md`.

## Provider abstraction

| Interface | Key method | Level |
|-----------|-----------|-------|
| `ISignatureProvider` | `signDigest(pubKey, digest)`, `encryptData`, `decryptData`; all async since 2.1.0 | low-level, key-specific |
| `IOnlineSignatureProvider` | `signTransaction(tx)` | high-level, signer picks keys |
| `IOnlineEncryptionProvider` | async `encryptData(buf, recipient, nonce?)` / `decryptData` (`nonce` since 2.1.0) | encryption |

Base classes (`extension_helpers.ts`): `ASignatureProvider.signTransaction` =
`generateSignatures(tx)` then `addSignature` each; `AEncryptionProvider` runs
`performOperationEncryption` (the marked texts) **before** signing. Concrete signers implement
`generateSignatures` (+ encrypt/decrypt).

TypeScript's `Transaction.sign()` was removed in 2.1.0 ([transactions.md](transactions.md), Gotchas).
By hand: `tx.addSignature(await wallet.signDigest(pubKey, tx.sigDigest))`; `signDigest` returns a
Promise since 2.1.0 (`extensions/signatures/index.ts:13`).

## Signer packages (npm, pluggable)

`@hiveio/wax-signers-{beekeeper, keychain, metamask, peakvault, external}`. Each signs with
`await signer.signTransaction(tx)`; how you create it differs (`findings/05-signing-signers.md`,
section 2). A sixth, `@hiveio/wax-signers-hb-auth`, is built elsewhere with its own versions.

| Signer | Create it with |
|--------|----------------|
| beekeeper | `await BeekeeperProvider.for(chainOrBase, wallet, pubKeyOrAccount, role?)`; with a `role` it needs the chain |
| keychain, peakvault | `KeychainProvider.for(account, role)`, `PeakVaultProvider.for(account, role)`; both throw for `owner` |
| metamask | `await MetaMaskProvider.for(accountIndex, roleOrAddressIndex, snapOrigin?)` |
| external (Google Drive wallet) | `await createExternalWallet(waxBase, authProvider, storagePasswordProvider, ...)`, then `await wallet.loadForHiveKey(account, role?)` or `await wallet.createForHiveKey(role, account, wif)` returns the signer |

```ts
const provider = await BeekeeperProvider.for(chain, wallet, "alice", "active");  // with a role it resolves the key via find_accounts and returns a Promise
await provider.signTransaction(tx);
```

- `role` (`owner`/`active`/`posting`/`memo`) of the beekeeper signer -> wax resolves the key via
  `find_accounts`: the first key of that authority, or `memo_key`
  (`signers-beekeeper/src/index.ts:36-48`). For another key pass its public key without a `role`.
  The other signers do not look keys up on the chain.
- Is the wallet installed? Ask the static `isExtensionInstalled()`: a boolean for `KeychainProvider` and
  `PeakVaultProvider`, a `Promise<boolean>` for `MetaMaskProvider`. The `for` of the first two does not
  check; a missing extension fails only when the signer is used (`signers-keychain/src/index.ts:62-69`;
  `signers-peakvault/src/index.ts:103-110`; `signers-metamask/src/index.ts:206-208`). MetaMask also needs the
  Hive snap: `provider.isSnapInstalled` tells, `await provider.installSnap()` installs it
  (`signers-metamask/src/index.ts:63-65`, `:310-316`).
- **Key custody stays in the backend** with beekeeper, keychain, metamask and peakvault - wax only ever
  sees the returned signature.
- Browser signers (keychain/metamask/peakvault) are TS-only; Python signs via a beekeepy
  unlocked wallet (`await tx.sign(wallet, key)`).
- Rust (binding new in 2.1.0; crates `hiveio-wax`, `hiveio-wax-macros` and the signer
  `hiveio-wax-signers-beekeeper`, no 2.1.0 on crates.io as of 2026-12-29) signs with
  `tx.sign(&signer, public_key)`, once per key (`rust/wax/src/base/transaction.rs:303-319`), and encrypts
  marked texts only when you call `tx.perform_operation_encryption(&signer)` before it;
  `resolve_public_key(&chain, account, role).await` gives the key of a role
  (`rust/signers/beekeeper/src/lib.rs:106-110`).

## Authorities

| | Call | Returns |
|--|------|---------|
| Offline: who must sign | `tx.requiredAuthorities` | `{ posting, active, owner: Set, other: authority[] }` |
| Online: authority trace | `OnlineTransaction.generateAuthorityVerificationTrace()` (TypeScript and Rust; not run by `chain.broadcast`) | recursive `cpp_trace_authority_verification` via the `IAccountAuthorityProvider` API callback; for the node's verdict on the signatures call `database_api.verify_authority` with the `pack` that was signed (`hf26` for `tx.sigDigest`; its default is legacy) |

Core also has `cpp_collect_signing_keys` / `cpp_minimize_required_signatures`: public in Python
(`python/wax/wax/__init__.py:108`, `:121`), not bound for TypeScript (`wasm_interface.cpp:159-251`).

## Keys

| Method | Purpose |
|--------|---------|
| `calculatePublicKey(wif)` | WIF private -> public |
| `getPrivateKeyFromPassword(account, role, password)` | derive a role key from a master password |
| `suggestBrainKey()`, async since 2.1.0 | generate a brain key + keys |
| `getPublicKeyFromSignature(sigDigest, sig)` | recover the signer's public key |
| `convertRawPrivateKeyToWif(hex)` / `convertRawPublicKeyToWif(hex)` | raw hex -> WIF / raw hex -> `STM...` text; no TypeScript method for the way back |

- Password key = SHA-256 of the text `account + role + password`
  (`hive:libraries/protocol/key_utils.cpp:11-20`). The role is not checked: `"Active"` or a
  misspelled role gives a valid key that the account does not have.
- Brain key = 16 upper-case words joined by single spaces; its private key = SHA-256 of the SHA-512 of
  that text + `" 0"` (`hive:libraries/protocol/key_utils.cpp:79-86`, `:93-122`).
- Since 2.1.0 `suggestBrainKey()` imports the word list from `build_wasm/brain_key_words.js`: a bundler
  has to emit that file, or the call rejects with a `WaxError` (`base_api.ts:463-471`). Python's
  `suggest_brain_key()` is synchronous and has the list built in.

## Memo encryption

- `await wax.encrypt(wallet, content, mainKey, otherKey?, nonce?)` -> ciphertext wrapped in the
  `#`-prefixed crypto-memo envelope (`cpp_crypto_memo_dump_string`).
- `await wax.decrypt(wallet, encrypted)` -> plaintext. Both are async since 2.1.0 and marked
  `@deprecated` in favor of the signers' `encryptData` / `decryptData`.
- A signer's `encryptData` can return a **signature instead of ciphertext**: the beekeeper and external
  signers for a binary buffer (`signers-beekeeper/src/index.ts:60-67`, `external-wallet.ts:219-221`),
  keychain and Peak Vault when the recipient is the signer's own account name
  (`signers-keychain/src/index.ts:89-101`, `signers-peakvault/src/index.ts:135-138`). Nothing can decrypt
  that. Pass a text and a public key; to encrypt for yourself, give your own public key.
- Transaction-level: `tx.startEncrypt(mainKey).pushOperation(op).stopEncrypt()` marks the operations pushed
  in between; `mainKey` is the recipient. The `signTransaction` of a signer that supports encryption
  encrypts their memo, comment body or `custom_json` json and then signs. `await tx.decrypt(provider)`
  (async, takes a signer since 2.1.0) decrypts `#`-texts.
- Signing such a transaction by hand (`sigDigest` + `addSignature`) encrypts nothing: the marked texts go
  out readable, without an error. Details and the fallback: `findings/05-signing-signers.md`, section 6.
- **Private-key-leak guard**: before it broadcasts an `OnlineTransaction`, `chain.broadcast` checks some
  of its texts for the private keys and the password of the accounts involved; a hit throws
  `WaxPrivateKeyLeakDetectedException`. A safety net, not a guarantee.
