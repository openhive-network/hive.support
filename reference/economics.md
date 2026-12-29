# Hive Economic Model Reference

Source: hive-core release 1.28.11 (`523aafd5cd`). All formulas verified against source code.

---

## Inflation

Started at 9.78% (HF16 model), decreasing 0.01% every 250,000 blocks (~8.68 days): at block B the rate is `max(978 - floor(B / 250000), 95)` basis points, so about 5.73% around block 101.3M (HF28, November 2025) and about 5.4% at 110M blocks. Floor: 0.95% at block 220,750,000 (~March 2037). Read the live value from the formula and the current head block, never from a cached "current rate".

```
inflation_rate = max(978 - floor(head_block_num / 250000), 95)   // basis points
new_hive = virtual_supply * inflation_rate / (10000 * 10512000)  // per block
```

HF28+: the `virtual_supply` of this formula is a local value without the treasury's HBD, to prevent a feedback loop: `(current_hbd_supply - treasury HBD balance) * median price + current_supply` (`database.cpp:1973-1983`). The `virtual_supply` field of the dynamic global properties still counts all HBD (`database.cpp:3143-3144`), so used here it overstates the inflation.

**Distribution (post-HF21):**

| Recipient | Share | Paid As |
|-----------|-------|---------|
| Content rewards | 65% | Added to reward pool |
| Vesting fund | 15% | Added to the vesting fund without new VESTS (each VEST gains HIVE value) |
| DHF (treasury) | 10% | Converted to HBD at median price |
| Witnesses | 10% (remainder) | HP, weighted by schedule type |

---

## Reward Distribution

Single reward fund ("post"): since 1.28.8 it exists from genesis (at 1.28.7 HF17 created it), and the decaying `recent_claims` payout model applies since HF17. Reward pool tracks `reward_balance` (HIVE) and `recent_claims` (uint128; each block subtracts `recent_claims * elapsed / 15 days`, HF19+).

### Post Payout Calculation

```
claim = rshares                          // linear curve (HF25+)
payout = reward_balance * claim / recent_claims
if payout < 0.020 HBD equivalent: payout = 0   // dust threshold
```

| Parameter | Value |
|-----------|-------|
| Cashout window | 7 days |
| Dust threshold | 0.020 HBD |
| Author/curator split | 50% / 50% (HF21+) |
| Reward curve | Linear (both author and curation, HF25+) |
| Claims decay | `recent_claims * elapsed / 15 days` subtracted each block (HF19+; 30 days HF17-HF19) |

### Author Payout Split

Author's 50% is split between HBD and HP based on `percent_hbd` setting and `hbd_print_rate`:

```
hbd_hive = author_tokens * percent_hbd / (2 * 10000)
vesting_hive = author_tokens - hbd_hive
to_hbd = hbd_hive * hbd_print_rate / 10000   // converted to HBD at the median price; the rest of hbd_hive is paid as HIVE
```

Since HF17 the HBD, the HIVE and the VESTS go to the author's reward balances and must be claimed (`claim_reward_balance_operation`).

---

## Curation

Curators split 50% of post rewards proportional to their `vote_weight / total_vote_weight`. Paid as HP.

### Vote Timing Weight (HF25+)

| Window | Weight |
|--------|--------|
| 0-24 hours | Full (1x) |
| 24-72 hours | Half (1/2x) |
| 72+ hours | One-eighth (1/8x) |

Last 12 hours before cashout (HF20+): the rshares of every vote, downvotes included, scale linearly to 0; no vote is rejected. Before HF20 a vote that raised the voter's rshares on the comment was rejected in that window (from HF17; in the last minute from HF7).

### Votes to rshares (HF28+ stable vote)

```
used_mana = effective_vesting_shares * abs_weight * 86400 / 10000
used_mana = ceil(used_mana / (vote_power_reserve_rate * 432000))
rshares = max(0, used_mana - 50000000)   // dust threshold per vote
```

| Parameter | Value |
|-----------|-------|
| Mana regeneration | 5 days (432,000s) |
| Vote dust threshold | 50,000,000 rshares |
| Downvote pool | 25% of upvote mana (separate pool, HF21+) |
| Unclaimed curation | Stays in reward pool (HF20+) |

---

## HBD Interest

