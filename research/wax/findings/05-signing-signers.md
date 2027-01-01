# Wax Part 05 - Signing & Signers

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`).
**Scope:** how a built transaction gets signed - the provider abstraction, the pluggable
signer packages (beekeeper / keychain / metamask / peakvault / external), required-
authority computation and online authority verification, key derivation/recovery, and
memo encryption (including the private-key-leak guard). Picks up the threads parts 03
(`sigDigest` / `addSignature`) and 01 (`IAccountAuthorityProvider`) deferred here.

---

## 1. The provider abstraction (3 interfaces + 2 base classes)

`ts/wasm/lib/detailed/extensions/signatures/index.ts` defines three provider contracts:

| Interface | Methods | Level |
|-----------|---------|-------|
| `ISignatureProvider` (`extensions/signatures/index.ts:4-35`) | `signDigest(pubKey, sigDigest)`, `encryptData(content, key, otherKey?, nonce?)`, `decryptData(content, key, otherKey?)` | low-level, **key-specific**; since 2.1.0 asynchronous (all three return promises) |
| `IOnlineSignatureProvider` (`extensions/signatures/index.ts:57-66`) | `signTransaction(tx): Promise<void>` | high-level, async, **signer picks keys** |
| `IOnlineEncryptionProvider` (`extensions/signatures/index.ts:37-55`) | async `encryptData(buffer, recipient, nonce?)` (`nonce` since 2.1.0), `decryptData(buffer)` (recipient by pubkey **or account name**, the latter only if the signer supports it) | high-level encryption |

The signing flow itself lives in two abstract base classes
(`extensions/signatures/extension_helpers.ts`) that concrete signers extend:

- `ASignatureProvider` (`:7-18`) implements `signTransaction`:
  ```ts
  const signatures = await this.generateSignatures(transaction);  // provider-specific
  for (const sig of signatures) transaction.addSignature(sig);     // validate + flush + append (part 03)
  ```
  Subclasses implement only `generateSignatures(tx): Promise<TSignature[]>` (`:17`).
- `AEncryptionProvider extends ASignatureProvider` (`:26-39`) overrides `signTransaction`
  to **encrypt memos first, then sign** (`extension_helpers.ts:28-32`); at 2.1.0 it waits for
  the encryption before it signs:
  ```ts
  await transaction.performOperationEncryption?.(this);  // encrypt marked memo ops (section 6)
  await super.signTransaction(transaction);         // then the base sign flow
  ```
  and adds abstract `encryptData` / `decryptData`.

So the modern signing path is: build tx -> `await provider.signTransaction(tx)` ->
`await chain.broadcast(tx)`. (The `Transaction.sign(provider, pubKey)` method, deprecated at
2.0.2, was removed in 2.1.0. The manual equivalent is to sign `tx.sigDigest` yourself and pass
the result to `tx.addSignature(sig)`, `detailed/transaction.ts:396-404`; part 03, section
Signing. That manual way does not encrypt texts marked with `startEncrypt`, see section 6.)

To collect several signatures, call `signTransaction(tx)` of each signer on the same
transaction: every call appends the list that the signer returns. The beekeeper and the external
signer return only the signature they made; what the keychain, peakvault and metamask extensions
return for a transaction that already has signatures is decided in their own code, which is not in
this repository (unverified). For a signer on another device send
`tx.toApi()`, which carries the signatures made so far, and rebuild the transaction there with
`createTransactionFromJson`. The wax tests do both
(`ts/wasm/__tests__/detailed/hive_chain.ts:271-321`).

---

## 2. Signer packages (pluggable backends)

Signers ship as **separate npm sub-packages** under `ts/packages/` so the core stays
small (part 01): `signers-beekeeper`, `signers-keychain`, `signers-metamask`,
`signers-peakvault`, `signers-external` (npm names `@hiveio/wax-signers-*`). wax's README lists a
sixth, `@hiveio/wax-signers-hb-auth` for the hb-auth service worker (`ts/README.md:87-92`); it is not
built in this repository and has versions of its own (1.28.11 on npm, looked up 2026-12-29). Each
signer built here is a
class that extends `AEncryptionProvider` with a backend-specific `generateSignatures`. How you
create it differs per package: the form `for(chainOrBase, backend, key, role?)` belongs to the
beekeeper signer only.

### BeekeeperProvider (canonical example)

`signers-beekeeper/src/index.ts:27` (`class BeekeeperProvider extends AEncryptionProvider`):

- `static for(chainOrBase, wallet, publicKeyOrAccount, role?)` (`:36-48`):
  - no `role` -> bind directly to the given public key.
  - with `role` -> `database_api.find_accounts([account])` resolves the **key for that
    role** (`owner`/`active`/`posting`/`memo`; `memo` maps to `memo_key`), returning a
    `Promise`. So you can sign by **account + role** and wax pulls the right key from
    chain state: the first entry of the authority's `key_auths`
    (`signers-beekeeper/src/index.ts:46`). For another key of the authority pass that public
    key, without a `role`.
- `generateSignatures(tx)` (`signers-beekeeper/src/index.ts:86-90`) =
  `await wallet.signDigest(this.publicKey, tx.sigDigest)`
  - delegates to the beekeeper unlocked wallet.
- `encryptData` (for a string; a binary buffer is signed instead, section 6) / `decryptData`
  (`signers-beekeeper/src/index.ts:60-78`) forward to `base.encrypt` / `base.decrypt` (section 6).

Usage. With a `role`, `for` returns a `Promise`, so `await` it. The example in the doc comment of
the class (`signers-beekeeper/src/index.ts:11-25`) leaves the `await` out and gives the arguments
in another order than the signature.
```ts
const provider = await BeekeeperProvider.for(chain, myWallet, "myaccount", "active");
const tx = await chain.createTransaction();
// ...pushOperation...
await provider.signTransaction(tx);
await chain.broadcast(tx);
```

Without a `role`, the default export of the package types `for` as synchronous
(`signers-beekeeper/src/index.ts:102`), while the named class returns
`BeekeeperProvider | Promise<BeekeeperProvider>` (`signers-beekeeper/src/index.ts:36`), which
TypeScript code has to `await` or cast.

### The other signers

| Signer | Create it with | What `generateSignatures` gives the backend |
|--------|----------------|---------------------------------------------|
| `keychain` (Hive Keychain browser extension) | `KeychainProvider.for(accountName, role)` (`signers-keychain/src/index.ts:55-57`) | the parsed `tx.toLegacyApi()` (`signers-keychain/src/index.ts:183-193`) |
| `peakvault` (Peak Vault extension) | `PeakVaultProvider.for(accountName, role)` (`signers-peakvault/src/index.ts:96-98`) | the parsed `tx.toLegacyApi()`, since 2.1.0 with the 64-bit integers as strings (`signers-peakvault/src/index.ts:33-45`) |
| `metamask` (MetaMask snap) | `await MetaMaskProvider.for(accountIndex, roleOrAddressIndex, snapOrigin?)` (`signers-metamask/src/index.ts:176-201`) | `tx.toApi()` (`signers-metamask/src/index.ts:156-160`) |
| `external` (wallet file in Google Drive) | `await createExternalWallet(waxBase, authProvider, storagePasswordProvider, storageFileName?, storage?)` (`external-wallet.ts:443-451`), then `await wallet.createForHiveKey(role, account, wif)` or `await wallet.loadForHiveKey(account, role?)` (`external-wallet.ts:280-318`), which return the signer | `tx.sigDigest` (`external-wallet.ts:227-231`) |

None of these looks up a key on the chain. `KeychainProvider` and `PeakVaultProvider` pass
account and role to the extension, and throw for the role `owner`
(`signers-keychain/src/index.ts:42-43`; `signers-peakvault/src/index.ts:83-84`). Since 2.1.0 the
keychain signer sends the extension capitalized role names (`Active`, `Posting`, `Memo`;
`signers-keychain/src/index.ts:6-11`); its `for` still takes the lowercase wax role.

To offer only the wallets a user has, call the static `isExtensionInstalled()` of the class. It
returns a boolean for keychain and Peak Vault, but a `Promise<boolean>` for MetaMask, so `await`
that one (`signers-keychain/src/index.ts:62-64`; `signers-peakvault/src/index.ts:103-105`;
`signers-metamask/src/index.ts:206-208`). `for` does not replace it: `KeychainProvider.for` and
`PeakVaultProvider.for` do not look for the extension, and a missing one shows up only when the
signer is used, as `Keychain is not installed` or `Peak Vault is not installed`
(`signers-keychain/src/index.ts:66-69`,`:179-180`; `signers-peakvault/src/index.ts:107-110`,`:173-174`).
For MetaMask the answer only says that a wallet with Snaps support is there. The Hive snap is asked for on the
instance, with `provider.isSnapInstalled`, and installed with `await provider.installSnap()`; without it
signing, encryption and reading the public keys fail with `The snap is not installed`
(`signers-metamask/src/index.ts:63-65`,`:310-316`,`:328-330`).

With the beekeeper, keychain, metamask and peakvault signers, **key custody stays in the
backend** - the private key is never handed to wax; wax only ever sees the returned signature.
The external signer is different: the application gives it WIF keys, per account role or custom
alias (`external-wallet.ts:305-318`, `:331-343`), and it stores them in an encrypted wallet file
(`wallet.json` by default) in the app data folder of the user's Google Drive, the only supported
storage (`external-wallet.ts:245-255`; `google-storage-provider.ts:21-26`). It is not a generic
bring-your-own provider; for a backend of your own extend `ASignatureProvider` or
`AEncryptionProvider` (section 1).

The signer packages carry the version of wax itself (`signers-beekeeper/package.json:20`). At
2.1.0 the beekeeper and external signers use `@hiveio/beekeeper` 1.28.10
(`ts/pnpm-lock.yaml:7-11`; 1.28.7-rc0 at 2.0.2) and await the calls of its wallet, so upgrade wax,
the signer and beekeeper together.

---

## 3. Required authorities and online verification

### Offline: which authorities are needed

`Transaction.requiredAuthorities` (`detailed/transaction.ts:290-341`) calls
`cpp_tx_required_authorities` (`foundation.hpp:282`) and returns
`{ posting, active, owner: Set<account>, other: authority[] }` - the account sets whose
posting/active/owner authority must sign, plus any `other` explicit authorities
(full `{ weight_threshold, account_auths, key_auths }` objects for ops carrying their
own authority).

### Online: do these signatures satisfy the authorities?

`OnlineTransaction.generateAuthorityVerificationTrace()` traces the signatures through the
accounts' authorities (`online_transaction.ts:169-213`); `performOnChainVerification()` and
`broadcast()` do not call it. Because account authorities can delegate to other
accounts (`account_auths`), resolution is **recursive and API-backed**:

1. Build the account set from the required active/owner (and posting) accounts.
2. Wrap it in an `AccountAuthorityCachingProvider(chain, accounts)` and expose it to C++
   via `IAccountAuthorityProvider.implement(...)` (`:190-192`) - the part-01 callback
   bridge.
3. Loop: `await authorityCache.acquireData()` (fetch this layer's authorities from the
   API) then `cpp_trace_authority_verification(requiredAuthorities, signatureKeys, impl)`
   (`:199`), **while `authorityCache.canContinue`** - each pass may reveal a deeper
   authority layer to fetch (`online_transaction.ts:196-201`).
4. The core returns an `authority_verification_trace`: for each authority it checked, a tree of the
   accounts and keys it visited, each with a status, and the path it ended with
   (`ts/wasm/src/wasm_interface.cpp:126-140`). The method converts it to `IVerifyAuthorityTrace`
   (`verify_authority_trace.ts:140-164`): `rootEntries` (the trees), `collectedData` (the paths, each
   with the signatures whose keys it contains, none if no key matched) and `verificationStatus` (the
   status of the last tree's root, `verify_authority_trace.ts:71-75`,`:149-150`); `rootEntry` and
   `finalAuthorityPath` are deprecated.

The core also exposes `cpp_collect_signing_keys` and `cpp_minimize_required_signatures`
(`foundation.hpp:286-287`) for computing/trimming the signing-key set.

---

## 4. Key derivation and recovery

All forward to the shared `foundation` (`foundation.hpp:81-111`), exposed on `WaxBaseApi`:

| Method (TS) | Core | Purpose |
|-------------|------|---------|
| `calculatePublicKey(wif)` (`base_api.ts:490`) | `cpp_calculate_public_key` | WIF private -> public key |
| `getPrivateKeyFromPassword(account, role, password)` (`base_api.ts:481`) | `cpp_generate_private_key(account, role, password)` | derive the role key from a master password |
| `suggestBrainKey()` (`base_api.ts:463-479`), async since 2.1.0 | `cpp_suggest_brain_key_from_word_list` (`cpp_suggest_brain_key` at 2.0.2) | generate a brain-key + keys |
| `getPublicKeyFromSignature(sigDigest, signature)` (`base_api.ts:351`) | `cpp_get_public_key_from_signature` | recover the signer's public key |
| `convertRawPrivateKeyToWif(hex)` / `convertRawPublicKeyToWif(hex)` (`base_api.ts:495`,`:500`) | `cpp_convert_raw_*` | raw bytes in hex -> WIF (private key) or the `STM...` text (public key); there is no TypeScript method for the way back |

Since 2.1.0 the wasm does not contain the brain key word list. `suggestBrainKey()` imports it on
demand from the package file `build_wasm/brain_key_words.js`, which a bundler has to emit, and
rejects with a `WaxError` when the import fails (`base_api.ts:463-471`). Python's
`suggest_brain_key()` is synchronous and uses the list built into the core
(`cython_modules_crypto.pyx:35-44`).

How the keys are derived, in the hived code that wax calls:

- `getPrivateKeyFromPassword`: the private key is the SHA-256 of the plain text
  `account + role + password`, without separators (`hive:libraries/protocol/key_utils.cpp:11-20`).
  The role is used as typed and not checked: `"Active"` or a misspelled role gives a valid key that
  the account does not have.
- `suggestBrainKey`: 16 words from the list, in upper case, joined by single spaces; the private key
  is the SHA-256 of the SHA-512 of that text followed by `" 0"`
  (`hive:libraries/protocol/key_utils.cpp:79-86`,`:93-122`).

(These overlap the clive key-generation audit material; wax is a thin wrapper over the
same fc crypto.)

---

## 5. Protocol config

`WaxBaseApi.config` (`base_api.ts:369-385`) = `cpp_get_hive_protocol_config(chainId)`
(`foundation.hpp:108`), a cached map of the hive protocol constants for the active chain
(cross-ref `reference/constants.md`). Cached after first access.

The values are strings compiled into wax from the hived it bundles, not read from a node: only
`HIVE_CHAIN_ID` follows `chainId` (`core/foundation.cpp:552-586`;
`hive:libraries/protocol/get_config.d/get_config.cpp.in:10-29`), and `HIVE_BLOCKCHAIN_VERSION` is
`1.28.10` at 2.1.0 (`hive:libraries/protocol/include/hive/protocol/config.hpp:139`). Since 2.1.0
the map has no `HIVE_ENABLE_SMT`, although the type `IChainConfig` still declares it
(`ts/wasm/src/get_config.d/config.ts.in:8`).

---

## 6. Memo encryption and the private-key-leak guard

### Encrypt / decrypt a memo

- `encrypt(wallet, content, mainKey, otherKey?, nonce?)` (`base_api.ts:357-365`), async since
  2.1.0: `wallet.encryptData(...)` produces the ciphertext, then
  `cpp_crypto_memo_dump_string({ content, from: mainKey, to: otherKey ?? mainKey })`
  (`foundation.hpp:139`) wraps it in the Hive crypto-memo envelope (the `#`-prefixed memo
  form).
