# Findings: Hardfork History — Evolution of Consensus Rules

## Summary

The hived 1.28.11 code defines **29 hardforks** from genesis; **28** of them can activate on mainnet, because HF29, defined since 1.28.8, is inactive on mainnet: only testnet and mirrornet builds register it (see HF29 below). Hardforks 1-22 are pre-fork (inherited from Steem, major version 0); hardfork 23 is the chain-split that created Hive (still version 0.23 - the major version bump to 1.x came at HF24); hardforks 24-29 are Hive-native (major version 1). Activation is **time-based**: hardforks 1-5 activate purely when the head block time passes a fixed timestamp (the time-only loop runs while `last_hardfork < HIVE_HARDFORK_0_5__54`, i.e. up to and including HF5, `database_hardfork.cpp:139-147`), while hardforks 6+ additionally require a **17-of-21 witness supermajority** signalling the same version+time (`HIVE_HARDFORK_REQUIRED_WITNESSES`, `protocol/config.hpp:227`). Each hardfork is defined in a `.hf` file under `libraries/protocol/hardfork.d/`, applied via `database::apply_hardfork()` (`database_hardfork.cpp:184`) with optional one-time state migrations, and gated throughout the codebase via `has_hardfork()` checks.

Two facts are central to understanding this part, and resolve most of the original open questions:

1. **The live consensus engine never consults block numbers.** `process_hardforks()` (`database_hardfork.cpp:120`) activates a hardfork when `next_hardfork_time <= head_block_time()` and the voted `next_hardfork` version exceeds the current one. The `HIVE_HARDFORK_*_BLOCK` constants in `hardfork_block.hpp` are **not referenced anywhere in `libraries/chain`** - they are consumed only by the offline `blockchain_converter` tool, which replays an existing block_log to generate a mirrornet (it is built only with `HIVE_CONVERTER_BUILD`, `programs/blockchain_converter/CMakeLists.txt:1-19`) and therefore decides hardfork state by block height rather than by block time and votes.

2. **HF28's activation time is a runtime value, not a compile-time constant.** `HIVE_HARDFORK_1_28_TIME` expands to `next_hf_time()` (`database.cpp:67`), which returns `1763557200` (2025-11-19 13:00:00 UTC) on mainnet but can be overridden by the `HIVE_HF28_TIME` environment variable.

The most consequential hardforks: **HF23** (the Steem->Hive fork) cleared the accounts of a fixed list (Steemit accounts, Tron puppets and accounts that voted for at least two sockpuppets, `0_22.hf:23`, `:38`, `:57`) and is the only hardfork **force-activated without a witness majority**; **HF20** introduced the Resource Credits system (largest feature addition and biggest one-time migration); **HF24** established Hive's identity (chain ID, treasury rename, account restoration); **HF28** is the most recent hardfork active on mainnet, while HF29 is defined in code since 1.28.8 but inactive on mainnet (see HF29 below).

**Software version vs. hardfork (1.28.11).** The mainnet `HIVE_BLOCKCHAIN_VERSION` is a *software* release identifier, distinct from the consensus hardfork version. It moved 1.28.7 -> 1.28.8 and then 1.28.8 -> 1.28.10 (`protocol/config.hpp:139`, mainnet branch), each time with **no new mainnet hardfork**; release 1.28.11 keeps `version(1, 28, 10)`, so a 1.28.11 mainnet node reports 1.28.10. The testnet and mirrornet branches moved 1.28.6 -> 1.29.0 at 1.28.8 and are 1.29.0 at 1.28.11 (`protocol/config.hpp:69`, `protocol/config.hpp:134`) because those builds register HF29 (see HF29 below). The latest consensus hardfork active on mainnet remains HF28. Because activation is time+vote gated and `process_hardforks()` never consults the software version (`database_hardfork.cpp:120-150`), bumping it cannot by itself activate a hardfork.

## Hardfork System Architecture

### How Hardforks Are Defined

Each hardfork lives in a `.hf` file in `libraries/protocol/hardfork.d/`:
- **Naming convention**: `{major}_{minor}.hf` (e.g., `0_17.hf`, `1_24.hf`)
- **Preamble**: `0-preamble.hf` defines `HIVE_NUM_HARDFORKS`: since 1.28.8 `29` in builds with `USE_ALTERNATE_CHAIN_ID` (testnet and mirrornet) and `28` in mainnet builds (`0-preamble.hf:15-20`); at 1.28.7 it was `28` in both
- Files are concatenated into the generated `hardfork.hpp` at build time (the generated file carries an "automatically generated … modify the .hf files in hardfork.d instead" banner)

Each `.hf` file defines (e.g. `1_28.hf`):
```cpp
#define HIVE_HARDFORK_X_Y  <sequential_id>          // e.g., 28
#define HIVE_HARDFORK_X_Y_TIME  <unix_timestamp or fn>  // activation time
#define HIVE_HARDFORK_X_Y_VERSION hardfork_version(X, Y)
// Optional: sub-feature aliases (two styles, see below)
```

**Sub-feature aliases come in two styles**, both expanding to the parent hardfork number so that `has_hardfork()` can document *which specific fix* a code path implements:
- **Numbered (pre-fork, HF1–22)**: `HIVE_HARDFORK_0_X__NNN`, where `NNN` is the original GitHub issue number — e.g. `HIVE_HARDFORK_0_20__1449` (`0_20.hf:31`). Note the **double underscore**. HF23 (the chain-split) has no sub-feature aliases.
- **Named (Hive-native, HF24-29)**: `HIVE_HARDFORK_1_X_FEATURE_NAME` with a descriptive name - e.g. `HIVE_HARDFORK_1_27_FIX_TIMESHARE_WITNESS_SCHEDULING` (`1_27.hf:13`), `HIVE_HARDFORK_1_28_STABLE_VOTE` (`1_28.hf:19`). Note the **single underscore** before the name. A naive grep for `__` misses these, and also the two named aliases of pre-fork hardforks: `HIVE_HARDFORK_0_7_FIRST_CASHOUT_TIME` (`0_7.hf:4`) and `HIVE_HARDFORK_0_21_PROPOSALS` (`0_21.hf:3`).

**Testnet support**: Times are wrapped in `USE_ALTERNATE_CHAIN_ID` guards so a testnet can override the activation timestamp via `testnet_blockchain_configuration::configuration_data.get_hf_time(...)`.

### How Hardforks Activate (live consensus)

**Source**: `database::process_hardforks()` (`database_hardfork.cpp:120-150`); witness voting in `witness_schedule.cpp:328-457` (since 1.28.10 also `tally_witness_versions()`, `:46-85`).

The switch from time-only to vote-based activation is itself gated on the `HIVE_HARDFORK_0_5__54` sub-feature:

**Pre-HF5 (time only)** — `database_hardfork.cpp:139-147`:
```
while last_hardfork < HIVE_NUM_HARDFORKS
  AND _hardfork_versions.times[last_hardfork + 1] <= head_block_time()
  AND last_hardfork < HIVE_HARDFORK_0_5__54
  -> apply_hardfork(last_hardfork + 1)
```

**Post-HF5 (witness vote + time)** — `database_hardfork.cpp:127-138`:
```
while _hardfork_versions.versions[last_hardfork] < next_hardfork
  AND next_hardfork_time <= head_block_time()
  -> apply_hardfork(last_hardfork + 1)
```
Here `next_hardfork`/`next_hardfork_time` are set by the witness-vote tally, not by `process_hardforks` itself. Note the loop compares **versions** and gates on **time** — no block height is involved.

The voting tally runs during witness-schedule updates (`witness_schedule.cpp:330-457`). Since 1.28.10, rounds whose head block time is at or after 2026-11-12T00:00:00Z (`canonical_version_tally_time()`, `witness_schedule.cpp:36-43`, compared at `:335`; from time 0 in builds with `IS_TEST_NET`) take the steps below in `tally_witness_versions()` (`:46-85`), whose result is applied at `:381-409`; rounds before that time are tallied by the code at `:350-359` and `:410-456`:
1. For each scheduled witness, count its `running_version` and its `(hardfork_version_vote, hardfork_time_vote)` tuple (`witness_schedule.cpp:341-348`, `:50-55`).
2. The highest version reached by >= `hardfork_required_witnesses`, counting the witnesses on newer versions too, becomes `majority_version` (`witness_schedule.cpp:59-71`, `:385-386`), stored in the witness schedule (`:499`). Since 1.28.10 `majority_version` is also an input of `remove_proposal`'s checks (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet), `VALIDATE_ALL_PROPOSAL_IDS`).
3. If any `(version, time)` tuple has >= `hardfork_required_witnesses` votes, set `next_hardfork`/`next_hardfork_time` to it (`witness_schedule.cpp:73-82`, `:388-400`).
4. If no tuple still holds a supermajority, **reset** `next_hardfork = current_hardfork_version` (`witness_schedule.cpp:401-408`) - a pending hardfork is cancelled if witnesses drop below threshold.

`HIVE_HARDFORK_REQUIRED_WITNESSES = 17` (`config.hpp:227`), commented as "17 of the 21 dpos witnesses (20 elected and 1 virtual time) … guarantees 75% participation on all subsequent rounds."

**Special case — HF23 forced activation** (`witness_schedule.cpp:367-379`):
```cpp
if( hpo.current_hardfork_version == HIVE_HARDFORK_0_22_VERSION )
{
  if( hpo.next_hardfork != HIVE_HARDFORK_0_23_VERSION )
  {
    ilog("Forcing HF23 without need to have witness majority version");
    _hpo.next_hardfork = HIVE_HARDFORK_0_23_VERSION;
    _hpo.next_hardfork_time = fc::time_point_sec(HIVE_HARDFORK_0_23_TIME);
  }
}
else { /* normal vote tally */ }
```
This `if`/`else` is **exclusive**: once a node's current version is exactly `0.22`, the entire normal vote-tally branch is skipped and HF23 is the unconditional next hardfork. After HF23 applies (current becomes `0.23`), the `else` branch resumes and normal witness voting governs all subsequent hardforks. This is the only place witness consent is bypassed.

### How the blockchain_converter determines hardforks (offline tool)

**Source**: `programs/blockchain_converter/converter.cpp:276-305` and `programs/blockchain_converter/converter.cpp:580-596`.

This is where `HIVE_HARDFORK_*_BLOCK` is actually used. The converter rewrites an existing block_log (or, with the `node_based_conversion` plugin, blocks fetched from remote nodes, `programs/blockchain_converter/README.md:28-33`) into mirrornet form; it does not use the hardfork times or live witness votes, so it maps **block height -> hardfork state**. It builds a compile-time array from the block constants via Boost preprocessor expansion (`converter.cpp:290-305`):
```cpp
const std::array< uint32_t, HIVE_NUM_HARDFORKS + 1 > blockchain_converter::hardfork_blocks = {
  /* HIVE_HARDFORK_0_1_BLOCK, ... , HIVE_HARDFORK_1_29_BLOCK, */
  static_cast< uint32_t >(-1) // default for hardforks beyond those defined
};
```
and decides hardfork state by height (`converter.cpp:590-596`):
```cpp
bool blockchain_converter::has_hardfork( uint32_t hf, uint32_t block_num ) {
  if( hf > HIVE_NUM_HARDFORKS ) hf = HIVE_NUM_HARDFORKS + 1;
  return block_num > hardfork_blocks.at(hf - 1);
}
```
The trailing `2^32 - 1` default means any hardfork index beyond those defined "never activates" during conversion. The constants are split into two "chains" - major-0 hardforks 1-23 and major-1 hardforks 24-`HIVE_NUM_HARDFORKS` (`converter.cpp:279-287`).