Paid on **savings HBD only** (HF25+). Rate = dgpo `hbd_interest_rate` (basis points APR): the median of the scheduled witnesses' votes (21 per round on mainnet: 20 elected + 1 timeshare, each property sorted separately, element `size()/2`), copied to the dgpo when the schedule becomes current (since HF28; before HF28 when the median is computed) (Part 07, section Interest Rate). A witness outside the top 20 counts only in rounds where it holds the timeshare slot, so when its value decides the 11th smallest the rate can change from one round to the next.

```
hbd_seconds += balance * elapsed_seconds
interest = hbd_seconds / 31536000 * rate / 10000    // simple within interval
// paid (and hbd_seconds reset) at the first savings-HBD adjustment, even a zero one, more than 30 days after the last payment; an account never paid has no 30-day wait (database.cpp:3574-3594)
```

| Parameter | Value |
|-----------|-------|
| Compound interval | Over 30 days: interest is paid at the first savings-HBD adjustment more than 30 days after the last payment (`database.cpp:3578`) |
| Eligible balance | Savings only (HF25+) |
| Default rate | 10% APR (1000 bps) |
| Type | Simple within interval, discrete compound across intervals |

---

## Conversions

### HBD to HIVE (convert_operation)

| Property | Value |
|----------|-------|
| Fee | None |
| Delay | 3.5 days |
| Price used | Median at completion time |
| Effect | HBD burned, HIVE created |

### HIVE to HBD (collateralized_convert_operation, HF25+)

| Property | Value |
|----------|-------|
| Fee | 5% |
| Collateral | 200% (user locks 2x HIVE) |
| Immediate payout | 50% of collateral converted to HBD at rolling minimum price minus fee |
| Settlement | 3.5 days later; excess collateral returned, required HIVE burned |
| Blocked when | `hbd_print_rate == 0` (HBD share at or above 20% since HF26), or the new HBD would push the HBD share over `hbd_stop_percent` |

If at settlement the required HIVE exceeds the collateral (the market median HIVE price at settlement is below half the minimum price used at the request; the 5% fee applies at both steps and cancels, `hive_evaluator_transfer.cpp:510-511`, `database_conversion.cpp:109-110`), all collateral is burned (insufficient collateral edge case -- HBD already in circulation).

---

## HBD Supply Management

### Print Rate (Soft Throttle)

```
hbd_percent = hbd_as_hive / virtual_supply   // since HF24 both without treasury HBD: a local value, not the dgpo field (database.cpp:3121-3128)
HF26+: start == stop == 20%  --> binary switch (100% or 0% HBD printing)
```

No gradual throttle since HF26. HBD payouts switch entirely to HIVE when the HBD share reaches 20% (`hbd_percent >= hbd_stop_percent`).

### Hard Cap (Haircut Rule)

At 30% of market cap (HF26+), `current_median_history` is artificially inflated to make HBD-to-HIVE conversions less favorable. `market_median_history` (true median) is unaffected.

Treasury HBD is excluded from the HBD share that sets the print rate since HF24 (`calculate_HBD_percent`) and from the hard-cap computation since HF25.

---

## DHF Funding

### Funding Sources
1. 10% of inflation (converted to HBD)
2. Daily 0.05% of treasury HIVE converted to HBD (HF24+)
3. Beneficiary rewards directed to treasury
4. Direct transfers (HBD; since HF24 also HIVE, converted to HBD at the median price on arrival)
5. Proposal creation fees (10 HBD, plus 1 HBD per day of runtime beyond 60 days since HF24)

### Proposal Payments

```
daily_budget = treasury_hbd / 100                 // 1% of treasury per day
budget = daily_budget * passed_seconds / 86400    // passed_seconds since the last hourly maintenance run (last_budget_time, reset by every run, global_property_object.hpp:122-126), normally 3600
```

Proposals sorted by total stake-weighted votes (descending). Paid in order until budget exhausted. Proposals with 0 votes are skipped. "Return proposal" is a convention (not code) that acts as a funding threshold.

HF29 switch `FIX_DHF_DAILY_PAY_OVERFLOW` (defined since 1.28.10, inactive on mainnet; Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)): `create_proposal` rejects a `daily_pay` above `HIVE_PROPOSAL_MAX_DAILY_PAY` = 292471208677, i.e. 292,471,208.677 HBD (`dhf_evaluator.cpp:90-94`, `libraries/protocol/include/hive/protocol/config.hpp:471`); HF29's one-time migration lowers the `daily_pay` of every existing proposal above that bound to it, with no virtual operation (`database_hardfork.cpp:511-528`).