- `decrypt(wallet, encrypted)` (`base_api.ts:387-391`), async since 2.1.0:
  `cpp_crypto_memo_from_string(encrypted)` (`foundation.hpp:132`) -> `{ content, from, to }`,
  then `wallet.decryptData(content, from, to)`. Since 2.1.0 the core also reads envelopes in the
  field order that wax 1.27.5 to 1.28.6 wrote (`core/foundation.cpp:672-694`, per its comment).

Both are marked `@deprecated` in favor of the signer packages (`detailed/interfaces.ts:949-982`).
The `encryptData(buffer, recipient, nonce?)` of a signer takes an optional `nonce` since 2.1.0;
without one a random nonce is generated, according to the doc comment
(`extensions/signatures/index.ts:43`). The beekeeper and external signers pass the `nonce` on
(`signers-beekeeper/src/index.ts:60-62`; `external-wallet.ts:219-221`). The keychain, metamask and
peakvault signers ignore it (`signers-keychain/src/index.ts:82`; `signers-metamask/src/index.ts:219`;
`signers-peakvault/src/index.ts:126`).

In two cases a signer's `encryptData` signs instead of encrypting, and nothing can decrypt the result:

- **A binary buffer, beekeeper and external**: the bytes go to `wallet.signDigest` as a hex text, and the
  signature is returned (`signers-beekeeper/src/index.ts:60-67`; its doc comment says so, `:56-57`). The
  external signer hands its arguments to the beekeeper signer (`external-wallet.ts:219-221`).