**Implication**: the value `HIVE_HARDFORK_1_28_BLOCK = 101319928` (`hardfork_block.hpp:30`) is the converter's threshold for treating HF28 as active during a replay/conversion. Since 1.28.8 the `_BLOCK` constants of hardforks 1-28 all record the actual mainnet block at which each activated; at 1.28.7 HF28's value was `100000000`, a round number set before the fact (corrected by commit `3e72e1bf1`, "fix HF28 activation block and add future activation block for HF29 for mirrornet"). `HIVE_HARDFORK_1_29_BLOCK = 150000000` (`hardfork_block.hpp:31`) is not a mainnet activation block: the converter treats blocks above it as HF29 blocks of a converted chain (`converter.cpp:590-596`); it is the HF29 entry of the table above, which runs to `HIVE_NUM_HARDFORKS`, i.e. 29 in the converter's mirrornet builds (`0-preamble.hf:15-20`). None of these constants affect live activation.

### The HF28 activation time and `next_hf_time()`

**Source**: `database.cpp:67-86`, `1_28.hf:4-10`.

`1_28.hf` declares `long next_hf_time();` and defines `HIVE_HARDFORK_1_28_TIME` as `next_hf_time()` on mainnet (or the testnet-config override under `USE_ALTERNATE_CHAIN_ID`). The function:
```cpp
long next_hf_time() {
  long hfTime =
#ifdef IS_TEST_NET
    1675818000; // Wednesday, February 8, 2023 1:00:00 AM
#else
    1763557200; // Wed Nov 19 2025 13:00:00 GMT+0000
#endif
  const char* value = getenv("HIVE_HF28_TIME");
  if (value) { hfTime = atol(value); /* logged */ }
  return hfTime;
}
```
`init_hardforks()` reads this into `_hardfork_versions.times[HIVE_HARDFORK_1_28]` (`database_hardfork.cpp:111`). This is why HF28 uses a *function* rather than a literal: it lets operators/tests override the activation time at runtime via the `HIVE_HF28_TIME` environment variable without recompiling. (The inline comment "Saturday, February 8, 2025…" at `1_28.hf:10` is stale; the actual values are in `next_hf_time()`.)

### Hardfork State Tracking

**Source**: `libraries/chain/include/hive/chain/detail/state/hardfork_property_object.hpp` (since 1.28.8 the only header of the object; at 1.28.7 a top-level `hive/chain/hardfork_property_object.hpp` was a one-line include of this `detail/state/` file).

The `hardfork_property_object` (singleton) stores:

| Field | Type | Purpose |
|-------|------|---------|
| `processed_hardforks` | `t_vector<time_point_sec>` | Timestamp of each applied hardfork (index = HF number); seeded with `genesis_time` at construction (`hardfork_property_object.hpp:23`) |
| `last_hardfork` | `uint32_t` | Current hardfork number |
| `current_hardfork_version` | `hardfork_version` | Current version (major.minor) |
| `next_hardfork` | `hardfork_version` | Next scheduled hardfork version |
| `next_hardfork_time` | `time_point_sec` | When the next hardfork activates |
| `h23_balances` | `t_flat_map<account_name_type, hf23_item>` | Balances cleared at HF23, kept for HF24 restoration (`hardfork_property_object.hpp:36`) |

- **`has_hardfork(n)`** = `processed_hardforks.size() > n` (`database_hardfork.cpp:152-155`).
- **`get_hardfork()`** = `processed_hardforks.size() - 1` (`database_hardfork.cpp:157-160`).
- **`apply_hardfork()`** appends to `processed_hardforks`, bumps `last_hardfork`, and asserts strict in-order application (`database_hardfork.cpp:533-541`).
- **`set_hardfork()`** (`database_hardfork.cpp:162-182`) is the testnet/debug path: for HF1-HF5 (`i <= HIVE_HARDFORK_0_5__54`) it backdates `_hardfork_versions.times[i]`, for HF6+ it forces `next_hardfork`/`next_hardfork_time`, optionally applying immediately.

The object is `FC_REFLECT`-ed including `h23_balances` (`hardfork_property_object.hpp:53-55`), so the field is part of the object's reflected (binary and JSON) serialization; shared memory holds the object itself, not a serialized form.

### Version System and the major-0/1 equivalence

**Source**: `libraries/protocol/include/hive/protocol/version.hpp`.

`version` packs major.hardfork.release into a `uint32_t`: bits 31–24 major, 23–16 hardfork, 15–0 release (`:30-34`). `hardfork_version` zeroes the release (`v_num & 0xFFFF0000`, `:83`).

The comparison operators funnel through `version::_operator<op>(val, val_call)` (`:48-75`), which contains a special rule for the HF24 major-version bump so that nodes near the cutover don't reject each other (`:52-61`):
```cpp
auto _val = ( val & 0xFF000000 ) >> 24;          // operand's major
if( major_v() == 0 && _val == 1 )  val &= 0x00FFFFFF;   // branch A
else if( major_v() == 1 && _val == 0 ) val &= 0x01FFFFFF; // branch B
```

**This equivalence is non-commutative**, and the exact bit math matters:
- **Branch A** (`this` major 0, operand major 1): `val &= 0x00FFFFFF` clears the operand's major byte to `0x00`. Both sides are now major-0 → `version(0,N) == version(1,N)` is **true**.
- **Branch B** (`this` major 1, operand major 0): `val &= 0x01FFFFFF`. The operand's major byte is already `0x00`, and `0x00 & 0x01 == 0x00`, so the mask is **inert** — the operand stays major-0 while `this` stays major-1. Hence `version(1,N) == version(0,N)` is **false**, and a major-1 version always compares **strictly greater** than the same-numbered major-0 version. (To make them equal, branch B would have needed `val |= 0x01000000`, not `&=`.)

**Consumer**: the per-block assertion `witness.running_version >= current_hardfork_version` at `database.cpp:2542-2549` (active after HF5) can see a cross-major comparison. There `this` is the witness's reported `running_version`:
- A witness reporting a major-0 `running_version` against a post-HF24 major-1 `current_hardfork_version` hits branch A → the major byte is neutralized and the comparison is decided on the hardfork number alone (the intended "don't reject during cutover" behavior).
- The symmetric case (major-1 running version vs a still-major-0 current version) hits branch B → `1.x` compares strictly greater than `0.y` → the `>=` assertion passes anyway.

Both directions yield "do not reject," so the inert branch B does not cause spurious block rejection at the HF24 boundary; the non-commutativity is a latent implementation quirk rather than an observable fault here.

### TIME vs ACTUAL_TIME

Three hardforks define an `ACTUAL_TIME` in addition to the scheduled `TIME`. The shared comment (`0_20.hf:4-18`, `1_24.hf:4-15`) explains: `TIME` is the *earliest* a hardfork was allowed (set in advance), while `ACTUAL_TIME` is the timestamp of the block where it *actually* took effect (knowable only after the fact, valid for mainnet only).

| HF | TIME | ACTUAL_TIME | Used? |
|----|------|-------------|-------|
| 19 | `1497970800` (2017-06-20 15:00:00) | `1497970809` (2017-06-20 15:00:**09**) | Yes — `HIVE_HF_19_SQRT_PRE_CALC = ACTUAL_TIME - HIVE_CASHOUT_WINDOW_SECONDS` (`0_19.hf:23-24`), consumed in the curation curve selection at `hive_evaluator_social.cpp:524` |
| 20 | `1537887600` (2018-09-25 15:00:00) | `1537887600` (identical) | **No** — `HIVE_HARDFORK_0_20_ACTUAL_TIME` is defined (`0_20.hf:25-28`) but is **not referenced in any `.cpp`/`.hpp`**; vestigial |
| 24 | `1601992800` (2020-10-06 14:00:00) | `1602703884` (2020-10-14 19:31:24) | Yes — selects the transaction signature-validation epoch at `full_transaction.cpp:558` |

Why `ACTUAL_TIME` is needed for HF24 (and was for HF20): transaction signature-validation rules are chosen by the timestamp of the block that contains the transaction (`full_transaction.cpp:132-137`; a transaction not yet in a block gets the rules for new transactions, `:139-140`), **before** block application, where `has_hardfork()` state isn't available. `get_transaction_signature_validation_rules_at_time()` (`full_transaction.cpp:548-562`) returns, in mainnet builds, `post_hf_1_24_rules` when `time > HIVE_HARDFORK_1_24_ACTUAL_TIME`, else `pre_hf_1_24_rules`; testnet and mirrornet builds always get `pre_hf_1_24_rules` (`:550-555`). Using the scheduled `TIME` (Oct 6) instead of the real `ACTUAL_TIME` (Oct 14) would misvalidate every transaction in the 8-day gap during replay. At 1.28.11 all pre-1.24 signature behavior (including HF20's) is folded into the single `pre_hf_1_24_rules` object, which is why HF20's own `ACTUAL_TIME` is not wired in.

## Current State

- **Highest hardfork defined**: HF29 (`hardfork.d/1_29.hf:2`), defined in code since 1.28.8 and inactive on mainnet: only builds with `USE_ALTERNATE_CHAIN_ID` (testnet, mirrornet) set `HIVE_NUM_HARDFORKS = 29` and register it, mainnet builds keep `HIVE_NUM_HARDFORKS = 28` (`0-preamble.hf:15-20`, `database_hardfork.cpp:113-117`; see HF29 below).
- **Highest hardfork activatable on mainnet**: HF28.
- **Blockchain version (1.28.11)**: `HIVE_BLOCKCHAIN_VERSION` 1.28.10 in mainnet builds, so a 1.28.11 mainnet node reports 1.28.10, and 1.29.0 in testnet and mirrornet builds (`protocol/config.hpp:139`, `protocol/config.hpp:69`, `protocol/config.hpp:134`).
- **HF28 activation time (code-defined)**: `next_hf_time()` = `1763557200` (2025-11-19 13:00:00 UTC) on mainnet, `1675818000` on testnet, overridable via `HIVE_HF28_TIME` (`database.cpp:67-86`). Activation additionally requires the post-HF5 witness supermajority (`process_hardforks`, `database_hardfork.cpp:120`).
- **HF28 block constant**: `HIVE_HARDFORK_1_28_BLOCK = 101319928` (`hardfork_block.hpp:30`). Since 1.28.8 it records the actual activation block, like the HF1-27 constants (at 1.28.7 it was the pre-chosen round number 100000000), and it is consumed **only by the `blockchain_converter`** (`converter.cpp:302`), never by live consensus.
- **HF29 block constant**: `HIVE_HARDFORK_1_29_BLOCK = 150000000` (`hardfork_block.hpp:31`), the converter's HF29 threshold for converted (mirrornet) chains (`converter.cpp:590-596`), not a mainnet activation block.

