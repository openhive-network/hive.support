# wax's README lists six signer packages, the KB five

- **Topic**: wax
- **Type**: correction
- **Affects**: reference/wax/README.md (5 signer packages), reference/wax/signing.md (Signer packages),
  research/wax/findings/05-signing-signers.md (2. Signer packages; scope line; code table),
  evals/wax.json (WAX-E008, corrected)
- **Source**: wax 2.0.2 (`c9c4918a84`), `ts/README.md:80-91`,
  `ts/wasm/lib/detailed/interfaces.ts:485-490`

## Description

The KB says wax has five signer packages (beekeeper, keychain, metamask, peakvault, external): the
ones built in the wax repository under `ts/packages`. wax's own README at the same release lists a
sixth, `@hiveio/wax-signers-hb-auth` (the hb-auth service worker signer), which is not built in the
wax repository, and the deprecation note of `ITransaction.sign` names it among the dedicated signature
providers. Found by the two graders of the 2026-12-08 evals v2 run (item WAX-E008, corrected from the
source in the same change).

## Evidence

- `ts/README.md:80-91`: the Signers list (beekeeper, hb-auth, metamask, keychain, peakvault,
  external).
- `ts/wasm/lib/detailed/interfaces.ts:485-490`: `@deprecated Use dedicated signature providers`,
  listing beekeeper, hb-auth, metamask, keychain, peakvault.
- `ts/packages/`: signers-beekeeper, signers-external, signers-keychain, signers-metamask,
  signers-peakvault.