- **The own account name as recipient, keychain and Peak Vault**: the text goes to the extension's
  `requestSignBuffer`, and its result is returned (`signers-keychain/src/index.ts:89-101`;
  `signers-peakvault/src/index.ts:135-138`). With a public key as recipient, the own key included, both
  call `requestEncodeWithKeys`, which encrypts (`signers-keychain/src/index.ts:102-115`;
  `signers-peakvault/src/index.ts:139-142`).

So pass a text and a public key. The transaction-level encryption below passes texts and the keys given
to `startEncrypt`, whose parameters are typed as public keys (`detailed/transaction.ts:180-184`, `:212`).

### Transaction-level memo encryption

`Transaction` marks operation ranges for encryption: `startEncrypt(mainKey, otherKey?)`
(`detailed/transaction.ts:180`) records a range in `indexKeeper`; `stopEncrypt`
(`detailed/transaction.ts:229`) closes it; `performOperationEncryption(provider)`
(`detailed/transaction.ts:186-227`, invoked by `AEncryptionProvider.signTransaction`) encrypts the
marked text fields before signing: the `memo` of the transfer, savings and recurrent transfer
operations, the `body` of a `comment` and the `json` of a `custom_json`
(`encryption_visitor.ts:18-49`). Nothing else encrypts them, so sign such a transaction with a
signer's `signTransaction`. If you have to sign by hand (`sigDigest` + `addSignature`), call
`await tx.performOperationEncryption(provider)` before you read `sigDigest` (its doc comment reserves
it for encryption providers, `interfaces.ts:330-337`, but it is in the published typings), or the
marked texts are signed and broadcast readable, without an error.

