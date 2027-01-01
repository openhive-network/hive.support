# Wax Reference - Assets & Formatters

Native assets, asset math, and the `waxify` formatter. Deep detail:
`findings/04-assets-formatters.md`. For the economic formulas, use the hive-core
reference (`../economics.md`).

## NaiAsset

```ts
interface NaiAsset { amount: string; precision: number; nai: string; }
```
`amount` is the integer count of smallest units, as a **string**: compute with `BigInt(amount)`, not
`Number(amount)`. Metadata (`ASSETS` record) is sourced from the C++ core at runtime.

| Asset | `nai` | `precision` | smallest unit |
|-------|-------|-------------|---------------|
| HIVE | `@@000000021` | 3 | 0.001 |
| HBD | `@@000000013` | 3 | 0.001 |
| VESTS | `@@000000037` | 6 | 0.000001 |

## Building (TypeScript)

| Builder | Input | Example |
|---------|-------|---------|
| `wax.hiveSatoshis(n)` / `hbdSatoshis` / `vestsSatoshis` | smallest units | `hiveSatoshis(1000)` = 1.000 HIVE |
| `wax.hive(n)` / `hbd` / `vests` | smallest units (deprecated aliases of `*Satoshis`) | |
| `wax.hiveCoins(n)` / `hbdCoins` / `vestsCoins` | whole coins (decimal), literal amounts only | `hiveCoins(1.5)` = 1.500 HIVE |
| `wax.getAsset(nai)` | a NaiAsset | -> `{ amount, symbol }`, e.g. `"1.000"`, `"HIVE"` |

- `*Coins` cut extra decimals off instead of rounding: `hiveCoins(2.0005)` is 2.000 HIVE,
  `hiveCoins(4.35 * 100)` is 434.999 HIVE. Numbers that JavaScript prints with an exponent and
  negative numbers with a fraction are not converted correctly (`base_api.ts:216-223`). Compute in
  smallest units with `BigInt` and call `*Satoshis`.
- The helpers below take an asset as a `NaiAsset` or as a number / string / bigint in **smallest
  units**. They and the builder classes ([operations.md](operations.md)) throw a `WaxError` for a
  `NaiAsset` with another `nai` or `precision` (internal `createAssetWithRequiredSymbol`,
  `base_api.ts:128-149`).
- **Python**: the properties `hive` / `hbd` / `vests` of a foundation or chain object return an
  `AssetFactory`: `chain.hive.coins(1.5)` (also cuts decimals off), `chain.hive.satoshis(1500)`. The
  module functions `wax.hive(amount)` / `hbd` / `vests` / `general_asset(asset_num, amount)` take
  smallest units and return a `python_json_asset`, not the protobuf asset.
- **Python asset arguments** since 2.1.0: a protobuf asset, the NAI form (dict or JSON text), the
  `Asset` of `hiveio-api` or the legacy text `"1.000 HIVE"` (at 2.0.2 not the last two), never a
  plain number (`python/wax/wax/_private/models/asset.py:99-154`). An asset of the wrong kind raises
  `CannotCreateAssetError` in the helper methods (at 2.0.2 `AssertionError` if it is a protobuf one)
  and `UnexpectedAssetTypeError` in the recurrent transfer and proposal builders.

## Conversions / economics helpers

Each forwards to a `cpp_*` function of the shared C++ core, which runs hived's own code (exceptions
below the table):

| wax method | Converts |
|------------|----------|
| `vestsToHp(vests, totalVestingFundHive, totalVestingShares)` | VESTS -> HP |
| `hpToVests(hive, ...)` | HP -> VESTS |
| `hbdToHive(hbd, base, quote)` / `hiveToHbd(amount, base, quote)` | via price feed (`base` in HBD, `quote` in HIVE) |
| `estimateHiveCollateral(...)` | collateralized convert |
| `estimateHbdInterest(...)` | HBD savings interest accrued so far, not what the chain would pay at that moment (`../economics.md`, section HBD Interest) |
| `calculateCurrentManabarValue(...)` / `calculateManabarFullRegenerationTime(...)` | manabar |
| `calculateCurrentManabarValueForAccount(account, type?)` / `calculateManabarFullRegenerationTimeForAccount(account, type?)` | the same, on a chain object (`type`: `EManabarType`, default `UPVOTE`) |
| `calculateHpApr(headBlockNum, vestingRewardPercent, virtualSupply, totalVestingFundHive)` | HP APR in percent |
| `calculateDelegableHp(...)`; on a chain object `calculateDelegableHpForAccount(account)` | HP an account can still delegate (since 2.1.0) |