## Hardfork Reference

### HF1 — Vesting Share Split
- **Block**: 905,693 — **Time**: 2016-04-25 17:30:00 UTC — **Version**: 0.1
- **One-time migration**: `perform_vesting_share_split(1000000)` (`database_hardfork.cpp:195-197`) — multiplied all VESTS amounts by 1,000,000
- **Conditional behavior**: permlink validation introduced (`validate_permlink_0_1`); curation weight calculation changed
- **Note**: introduced a rounding issue in power downs that persisted until HF28 fixed it (see HF28)

### HF2 — Witness Vote Retally
- **Block**: 934,585 — **Time**: 2016-04-26 18:00:00 UTC — **Version**: 0.2
- **One-time migration**: `retally_witness_votes()` (`database_hardfork.cpp:198-200`)
- **Conditional behavior**: max witness votes enforced; proxied witness vote adjustments; virtual schedule lap length change

### HF3 — Witness Vote Adjustment
- **Block**: 953,363 — **Time**: 2016-04-27 13:00:00 UTC — **Version**: 0.3
- **One-time migration**: `retally_witness_votes()` (`database_hardfork.cpp:201-203`)
- **Conditional behavior**: direct witness vote adjustment (vs proxied in HF2)

### HF4 — Virtual Schedule Fix
- **Block**: 1,041,497 - **Time**: 2016-04-30 15:00:00 UTC (`1462028400`, `0_4.hf:6`) - **Version**: 0.4
- **One-time migration**: `reset_virtual_schedule_time(*this)` (`database_hardfork.cpp:204-206`)
- **Conditional behavior**: virtual scheduled time overflow protection (clamped to `fc::uint128_max_value()`)

### HF5 — Witness Hardfork Voting
- **Block**: 1,934,236 — **Time**: 2016-05-31 17:00:00 UTC (`1464714000`) — **Version**: 0.5
- **One-time migration**: None (`database_hardfork.cpp:207-208`)
- **Key change**: **Introduced witness-based hardfork activation.** The `HIVE_HARDFORK_0_5__54` sub-feature is the literal gate that flips both `process_hardforks` (`database_hardfork.cpp:127` vs `:143`) and the witness-schedule tally (`witness_schedule.cpp:330`) from time-only to vote+time.
- **Sub-features (6)**: `__22, __54, __55, __56, __59, __62` (`0_5.hf:3-8`)

### HF6 — Reverse Auction & Rate Limiting
- **Block**: 2,790,882 — **Time**: 2016-06-30 14:00:00 UTC — **Version**: 0.6
- **One-time migration**: `retally_witness_vote_counts()` (`database_hardfork.cpp:209-211`)
- **Key changes**: reverse auction mechanism; posting intervals (before HF6 one post of any kind per 60 seconds; from HF6 the 1.28.11 code applies a root post every 5 minutes and a reply every 3 seconds, rules its comment dates to HF20 `__2019`, the earlier HF6 and HF12 rules having been stricter; `__113`, `hive_evaluator_social.cpp:203-214`; Part 04, section comment_evaluator); a vote edit that keeps the same weight is rejected (`__112`, `hive_evaluator_social.cpp:573-574`); order ID full 32-bit range
- **Sub-features (9)**: `#74, #78, #80, #101, #104, #112, #113, #114, #127`

### HF7 — Cashout Time & Upvote Lockout
- **Block**: 2,889,019 — **Time**: 2016-07-04 00:00:00 UTC — **Version**: 0.7
- **One-time migration**: None (`database_hardfork.cpp:212-213`)
- **Conditional behavior**: first payouts (no comment cashout before HF7, gated by the named alias `HIVE_HARDFORK_0_7_FIRST_CASHOUT_TIME`, `database_comment.cpp:400-401`); upvote lockout of 1 minute before payout (until HF17), gated by the bare `HIVE_HARDFORK_0_7` in the pre-HF20 vote evaluator, for a vote that raises the voter's rshares on the comment (`hive_evaluator_social.cpp:384-390`); since HF20 there is no lockout; instead a vote's rshares scale down over the last 12 hours before payout (`hive_evaluator_social.cpp:711-716`) and votes at or after the cashout time are rejected (`:628`) (Part 04, section vote_evaluator). The numbered alias `HIVE_HARDFORK_0_7__117` has no consumer.

### HF8 — Vote Count Retally
- **Block**: 2,889,959 — **Time**: 2016-07-04 01:00:00 UTC (1 hour after HF7) — **Version**: 0.8
- **One-time migration**: `retally_witness_vote_counts(true)`: with `force` set it recounts `witnesses_voted_for` of every account from the witness-vote index, not only of accounts with a proxy (`database_hardfork.cpp:214-216`, `database_witness.cpp:174-200`)

### HF9 — Compromised Account Recovery
- **Block**: 3,202,773 — **Time**: 2016-07-14 00:00:00 UTC — **Version**: 0.9
- **One-time migration** (`database_hardfork.cpp:217-236`): iterate `hardfork9::get_compromised_accounts()` and reset each existing account's owner/active/posting authorities to `HIVE_HF_9_COMPROMISED_ACCOUNTS_PUBLIC_KEY_STR` (151 accounts listed at `0_9.hf:19-169`, from a security breach, including prominent names)
- **Sub-feature**: `HIVE_HARDFORK_0_9__141` — liquidity weight calculation change

### HF10 — Liquidity Reward Period
- **Block**: 3,239,649 — **Time**: 2016-07-15 12:00:00 UTC — **Version**: 0.10
- **One-time migration**: `retally_liquidity_weight()` (`database_hardfork.cpp:237-239`)
- **Key change**: minimum liquidity reward period → 30 minutes (`HIVE_MIN_LIQUIDITY_REWARD_PERIOD_SEC_HF10`)

### HF11 — Recovery Account Restriction
- **Block**: 3,276,913 — **Time**: 2016-07-17 15:00:00 UTC — **Version**: 0.11
- **One-time migration**: None (`database_hardfork.cpp:240-241`)
- **Key change**: an account created by `HIVE_TEMP_ACCOUNT` gets no recovery account: the creator, passed as the recovery account, is replaced by none when it is `temp` (before HF11 every new account got `steem`) (`hive_evaluator_account.cpp:132-140`, callers `:187-188`, `:243-244`, `:471-472`)

### HF12 — Liquidity Rewards Removed
- **Block**: 3,533,567 — **Time**: 2016-07-26 15:00:00 UTC — **Version**: 0.12
- **One-time migration** (`database_hardfork.cpp:242-250`): `apply_hardfork_12_comment_cashout_fix()` then **clear the liquidity reward index** (`liquidity_reward_balance_idx.clear()`) — mechanism discontinued permanently
- **Sub-features (4)**: `#176, #177, #178, #179`
- **Conditional behavior**: post bandwidth limiting, frozen-discussion detection, comment editing restrictions, cashout time calculations

### HF13 — PoW Deprecation
- **Block**: 4,105,155 — **Time**: 2016-08-15 14:00:00 UTC — **Version**: 0.13
- **One-time migration**: None (`database_hardfork.cpp:251-252`)
- **Key change**: `pow` operation deprecated ("Use pow2 instead")
- **Sub-features (3)**: `#248, #256, #257`. (The bare `HIVE_HARDFORK_0_13` appears only in `init`/`case`; all runtime behavior is gated via these numbered sub-features.)