It calls `provider.encryptData(text, mainKey, nonce)` for one text after another. So `mainKey` is
the recipient, and the signer encrypts from its own key (in `encrypt()` above, `mainKey` is the
sender). `otherKey` is stored, but no 2.1.0 code reads it (`detailed/transaction.ts:181`, `:201`): to
encrypt for somebody else, pass the recipient's key as `mainKey`.

`await tx.decrypt(provider)` (`detailed/transaction.ts:354-389`) walks the operations and decrypts
`#`-prefixed texts via an `EncryptionVisitor`. Since 2.1.0 it is async and takes an encryption
provider, such as a signer; at 2.0.2 the parameter is a wallet (`ISignatureProvider`).

### Private-key-leak guard

`scanForMatchingPrivateKeys(content, account, accountAuthorities, memoKey, otherKeys?)`
(`base_api.ts:412-420`) checks a text against the account's private keys and password and
**throws** on a hit. The core function is `cpp_check_memo_for_private_keys`
(`foundation.hpp:141`), which the wasm binds as `cpp_scan_text_for_matching_private_keys`
(`ts/wasm/src/wasm_interface.cpp:207`) and Python exports as `check_memo_for_private_keys`
(`python/wax/wax/__init__.py:107`). This is the source of `WaxPrivateKeyLeakDetectedException`
surfaced by `WasmManager` (part 01, `wasm_errors.ts:48-52`). The online checks run it on some of
the text fields of a transaction (part 06, section "Broadcast"). Treat it as a safety net against
publishing a key by mistake, not as a guarantee. (Marked `@internal` - the `wax_authorities`
parameter type is awkward for direct TS use.)