- wax's own arithmetic, not hived's: full regeneration time, HP APR and delegable HP. The last one
  follows hived's delegation evaluator without its minimum delegation (`base_api.ts:516-558`;
  Part 04, section Asset math / economics helpers).
- The APR joins percent and decimals without zero padding: 3.05 % comes back as 3.5
  (`core/foundation.cpp:879-883`; read in the code, not run). With the dgpo `virtual_supply` it is
  somewhat higher than what the chain pays (`../economics.md`, section Inflation).
- **Python**: methods `vests_to_hp`, `hbd_to_hive`, `hive_to_hbd`, ...; module functions
  `calculate_vests_to_hp`, `calculate_hbd_to_hive`, `calculate_hive_to_hbd`, ... and
  `calculate_hp_to_vests`, which has no method. Missing: `getAsset`, a public `ASSETS`, the
  `...ForAccount` and the delegable HP methods.

## waxify formatter (TypeScript-only)

A decorator-driven, template-literal formatter that renders Hive objects to readable text.

```ts
wax.waxify`Transfer of ${wax.hiveCoins(1)} from ${from}`;   // "Transfer of 1.000 HIVE from alice"
```

- Default renderers (`DefaultFormatters`): assets (`nai` -> `"1.000 HIVE"`), transactions
  (`operations` -> the transaction id), `custom_json` ids `rc` / `community` / `follow` and witness
  props (-> the decoded data). An operation or any other object prints as JSON with these parts
  rendered; `wax.formatter.format(obj)` skips the JSON step (`formatters/base.ts:63-74`).
- `formatNumber(amount, precision?, locales?)` - BigInt-based, locale grouping,
  arbitrary precision. It takes whole coins, like the text from `getAsset`: `precision` pads or cuts
  decimals, `formatNumber("765432123.4567", 3, "en-US")` is `"765,432,123.456"`.
- Extend with `wax.formatter.extend(CustomFormatter, options?)` or, for options alone,
  `wax.formatter.extend({ asset: { displayAsNai: true, appendTokenName: true, formatAmount: true } })`:
  returns a new formatter; options you leave out are at their defaults. The TypeScript type wants all
  three of these in an `asset` group (`formatters/types.ts:21-47`, `:184`); plain JavaScript may give
  one. Other options: `locales` under `asset` (default: the host's), `displayAsId` under
  `transaction`, `createDefaultFormatters` at the top level.
- **No Python equivalent** - Python consumers format assets themselves. Since 2.1.0 the `Asset` of
  `hiveio-api` helps: `str(Asset.from_asset_like(value))` -> `1.001 HIVE`, without digit grouping.

## Rust (since 2.1.0)

Crates `hiveio-wax`, `hiveio-wax-macros` and `hiveio-wax-signers-beekeeper` over the same core (no
2.1.0 on crates.io as of 2026-12-29), with the same builders, conversions and default renderers
(`foundation.hive_satoshis(1500)?`, `foundation.formatter().display(&value)?`), but no deprecated
aliases, no delegable HP, no template tag, and digit separators instead of `locales`. An asset
argument is a `NaiAsset`, not a plain number; the builders, `calculate_account_hp`,
`calculate_witness_votes_hp` and `create_asset_with_required_symbol` also take its JSON text
(`NaiAssetConvertible`, `rust/wax/src/base/models/asset.rs:282-288`;
`rust/wax/src/base/foundation.rs:300-329`,`:422-428`).
