# Wax Part 04 - Assets & Formatters

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`).
**Scope:** how wax represents and builds the three native assets (HIVE / HBD / VESTS),
the asset-math / economics helpers it exposes, and the `waxify` output formatter. The
economic *formulas* themselves (vests<->HP, HBD interest, inflation, ...) are the
hive-core KB's domain (`reference/economics.md`); wax runs the **same C++ core** math,
so this part documents the wax surface and cross-references the formulas rather than
re-deriving them.

Central file: `ts/wasm/lib/detailed/base_api.ts`.

---

## 1. The three native assets and the NAI representation

wax represents every asset as a **`NaiAsset`** (`ts/wasm/lib/detailed/api/types/asset.ts:1-5`):

```ts
interface NaiAsset { amount: string; precision: number; nai: string; }
```

`amount` is a **string** (the integer count of smallest units) - deliberately not a JS
`number`, so large balances survive without floating-point loss. `nai` is the Hive asset
identifier and `precision` the decimal places:

| Asset | `nai` | `precision` | smallest unit |
|-------|-------|-------------|---------------|
| HIVE | `@@000000021` | 3 | 0.001 HIVE |
| HBD | `@@000000013` | 3 | 0.001 HBD |
| VESTS | `@@000000037` | 6 | 0.000001 VESTS |

(The three NAIs are verified present in wax's own tests; the canonical definitions are
in the hive-core KB / `asset_symbol.hpp`.) wax does **not** build assets from TS
constants - the `ASSETS` record (`base_api.ts:45`) is built at construction by calling
`hbdSatoshis(0)` / `hiveSatoshis(0)` / `vestsSatoshis(0)` (`base_api.ts:56-60`), i.e. the
`nai`/`precision` metadata comes from the C++ core at runtime. `EAssetName`
(`base_api.ts:28`) is the `{ HIVE, HBD, VESTS }` enum keying that record. Since 2.1.0 the
error classes have their own table of the three NAIs and symbols, used only to print the assets
in assertion messages (`cxx_exception_data.ts:112-116`,`:138-147`).

---

## 2. Building assets (TypeScript)

Two unit conventions, both producing a `NaiAsset`:

| Builder | Input | Notes |
|---------|-------|-------|
| `hiveSatoshis` / `hbdSatoshis` / `vestsSatoshis(amount)` (`base_api.ts:249-259`) | smallest units (integer) | thin wrappers over the core `cpp_hive` / `cpp_hbd` / `cpp_vests` (`foundation.hpp:114-116`) |
| `hive` / `hbd` / `vests(amount)` (`base_api.ts:237-246`) | smallest units | aliases of the `*Satoshis` form, marked `@deprecated` (`interfaces.ts:806`, `:823`, `:840`) |
| `hiveCoins` / `hbdCoins` / `vestsCoins(amount)` (`base_api.ts:225-234`) | whole coins (decimal) | scales by precision via `naiAssetToLong(amount, precision)` (`base_api.ts:216-223`); for plain decimal values only, see the trap below |

> **Trap:** the `*Coins` builders work on the text that JavaScript prints for the number. Extra
> decimals are cut off, not rounded: `hiveCoins(2.0005)` is 2.000 HIVE, and `hiveCoins(4.35 * 100)`
> is 434.999 HIVE, because that product is 434.99999999999994 in floating point. Numbers that
> JavaScript prints with an exponent (closer to zero than 0.000001, or from 1e21 up) and negative
> numbers with a fraction are not converted correctly. Pass literal amounts only; compute in smallest
> units with `BigInt` and call `*Satoshis`.

`cpp_general_asset(asset_num, amount)` (`foundation.hpp:113`) is the generic builder
beside them: it takes the asset number, and the three do not call it
(`core/foundation.cpp:117-135`). No TypeScript method wraps it, there is only the raw WASM
binding (`ts/wasm/src/wasm_interface.cpp:180`).

### Coercion and validation

- `createAssetWithRequiredSymbol(requiredSymbol, source)` (`base_api.ts:141`) coerces a
  loose input (`TNaiAssetSource`: a `NaiAsset`, or a number, string or bigint in smallest units,
  `interfaces.ts:26-28`) into a `NaiAsset` of the required symbol. Where several symbols are allowed,
  only a `NaiAsset` is accepted (`base_api.ts:145-146`). If already a `NaiAsset` it validates via
  `assertAssetSymbol` (`base_api.ts:128`), which checks `nai` **and** `precision` match
  and throws a `WaxError` otherwise. This is how the operation/economics builders refuse
  a HIVE asset where HBD is required.
- `getAsset(nai)` (`base_api.ts:333`) -> `{ amount, symbol }` via the core
  `cpp_asset_value` / `cpp_asset_symbol` (`foundation.hpp:121-122`) - the inverse, used
  by the formatter.

---

## 3. Asset math / economics helpers

wax surfaces the core economic calculators (each forwards to a `cpp_*` on the shared
`foundation`, which runs hived's own code, so results are identical to hived's; the
exceptions are named below the table):

| wax method (TS) | Core call | hive-core formula |
|-----------------|-----------|-------------------|
| `vestsToHp(vests, totalVestingFundHive, totalVestingShares)` (`base_api.ts:261`) | `cpp_vests_to_hp` | `reference/economics.md` (VESTS<->HP) |
| `hpToVests(hive, ...)` (`base_api.ts:269`) | `cpp_hp_to_vests` | same |
| `hbdToHive(hbd, base, quote)` (`base_api.ts:277`) | `cpp_hbd_to_hive` | price-feed conversion |
| `hiveToHbd(amount, base, quote)` (`base_api.ts:285`) | `cpp_hive_to_hbd` | same |
| `estimateHiveCollateral(...)` (`base_api.ts:151`) | `cpp_estimate_hive_collateral` | collateralized convert |
| `estimateHbdInterest(...)` (`base_api.ts:167`) | `cpp_evaluate_hbd_interest` | HBD savings interest |
| `calculateCurrentManabarValue(...)` (`base_api.ts:432`) | `cpp_calculate_current_manabar_value` | manabar regen |
| `calculateManabarFullRegenerationTime(...)` (`base_api.ts:454`) | `cpp_calculate_manabar_full_regeneration_time` | manabar regen |

Implementation notes worth recording:

- **Two more names for `vestsToHp`**: `calculateAccountHp` and `calculateWitnessVotesHp`
  (`base_api.ts:505-510`, `:560-566`).
- **64-bit splitting for interest.** `estimateHbdInterest` splits the account's
  `savings_hbd_seconds` (a 128-bit-ish accumulator) into hi/lo 64-bit halves
  (`base_api.ts:169-170`) because the WASM boundary passes 64-bit integers; the C++
  side recombines them.
- **The interest is the amount accrued so far**, not what the chain would pay at that moment: the
  core always evaluates it (`core/foundation.cpp:980`), while hived evaluates and pays it only when
  more than 30 days have passed since the last payment
  (`hive:libraries/chain/database.cpp:3578-3580`; `reference/economics.md`, section "HBD Interest").
- **Manabar percent** is computed JS-side from the returned value vs max
  (`calculateManabarPercent`, `base_api.ts:423`), while the actual mana value and
  regeneration time come from C++. A zero maximum never reaches C++: the value is 0 at 100
  percent and the regeneration time is the host's current time
  (`base_api.ts:433-438`, `:455-456`).
- **Regeneration time** is wax's own last step: the core takes the current mana from hived's
  `regenerate_mana` and projects the rest itself (`core/foundation.cpp:816-847`).
- **Delegable HP (since 2.1.0)** is TypeScript arithmetic. `calculateDelegableHp(...)`
  (`base_api.ts:554-558`) returns the HP an account can still delegate; it takes the account
  data, the head block time, the downvote pool percent and the two vesting totals. On a chain
  object `calculateDelegableHpForAccount(account)` (`chain_api.ts:376-389`) reads them through
  the API. The limits are re-implemented in TypeScript, following hived's delegation evaluator
  from HF22 on (`base_api.ts:516-552`; `hive:libraries/chain/hive_evaluator_transfer.cpp:742-790`);
  only the manabar values and VESTS -> HP come from the core. The chain's minimum delegation is
  not applied (see `delegate_vesting_shares_operation` in `reference/operations.md`).

The core also has `cpp_calculate_hp_apr` and `cpp_calculate_inflation_rate_for_block`
(`foundation.hpp:161`,`:214`); these are part of the same economic surface (cross-ref
`reference/economics.md`), with wax's own arithmetic in the core
(`core/foundation.cpp:83-95`, `:868-885`). The first is `calculateHpApr` in TypeScript
(`base_api.ts:568-575`); the second has no TypeScript method, only the raw WASM binding
(`ts/wasm/src/wasm_interface.cpp:215`). Python has `calculate_hp_apr` on the foundation
(`python/wax/wax/_private/base_api.py:283-304`) and both as module functions
(`cpp_python_bridge.pyi:59-71`). The core joins the APR percent and its two decimals without
zero padding, so an APR of 3.05 % is returned as 3.5 (`core/foundation.cpp:879-883`; read in
the code, not run).

The supply is a parameter of `cpp_calculate_hp_apr`. Since HF28 the chain leaves the treasury's HBD
out of the supply it inflates, while the dgpo field `virtual_supply` still counts it
(`reference/economics.md`, section "Inflation"), so an APR computed from that field is somewhat
higher than what the chain pays.

> **Cross-KB note:** because wax computes with hived's own protocol library, a value wax
> computes (e.g. VESTS->HP) should match what the chain would compute for the same dgpo
> inputs. wax is a faithful client mirror, not a re-implementation; the exceptions are the
> interest estimate, the regeneration time, the HP APR, the inflation rate and the delegable HP
> described above.

---

## 4. The `waxify` formatter (TypeScript)

`waxify` turns raw Hive objects (assets, transactions and the payloads listed below) into readable
strings via a **template-literal tag**. An operation, or any other object that no rule matches, is
printed as JSON with the parts that match rendered in it (`formatters/base.ts:29-70`):

- `WaxBaseApi.formatter = WaxFormatter.create(this)` (`base_api.ts:69`); the `waxify`
  getter (`base_api.ts:70-72`) exposes `WaxFormatterBase.waxify(strings, ...args)`
  (`formatters/base.ts:76`), so you write ``wax.waxify`... ${op} ...` `` and embedded
  Hive objects are formatted in place. `format(data)` (`formatters/base.ts:72`) formats
  a single object.

### The matching engine

`WaxFormatter` (`formatters/waxify.ts:21`) holds two rule sets: `matchers` (by property
name, optionally by property value) and `instances` (by `instanceof`). During traversal,
`handleProperty` / `handleInstanceOf` (`waxify.ts:152-191`) pick the format function for
each property. Rules are registered with the `@WaxFormattable({ matchProperty, matchValue,
... })` decorator (reflect-metadata).

### Default formatters

`WaxFormatter.create` installs `DefaultFormatters` when `options.createDefaultFormatters`
is set (`waxify.ts:35-36`). They cover (`formatters/default_formatters.ts`):

| Match | Renders |
|-------|---------|
| `matchProperty: "nai"` (`:28-30`) | a `NaiAsset` -> via `formatNai` (`:13-25`): `getAsset` then `formatNumber`, e.g. `"1.000 HIVE"` |
| `matchProperty: "operations"` (`:33-46`) | a transaction -> its id (HF26 form; option `transaction.displayAsId`, on by default) |
| `matchProperty: "id", matchValue: "rc"` (`:48`) | RC `custom_json` |
| `matchProperty: "id", matchValue: "community"` (`:68`) | community `custom_json` |
| `matchProperty: "id", matchValue: "follow"` (`:96`) | follow `custom_json` |
| `matchProperty: "props"` (`:117`) | witness props |

`formatNai` honors the options under `asset` (a top-level `displayAsNai` is ignored,
`formatters/base.ts:19-25`): `displayAsNai` (return the raw `NaiAsset`), `formatAmount`
(run `formatNumber`), `appendTokenName` (`"<amount> <symbol>"`), and `locales`.

### Number formatting

`formatNumber(amount, precision?, locales?)` (`waxify.ts:60-85`) is BigInt-based and
locale-aware: it groups the integer part with `Intl.NumberFormat` and appends the fraction, which
`precision` cuts or pads. The amount is in whole coins, like the text from `getAsset`: it does not
scale smallest units, so `formatNumber("1000", 3, "en-US")` is `1,000.000`, not `1.000`. The code
comments give three reasons for not using `Intl.NumberFormat` alone (`waxify.ts:59`,`:69`): it
takes no dynamic precision, SMTs could have more than 20 decimals (hived allows at most 12,
`hive:libraries/protocol/include/hive/protocol/asset_symbol.hpp:55`), and amounts can exceed
`MAX_SAFE_INTEGER`.

### Extending

`extend(CustomFormatter | options, options?)` (`waxify.ts:87-147`) clones the current
matcher/instance set and merges a decorated custom-formatter class, returning a new
immutable `WaxFormatter`. This is how an app adds rendering for its own `custom_json`
ids or operation types. The options are not taken over: those you do not pass are at their defaults
in the new formatter (`formatters/base.ts:19-25`).

---

## 5. Python parallel

The asset/economics surface exists in Python (same C++ core), except `getAsset`, the delegable
HP helper of section 3, the two manabar methods that take an account name
(`calculateCurrentManabarValueForAccount` and `calculateManabarFullRegenerationTimeForAccount`,
`chain_api.ts:355-374`) and a public `ASSETS` record; the formatter does not.

| Capability | TypeScript | Python |
|------------|------------|--------|
| Build asset | `wax.hiveCoins(1.5)` for whole coins, `wax.hiveSatoshis(1500)` for smallest units (`base_api.ts:225-259`) | on a foundation or chain object the properties `hive` / `hbd` / `vests` return an `AssetFactory` (`_private/base_api.py:145-155`; `interfaces.py:382-392`): `chain.hive.coins(1.5)` for whole coins (extra decimals are cut off here too, `python/wax/wax/_private/converters/decimal_converter.py:53-56`), `chain.hive.satoshis(1500)` for smallest units; the module function `wax.hive(amount)` is the core builder, in smallest units (`cpp_python_bridge.pyi:43-45`) |
| Generic | `cpp_general_asset` (raw WASM binding) | `general_asset(asset_num, amount)` (`cpp_python_bridge.pyi:42`) |
| Conversions | `vestsToHp` / `hbdToHive` / ... | methods `vests_to_hp` / `hbd_to_hive` / `hive_to_hbd` (`_private/base_api.py:157-203`); module functions `calculate_vests_to_hp` / `calculate_hbd_to_hive` / `calculate_hive_to_hbd` / `calculate_hp_to_vests` (`cpp_python_bridge.pyi:47-58`), the last one without a method |
| Asset argument | a `NaiAsset` with matching `nai` and `precision`, or a number / string / bigint in smallest units (section 2) | since 2.1.0 a protobuf asset, the `Asset` of `hiveio-api`, the NAI form as a dict or JSON text, or the legacy text `"1.000 HIVE"`; an asset of another kind raises `CannotCreateAssetError`, and so does a dict or JSON text with a wrong precision (`python/wax/wax/_private/models/asset.py:99-154`); the recurrent transfer and proposal builders raise `UnexpectedAssetTypeError` for another kind (`python/wax/wax/complex_operations/recurrent_transfer.py:63-66`, `python/wax/wax/complex_operations/update_proposal_operation.py:68-80`). At 2.0.2 only the protobuf, dict and JSON forms, and an `AssertionError` for a protobuf asset of another kind |
| Asset value type | `NaiAsset` (`{amount,precision,nai}`) | `NaiAsset`, an alias of the protobuf `asset` message, for the methods (`python/wax/wax/models/asset.py:14`); `python_json_asset` only for the module functions (`python/wax/wax/wax_result.py:36-39`) |
| `waxify` formatter | **yes** (`formatters/`) | **no equivalent** |

So the Python package has no output formatter; Python consumers format assets themselves. Since
2.1.0 wax pins `hiveio-api` (`python/wax/pyproject.toml:47`), whose `Asset` gives the legacy
text without digit grouping: `str(Asset.from_asset_like(value))` is `1.001 HIVE` for 1001
smallest units of HIVE. The same class checks the precision of the NAI form
(`hive:libraries/plugins/apis/api_generation/python_api_package/hiveio_api_template/fields/public/_assets.py:339-370`, `:554-556`, `:270-286`).

**Rust (since 2.1.0).** The repository also has a Rust binding over the same core, the crates
`hiveio-wax`, `hiveio-wax-macros` and `hiveio-wax-signers-beekeeper` (no 2.1.0 on crates.io yet;
part 01, section 1), with the same builders, conversions and default
formatting rules (`foundation.formatter().display(&value)`,
`rust/wax/src/base/formatters/formatter.rs:121-143`). Where it differs: there are no `hive` /
`hbd` / `vests` aliases, only `hive_coins` / `hive_satoshis` and so on
(`rust/wax/src/base/foundation.rs:164-213`); an asset argument is a `NaiAsset`, not a plain number, and only the
builders, `calculate_account_hp`, `calculate_witness_votes_hp` and `create_asset_with_required_symbol` also
take its JSON text (`NaiAssetConvertible`, `rust/wax/src/base/models/asset.rs:282-288`;
`rust/wax/src/base/foundation.rs:300-329`, `rust/wax/src/base/foundation.rs:422-428`); `general_asset` and
`calculate_inflation_rate_for_block` are public methods
(`rust/wax/src/base/foundation.rs:220-229`,`:412-419`); `create_asset_with_required_symbol` compares only
the NAI and leaves the precision to the core (`rust/wax/src/base/models/asset.rs:118-129`,
`core/foundation.cpp:97-110`); the formatter takes digit separators instead of `locales`
(`rust/wax/src/base/formatters/options.rs:50-60`) and has no template tag; and the delegable HP
helper is missing.

---

## 6. Notable findings

1. **`NaiAsset.amount` is a string, not a number** (`asset.ts:2`) - precision-safe by
   design; the formatter takes the core's decimal text of it (`getAsset`) and parses the
   integer part as `BigInt` (`waxify.ts:71`). Treating it as a JS number elsewhere is
   a bug risk.
2. **Asset metadata is sourced from C++ at runtime**, not hardcoded in TS - `ASSETS` is
   built from `cpp_*` calls at construction (`base_api.ts:56-60`), so symbol/precision
   always match the linked core. The one exception since 2.1.0 is the table that the assertion
   messages use (section 1).
3. **wax's economics are the chain's economics.** Every conversion forwards to a `cpp_*`
   wrapper over hived's own code; wax does not approximate. Cross-ref `reference/economics.md`
   for the formulas rather than reading them out of wax. What wax computes itself is named in
   section 3, since 2.1.0 also the delegable HP.
4. **`waxify` is TS-only** and decorator-driven; it ships default renderers for assets,
   transactions (as their id), witness props and the rc/community/follow `custom_json` ids,
   and is extensible per app. The Rust binding (since 2.1.0) has a formatter with the same
   default rules but no template tag (section 5).
5. **Symbol validation is strict** - `createAssetWithRequiredSymbol` rejects a wrong-NAI
   or wrong-precision asset (`base_api.ts:128-137`), so builders fail fast rather than
   emitting a malformed operation. This is the TypeScript rule; section 5 has the Python and
   Rust ones.

---

## 7. Code References

| Topic | File:line |
|-------|-----------|
| NaiAsset type | `ts/wasm/lib/detailed/api/types/asset.ts:1-5` |
| EAssetName / ASSETS record | `base_api.ts:28`, `:45`, `:56-60` |
| Asset builders (satoshis / coins / aliases) | `base_api.ts:225-259` |
| Core asset builders | `core/foundation.hpp:113-116` |
| createAssetWithRequiredSymbol / assertAssetSymbol | `base_api.ts:141`, `:128` |
| getAsset (value/symbol) | `base_api.ts:333`; `foundation.hpp:121-122` |
| Conversions (vests/hp, hbd/hive) | `base_api.ts:261-291`; `foundation.hpp:172-205` |
| Collateral / interest | `base_api.ts:151`, `:167`; `foundation.hpp:225`,`:239` |
| Manabar | `base_api.ts:423-460`; `foundation.hpp:144-145` |
| Delegable HP (since 2.1.0) | `base_api.ts:516-558`; `chain_api.ts:376-389` |
| HP APR / inflation rate | `base_api.ts:568-575`; `foundation.hpp:161`,`:214`; `core/foundation.cpp:83-95`,`:868-885`,`:951-957` |
| WaxFormatter + matching | `ts/wasm/lib/detailed/formatters/waxify.ts:21`,`:152-191` |
| formatNumber | `formatters/waxify.ts:60-85` |
| waxify tag / format | `formatters/base.ts:76`,`:72` |
| Default formatters | `formatters/default_formatters.ts:10`,`:13-30`,`:33-117` |
| extend | `formatters/waxify.ts:87-147` |
| Python assets / conversions | `python/wax/wax/_private/base_api.py:145-203`; `cpp_python_bridge.pyi:42-58` |
| Python asset arguments (since 2.1.0) | `python/wax/wax/_private/models/asset.py:99-154` |
| Rust assets / formatter (since 2.1.0) | `rust/wax/src/base/foundation.rs:98-108`,`:164-428`; `rust/wax/src/base/models/asset.rs:118-129`; `rust/wax/src/base/formatters/formatter.rs:43-163` |

---

## 8. Open Questions (for later parts / zoom)

- **`getAsset` legacy-string output.** Whether wax can emit the legacy `"1.000 HIVE"`
  asset string (vs the NAI object) on the serialization path is a part-03/06 cross-check.
- **Formatter traversal depth.** How `waxify` recurses into nested operations/extensions
  (and interacts with the binary-view metadata) is unexplored.