---

## 7. Python parallel

Python shares the C++ crypto/authority core but **not** the TS signer-package ecosystem:

- Signing is via a beekeepy unlocked wallet directly: `await tx.sign(wallet, public_key)`
  -> `wallet.sign_digest(sig_digest, key)` (`_private/transaction.py:112-114`, part 03), plus
  `add_signature`.
- Signer recovery: the `signature_keys` property of the transaction
  (`_private/transaction.py:99-101`) or, for one signature, the foundation method
  `get_public_key_from_signature(sig_digest, sig)` (`_private/base_api.py:205-210`).
- The browser-extension signers (keychain / metamask / peakvault) are inherently
  web/TypeScript and have **no Python equivalent**; beekeeper exists in both worlds (as a
  TS provider package vs a Python beekeepy wallet).
- Key derivation and memo crypto exist in Python via the same `cpp_python_bridge`
  functions (`generate_password_based_private_key`, `calculate_public_key`,
  `decode_encrypted_memo` / `encode_encrypted_memo`, `check_memo_for_private_keys`; see part 01
  `__init__` exports). `generate_private_key()` takes no arguments and returns a random key
  (`cython_modules_crypto.pyx:15-21`).
- The two memo functions only pack and unpack the envelope around content that is already
  encrypted (`cython_modules_memo.pyx:11-35`). Python has no counterpart of `encrypt()`,
  `startEncrypt` or `tx.decrypt()`.