### HF14 - Witness Scheduling & Custom Binary
- **Block**: 5,137,542 — **Time**: 2016-09-20 15:00:00 UTC — **Version**: 0.14
- **One-time migration**: None (`database_hardfork.cpp:253-254`)
- **Key changes**: disabled witnesses skipped in schedule (#278); `custom_binary` enabled (#317, `hive_evaluator.cpp:415`; the 1.28.11 evaluator rejects `custom_binary` unconditionally before that gate, `hive_evaluator.cpp:413`); `decline_voting_rights` enabled (#324, `hive_evaluator_account.cpp:603`); account-creation-fee symbol canonicalization (#410); vote dust threshold (#259); witness shutdown threshold for missed blocks (#278)
- **Sub-features (12)**: `#143, #230, #239, #240, #259, #278, #306, #307, #317, #324, #327, #410` (`0_14.hf:3-15`; `#143`, `#239`, `#240` and `#307` have no consumer)

### HF15 — Posting Authority Verification
- **Block**: 6,547,932 — **Time**: 2016-11-08 16:00:00 UTC — **Version**: 0.15
- **One-time migration**: None (`database_hardfork.cpp:255-256`)
- **Key change**: authority account existence verification for posting authority updates (#465)

### HF16 — Power Down Reduction & Inflation Model
- **Block**: 7,353,249 — **Time**: 2016-12-06 16:00:00 UTC — **Version**: 0.16
- **One-time migration** (`database_hardfork.cpp:257-265`): trim feed history window to `HIVE_FEED_HISTORY_WINDOW`
- **Key changes**: **power down 104 weeks -> 13 weeks** (`HIVE_VESTING_WITHDRAW_INTERVALS`); conversion delay -> `HIVE_CONVERSION_DELAY`; Equihash PoW enabled (#551); **new inflation model** (9.78% at block 0, narrowing 0.01% every 250k blocks, so 9.5% from block 7,000,000, about when HF16 activated; floor 0.95%; `protocol/config.hpp:253-255`); PoW difficulty adjusted
- **Sub-features (2)**: `#551, #562`

### HF17 — Reward Fund System & Mining End
- **Block**: 10,629,455 — **Time**: 2017-03-30 15:00:00 UTC (`1490886000`) — **Version**: 0.17
- **One-time migration** (`database_hardfork.cpp:266-292`): witness schedule -> **20 voted + 0 miner + 1 runner** (was 19+1+1, `database_hardfork.cpp:275-280`); re-seed the "post" `reward_fund_object`, which since 1.28.8 exists from genesis (`database_init.cpp:322-326`): set its `last_update` to the HF17 block time and, outside testnet (`IS_TEST_NET`) builds, its `recent_claims` to `HIVE_HF_17_RECENT_CLAIMS` (`database_hardfork.cpp:282-288`); `apply_hardfork_17_comment_cashout_fix()` (`database_hardfork.cpp:290`). At 1.28.7 HF17 created the fund, moving the dgpo's `total_reward_fund_hive` into it and zeroing that field and `total_reward_shares2` (Part 07, section Reward Pool)
- **Key changes**: comment depth limit 6 -> 65,535; reward fund system; `pow2` mining **disabled** permanently (#770); upvote lockout -> 12 hours (`__900`, pre-HF20 vote evaluator only, `hive_evaluator_social.cpp:384-390`)
- **Sub-features (14)**: `#659, #733, #766, #767, #769, #770, #771, #772, #773, #774, #818, #869, #926, #900` (`0_17.hf:3-16`)
- **Hardcoded migration data**: `HIVE_HF_17_NUM_POSTS` (49,357), `HIVE_HF_17_NUM_REPLIES` (242,051), `HIVE_HF_17_RECENT_CLAIMS` (`0_17.hf:26-28`)

### HF18 — Empty Version Marker
- **Block**: 10,629,486 (31 blocks after HF17) — **Time**: 2017-03-30 15:00:00 UTC (`1490886000`, **identical to HF17**) — **Version**: 0.18
- **One-time migration**: None — `case HIVE_HARDFORK_0_18: break;` (`database_hardfork.cpp:293-294`)
- **Verified empty**: `HIVE_HARDFORK_0_18` appears in only four places, all in `database_hardfork.cpp` (the three `init_hardforks` lines `:80-82` and the empty `case` `:293`), plus the converter-only block constant. `0_18.hf` defines **no** sub-feature aliases and there is **no** `has_hardfork(HIVE_HARDFORK_0_18)` anywhere in the codebase. It is the **only** hardfork with neither a migration nor any behavioral consumer — a pure version-number bump.
- **Why a 31-block gap despite identical TIME**: because `process_hardforks` (post-HF5) gates on the voted `next_hardfork` *version*, not time. Both HF17 and HF18 satisfy the time check immediately, so HF18 applied only once witnesses re-signalled `0.18` after `0.17` — the gap reflects witness re-signalling latency, not a time delay.

### HF19 — Linear Rewards & Vote Cleanup
- **Block**: 12,988,978 — **Time**: 2017-06-20 15:00:00 UTC (`1497970800`); **ACTUAL_TIME** 2017-06-20 15:00:**09** (`1497970809`) — **Version**: 0.19
- **One-time migration** (`database_hardfork.cpp:295-331`): `vote_power_reserve_rate = HIVE_REDUCED_VOTE_POWER_RATE`; reward fund `recent_claims = HIVE_HF_19_RECENT_CLAIMS` outside testnet builds (`database_hardfork.cpp:304-306`), author curve -> linear, curation curve -> square_root; remove all zero-amount delegation objects; `remove_old_cashouts()`
- **Sub-features (9)**: `#822, #876, #971, #977, #987, #997, #1051, #1052, #1053` (`0_19.hf:10-18`)
- **ACTUAL_TIME use**: `HIVE_HF_19_SQRT_PRE_CALC = ACTUAL_TIME − HIVE_CASHOUT_WINDOW_SECONDS` (`0_19.hf:24`), the cutoff used to pick the curation curve at `hive_evaluator_social.cpp:524`

### HF20 — Resource Credits System
- **Block**: 26,256,743 — **Time**: 2018-09-25 15:00:00 UTC (`1537887600`); **ACTUAL_TIME** identical (`1537887600`) — **Version**: 0.20
- **One-time migration** (`database_hardfork.cpp:332-413`): set `delegation_return_period`, `reverse_auction_seconds` (HF20), `hbd_stop_percent`/`hbd_start_percent` (10%/9%), zero `available_account_subsidies`; multiply the `account_creation_fee` of the scheduled witnesses and of the median props by `HIVE_CREATE_ACCOUNT_WITH_HIVE_MODIFIER`; **initialize the entire RC system** (`database_hardfork.cpp:362-410`; Part 15, section HF20 genesis of RC state) - load `resource_parameters.json`, create `rc_resource_param_object`, `set_pool_params`, create `HIVE_RC_WINDOW_BUCKET_COUNT` usage buckets, `rc_pool_object`, two `rc_stats_object`s; set every account's `rc_adjustment = HIVE_RC_HISTORICAL_ACCOUNT_CREATION_ADJUSTMENT` and fill its RC manabar to max
- **Key changes**: RC system; `claim_account`/`create_claimed_account` (#1771); `account_create_with_delegation` deprecated (#1760); negative vesting withdrawal rejected; limit-order expiration capped at 28 days (#1449); mana-based delegation voting; authority size validation; exact account-creation fee
- **Sub-features (22)**: `__409, __1449, __1620, __1760, __1761, __1762, __1764, __1765, __1771, __1782, __1811, __1815, __1860, __1877, __1944, __2019, __2022, __2428, __2539, __2642, __2651, __SP190` (`0_20.hf:30-51`)
- Defines `ACTUAL_TIME` (= TIME) but it is unused in current C++ (see TIME vs ACTUAL_TIME)

### HF21 — Economic Improvement Proposal (EIP)
- **Block**: 35,921,786 — **Time**: 2019-08-27 15:00:00 UTC — **Version**: 0.21
- **One-time migration** (`database_hardfork.cpp:414-447`): `proposal_fund_percent = 10%`, `content_reward_percent = 65%`, `downvote_pool_percent = 25%`, `reverse_auction_seconds` (HF21); create treasury account if missing and `lock_account(get_treasury())`; reward fund -> 50% curation, `convergent_linear` author curve, `convergent_square_root` curation curve, `HIVE_CONTENT_CONSTANT_HF21`, and `recent_claims = HIVE_HF21_CONVERGENT_LINEAR_RECENT_CLAIMS` outside testnet builds (`database_hardfork.cpp:442-444`)
- **Key changes**: convergent linear rewards; DHF / proposal system; separate downvote pool; treasury cannot receive vesting; `account_update2` (#3274); comment-edit throttle 1/block (#3313); power-down rounding fix
- **Sub-features (6)**: `#2203, #3004, #3274, #3313, #3336, #3343`
- **Stall block**: `HIVE_HF_21_STALL_BLOCK = 35,922,615` — downvote mana initialization workaround

### HF22 — Downvote Mana Fix
- **Block**: 35,974,326 — **Time**: 2019-08-29 15:00:00 UTC (`1567090800`) — **Version**: 0.22
- **One-time migration**: None (`database_hardfork.cpp:448-449`)
- **Key changes**: downvote mana proportional calculation fix (sub-feature `HIVE_HARDFORK_0_22__3485`, `0_22.hf:10`); delegation mana adjustments corrected
- **Carries the HF23 clear list**: `hardforkprotect::get_steemit_accounts()` is *defined* in `0_22.hf:19+` (**332 account-name entries**, 4 of them duplicates, so the `std::set` holds 328 names) but only *called* at HF23 - the exclusion list was prepared one hardfork in advance

### HF23 — The Steem→Hive Fork ⚡
- **Block**: 41,818,752 — **Time**: 2020-03-20 14:00:00 UTC (`1584712800`) — **Version**: 0.23
- **One-time migration** (`database_hardfork.cpp:450-466`): `clear_accounts(hardforkprotect::get_steemit_accounts())` - sweeps the balances of the 328 listed accounts (those that exist) to the treasury (see "The HF23 Clear / HF24 Restore Mechanism")
- **FORCED without witness majority** — the unique override at `witness_schedule.cpp:367-379`
- **TAPOS reset present but commented out** (`database_hardfork.cpp:454-464`): the loop that would zero the `block_summary_index` block IDs (replay-attack mitigation) is disabled. The verbatim rationale: *"Reset TAPOS buffer to avoid replay attack - do it only for mainnet, since is far away from such blocks. … Skip it now since it is ineffective, but i.e. breaks live 5M mirrornet instance having applied all HFs."* So HF23 did **not** clear TAPOS; replay separation from Steem rests on the chain-ID change at HF24.
- **Significance**: the community fork away from Steemit Inc / Tron control

### HF24 — First Hive-Native Hardfork
- **Block**: 47,797,680 — **Time (scheduled)**: 2020-10-06 14:00:00 UTC (`1601992800`); **ACTUAL_TIME**: 2020-10-14 19:31:24 UTC (`1602703884`) — **Version**: 1.24 (first major version 1)
- **One-time migration** (`database_hardfork.cpp:467-476`, plus the two post-mark blocks below):
  - `restore_accounts(hardforkprotect::get_restored_accounts())` — restores liquid balances for **51 accounts** (see below)
  - On mainnet, `set_chain_id(HIVE_CHAIN_ID)` = `beeab0de...` (skipped in builds with `USE_ALTERNATE_CHAIN_ID`, testnet and mirrornet, `database_hardfork.cpp:470-474`)
  - **Treasury rename** `steem.dao` -> `hive.fund`: keyed by `HIVE_HARDFORK_1_24_TREASURY_RENAME` (= 24, `1_24.hf:34`) and run **after** the hardfork is marked applied (`database_hardfork.cpp:543-558`), because `consolidate_treasury_balance()` depends on the HF already being recorded
  - `set_blockchain_config(...)` updated with the new treasury/chain-id (`database_hardfork.cpp:560-566`)
- **Key changes**: major version 0→1; signature-validation epoch switch keyed on `ACTUAL_TIME` (`full_transaction.cpp:558`); HIVE transfers to treasury auto-convert to HBD; delayed voting introduced; updating paid-out comment parameters forbidden; `update_proposal` enabled; HBD interest "touched" when clearing accounts

### HF25 — Recurrent Transfers & Linear Rewards
- **Block**: 55,235,767 — **Time**: 2021-06-30 14:00:00 UTC — **Version**: 1.25
- **One-time migration** (`database_hardfork.cpp:477-491`): reward fund both curves -> **linear** (without re-seeding `recent_claims`, unlike HF17, HF19 and HF21); `reverse_auction_seconds = HF25` (0 / disabled); `early_voting_seconds = HF25` (24h); `mid_voting_seconds = HF25` (48h)
- **Key changes**: recurrent transfers; `collateralized_convert` (HIVE→HBD, 2× collateral); governance vote expiration 365 days; HBD hard cap no longer counts treasury balance (#140); proposal end-date extension; expired-proposal vote protection

### HF26 — Governance & Vote Improvements
- **Block**: 68,676,505 — **Time**: 2022-10-11 12:00:00 UTC — **Version**: 1.26
- **One-time migration** (`database_hardfork.cpp:492-505`): HBD cap -> 20%/20%; **create a second `witness_schedule_object` (id=1)** as the "future" schedule (`copy_values_from` current; asserts id==1)
- **Key changes**: dust votes count as votes; no vote-edit penalty; owner authority update twice per `HIVE_OWNER_UPDATE_LIMIT`, one hour on mainnet (`util/owner_update_limit_mgr.cpp:12-23`, `protocol/config.hpp:165`); old soft forks solidified (`HIVE_CUSTOM_OP_DATA_MAX_LENGTH` enforced on `custom` and `custom_json`, `hive_evaluator.cpp:365-380`; the `1_26.hf:20` comment also names disabling `custom_binary`, which the 1.28.11 evaluator rejects at every hardfork, `hive_evaluator.cpp:413`); future witness schedule always computed (gated by `HIVE_HARDFORK_1_26_FUTURE_WITNESS_SCHEDULE`, `witness_schedule.cpp:517`); fast-confirmation operation enabled

### HF27 — Timeshare Witness Scheduling Fix
- **Block**: 69,050,084 — **Time**: 2022-10-24 12:00:00 UTC (`1666612800`, 13 days after HF26) — **Version**: 1.27
- **One-time migration**: None (no explicit `case`; falls to `default: break`)
- **Key change**: fix timeshare-witness scheduling to restore pre-HF26 behavior. Gated by the **named** sub-feature `HIVE_HARDFORK_1_27_FIX_TIMESHARE_WITNESS_SCHEDULING` (`1_27.hf:13`), consumed at `witness_schedule.cpp:89` and `database_witness.cpp:66`, where it selects which `witness_schedule_object` (current id=0 vs future id=1) drives scheduling. (HF27 has no `__NNN` aliases - its single gate is the named flag, which is why it is *not* an empty hardfork despite the bare `HIVE_HARDFORK_1_27` appearing only in `init`.)

### HF28 — Power Down Fix, Stable Votes, Authority Improvements
- **Block**: 101,319,928 (`HIVE_HARDFORK_1_28_BLOCK`, `hardfork_block.hpp:30`; since 1.28.8 the actual activation block, at 1.28.7 the pre-chosen 100000000; converter-only, see Current State) - **Time**: `next_hf_time()` = `1763557200` (2025-11-19 13:00:00 UTC) mainnet / `1675818000` testnet, overridable via `HIVE_HF28_TIME` - **Version**: 1.28
- **One-time migration**: `remove_proposal_votes_for_accounts_without_voting_rights()` only (`database_hardfork.cpp:506-510`). Every other HF28 feature below is **runtime-gated** via its named sub-feature, not a one-time migration.
- **Sub-features (10 named flags, `1_28.hf:14-33`)**:
  - `FIX_POWER_DOWN` — fixes the prolonged power-down rounding bug introduced by HF1's vesting split ("yes, that long ago")
  - `FIX_CANCEL_POWER_DOWN` — better "no-op" detection for cancel-power-down
  - `STABLE_VOTE` — use **max mana** (not current mana) for vote strength (issue #609)
  - `GLOBAL_WITNESS_PROPS` — max block size and HBD APR applied at schedule *activation* rather than creation (consumed at `witness_schedule.cpp:213,535`)
  - `EXPIRATION_TIME` — longer signature expiration (up to 24h) and transaction runtime (up to 1h)
  - `ALLOW_STRICT_AND_MIXED_AUTHORITIES` — accept only the required authority level; owner/active may be combined with posting in one transaction (consumed across 3 files)
  - `ALLOW_REDUNDANT_SIGNATURES` — redundant signatures permitted
  - `NO_DHF_HBD_IN_INFLATION` — exclude treasury HBD from virtual-supply inflation calc
  - `DONT_TRY_VOTE_FOR_NONEXISTENT_PROPOSAL` — reject voting on a nonexistent proposal
  - `DONT_TRY_REMOVE_NONEXISTENT_PROPOSAL` — reject removing a nonexistent proposal

### HF29 (Defined Since 1.28.8, Inactive on Mainnet)
- **Block constant**: `HIVE_HARDFORK_1_29_BLOCK = 150000000` (`hardfork_block.hpp:31`), the converter's HF29 threshold for converted (mirrornet) chains, not a mainnet activation block - **Time**: placeholder default `HIVE_HARDFORK_1_29_DEFAULT_TIME` = `4102444800` (2100-01-01 00:00:00 UTC, `1_29.hf:11`); builds with `USE_ALTERNATE_CHAIN_ID` take HF29's time from the `hardfork_schedule` of the `alternate-chain-spec` when it covers hardfork 29, otherwise this default (`1_29.hf:13-17`, `testnet_blockchain_configuration.cpp:66-75`) - **Version**: 1.29 (`1_29.hf:19`)
- **Definition**: since 1.28.8, `hardfork.d/1_29.hf` defines `HIVE_HARDFORK_1_29` = 29 (`1_29.hf:2`). Only builds with `USE_ALTERNATE_CHAIN_ID`, i.e. testnet and mirrornet (`cmake/hive_options.cmake:31-35`), set `HIVE_NUM_HARDFORKS` to 29 and register HF29's time and version (`0-preamble.hf:15-20`, `database_hardfork.cpp:113-117`). A mainnet build keeps `HIVE_NUM_HARDFORKS` = 28, and `process_hardforks()` applies a witness-voted next hardfork only if `last_hardfork < HIVE_NUM_HARDFORKS` (`database_hardfork.cpp:129-134`), so a mainnet build, from 1.28.8 through 1.28.11, cannot activate HF29.
- **One-time migration** (since 1.28.10): HF29's one-time migration in `apply_hardfork()` lowers the `daily_pay` of every existing proposal above `HIVE_PROPOSAL_MAX_DAILY_PAY` to that bound, with no virtual operation (`database_hardfork.cpp:511-528`; the bound: `FIX_DHF_DAILY_PAY_OVERFLOW` below).
- **Sub-features (11 named flags, `1_29.hf:21-42`; five since 1.28.8, six since 1.28.10)**:
  - `ALLOW_MODIFY_LAST_RECURRENT_TRANSFER`: a recurrent transfer may be modified or deleted with `executions == 1`; before HF29 the evaluator requires at least 2 on every path, and creation always does (`hive_evaluator_transfer.cpp:976-978, 991-996, 1011-1016`; Part 12, section Hardfork-conditional behavior (verified evolution)).
  - `FIX_ENFORCEMENT_OF_AUTHORITY_SIZE_ON_RECOVERY_REQUEST`: `request_account_recovery` checks the size of the new owner authority on every request path (`hive_evaluator_account.cpp:498-504`). A node, from 1.28.8 through 1.28.11, already applies this check to new transactions submitted to it (API or P2P) and to blocks it produces (`is_in_control()`, `database.hpp:179`).
  - `FIX_LIMIT_ORDER_ASSETS`: `limit_order_create` and `limit_order_create2` accept only the HIVE:HBD market (`hive_evaluator_transfer.cpp:540-546, 578-584`). As with the previous switch, a node, from 1.28.8 through 1.28.11, already rejects other markets in new transactions submitted to it and in blocks it produces.
  - `RC_IS_CONSENSUS`: the RC payer and balance checks assert in every mode, which makes RC part of consensus (`rc/rc_utility.cpp:561-562, 605`; Part 15, section What it would take to flip the switch). Before HF29 they assert only when the node is in control, the balance check also when it re-applies its pending transactions (Part 15). Three RC invariant checks assert only under HF29 in mainnet builds and are otherwise logged as `NOTIFYALERT` (`:408, 445, 473`); testnet and mirrornet builds assert them unconditionally (`:404, 442, 470`).
  - `VALIDATE_ALL_PROPOSAL_IDS`: `remove_proposal` checks every listed id: since 1.28.10 the id must be in [0, 2^32-1], and an existing proposal must belong to `proposal_owner` (`dhf_evaluator.cpp:259-274`, `:291-292`); a proposal already flagged for removal counts as nonexistent, so listing it again fails (`:285-289`; unit test `tests/unit/tests/proposal_tests.cpp:3708-3710`; switch `hardfork.d/1_29.hf:29-30`). HF29 makes the range and owner checks of every id unconditional. Before HF29 a 1.28.10 or 1.28.11 node applies them to new transactions submitted to it (API or P2P) and to blocks it produces, and to every block while the witness schedule in force records a `majority_version` of 1.28.9 or newer (`dhf_evaluator.cpp:23-30`, `:262-264`). That value is tallied once per round of 21 blocks from the versions the scheduled witnesses last reported in their blocks: the highest version that at least `HIVE_HARDFORK_REQUIRED_WITNESSES` (17) of them run, counting newer versions too (`database_witness.cpp:264-276`; `witness_schedule.cpp:59-71`, `:341-343`, `:383-386`, `:499`, `:510-512`); since HF26 the value in force during a round was tallied at the start of the previous round, over that round's witnesses (`witness_schedule.cpp:527-538`).
  - `STAMP_BLOCK_EXTENSION`, since 1.28.10: a block carries a `state_stamp` header extension with the merkle root of the state stamps published since the previous block that carried one, and every node checks that root against its own collection; a block with no stamps to publish carries none (`database_witness.cpp:291-298, 308-327`; producer `libraries/plugins/witness/block_producer.cpp:113-126`). Before HF29 a block with this extension is rejected (`database_witness.cpp:293-294`). Stamps and their state object: Part 05.
  - `DOWNVOTE_MANA_OVERFLOW`, since 1.28.10: the change of downvote mana that follows a change of an account's vesting shares is computed in 128-bit integer arithmetic (`libraries/chain/util/manabar.cpp:28-35`).
  - `FIX_DHF_DAILY_PAY_OVERFLOW`, since 1.28.10: `create_proposal` rejects a `daily_pay` above `HIVE_PROPOSAL_MAX_DAILY_PAY` = 292471208677, i.e. 292,471,208.677 HBD (`dhf_evaluator.cpp:90-94`, `libraries/protocol/include/hive/protocol/config.hpp:471`); HF29's one-time migration lowers the `daily_pay` of every existing proposal above that bound to it, with no virtual operation (`database_hardfork.cpp:511-528`).
  - `DELEGATE_RC_OPERATION`, since 1.28.10: operation 37 is `delegate_rc_operation` (`libraries/protocol/include/hive/protocol/operations.hpp:62`; before 1.28.10 that slot held the never-used `reset_account_operation` placeholder), the delegation of the `"rc"` custom_json as a regular operation, signed with the posting authority of `from` (`libraries/protocol/include/hive/protocol/hive_operations.hpp:865-874`); its evaluator rejects it before HF29 (`rc/rc_utility.cpp:163-170`). Delegation rules: Part 08.
  - `STRICT_RC_DELEGATION_RULES`, since 1.28.10: the minimum RC delegation and the refusal to delegate while the account still has expired delegations awaiting removal (`rc_expired_delegation_object`, `rc/rc_objects.hpp:200-207`) apply to RC delegations in blocks as well as to new transactions (`rc/rc_utility.cpp:54-68`).
  - `REVERT_RC_USAGE_OF_FAILED_CUSTOM_OPS`, since 1.28.10: when an `"rc"` custom_json fails, the RC usage collected by the operations inside it is reverted together with their state changes (`rc/rc_utility.cpp:878-889`).
- **Reference description**: Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet).

## Hardfork-Conditional Code Map

> Line numbers below are at release 1.28.11 (`523aafd5cd`). Note the two alias styles: `__NNN` (numbered, HF1-22) and `_FEATURE_NAME` (named, HF24-29; also the two pre-fork aliases `HIVE_HARDFORK_0_7_FIRST_CASHOUT_TIME`, `0_7.hf:4`, and `HIVE_HARDFORK_0_21_PROPOSALS`, `0_21.hf:3`). The HF29 rows are switches of a hardfork defined since 1.28.8 and inactive on mainnet (see HF29 (Defined Since 1.28.8, Inactive on Mainnet)).

| Feature/Rule | Added/Changed At | Code Location |
|--------------|-----------------|---------------|
| Permlink validation | HF1 | `hive_evaluator_social.cpp` |
| Vesting share split (1M multiplier) | HF1 | `database_comment.cpp:612` |
| Max witness votes limit | HF2 | `hive_evaluator.cpp:315` |
| Virtual schedule lap length | HF2 | `database_witness.cpp:69,91` |
| Virtual schedule overflow fix | HF4 | `database_witness.cpp:70,94-98` |
| Witness hardfork voting (time→vote switch) | HF5 (`__54`) | `database_hardfork.cpp:127,143`; `witness_schedule.cpp:330` |
| Reverse auction mechanism | HF6 | `0_6.hf` |
| Posting intervals (one post per 60 s before HF6; from HF6 a root post per 5 min and a reply per 3 s in the 1.28.11 code) | HF6 (`__113`) | `hive_evaluator_social.cpp:203-214` |
| Vote edit that keeps the same weight rejected | HF6 (`__112`) | `hive_evaluator_social.cpp:573-574` |
| Order ID full range | HF6 | `database_market.cpp:52` |
| Upvote lockout (1 min, 12 h from HF17; pre-HF20 vote evaluator only) | HF7 (bare `HIVE_HARDFORK_0_7`) / HF17 (`__900`) | `hive_evaluator_social.cpp:384-390` |
| Compromised account recovery | HF9 | `database_hardfork.cpp:217` |
| Liquidity rewards removed | HF12 | `database_hardfork.cpp:246-248` |
| PoW deprecated | HF13 | `hive_evaluator.cpp:535` |
| Disabled witnesses skipped | HF14 | `witness_schedule.cpp:232` |
| `custom_binary` enabled (rejected unconditionally by the 1.28.11 evaluator) | HF14 | `hive_evaluator.cpp:413,415` |
| Posting authority verification | HF15 | `hive_evaluator_account.cpp:319` |
| Power down 104→13 weeks | HF16 | `hive_evaluator_transfer.cpp:373` |
| Inflation model (9.5%→0.95%) | HF16 | `database.cpp:1959` |
| Witness schedule 20/0/1 | HF17 | `database_hardfork.cpp:275` |
| Comment depth 65535 | HF17 | `hive_evaluator_social.cpp:186` |
| Reward fund system (decaying `recent_claims`; since 1.28.8 the fund exists from genesis and HF17 re-seeds it) | HF17 | `database_hardfork.cpp:282-288`; `database_comment.cpp:414-430` |
| Mining disabled | HF17 | `hive_evaluator.cpp:543` |
| Curation curve sqrt pre-calc cutoff | HF19 (`__1052`) | `hive_evaluator_social.cpp:524` |
| Vote power reserve rate | HF19 | `database_hardfork.cpp:299` |
| Linear author, sqrt curation | HF19 | `database_hardfork.cpp:307-308` |
| RC system initialized | HF20 | `database_hardfork.cpp:362` |
| Account claim/create | HF20 | `hive_evaluator_account.cpp:394,455` |
| Delegation with creation deprecated | HF20 | `hive_evaluator_account.cpp:205` |
| Authority size validation | HF20 | `hive_evaluator_account.cpp:281` |
| Mana-based voting | HF20 | `hive_evaluator_social.cpp:858` (dispatch to `hf20_vote_evaluator`, `:607`) |
| Convergent linear rewards | HF21 | `database_hardfork.cpp:439-440` |
| DHF / proposals | HF21 | `dhf_evaluator.cpp:50` |
| Downvote pool (25%) | HF21 | `database_hardfork.cpp:420` |
| Treasury locked | HF21 | `database_hardfork.cpp:434` |
| account_update2 enabled | HF21 | `hive_evaluator_account.cpp:352` |
| Downvote mana proportional calc | HF22 (`__3485`) | `hive_evaluator_social.cpp:667` |
| Steemit accounts cleared | HF23 | `database_hardfork.cpp:452` |
| HF23 forced (no witness vote) | HF23 | `witness_schedule.cpp:367` |
| Per-block running_version assert | HF5 (`__54`) | `database.cpp:2546` |
| Chain ID set to Hive | HF24 | `database_hardfork.cpp:473` |
| Accounts restored from HF23 | HF24 | `database_hardfork.cpp:469` |
| Treasury renamed (hive.fund) | HF24 (`_TREASURY_RENAME`) | `database_hardfork.cpp:543` |
| Sig-validation epoch switch | HF24 (`_ACTUAL_TIME`) | `full_transaction.cpp:558` |
| Delayed voting | HF24 | `database.cpp:1908` |
| HIVE→treasury auto-converts to HBD | HF24 | `hive_evaluator_transfer.cpp:270` |
| update_proposal enabled | HF24 | `dhf_evaluator.cpp:129` |
| Recurrent transfers | HF25 | `hive_evaluator_transfer.cpp:954` |
| Collateralized convert | HF25 | `hive_evaluator_transfer.cpp:488` |
| Governance vote expiration | HF25 | `1_25.hf` |
| Linear rewards (both curves) | HF25 | `database_hardfork.cpp:481-482` |
| Dust votes count | HF26 | `hive_evaluator_social.cpp:753` |
| No vote edit penalty | HF26 | `hive_evaluator_social.cpp:757` |
| HBD cap 20% | HF26 | `database_hardfork.cpp:494` |
| Owner authority update: twice per `HIVE_OWNER_UPDATE_LIMIT` (60 minutes) instead of once | HF26 | `hive_evaluator_account.cpp:302`, `util/owner_update_limit_mgr.cpp:12-23` |
| Soft forks solidified | HF26 | `hive_evaluator.cpp:365` |
| Future witness schedule (create) | HF26 | `database_hardfork.cpp:499` |
| Future witness schedule (use) | HF26 (`_FUTURE_WITNESS_SCHEDULE`) | `witness_schedule.cpp:517` |
| Timeshare witness fix | HF27 (`_FIX_TIMESHARE_WITNESS_SCHEDULING`) | `witness_schedule.cpp:89`; `database_witness.cpp:66` |
| Power down fix (HF1 bug) | HF28 (`_FIX_POWER_DOWN`) | `database_vesting.cpp:128` |
| Cancel power down fix | HF28 (`_FIX_CANCEL_POWER_DOWN`) | `hive_evaluator_transfer.cpp:360` |
| Stable vote (max mana) | HF28 (`_STABLE_VOTE`) | `hive_evaluator_social.cpp:661` |
| Global witness props timing | HF28 (`_GLOBAL_WITNESS_PROPS`) | `witness_schedule.cpp:213,535` |
| Extended tx expiration | HF28 (`_EXPIRATION_TIME`) | `database.cpp:2792` |
| Strict/mixed authorities | HF28 (`_ALLOW_STRICT_AND_MIXED_AUTHORITIES`) | `database.cpp:2865` |
| Redundant signatures | HF28 (`_ALLOW_REDUNDANT_SIGNATURES`) | `database.cpp:2866` |
| DHF HBD excluded from inflation | HF28 (`_NO_DHF_HBD_IN_INFLATION`) | `database.cpp:1973` |
| Proposal vote/remove validation | HF28 (2 flags) | `dhf_evaluator.cpp:199`, `:280` |
| A recurrent transfer may be modified or deleted with `executions == 1` | HF29 (`_ALLOW_MODIFY_LAST_RECURRENT_TRANSFER`) | `hive_evaluator_transfer.cpp:991,1011` |
| `request_account_recovery` checks the size of the new owner authority on every request path | HF29 (`_FIX_ENFORCEMENT_OF_AUTHORITY_SIZE_ON_RECOVERY_REQUEST`) | `hive_evaluator_account.cpp:500` |
| `limit_order_create` and `limit_order_create2` accept only the HIVE:HBD market | HF29 (`_FIX_LIMIT_ORDER_ASSETS`) | `hive_evaluator_transfer.cpp:541,579` |
| The RC payer and balance checks assert in every mode, which makes RC part of consensus | HF29 (`_RC_IS_CONSENSUS`) | `rc/rc_utility.cpp:561-562,605` |
| `remove_proposal` checks every listed id (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet), `VALIDATE_ALL_PROPOSAL_IDS`) | HF29 (`_VALIDATE_ALL_PROPOSAL_IDS`) | `dhf_evaluator.cpp:262-264,285` |
| A block carries a `state_stamp` header extension with the merkle root of the state stamps published since the previous block that carried one, and every node checks that root against its own collection | HF29 (`_STAMP_BLOCK_EXTENSION`), since 1.28.10 | `database_witness.cpp:293,308`; `libraries/plugins/witness/block_producer.cpp:118` |
| The change of downvote mana that follows a change of an account's vesting shares is computed in 128-bit integer arithmetic | HF29 (`_DOWNVOTE_MANA_OVERFLOW`), since 1.28.10 | `database.cpp:1262,3423`; `hive_evaluator_transfer.cpp:704,838,877`; `libraries/chain/util/manabar.cpp:28-35` |
| `create_proposal` rejects a `daily_pay` above `HIVE_PROPOSAL_MAX_DAILY_PAY` = 292471208677, i.e. 292,471,208.677 HBD | HF29 (`_FIX_DHF_DAILY_PAY_OVERFLOW`), since 1.28.10 | `dhf_evaluator.cpp:90-94` |
| Operation 37 is `delegate_rc_operation`, the delegation of the `"rc"` custom_json as a regular operation; its evaluator rejects it before HF29 | HF29 (`_DELEGATE_RC_OPERATION`), since 1.28.10 | `rc/rc_utility.cpp:165` |
| The minimum RC delegation and the refusal to delegate while the account still has expired delegations awaiting removal apply to RC delegations in blocks as well as to new transactions | HF29 (`_STRICT_RC_DELEGATION_RULES`), since 1.28.10 | `rc/rc_utility.cpp:54` |
| When an `"rc"` custom_json fails, the RC usage collected by the operations inside it is reverted together with their state changes | HF29 (`_REVERT_RC_USAGE_OF_FAILED_CUSTOM_OPS`), since 1.28.10 | `rc/rc_utility.cpp:885` |

## One-Time Migrations Summary

`apply_hardfork()` (`database_hardfork.cpp:184-569`) is a `switch` on the hardfork number. Most cases that change behavior do so via `has_hardfork()` elsewhere; the migrations below are the *one-time* state changes that run exactly once at activation:

| HF | Migration | Description |
|----|-----------|-------------|
| 1 | `perform_vesting_share_split(1000000)` | Multiply all VESTS by 1M |
| 2, 3 | `retally_witness_votes()` | Recount witness votes |
| 4 | `reset_virtual_schedule_time()` | Reset witness scheduling |
| 6 | `retally_witness_vote_counts()` | Recount vote counts |
| 8 | `retally_witness_vote_counts(true)` | Recount with reset |
| 9 | Reset compromised accounts | Set authorities to recovery key (151 accounts listed) |
| 10 | `retally_liquidity_weight()` | Recount liquidity weights |
| 12 | Comment cashout fix + clear liquidity reward index | Permanently remove mechanism |
| 16 | Trim feed history window | Resize to new constant |
| 17 | Change witness schedule, re-seed the reward fund (since 1.28.8 it exists from genesis; at 1.28.7 HF17 created it), comment cashout fix | Major structural change |
| 19 | Reset vote rate, reward curves, remove zero delegations, remove old cashouts | Economic reset |
| 20 | **Initialize entire RC system** + set every account's RC | Biggest one-time migration |
| 21 | Set EIP parameters, create+lock treasury, update reward fund | Economic overhaul |
| 23 | **Clear 328 listed accounts** (332 list entries, 4 duplicates; Steemit accounts, Tron puppets and accounts that voted for at least two sockpuppets) | The Hive fork action |
| 24 | Restore 51 accounts, set chain ID, rename+consolidate treasury, update config | Hive identity established |
| 25 | Set linear reward curves, disable reverse auction, set voting windows | Reward simplification |
| 26 | Raise HBD cap, create future witness schedule (id=1) | Governance improvements |
| 28 | `remove_proposal_votes_for_accounts_without_voting_rights()` | Cleanup |
| 29 | Lowers the `daily_pay` of every existing proposal above `HIVE_PROPOSAL_MAX_DAILY_PAY` to that bound, with no virtual operation (`database_hardfork.cpp:511-528`) | Since 1.28.10; HF29 is defined and inactive on mainnet |

Hardforks **5, 7, 11, 13, 14, 15, 18, 22, 27** have no one-time migration (`break`/`default`). Of these, only **HF18** has no behavioral consumer at all; the rest gate runtime behavior through sub-feature aliases, except that HF11 gates only through its bare constant `HIVE_HARDFORK_0_11` (`hive_evaluator_account.cpp:132,300`; its alias `__169` has no consumer) and HF7 through the bare `HIVE_HARDFORK_0_7` (`hive_evaluator_social.cpp:388`) besides the named alias `HIVE_HARDFORK_0_7_FIRST_CASHOUT_TIME` (`database_comment.cpp:400`). **HF29**, defined since 1.28.8 and inactive on mainnet, has the one-time migration in the table since 1.28.10 (`database_hardfork.cpp:511-528`) and gates runtime behavior through its eleven named switches (`1_29.hf:21-42`).

## The HF23 Clear / HF24 Restore Mechanism

This pair is the heart of the Steem→Hive transition, and the `h23_balances` lifecycle answers a long-standing open question.

**Clear (HF23)** - `clear_accounts()` -> `clear_account()` (`database.cpp:1706-1895`):
- For each of the 328 listed accounts that exists (`database.cpp:1706-1717`), `clear_account()` removes its outgoing delegations (active ones and those still being returned), pending escrows, limit orders, conversion requests and savings withdrawals; converts the account's VESTS and pending VESTS rewards to HIVE and sends that to the treasury; and sweeps all liquid HIVE/HBD (balance + savings + rewards) to the treasury. The HBD "touch" that first adds pending interest runs only when HF24 is active (`database.cpp:1828-1835`), so not in the HF23 run itself.
- Crucially, it records **only the liquid totals** via `gather_balance(account_name, vop.hive_transferred, vop.hbd_transferred)` (`database.cpp:1892`). `hf23_item` holds just `{ hive_balance, hbd_balance }` (`hf23_helper.hpp:12-16`) - the HIVE that came from converting the account's VESTS (`total_hive_from_vests`) is **not** recorded per-account.

**Restore (HF24)** - `restore_accounts()` (`database.cpp:1662-1704`):
- For each of the **51** accounts in `get_restored_accounts()` (`0_23.hf:18-81`), look up its saved `hf23_item` and move those HIVE/HBD amounts back from the treasury, emitting a `hardfork_hive_restore_operation`.
- It **reads** `found->second` but **never erases** the entry from `h23_balances`.

**Consequences:**
- Restoration returns only the **liquid** balances that were swept; powered-up stake (VESTS, already converted to HIVE and pooled into the treasury at clear time) was not tracked per account and is not returned by this mechanism.
- `h23_balances` permanently retains one entry per cleared account that existed at HF23 (**at most 328**, `gather_balance`, `database_hardfork.cpp:576-580`): both the 51 restored and at most 277 never restored, living in shared-memory state indefinitely (it is `FC_REFLECT`-ed into the `hardfork_property_object`). Because the data persists and `restore_accounts()` takes an arbitrary set, a future hardfork could in principle restore additional accounts by calling it with a new list.

**The 51 restored accounts** (`0_23.hf:22-77`), by category:
- **30** "errored accounts" (erroneously included in the HF23 clear list)
- **4** that won their airdrop appeal via proposal #104
- **17** that won their airdrop appeal via proposal #111

## Key Discoveries

1. **Live activation never uses block numbers.** `process_hardforks()` (`database_hardfork.cpp:120`) is purely version+time driven. `HIVE_HARDFORK_*_BLOCK` is referenced nowhere in `libraries/chain` - only in the offline `blockchain_converter` (`converter.cpp:302,590-596`), which must decide hardfork state by block height because it replays existing logs. This is the key to the "block 100M" confusion: at 1.28.7 `HIVE_HARDFORK_1_28_BLOCK` was 100,000,000, set before HF28 activated (since 1.28.8 it is the actual activation block 101,319,928, `hardfork_block.hpp:30`), and either way that constant gates the converter, not the chain.

2. **HF28's activation time is overridable at runtime.** `HIVE_HARDFORK_1_28_TIME` = `next_hf_time()` (`database.cpp:67`), which returns `1763557200` on mainnet but honors the `HIVE_HF28_TIME` env var — the reason HF28 uses a function instead of a compile-time literal.

3. **HF23 forced activation is exclusive, not just additive.** When `current_hardfork_version == 0.22`, the witness-vote tally is entirely skipped and HF23 is forced (`witness_schedule.cpp:367-379`). Normal voting resumes only after HF23 is applied.

4. **HF18 is the single truly-empty hardfork.** Verified: zero sub-feature aliases, zero `has_hardfork()` consumers, empty `case` (`database_hardfork.cpp:293`). It shares HF17's exact timestamp; the 31-block gap is witness re-signalling latency, since post-HF5 activation keys on the voted version, not time.

5. **`h23_balances` is never erased and only ever held liquid balances.** HF24 restoration reads but does not delete entries (`database.cpp:1662-1704`), and only liquid HIVE/HBD was ever recorded (`gather_balance`, `:1892`). The map retains every cleared account's entry (at most 328) permanently.

6. **Corrected counts**: HF23 cleared at most **328** accounts (`get_steemit_accounts`, `0_22.hf:19+`: 332 entries, 4 duplicates); HF24 restored **51** = 30 errored + 4 (proposal #104) + 17 (proposal #111) (`0_23.hf:18-81`). (Earlier estimates of "~360" and "~47/29+4+14" were imprecise.)

7. **Three hardforks carry an `ACTUAL_TIME`, for two different reasons.** HF19's drives the curation-curve cutoff (`HIVE_HF_19_SQRT_PRE_CALC`, used at `hive_evaluator_social.cpp:524`); HF24's drives the signature-validation epoch (`full_transaction.cpp:558`); HF20's is defined but unused. `ACTUAL_TIME` is needed wherever behavior is selected by a block timestamp before `has_hardfork()` state is available.

8. **The major-0/1 version equivalence is non-commutative.** Branch A (`version.hpp:58-59`) correctly neutralizes a major-1 operand when compared against a major-0 `this`; branch B (`:60-61`) uses `&= 0x01FFFFFF`, which is inert against an already-major-0 operand, so `version(1,N) == version(0,N)` is false while `version(0,N) == version(1,N)` is true. The per-block running_version assert (`database.cpp:2546`) is unaffected: both comparison directions resolve to "do not reject" at the HF24 cutover.

9. **Two distinct sub-feature alias conventions.** Pre-fork hardforks (HF1-22) use numbered `__NNN` (GitHub issue) aliases; Hive-native hardforks (HF24+) use named `_FEATURE_NAME` flags. HF27 (`_FIX_TIMESHARE_WITNESS_SCHEDULING`), the ten HF28 flags and the eleven switches of HF29 (`1_29.hf:21-42`; five since 1.28.8, six since 1.28.10; HF29 is defined and inactive on mainnet) are named, and so are two aliases of pre-fork hardforks, `HIVE_HARDFORK_0_7_FIRST_CASHOUT_TIME` (`0_7.hf:4`) and `HIVE_HARDFORK_0_21_PROPOSALS` (`0_21.hf:3`): a grep that only matches `__` will under-count modern hardforks and miss those two.

10. **HF1's rounding bug lasted to HF28.** `HIVE_HARDFORK_1_28_FIX_POWER_DOWN` (`1_28.hf:14`) explicitly fixes "prolonged power down caused by disturbance introduced during HF1 (yes, that long ago)."

11. **Treasury rename is deliberately ordered after the HF mark.** The `steem.dao → hive.fund` rename runs in a second block at `database_hardfork.cpp:543-558`, after `processed_hardforks` is updated, because `consolidate_treasury_balance()` assumes the hardfork is already recorded.

12. **HF23 did not reset TAPOS.** The replay-buffer reset is commented out (`database_hardfork.cpp:454-464`) as "ineffective" and because it "breaks live 5M mirrornet"; replay separation relied on the HF24 chain-ID change instead.

## Economic Parameter Evolution

| Parameter | Pre-HF16 | HF16 | HF19 | HF20 | HF21 | HF25 | HF26 |
|-----------|----------|------|------|------|------|------|------|
| Inflation | Fixed formula | 9.5% -> 0.95% | - | - | - | - | - |
| Power down | 104 weeks | 13 weeks | - | - | - | - | - |
| Reverse auction | 30 min (enforced from `HIVE_HARDFORK_0_6_REVERSE_AUCTION_TIME`, six days before HF6, `0_6.hf:29`, `hive_evaluator_social.cpp:546`) | - | - | 15 min | 5 min | **0 (disabled)** | - |
| HBD cap start | 2% (from HF14) | - | - | 9% | - | - | **20%** |
| HBD cap stop | 5% (from HF14) | - | - | 10% | - | - | **20%** |
| Content reward % | - | 75% | - | - | 65% | - | - |
| Curation % | 50%; 25% from HF8 | - | - | - | 50% | - | - |
| Proposal fund % | - | - | - | - | 10% | - | - |
| Downvote pool % | - | - | - | - | 25% | - | - |
| Author reward curve | - | - | linear | - | convergent_linear | **linear** | - |
| Curation reward curve | - | - | square_root | - | convergent_sqrt | **linear** | - |
| Witness composition (voted/miner/runner) | 19/1/1 | - | - | - | - | - | - |
| (from HF17) | 20/0/1 | - | - | - | - | - | - |

A dash means no value or no change in that column. Values, sources and the curves before HF19: Part 07, sections Distribution Splits, Author vs Curator Split, Curation Reward Distribution, Reward Curves and HBD Print Rate and Author Payout.

## Witness Schedule Composition History

| Period | Voted | Miner | Runner | Total |
|--------|-------|-------|--------|-------|
| Genesis–HF17 | 19 | 1 | 1 | 21 |
| HF17+ | 20 | 0 | 1 | 21 |

Mining was deprecated at HF13 (`pow`) and disabled at HF17 (`pow2`), removing the miner slot (`database_hardfork.cpp:275-280`). Separately, the *scheduling* of the timeshare/runner witness changed twice in the Hive era: HF26 introduced a "future" `witness_schedule_object` (id=1, `:499-503`), and HF27 fixed timeshare scheduling by selecting between the current and future schedule objects (`witness_schedule.cpp:89`, `database_witness.cpp:66`).

## Code References

| File | Purpose |
|------|---------|
| `libraries/protocol/hardfork.d/*.hf` | Hardfork definitions (29 files + `0-preamble.hf`; `1_29.hf` since 1.28.8) |
| `libraries/chain/database_hardfork.cpp` | `init_hardforks()` (:25; HF29 registered only with `USE_ALTERNATE_CHAIN_ID`, `:113-117`), `process_hardforks()` (:120), `has_hardfork()` (:152), `get_hardfork()` (:157), `set_hardfork()` (:162), `apply_hardfork()` (:184), `gather_balance()` (:576) |
| `libraries/chain/include/hive/chain/detail/state/hardfork_property_object.hpp` | State-tracking object (incl. `h23_balances`) |
| `libraries/chain/include/hive/chain/util/hf23_helper.hpp` | `hf23_item { hive_balance, hbd_balance }` |
| `libraries/protocol/include/hive/protocol/hardfork_block.hpp` | Block constants (converter-only) |
| `libraries/protocol/include/hive/protocol/version.hpp` | `version` / `hardfork_version`; major-0/1 equivalence (:48-75) |
| `libraries/chain/witness_schedule.cpp:328-457` | Witness-vote tally + HF23 force; since 1.28.10 rounds from 2026-11-12T00:00:00Z are tallied by `tally_witness_versions()` (`:46-85`) |
| `libraries/chain/database.cpp:67-86` | `next_hf_time()` (HF28 time + env override) |
| `libraries/chain/database.cpp:1662-1704` | `restore_accounts()` (HF24) |
| `libraries/chain/database.cpp:1706-1895` | `clear_accounts()` / `clear_account()` (HF23) |
| `libraries/chain/database.cpp:2542-2549` | Per-block `running_version >= current_hardfork_version` assert |
| `libraries/chain/full_transaction.cpp:548-562` | Signature-validation epoch keyed on `HIVE_HARDFORK_1_24_ACTUAL_TIME` |
| `programs/blockchain_converter/converter.cpp:276-305,580-596` | Block-height-based `has_hardfork()` for offline conversion |
| `libraries/chain/database_dhf.cpp` | `remove_proposal_votes_for_accounts_without_voting_rights()` (HF28) |
| `libraries/protocol/include/hive/protocol/config.hpp:227` | `HIVE_HARDFORK_REQUIRED_WITNESSES = 17` |

## Activation Block Reference

For HF1-28, the block below is the actual mainnet block at which the hardfork activated, as recorded in `hardfork_block.hpp` (a historical record, not an activation threshold: activation is time/vote-based); for HF28 only since 1.28.8 (`hardfork_block.hpp:30`; at 1.28.7 the constant was 100,000,000). For HF29, defined since 1.28.8 and inactive on mainnet, the listed value is a placeholder used only by the converter, *not* an activation block (`hardfork_block.hpp:31`). The date is that of the hardfork's `TIME` (for HF24 its `ACTUAL_TIME`).

| Hardfork | Block (`hardfork_block.hpp`) | Date (UTC) | Era |
|----------|-------|------------|-----|
| HF1 | 905,693 | 2016-04-25 | Steem |
| HF2 | 934,585 | 2016-04-26 | Steem |
| HF3 | 953,363 | 2016-04-27 | Steem |
| HF4 | 1,041,497 | 2016-04-30 | Steem |
| HF5 | 1,934,236 | 2016-05-31 | Steem |
| HF6 | 2,790,882 | 2016-06-30 | Steem |
| HF7 | 2,889,019 | 2016-07-04 | Steem |
| HF8 | 2,889,959 | 2016-07-04 | Steem |
| HF9 | 3,202,773 | 2016-07-14 | Steem |
| HF10 | 3,239,649 | 2016-07-15 | Steem |
| HF11 | 3,276,913 | 2016-07-17 | Steem |
| HF12 | 3,533,567 | 2016-07-26 | Steem |
| HF13 | 4,105,155 | 2016-08-15 | Steem |
| HF14 | 5,137,542 | 2016-09-20 | Steem |
| HF15 | 6,547,932 | 2016-11-08 | Steem |
| HF16 | 7,353,249 | 2016-12-06 | Steem |
| HF17 | 10,629,455 | 2017-03-30 | Steem |
| HF18 | 10,629,486 | 2017-03-30 | Steem |
| HF19 | 12,988,978 | 2017-06-20 | Steem |
| HF20 | 26,256,743 | 2018-09-25 | Steem |
| HF21 | 35,921,786 | 2019-08-27 | Steem |
| HF22 | 35,974,326 | 2019-08-29 | Steem |
| HF23 | 41,818,752 | 2020-03-20 | **Hive Fork** |
| HF24 | 47,797,680 | 2020-10-14 (ACTUAL_TIME) | Hive |
| HF25 | 55,235,767 | 2021-06-30 | Hive |
| HF26 | 68,676,505 | 2022-10-11 | Hive |
| HF27 | 69,050,084 | 2022-10-24 | Hive |
| HF28 | 101,319,928 | TIME = 2025-11-19 (`next_hf_time()`) | Hive |
| HF29 | 150,000,000 (converter threshold for converted chains, not a mainnet activation block) | none on mainnet (placeholder default `TIME` 2100-01-01, `1_29.hf:11`) | Hive; defined since 1.28.8, inactive on mainnet |

## Discrepancies and Potential Issues

1. **HF28 block number (100,000,000 at 1.28.7) is converter-only, not an activation parameter; the mismatch is resolved in 1.28.8.** Through 1.28.7, unlike HF1-27, whose `_BLOCK` constants record the actual mainnet activation block, HF28's was a pre-chosen round number. Since 1.28.8 (commit `3e72e1bf1`) `HIVE_HARDFORK_1_28_BLOCK` is 101,319,928, the actual activation block (`hardfork_block.hpp:30`), and the added `HIVE_HARDFORK_1_29_BLOCK` = 150,000,000 is the converter's HF29 threshold for converted chains, not a mainnet activation block (`hardfork_block.hpp:31`). Both are consumed solely by `blockchain_converter` (`converter.cpp:302`). Live activation is governed entirely by `next_hf_time()` + witness supermajority. There is no coordination mechanism tying live activation to a block number - the two are independent.

2. **HF18 is effectively empty (verified).** No migration, no sub-feature aliases, no `has_hardfork(HIVE_HARDFORK_0_18)` anywhere — only `init_hardforks` registration and an empty `case`. Same timestamp as HF17; purely a version-number bump.

3. **`h23_balances` persists permanently.** HF24 restoration reads without erasing (`database.cpp:1662-1704`), so the `hardfork_property_object` carries the balance records of every cleared account (at most 328) in shared memory indefinitely - dead weight after HF24, but it also leaves the door open for a future restore.

4. **HF23 TAPOS reset is commented out.** The block-summary reset (`database_hardfork.cpp:454-464`) is disabled because it was "ineffective" and "breaks live 5M mirrornet." So the Steem→Hive fork did not clear TAPOS; replay separation relied on the HF24 chain-ID change.

5. **Version comparison is non-commutative across the major-0/1 boundary.** `version.hpp:60-61`'s `val &= 0x01FFFFFF` is inert (it cannot set a major bit via AND), so the equivalence only fully works when the major-0 operand is on the left. `version(0,N) == version(1,N)` is true but `version(1,N) == version(0,N)` is false. The witness `running_version` check (`database.cpp:2546`) is unaffected because both directions resolve to "do not reject" at the HF24 cutover; the quirk is latent, not an observed fault. (Out of scope for this part: a full audit of every `version` comparison across plugins/p2p to confirm none depends on the broken branch, a candidate for a dedicated zoom.)

6. **HF20 defines an unused `ACTUAL_TIME`.** `HIVE_HARDFORK_0_20_ACTUAL_TIME` (`0_20.hf:25-28`) has no `.cpp`/`.hpp` consumer; at 1.28.11 the pre-1.24 signature behavior it once keyed is bundled in `pre_hf_1_24_rules`. Harmless but vestigial.

## Open Questions

All four prior open questions are now resolved:

1. **~~What prevents HF28 from activating before block 100,000,000? How are the block number and time coordinated?~~** *Resolved.* Nothing about block 100M participates in live activation. Live activation is purely `next_hardfork_time <= head_block_time()` plus the voted `next_hardfork` version (`database_hardfork.cpp:120-138`). The `HIVE_HARDFORK_1_28_BLOCK` constant is consumed only by the offline `blockchain_converter` (`converter.cpp:302,590-596`); it and the time are not coordinated because they serve different tools (offline replay vs. live chain). Since 1.28.8 the constant no longer holds 100,000,000 but the actual activation block 101,319,928, recorded after the fact like the HF1-27 constants (`hardfork_block.hpp:30`).

2. **~~Will HF28 activate at block 100M? Is the block number used for activation?~~** *Resolved.* The block number is never used for live activation (no `libraries/chain` reference); the code ties activation to `next_hf_time()` + witness vote, not to a block height. Since 1.28.8 the code records that HF28 activated at block 101,319,928 (`hardfork_block.hpp:30`, commit `3e72e1bf1`), not at block 100M.

3. **~~Are there other "empty" hardfork slots besides HF18?~~** *Resolved.* No. HF18 is the unique hardfork with neither a one-time migration nor any sub-feature/`has_hardfork()` consumer. The other migration-less hardforks (5, 7, 11, 13, 14, 15, 22, 27) all gate runtime behavior through aliases, HF11 and partly HF7 through their bare constants (see One-Time Migrations Summary) - including HF27, whose single gate is the *named* flag `_FIX_TIMESHARE_WITNESS_SCHEDULING`. HF29, defined since 1.28.8 and inactive on mainnet, has a one-time migration since 1.28.10 and eleven named switches, listed in HF29 (Defined Since 1.28.8, Inactive on Mainnet).

4. **~~What happens to `h23_balances` after HF24? Could a future hardfork restore more?~~** *Resolved.* `restore_accounts()` reads but never erases (`database.cpp:1671-1702`), so the map permanently retains every cleared account (at most 328) (only the 51 in `get_restored_accounts()` were credited back, and only their liquid HIVE/HBD; vesting-derived HIVE was never recorded per account). The data persistence means a future hardfork could call `restore_accounts()` with a new set to restore additional accounts.

**Remaining (minor / out of scope):** A complete audit of every `version`/`hardfork_version` comparison outside `libraries/chain` (plugins, p2p handshake, wallet) to confirm none relies on the non-commutative branch-B path (Discrepancy #5) would belong in a dedicated zoom rather than this part.