| Parameter | Value |
|-----------|-------|
| Payment interval | 1 hour |
| Daily budget | 1% of treasury HBD |
| Treasury HIVE conversion | 0.05%/day to HBD |

---

## Vesting / Power Down

### Power Up (HIVE to HP)

```
vesting_share_price = total_vesting_shares / total_vesting_fund_hive
new_vests = hive_amount * vesting_share_price
```

With empty pools the price is 1 VESTS per HIVE (`VEST_price(1000000, 1000)` in satoshis, the genesis price); HF1 multiplied all VESTS by 1,000,000 (Part 01, Key Discovery 10). Since then the VESTS-per-HIVE ratio falls over time as vesting rewards add HIVE without creating VESTS, though not strictly: claimed reward VESTS enter the pools at the account's own ratio (Part 07, section Power Up).

30-day delayed voting after power-up (HF24+), effectively just over 29 to 30 days since new VESTS are kept in daily buckets (Part 14, Key Discovery 6) -- affects governance weight only.

### Power Down (HP to HIVE)

```
weekly_installment = requested_vests / 13    // rounded up (HF21+)
hive_per_installment = installment_vests / vesting_share_price
```

| Parameter | Value |
|-----------|-------|
| Installments | 13 weekly (HF16+) |
| Interval | 7 days |
| Max withdraw routes | 10 |
| Cancel | Set vesting_shares = 0 |

---

## Price Feed

Witnesses publish HIVE/HBD price feeds. Updated hourly (every 1,200 blocks).

```
Collect feeds from scheduled witnesses (max age: 7 days)
Require >= 7 valid feeds
Median of hourly medians over 3.5-day window (84 entries)
```

Node policy since 1.28.10, not a rule for blocks: a node in control (`is_in_control()`: a new transaction from the API or P2P, or a block it produces) refuses a feed from `feed_publish`, or an `hbd_exchange_rate` (legacy `sbd_exchange_rate`) of `witness_set_properties`, that is more than 100 times above or below `market_median_history` once that median is set, in builds without `IS_TEST_NET` (mainnet, mirrornet; testnet builds take the limit from the `alternate-chain-spec` key `max_feed_deviation_from_median`, 0 = off by default), while blocks of other producers, replay and the re-application of pending transactions skip the check (`hive_evaluator.cpp:36-57`, called at `:213` and `:642`; `testnet_blockchain_configuration.hpp:48-50`; Part 04, section feed_publish_evaluator).

| Field | Description |
|-------|-------------|
| `current_median_history` | Median price (may be adjusted by hard cap) |
| `market_median_history` | True median (no hard cap adjustment) |
| `current_min_history` | Rolling minimum (used for collateralized conversion) |
| `current_max_history` | Rolling maximum; the hard-cap correction can raise it (`database.cpp:2766-2767`) |

---

## Block Processing Order (Economic Operations)

```
1. clear_expired_orders
2. clear_expired_delegations  -- return VESTS of reduced or removed delegations after their return period
3. update_witness_schedule
4. update_median_feed         -- price update
5. update_virtual_supply      -- recalculate virtual supply
6. clear_null_account_balance -- burn what `null` holds (HF14+)
7. consolidate_treasury_balance -- old treasury balances to the current treasury (HF24+)
8. process_funds              -- INFLATION (create new HIVE)
9. process_conversions        -- HBD/HIVE conversion settlements
10. process_comment_cashout   -- REWARD PAYOUTS
11. process_vesting_withdrawals -- POWER DOWN installments
12. process_savings_withdraws
13. update_virtual_supply     -- cover HBD changes
14. process_proposals         -- DHF PAYMENTS
15. process_recurrent_transfers
```

Economic steps only; the full per-block order is in Part 07, section Block Processing Order.

---

## Notable Design Details

- **HF26 print rate cliff**: `start == stop == 20%` creates binary on/off, no gradual throttle
- **Collateralized conversion uses different prices**: immediate = `current_min_history` (conservative), settlement = `market_median_history` (true median, not hard-cap-corrected)
- **Interest is discrete compound**: simple within each accrual period, which ends at the first savings-HBD adjustment more than 30 days after the last payment; it compounds only at those payments
- **Dust threshold is per-vote**: 50M rshares subtracted from each vote individually; small accounts can have zero-impact votes
- **Witness pay is unequal**: weighted by schedule type (elected/timeshare/miner) and normalization factor