- `collect_signing_keys` and `minimize_required_signatures` (section 3) are public functions in
  Python (`python/wax/wax/__init__.py:108`, `:121`); the wasm does not bind them
  (`wasm_interface.cpp:159-251`).

**Rust** (binding new in 2.1.0): the crates are `hiveio-wax`, `hiveio-wax-macros` and the signer
`hiveio-wax-signers-beekeeper` (no 2.1.0 on crates.io yet; part 01, section 1).
There `tx.sign(&provider, public_key)` is the signing call, once per key, and it does not encrypt:
call `tx.perform_operation_encryption(&provider)` on marked operations first
(`rust/wax/src/base/transaction.rs:303-319`, `:363-405`); and both keys of
`start_encrypt(main_key, other_key)` count, the first as the sender's and the second as the
recipient's (`rust/signers/beekeeper/src/lib.rs:64-85`).

---

## 8. Notable findings

1. **Sign by account + role.** `BeekeeperProvider.for(chain, wallet, account, role)` resolves the
   role key from chain state (`signers-beekeeper/src/index.ts:36-48`), so callers need not know
   the public key up front. The other signers are created in other ways (section 2).
2. **Encrypt-then-sign is enforced by the base class.** At 2.1.0
   `AEncryptionProvider.signTransaction` waits for `performOperationEncryption` before it signs
   (`extension_helpers.ts:28-32`), so the signature covers the encrypted text.
3. **Online authority verification is recursive/multi-layer** and API-backed via the
   `IAccountAuthorityProvider` callback - it keeps fetching deeper `account_auths` layers
   until the authority tree is resolved (`online_transaction.ts:196-201`).
4. **Key custody stays outside wax core.** The beekeeper, keychain, metamask and peakvault signers
   return signatures; private keys stay in the backend. The external signer is given WIF keys and
   stores them (section 2). wax's own key methods operate on WIF/raw inputs
   the caller supplies.
5. **Built-in private-key-leak guard** (`scanForMatchingPrivateKeys`) throws a dedicated
   exception - a safety feature for memo/post content.
6. **Browser signers are TS-only**; Python signs via beekeepy wallets, Rust via a Beekeeper wallet.

---

## 9. Code References

| Topic | File:line |
|-------|-----------|
| Provider interfaces | `ts/wasm/lib/detailed/extensions/signatures/index.ts:4-66` |
| Base provider classes (sign flow) | `extensions/signatures/extension_helpers.ts:7-39` |
| BeekeeperProvider | `ts/packages/signers-beekeeper/src/index.ts:27`,`:36-48`,`:86-90` |
| Signer packages | `ts/packages/signers-{beekeeper,keychain,metamask,peakvault,external}` |
| Factories of the other signers | `signers-keychain/src/index.ts:55-57`; `signers-peakvault/src/index.ts:96-98`; `signers-metamask/src/index.ts:176-201`; `external-wallet.ts:443-451` |
| requiredAuthorities | `ts/wasm/lib/detailed/transaction.ts:290-341`; `core/foundation.hpp:282` |
| Online authority verification | `ts/wasm/lib/detailed/online_transaction.ts:169-213`; `foundation.hpp:255`,`:21` |
| collect / minimize signing keys | `foundation.hpp:286-287` |
| Key derivation/recovery | `base_api.ts:351`,`:463-503`; `foundation.hpp:81-111` |
| Protocol config | `base_api.ts:369-385`; `foundation.hpp:108` |
| Memo encrypt/decrypt | `base_api.ts:357-365`,`:387-391`; `foundation.hpp:132`,`:139` |
| Tx-level memo encryption | `detailed/transaction.ts:180-240`,`:354-389`; `encryption_visitor.ts:18-49` |
| Private-key-leak guard | `base_api.ts:412-420`; `foundation.hpp:141`; `wasm_errors.ts:48-52` |
| Python signing | `python/wax/wax/_private/transaction.py:112-114`,`:99-101`; `python/wax/wax/_private/base_api.py:205-210` |
| Rust signing | `rust/wax/src/base/transaction.rs:303-319`; `rust/signers/beekeeper/src/lib.rs:38-97` |

---

## 10. Open Questions (for later parts / zoom)

- **`AccountAuthorityCachingProvider` internals.** The exact caching/`canContinue`
  termination logic and how many API round-trips a deep authority tree costs is untraced.
- **memo `nonce` semantics** - a zoom candidate.
