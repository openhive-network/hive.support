# Findings: Consensus Mechanisms — Block Production, Witness Schedule, Fork Resolution

## Summary

Hive uses Delegated Proof of Stake (DPoS) with 21 active witnesses producing blocks every 3 seconds. The consensus layer is built on five interacting subsystems: (1) witness scheduling via a virtual-time fair queuing algorithm, (2) a 200ms polling production loop in the witness plugin, (3) a single dedicated writer thread in the chain plugin that serializes all state mutations through FIFO queues served in strict priority (blocks first, then, since 1.28.10, fast confirms, then other transactions), (4) an in-memory fork database tracking competing chains with longest-chain selection (since 1.28.10 a block of another branch is checked against the state at its fork point before it is stored: refused, kept unchecked within bounds, or stored as any block), and (5) a 75%-of-witnesses irreversibility threshold with HF26 "fast confirm" acceleration.

All code verified directly from `libraries/chain/`, `libraries/plugins/chain/`, `libraries/plugins/witness/`, `libraries/plugins/queen/`, `libraries/plugins/debug_node/`, `libraries/plugins/p2p/` and `libraries/net/` in the hive-core repository at release 1.28.11 (`523aafd5cd`).

---

## Chain Plugin Thread Model and Write Queues

All blockchain state mutations (P2P blocks, transactions, and block-generation requests) are processed by a **single dedicated writer thread** named `write_queue` (`chain_plugin.cpp:592-890`, thread name set at :622-623). Other threads (P2P, API/webserver, witness timer) never mutate chain state directly; they enqueue requests and (usually) wait on a promise. The exception is the debug node API, whose write methods run on the API thread under the write lock (`debug_node_api.cpp:155-161`, `json_rpc/utility.hpp:58-69`).

### Three queues, strict priority

Since 1.28.10 three plain FIFO queues guarded by one mutex (`chain_plugin.cpp:253-348`):

| Queue | What goes in | Enqueued by |
|-------|-------------|-------------|
| `priority_write_queue` | P2P/sync blocks, block-generation requests | `accept_block()` `chain_plugin.cpp:2449`, `push_generate_block_request()` :2600, `queue_generate_block_request()` :2616 |
| `fast_confirm_write_queue` (since 1.28.10) | Fast confirms of the shape the node accepts (see Fast Confirm Mechanism), at most `2 * HIVE_MAX_WITNESSES` = 42 waiting per sender (`transaction_flow_control::get_sender()`: the delivering peer's node key, empty for local submissions), and only while none of that sender's fast confirms waits in `write_queue` | `add_to_transaction_write_queue()` `chain_plugin.cpp:291-318` (limit :273) |
| `write_queue` | Other transactions (API and P2P); also a sender's fast confirms beyond its room in the lane, and its later ones until those have drained | `add_to_transaction_write_queue()`, called by `accept_transaction()` `chain_plugin.cpp:2479`, `:2491` (boost or fc promise) and `queue_transaction()` :2519, :2525 |

The worker takes each item from the first non-empty queue in that order (`pop_write_request()`, `chain_plugin.cpp:333-348`, called at :722 and again inside the batch loop at :820). **Blocks therefore always jump ahead of any backlog of pending transactions, and fast confirms in the lane ahead of other transactions**, but there is no further prioritization inside a queue.

### Entry points and blocking behavior

| Entry point | Queue | Blocks caller? | Caller |
|-------------|-------|----------------|--------|
| `chain_plugin::accept_block(p2p_block_ctrl, syncing)` | priority | yes - until TXS_EXECUTED / FORK_IGNORE / failure; returns `block_ctrl->forked()` (`chain_plugin.cpp:2457`); since 1.28.8 a block more than 1 s ahead of the local clock is first held for up to 4 s (5 s limit minus 1 s lead) before it is queued (see Entry Points and Skip Flags by Source) | p2p_plugin `handle_block` (`p2p_plugin.cpp:180-214`) |
| `chain_plugin::accept_transaction(full_tx, lock_type)` | normal or (since 1.28.10) fast-confirm lane | yes - until tx applied/failed; since 1.28.10 it also throws when a fast confirm was ignored rather than recorded (`chain_plugin.cpp:2498-2507`) | API broadcast, through `determine_encoding_and_accept_transaction` |
| `chain_plugin::queue_transaction(trx_ctrl)` | normal or (since 1.28.10) fast-confirm lane | no | fire-and-forget broadcasters (colony plugin); since 1.28.10 also P2P transactions: p2p_plugin `submit_transaction` (`p2p_plugin.cpp:282-304`, uses `lock_type::fc`) sets the sender to the delivering peer's node key and gets the outcome back by callback when the writer is done (`p2p_plugin.cpp:44-62`) |
| `chain_plugin::push_generate_block_request(ctrl)` | priority | yes — until APPLIED phase (`block_flow_control.cpp:265-272`) | witness plugin `maybe_produce_block` (`witness_plugin.cpp:538`) |
| `chain_plugin::queue_generate_block_request(ctrl)` | priority | no (`chain_plugin.cpp:2609-2619`) | queen plugin (called from *within* the writer thread - blocking would deadlock) |
| `determine_encoding_and_accept_transaction` | normal or (since 1.28.10) fast-confirm lane | yes | API JSON path: tries HF26 serialization first, retries with legacy pack on `transaction_auth_exception` (`chain_plugin.cpp:2529-2564`); since 1.28.10 it first refuses a fast confirm not of the accepted shape and a transaction over the signature-count cap (see Transaction Application Chain), and gives no fast confirm to the worker thread pool (`chain_plugin.cpp:2536-2542`) |

### Sync mode vs live mode

The worker starts in **sync mode** (if P2P is enabled) and drains the queues as fast as possible while holding the write lock. It switches to **live mode** when the head block time comes within 1 minute of system time (`get_time_gap_to_live_sync`, `chain_plugin.cpp:578-583`; `force_live_sync` config skips the wait). On the transition it calls `db.notify_end_of_syncing()` and `default_block_writer->set_is_at_live_sync()` (:828-837); `notify_end_of_syncing` flushes state and the external storages and, outside testnet builds, switches the state flush interval to `flush-state-interval-live` (default 1 block; an option since 1.28.8, fixed at 1 at 1.28.7; `database.cpp:1089-1104`, `chain_plugin.cpp:1879-1880`).

In live mode the worker voluntarily releases the write lock after `write_lock_hold_time` to let reader (API) threads in (`chain_plugin.cpp:778-807`):

- Default: `HIVE_BLOCK_INTERVAL * 1000 / 6` = **500ms** (`chain_plugin.cpp:352`)
- Witness nodes with configured witnesses+keys raise it to 1/3 of block interval = **1000ms** (`witness_plugin.cpp:666-668` via `set_write_lock_hold_time`)

Note: the loop's design comment (`chain_plugin.cpp:655-666`) mentions a 10ms sleep after yielding the lock; no such sleep exists in the loop body: the thread goes straight back to the queues, takes the next item and requests the write lock again, and waits on the condition variable only when all write queues are empty (`chain_plugin.cpp:687-730`). (Stale comment, behavior is harmless.)

If P2P is disabled but work is enabled (e.g. queen mode), the worker runs in "API mode" (`chain_plugin.cpp:633-645`). When `--stop-at-block` is reached with P2P on and no `--exit-at-block`, the writer logs "entering API mode" and sets a stop request that makes `is_running()` false, so it leaves its loop once its write queues are empty while the application keeps running; otherwise it requests an interrupt (`chain_plugin.cpp:753-776`, `:568-576`, `:712-718`); a writer that starts in API mode calls `db.notify_end_of_syncing()` at once, since 1.28.8 under the write lock (`chain_plugin.cpp:638-640`). With no new data for 30 seconds (10 x block interval) it logs a "No P2P data (block/transaction) received" warning, or a debug-level "No activity" message when P2P is disabled (`chain_plugin.cpp:626-627`, `:673-684`). The writer also reports a utilization breakdown (waiting for work / locks / processing transactions / blocks) every 30 seconds (`chain_plugin.cpp:840-864`).

### Where blocks are actually processed

A `write_request_visitor` (`chain_plugin.cpp:432-566`) dispatches each dequeued item:

- **P2P block** → `cp.push_block(*p2p_block_ctrl, skip_flags)` (:471)
- **Transaction** -> `cp.push_transaction(full_tx, skip_nothing, tx_ctrl->can_be_held())` (`chain_plugin.cpp:497`); since 1.28.10 its result says whether the transaction is to be relayed (`set_relay()`, :498; held transactions: see Pending Transaction Reapplication), and a fast confirm that was ignored rather than recorded is marked ignored (:499-507); separate catch branches count auth failures and RC failures for block stats (`chain_plugin.cpp:513-522`)
- **Generate request** -> `cp.block_generator->generate_block(ctrl)` (`chain_plugin.cpp:549`) - the block generator is the witness plugin's registered `block_producer` (`witness_plugin.cpp:635`, the only registration in the tree); the chain plugin holds one generator, and a later registration replaces the earlier one with a warning (`chain_plugin.cpp:2667-2676`)

The visitor accumulates incoming-transaction counters between blocks and passes them to `on_write_queue_pop` when the next block is popped (`chain_plugin.cpp:448-455`), which is how per-block stats know how many transactions arrived "before" the block.

---

## Block Flow Control

`block_flow_control` (`block_flow_control.hpp:116-221`) wraps a block being processed, tracks its progress through phases, collects timing statistics, and releases the caller's promise at the right moment. Subclasses cover each block source.

### Phases

```
REQUEST      request created (default)
START        picked from worker queue          on_write_queue_pop()
FORK_DB      inserted into fork database       on_fork_db_insert()
FORK_APPLY   fork switch required              on_fork_apply()   (was_fork = true)
FORK_IGNORE  block on shorter fork — ignored   on_fork_ignore()  (was_ignored = true)
FORK_NORMAL  extends active fork               on_fork_normal()
TXS_EXECUTED all block transactions applied    on_end_of_transactions()
APPLIED      block fully applied               on_end_of_apply_block()
END          pending reapplied, all done       on_end_of_processing()
```

(`block_flow_control.hpp:135-146`, transitions in `block_flow_control.cpp:60-121`. END is only entered if no exception occurred and phase reached APPLIED, :119-120.)

Since 1.28.10 three more outcomes enter FORK_IGNORE, each also setting a flag of its own: `on_fork_refuse()` (the block was not stored), `on_fork_producer_refuse()` (it cannot be valid on its branch; also counts as refused) and `on_fork_unchecked()` (it was kept unchecked, or dropped by the bounds on unchecked blocks) (`block_flow_control.cpp:83-99`, `block_flow_control.hpp:159-167`, `:193-195`; when each happens: Fork Database and Resolution).

### Subclasses and their differences

| Class | Buffer tag | Promise released at | Notes |
|-------|-----------|--------------------|-------|
| `generate_block_flow_control` | `gen` | APPLIED (`on_end_of_apply_block`, `block_flow_control.cpp:265-272`) or failure | Releasing earlier would let the witness loop see stale state and try to produce the same block again (comment :269-272). Work-time stats end at FORK_DB insert (:258-263). |
| `witness_generate_block_flow_control` (witness plugin subclass) | `gen` | same | Overrides `on_fork_db_insert()` to **broadcast the block via P2P as soon as it enters the fork DB**, before it is applied (`witness_plugin.cpp:115-134`); since 1.28.10 through `broadcast_block_without_waiting()`, which queues the block for the P2P thread to broadcast and does not wait for it (`p2p_plugin.cpp:923-932`, `libraries/net/node.cpp:10519-10522`) |
| `queen_generate_block_flow_control` (queen plugin subclass) | `queen` | n/a (nobody waits) | `skip_transaction_reapplication() == true`; recalculates stats against block timestamp (`queen_plugin.cpp:72-96`) |
| `debug_generate_block_flow_control` (debug_node plugin subclass) | `debug` | same as `gen` when queued with `push_generate_block_request`; no promise when the plugin calls the block producer itself under the caller's write lock (the `debug_node_api` path, `debug_node_plugin.cpp:412-435`, `debug_node_api.cpp:62-66`) | Since 1.28.8 `skip_transaction_reapplication()` returns the `skip_tx_reapplication` argument of the C++ `debug_generate_blocks` (default false; `debug_node_api` does not pass it), so unit tests can build blocks through the queen fast path; the stats report is printed only when the plugin's logging is on (`debug_node_plugin.cpp:34-60`) |
| `p2p_block_flow_control` | `p2p` | TXS_EXECUTED (`block_flow_control.cpp:296-301`), FORK_IGNORE (:289-294), or failure | **The P2P thread resumes before post-block processing and pending reapplication** — those run on the writer thread while P2P fetches the next block. Work-time stats end at the same points. |
| `sync_block_flow_control` | `sync` | same as p2p | Suppresses the per-block stats report unless the block is within `HIVE_UP_TO_DATE_MARGIN__BLOCK_STATS` = 20s of now (`block_flow_control.cpp:314-324`, `protocol/config.hpp:434`) - avoids log spam slowing down sync |
| `existing_block_flow_control` | `old` | n/a | For already-known blocks: used when a **fast confirm triggers a fork switch** (`chain_plugin.cpp:1249`) and in tests |

In block-stats reports the buffer tag is replaced by `broken` (an exception, or the block did not reach the END phase), `forked`, or `ignored` (`block_flow_control.cpp:175-183`); `ignored` is the tag of a stored block on a fork that is not longer than the current chain, and of a repeated block: it is not applied, but the chain plugin still calls `on_end_of_apply_block()` and the restorer `on_end_of_processing()`, so it passes from FORK_IGNORE to END (`sync_block_writer.cpp:458-467`, `chain_plugin.cpp:1380-1384`, `db_with.hpp:249`). Reports include offset from block timestamp, wait/work/cleanup times, and before/after transaction counts (`block_flow_control.cpp:170-247`); report type/output configured via `block-stats-report-type/-output` (`chain_plugin.cpp:1885-1886`, applied at :2227). Outputs: `DLOG`, `ILOG` (default), `NOTIFY`, `LOG_NOTIFY` (alias `BOTH`) and, since 1.28.8, `JSONL`, which appends each report as one JSON line to `block_stats.jsonl`, opened by a relative name, so in the node's working directory (`block_flow_control.cpp:13-19`, `:46-57`, `:148-154`). Since 1.28.10 no report at all is written for a block that was refused or kept unchecked (`block_flow_control.cpp:131-133`).

---

## Block Production Flow

### Overview: From "Witness's Turn" to "Block in Chain"

1. **Witness plugin polls** every 200ms (`schedule_production_loop()` in `witness_plugin.cpp:389-400`)
2. **Slot check**: converts current time to slot number, looks up scheduled witness for that slot
3. **If it's our turn**: verify private key available, check network participation rate
4. **Enqueue generation request** to the priority write queue and wait
5. **Writer thread generates block**: re-applies pending transactions, creates signed block
6. **Push through fork DB**: same `push_block` pipeline as P2P blocks
7. **Broadcast**: P2P broadcast fires at fork-DB insert (before apply finishes)
8. **Apply block**: full `_apply_block()` pipeline; witness thread resumes at APPLIED
9. **Fast confirm** (HF26+): on `notify_finish_push_block`, locally-represented scheduled witnesses broadcast approval transactions

### Witness Plugin Production Loop

The witness plugin uses a **timer-based polling loop** with a 200ms cycle:

```
BLOCK_PRODUCTION_LOOP_SLEEP_TIME = 200,000 microseconds (200ms)
BLOCK_PRODUCING_LAG_TIME = 750ms (max acceptable production delay)
```

**`schedule_production_loop()`** (`witness_plugin.cpp:389-400`):
- Sets async timer aligned to the next 200ms boundary (minimum 50ms sleep)
- On expiry, calls `block_production_loop()`

**`block_production_loop()`** (`witness_plugin.cpp:402-487`):
- Checks if past genesis time
- Calls `maybe_produce_block()`, logs the outcome per `block_production_condition`
- On `unknown_hardfork_exception` (node out of date) or cancellation: stops production and interrupts the app (`witness_plugin.cpp:420-434`)
- Reschedules itself unless production was stopped that way or the writer thread finished (`witness_plugin.cpp:482-485`); a timer wait that ends with an error (for example after `_timer.cancel()` at shutdown) returns at once without rescheduling (`witness_plugin.cpp:404`)

**Production decision data** is precomputed and cached in a mutex-guarded `produce_block_data` struct, refreshed by `update_produce_block_data()` (`witness_plugin.cpp:330-387`) after every pushed block (`on_finish_push_block` :327) and when keys/witnesses change. The decision logic:

1. If production not enabled: enable it once `get_slot_time(1) >= now` (i.e. chain caught up), else `not_synced` (:345-351)
2. Get scheduled witness for the slot: `scheduled_witness = _db.get_scheduled_witness(slot)`
3. Check it is one of our configured witnesses — **skipped entirely in queen mode** (`if( not _queen_mode && _witnesses.find(...) == end ) return not_my_turn;` :353-356)
4. Look up the witness's on-chain `signing_key` and find the matching private key (`no_private_key` if absent)
5. Check participation: `witness_participation_rate() >= _required_witness_participation` (`low_participation` if not; default 33%, `witness_plugin.cpp:33`)

The full condition enum: `produced, not_synced, not_my_turn, not_time_yet, no_private_key, low_participation, lag, exception_producing_block, wait_for_genesis`.

**`maybe_produce_block()`** (`witness_plugin.cpp:489-546`):
- Time check adds a 500ms buffer: `now = fc::time_point::now() + 500ms` (:497)
- If the cached slot time is still in the future → `not_time_yet`
- **Lag handling** (:508-527): if `now` (the wall clock plus 500 ms, in whole seconds, `witness_plugin.cpp:496-497`) is more than 750ms past the cached slot time, i.e. from about 500 ms of real time after the slot, recompute production data for the *next future slot* (rounded up by whole block intervals) under a 200ms-bounded read lock; if it was actually our turn, report `lag` and skip producing for that slot
- If it's our turn: create a `witness_generate_block_flow_control` and call `_chain_plugin.push_generate_block_request()`: **synchronous**; the witness thread waits until the block is applied so that the next loop iteration sees the new head (comment `witness_plugin.cpp:542-544`)

### Block Assembly

Generation happens on the writer thread in `block_producer::generate_block` -> `_generate_block()` (`block_producer.cpp:19-87`):

1. Re-verify slot and witness: `get_scheduled_witness(slot) == witness_owner` (:37-40)
2. Verify signing key matches witness object (unless `skip_witness_signature`) (:44-45)
3. Build header: `previous = head_block_id()`, timestamp = slot time, witness (:47-51)
4. **`adjust_hardfork_version_vote()`** (`block_producer.cpp:53`, `:89-111`): adds block header extensions - reported `version` if running version differs from witness record, and a `hardfork_version_vote` correcting the witness's on-chain vote to match the binary's next-known hardfork (or to *reject* an unknown future hardfork). Since 1.28.10 it is followed by `add_state_stamp()` (`block_producer.cpp:54`, `:113-126`), the producer side of the HF29 switch `STAMP_BLOCK_EXTENSION` (see Phase 6 below)
5. Select transactions by `generate_block_ctrl->skip_transaction_reapplication()`: normal path `apply_pending_transactions()`, fast path `fill_block_with_transactions()` for queen blocks and, since 1.28.8, debug-plugin blocks generated with `skip_tx_reapplication` (`block_producer.cpp:57-60`)
6. Create `full_block_type` from header + transactions + signer; size assert `<= HIVE_MAX_BLOCK_SIZE` unless `skip_block_size_check` (:69-74)
7. `generate_block_ctrl->store_produced_block(full_block)` then **`_chain.push_block(*generate_block_ctrl, skip)`** (:75-79) — the produced block goes through the same fork-DB/apply pipeline as a P2P block; a failure here logs `NOTIFYALERT!` (:83-84)

**Transaction selection** (`apply_pending_transactions`, `block_producer.cpp:128-233`):
- Rebuilds the pending session as **two nested undo sessions** (`_pending_tx_session.emplace(start_undo_session(), start_undo_session())` :152-154) — outer for the whole attempt, inner squashed per accepted transaction
- Sets the current witness (`dgp.set_current_witness(witness_owner)`) *before* applying transactions so evaluators know the producer, and squashes that change so a failing first transaction can't undo it (`block_producer.cpp:156-162`)
- Tx status: `TX_STATUS_GEN_BLOCK` (:166)
- Duplicate check: `skip_transaction_dupe_check` is set, so `_apply_transaction` neither checks nor fills the consensus `transaction_index`; the producer calls `is_known_transaction(trx_id)` itself, which looks in `transaction_index` (transactions of applied blocks) and in the in-memory `_pending_tx_index`, cleared first and refilled with every included transaction (`block_producer.cpp:168-172`, `:203-211`; `database.cpp:362-369`, `:2915-2937`)
- Per transaction, in pending order: skip if `runtime_expiration < when` (counted failed); skip if it would reach `maximum_block_size` (`new_total_size >= maximum_block_size`, counted unused); skip a known transaction (counted failed); apply in the inner session: on success squash and include, on exception undo and leave for post-block reapplication (`block_producer.cpp:179-224`)
- Stops early, at the next transaction, once more than `HIVE_BLOCK_GENERATION_POSTPONED_TX_LIMIT` = 5 have been skipped as oversize (`protocol/config.hpp:421`; `block_producer.cpp:181-182`)
- Block size accounting: `total_block_size = pack_size(header) + 4` then add each tx size (`block_producer.cpp:133-137`)

**Queen fast path** (`fill_block_with_transactions`, `block_producer.cpp:235-270`): no reapplication, no undo sessions: pending transactions are appended in order until the size limit (expired ones are skipped with a warning), relying on the assumptions the comment lists for queen mode (no source of transactions that could change authorization after the check made when a transaction was added to pending, no edge-case expiration, no deep forks that could fail to reapply all transactions; comment :240-245). Since 1.28.8 debug-plugin blocks can take this path too (`debug_generate_blocks` with `skip_tx_reapplication`, `debug_node_plugin.cpp:44`, `:363-364`; used by unit tests, `database_fixture.cpp:144-147`).

### Block Signing

- Block is signed via `fc::ecc::private_key` passed as `signer` to `full_block_type::create_from_block_header_and_transactions()`
- The signing key must match `witness_object.signing_key` on the witness's chain record
- Signing is skipped if `skip_witness_signature` flag is set (testing only)

### Post-Generation

1. **Fork DB insert** -> `witness_generate_block_flow_control::on_fork_db_insert()` broadcasts, since 1.28.10 via `p2p.broadcast_block_without_waiting(full_block)` (`witness_plugin.cpp:126-130`) - broadcast happens *before* the block is applied to state
2. **Apply** through `_apply_block()`; witness thread's promise releases at APPLIED
3. **Fast confirms** for other locally-represented witnesses are generated from the `notify_finish_push_block` handler (see Irreversibility)

---

## Queen Plugin (`queen_mode`)

The queen plugin (`libraries/plugins/queen/queen_plugin.cpp`) is a **benchmark/CI driver for builds with `USE_ALTERNATE_CHAIN_ID`** (testnet builds and converter/mirrornet builds, `cmake/hive_options.cmake:31-34`) that produces blocks as fast as transactions arrive instead of on the 3-second schedule. It cannot run on mainnet: `plugin_initialize` hard-fails unless built with `USE_ALTERNATE_CHAIN_ID` because "it has to turn off p2p" (`queen_plugin.cpp:273-275`).

Setup (`plugin_initialize`, `queen_plugin.cpp:268-297`):
- `_chain.disable_p2p(false)` — disables P2P but keeps the writer loop working ("API mode"; `chain_plugin.cpp:585-590` — the `false` keeps `is_work_enabled = true`)
- `_witness.enable_queen_mode()` (`witness_plugin.cpp:590-597`) — sets `_production_enabled = true` and `_queen_mode = true`

**What `_queen_mode` does in the witness plugin**: the flag makes the plugin **represent every scheduled witness** rather than only those in its config: the witness-identity check in `update_produce_block_data` is bypassed (`witness_plugin.cpp:355`), and the fast-confirm filter would treat all scheduled witnesses as local (:260), but that code runs only with `_is_p2p_enabled` (:245), which stays false under queen (P2P disabled, :675), so queen mode sends no fast confirms. The private key for each witness's signing key must still be present in `_private_keys` (practical on testnets where all witnesses use init keys). The normal 200ms production loop is *not* started (P2P disabled -> `plugin_startup` returns early, `witness_plugin.cpp:675-680`).

Production trigger (`on_post_apply_transaction`, `queen_plugin.cpp:98-127`): after each new/reapplied pending transaction, queen decrements its remaining block-size/tx-count budget (`queen-block-size`, `queen-tx-count` options; 0 = max/unlimited). When a transaction uses up the budget (the remaining block size is no longer larger than the transaction, or the transaction count reaches its limit, `queen_plugin.cpp:108`; so `queen-tx-count` 1 gives one-transaction blocks), it creates a `queen_generate_block_flow_control` with skip flags `skip_validate | skip_validate_invariants | skip_undo_block` and calls **`queue_generate_block_request`** (non-blocking: queen runs inside the writer thread via the signal, so the request lands in the priority queue and is the next item the writer takes, ahead of queued transactions, `chain_plugin.cpp:333-348`, `:820`).

Per-block bookkeeping (`prepare_for_new_block`, `queen_plugin.cpp:162-223`): resets budgets from `dgpo.get_maximum_block_size() - 256`, then scans up to 21 future slots for one it can sign: `no_private_key` slots are skipped by advancing production data one block interval (`_witness.update_production_data(next_slot_time + HIVE_BLOCK_INTERVAL)`), `low_participation` or no signable slot requests the node's shutdown (since 1.28.11 through the interrupt flag, `theApp.generate_interrupt_request()`). `on_fail_apply_block` also requests the node's shutdown: queen-produced blocks must never fail (:152-160). On shutdown it prints production statistics (:225-248).

---

## Witness Scheduling

### Schedule Structure

- **HIVE_MAX_WITNESSES** = 21 active witnesses per round
- Schedule stored in `witness_schedule_object` with a fixed 21-element array `current_shuffled_witnesses`
- Two schedule objects after HF26: current (ID 0) and future (ID 1)

### Witness Categories

| Category | Pre-HF17 | Post-HF17 | Selection Method |
|----------|----------|-----------|------------------|
| **Elected** (top voted) | 19 | 20 | Highest votes from `by_vote_name` index |
| **Miner** (PoW) | 1 | 0 | Top of `by_pow` index |
| **Timeshare** (runner-up) | 1 | 1 | Virtual time fair queuing from `by_schedule_time` index |
| **Total** | **21** | **21** | |

Constants from `config.hpp`:
```
HIVE_MAX_VOTED_WITNESSES_HF0  = 19     HIVE_MAX_VOTED_WITNESSES_HF17  = 20
HIVE_MAX_MINER_WITNESSES_HF0  = 1      HIVE_MAX_MINER_WITNESSES_HF17  = 0
HIVE_MAX_RUNNER_WITNESSES_HF0 = 1      HIVE_MAX_RUNNER_WITNESSES_HF17 = 1
```

### Schedule Recalculation

**Trigger**: Every `HIVE_MAX_WITNESSES` (21) blocks — approximately every 63 seconds.

```cpp
// witness_schedule.cpp:512
if( (db.head_block_num() % HIVE_MAX_WITNESSES) == 0 )
```

**Algorithm** (`update_witness_schedule4()` in `witness_schedule.cpp:218-503`):

1. **Select elected witnesses** (`witness_schedule.cpp:223-237`):
   - Iterate `by_vote_name` index (descending by votes, ascending by name)
   - Skip disabled witnesses (empty signing key) after HF14
   - Take top `max_voted_witnesses`

2. **Select miner witnesses** (`witness_schedule.cpp:241-271`):
   - Iterate `by_pow` index
   - Skip if already elected or disabled
   - Remove from PoW queue after processing
   - Take `max_miner_witnesses`

3. **Select timeshare witnesses** (`witness_schedule.cpp:275-297`):
   - Iterate `by_schedule_time` index (virtual time ordering)
   - Skip if already elected, miner, or disabled
   - Fill remaining slots to reach 21

4. **Update virtual times** (`witness_schedule.cpp:301-322`):
   - Advance all processed witnesses' virtual_last_update to new_virtual_time
   - Recalculate virtual_scheduled_time: `new_virtual_time + LAP_LENGTH / (votes + 1)`
   - If overflow detected: `reset_virtual_schedule_time()` sets the current virtual time and every witness's `virtual_position` and `virtual_last_update` to 0, and its `virtual_scheduled_time` to `LAP_LENGTH / (votes + 1)` (`witness_schedule.cpp:87-106`)

5. **Majority version / hardfork vote processing** (`witness_schedule.cpp:328-457`): determine majority `running_version` and next hardfork votes; if a hardfork majority is lost, `hpo.next_hardfork` is reset to current (:401-408, :449-455). Since 1.28.10, rounds whose head block time is at or after 2026-11-12T00:00:00Z (`canonical_version_tally_time()`, `witness_schedule.cpp:36-43`; from time 0 in builds with `IS_TEST_NET`) are tallied by `tally_witness_versions()` (`witness_schedule.cpp:46-85`, applied at :381-409) from the running version, hardfork version vote and hardfork time vote of each scheduled witness (:341-348): `majority_version` is the highest running version that at least `hardfork_required_witnesses` (17 by default, `HIVE_HARDFORK_REQUIRED_WITNESSES`) of them run, counting newer versions too, and the next hardfork is the (version, time) vote that at least that many cast. Since 1.28.10 `majority_version` is also an input of `remove_proposal`'s checks (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet), `VALIDATE_ALL_PROPOSAL_IDS`)

6. **Shuffle** (`witness_schedule.cpp:479-495`) - see Shuffle Algorithm below; also sets `next_shuffle_block_num = head_block_num + num_scheduled_witnesses` (:498) and `witness_pay_normalization_factor` (:474-477)

7. **Calculate median witness properties** (`update_median_witness_props`, `witness_schedule.cpp:124-216`, called at :502):
   - Sort all scheduled witnesses' proposed values
   - Take median for: `account_creation_fee`, `maximum_block_size`, `hbd_interest_rate`, `account_subsidy_budget`, `account_subsidy_decay`

### Future Witness Schedule (HF26+)

`update_witness_schedule()` (`witness_schedule.cpp:510-547`) — after `HIVE_HARDFORK_1_26_FUTURE_WITNESS_SCHEDULE`, two schedules are maintained:

```cpp
// witness_schedule.cpp:527-538
const witness_schedule_object& future_wso = db.get_future_witness_schedule_object();
db.modify(wso, [&](witness_schedule_object& ws) { ws.copy_values_from(future_wso); }); // promote
update_witness_schedule4(db, future_wso); // compute next round into future schedule
```

This pre-computes the next round's schedule one round in advance. Additional steps on the same cadence: after HF28, promoted global witness properties are copied to the dgpo (`update_global_witness_properties`, :535-536); after HF20, RC pool parameters are refreshed from the schedule (`db.rc().set_pool_params(wso)`, :544-545).

### Virtual Time Fair Queuing (Timeshare Selection)

The timeshare/runner-up witness slot uses a virtual time scheduling algorithm to give all non-top-20 witnesses proportional block production based on their vote weight:

**Key fields on `witness_object`:**
- `virtual_last_update` — when witness last advanced in virtual time
- `virtual_position` — position in current virtual lap
- `virtual_scheduled_time` — when witness should complete lap (lower = sooner)
- `votes` — total governance votes (sum of all voters' vesting shares)

**Formula:**
```
virtual_scheduled_time = virtual_last_update + (LAP_LENGTH - virtual_position) / (votes + 1)
```

Witnesses with more votes complete the virtual lap faster, getting scheduled sooner. The `HIVE_VIRTUAL_SCHEDULE_LAP_LENGTH2` constant is a `uint128` value ensuring fair distribution.

**When votes change** (`database_witness.cpp:79-100`):
```cpp
delta_pos = votes * (current_virtual_time - virtual_last_update);
virtual_position += delta_pos;
virtual_last_update = current_virtual_time;
votes += delta;
virtual_scheduled_time = virtual_last_update + (LAP_LENGTH - virtual_position) / (votes + 1);
```

### Shuffle Algorithm

After witnesses are selected, their order is randomized using a **XORshift PRNG** seeded with the head block timestamp:

```cpp
// witness_schedule.cpp:479-495
auto now_hi = uint64_t(db.head_block_time().sec_since_epoch()) << 32;
for( uint32_t i = 0; i < num_scheduled_witnesses; ++i )
{
    uint64_t k = now_hi + uint64_t(i)*2685821657736338717ULL;
    k ^= (k >> 12);
    k ^= (k << 25);
    k ^= (k >> 27);
    k *= 2685821657736338717ULL;

    uint32_t jmax = num_scheduled_witnesses - i;
    uint32_t j = i + k%jmax;
    std::swap(current_shuffled_witnesses[i], current_shuffled_witnesses[j]);
}
```

This is a **Fisher-Yates shuffle** with deterministic XORshift random. The seed changes every 21 blocks (new schedule), making the order predictable (necessary for consensus) but non-trivially manipulable.

### Slot System

**Slot-to-witness mapping** (`database.cpp:1141-1147`):
```cpp
account_name_type database::get_scheduled_witness( uint32_t slot_num ) const
{
    uint64_t current_aslot = dpo.get_current_aslot() + slot_num;
    return wso.current_shuffled_witnesses[ current_aslot % wso.num_scheduled_witnesses ];
}
```

- `current_aslot` = absolute slot number since genesis (includes missed slots)
- Maps to witness: `shuffled_witnesses[aslot % 21]`
- Each slot = 3 seconds (`HIVE_BLOCK_INTERVAL`)

**Time-to-slot conversion** (`database.cpp:1174-1180`):
```cpp
uint32_t database::get_slot_at_time(fc::time_point_sec when) const
{
    fc::time_point_sec first_slot_time = get_slot_time( 1 );
    if( when < first_slot_time ) return 0;
    return (when - first_slot_time).to_seconds() / HIVE_BLOCK_INTERVAL + 1;
}
```

`get_slot_time(slot_num)` (`database.cpp:1149-1172`): slot 0 returns `fc::time_point_sec()` (epoch zero; only the code comment calls slot 0 the head slot time); slot N >= 1 is the head block time rounded down to a multiple of `HIVE_BLOCK_INTERVAL`, plus N intervals; before any block exists it is the dgpo time (genesis) plus N intervals, so the first block is at genesis + one interval.

### Missed Blocks

When a block arrives with a timestamp more than one slot past the head block, the intervening slots were missed. `update_global_dynamic_data()` computes `missed_blocks = get_slot_at_time(b.timestamp) - 1` (`database.cpp:3064-3067`) and calls `update_witness_missed_blocks()` (`database_witness.cpp:343-365`):

1. For each missed slot, the witness scheduled at that slot (if different from the current producer) gets:
   - `total_missed++` counter increment
   - `producer_missed_operation` virtual operation emitted
   - Between HF14 (`HIVE_HARDFORK_0_14__278`) and HF20 (`HIVE_HARDFORK_0_20__SP190`): if `head_block_num - last_confirmed_block_num > HIVE_WITNESS_SHUTDOWN_THRESHOLD` (= `HIVE_BLOCKS_PER_DAY` = 28,800 blocks on mainnet), witness is **disabled** by clearing signing key, and `shutdown_witness_operation` is emitted (this auto-shutdown no longer applies after HF20)

2. Participation tracking updates via `update_global_dynamic_data()` — see Participation Tracking below

### Witness Voting

- **Type**: Approval voting — each account votes for up to 30 witnesses
- **Weight**: Voter's governance vote power (derived from vesting shares/VESTS)
- **Storage**: `witness_vote_object` pairs (account, witness)
- **Invariant**: `FC_ASSERT( w.votes <= ctx.total_vesting_shares.amount )`, `ctx.total_vesting_shares` being the dgpo's `get_total_vesting_shares()` read once per batch of witnesses (`database_witness.cpp:68`, `:89`), on every vote change made through `adjust_witness_vote` or `adjust_witness_votes` (both apply `adjust_witness_vote_in_context`, `database_witness.cpp:79-122`; before HF2 the witness vote evaluator changed `w.votes` directly, `hive_evaluator.cpp:332`, `:352`), and for every witness in `validate_witness_votes_invariant` (`database_witness.cpp:330-341`) - votes can never exceed total vesting

---

## Block Application Sequence

### Entry Points and Skip Flags by Source

| Source | Path | Notable skip flags |
|--------|------|--------------------|
| P2P block (live) | `accept_block` -> clock check (see below) -> writer -> `chain_plugin::push_block` -> fork DB -> `apply_block_extended` | `skip_transaction_signatures` unless the node is a block producer or `p2p-force-validate` (`p2p_plugin.cpp:208`) |
| P2P block (sync) | same, with `sync_block_flow_control` | same as live (sync mode affects stats/lock behavior, not validation flags) |
| Block before last checkpoint | same | large set: witness/tx signatures, dupe, size, TaPoS, authority, undo-history, schedule, validate, invariants + `skip_undo_block` (`chain_plugin.cpp:1334-1350`); merkle and fork DB explicitly NOT skipped (comments :1339, :1343); since 1.28.10 `database::apply_block` keeps the dupe check for blocks less than 25 h before the node's clock (see below) |
| Self-produced | `push_generate_block_request` -> writer -> `block_producer` -> `chain_plugin::push_block` | `skip_block_size_check` is NOT in the set; production uses node flags + `skip_undo_history_check` when production is enabled at startup, by `enable-stale-production` or because the next slot is not yet past (`witness_plugin.cpp:673`, `:687-691`, `:345-348`) |
| Replay | `reindex_internal` -> `db.apply_block()` directly - **no fork DB, no flow control**, `irreversible_block_writer` (store_block is a no-op, `irreversible_block_writer.cpp:19-21`) | `skip_validate_invariants | skip_block_log | skip_undo_block` ("needed to keep head block == LIB") + unless `--validate-during-replay`: witness/tx signatures, dupe, TaPoS, merkle, schedule, authority, validate (`chain_plugin.cpp:1532-1550`); since 1.28.10 the dupe skip is dropped for blocks less than 25 h before the node's clock (see below) |

**Clock check before queuing (node policy, not block validity).** `accept_block` calls `check_time_in_block` before it queues a block (`chain_plugin.cpp:2434`, `:2631-2665`). A block whose timestamp is more than `allow_future_time` = 5 s ahead of the local clock is rejected. Since 1.28.8 a block more than `block_accept_lead_time` = 1 s ahead is held (`fc::usleep`) until 1 s before its timestamp and only then queued; at most `max_held_blocks` = 4 blocks are held at a time, and an early block arriving while 4 are held is rejected; if write processing has finished when the hold ends, `fc::canceled_exception` is thrown. At 1.28.7 every block within the 5 s limit was queued at once. The three values are hard-coded members, not options (`chain_plugin.cpp:231-249`). The check covers every block entering through `accept_block`: P2P live and sync blocks (`p2p_plugin.cpp:214`) and the testnet-only pacemaker plugin (`pacemaker_plugin.cpp:178`, `:208-210`); self-produced blocks, debug-plugin blocks and replay do not pass through it. Block validity itself has no wall-clock test (Phase 4 below).

### `push_block` vs `apply_block` — the precise difference

- **`chain_plugin::push_block(block_ctrl, skip)`** (`chain_plugin.cpp:1326-1407`) is the full pipeline for a **new** block: checkpoint skip-flag handling; since 1.28.10 a pre-pass, `sync_block_writer::push_block_without_state_change()`, that settles a block it refuses, or stores unchecked while the block can change no state, without taking out and reapplying the pending transactions (`chain_plugin.cpp:1358-1374`, `sync_block_writer.cpp:322-378`); `without_pending_transactions` (clear pending, restore+reapply after), `_push_block` -> `sync_block_writer::push_block` (fork DB insertion, fork resolution, possibly applying several blocks), `notify_finish_push_block` (since 1.28.10 not for a block refused or kept unchecked), `on_end_of_apply_block`; last the free-memory check, since 1.28.10 after the pending transactions are reapplied (`chain_plugin.cpp:1398-1400`). It may conclude the block is on a shorter fork and not apply it at all, or, since 1.28.10, refuse it or keep it unchecked (see Fork Database and Resolution).
- **`database::apply_block_extended(full_block, skip, block_ctrl)`** (`database.cpp:2377-2396`) is the state transition for one block assumed to extend the current state head: sets `TX_STATUS_P2P_BLOCK`, wraps `apply_block()` in an undo session unless `skip_undo_block`.
- **`database::apply_block()`** applies skip flags via `detail::with_skip_flags()` then delegates to `_apply_block()` (consensus-critical body). Since 1.28.10 it first clears `skip_transaction_dupe_check` for a block whose timestamp is less than `HIVE_MAX_TIME_UNTIL_SIGNATURE_EXPIRATION` + `HIVE_MAX_TIME_UNTIL_EXPIRATION` (24 h + 1 h) before the node's clock, so such a block's transactions are checked against and recorded in `transaction_index` in replay and below a checkpoint as well (`database.cpp:2325-2342`, `protocol/config.hpp:228-229`).
- There is no `database::push_block` — fork choice lives in `sync_block_writer`/`fork_database`, state transition in `database`.

### `_apply_block()`, The Consensus-Critical Method (`database.cpp:2443-2628`)

This is the heart of consensus. The exact execution order:

#### Phase 1: Pre-Block Setup (`database.cpp:2450-2462`)
```
1. notify_pre_apply_block()
2. rc().reset_block_info()
3. Store _currently_processing_block_id
4. Set _current_block_num, _current_timestamp, _current_trx_in_block = 0
```

#### Phase 2: Genesis Hardfork Processing (`database.cpp:2464-2495`)
Only on block 1:
- `process_genesis_accounts()`
- Apply all hardforks whose activation time ≤ genesis block timestamp
- Update witness hardfork version votes

#### Phase 3: Merkle Root Validation (`database.cpp:2497-2521`)
- Compute merkle root from block's transactions
- Assert matches `block.transaction_merkle_root`
- Exception: known bad merkle roots in `shared_db_merkle` map are tolerated (historical chain data)
- Since 1.28.10 the same rule, with the same exceptions (`is_acceptable_merkle_root()`, `shared_db_merkle.hpp:24-34`), is also applied before the block is stored in the fork DB, and a mismatch there throws `block_body_mismatch_exception` (`sync_block_writer.cpp:109-122`; see `sync_block_writer::push_block()` - Fork Decision)

#### Phase 4: Block Header Validation - `validate_block_header()` (`database.cpp:3028-3050`, called at :2523)
Five critical assertions in order:
1. **Chain continuity**: `head_block_id() == next_block_header.previous`
2. **Timestamp monotonicity**: `head_block_time() < next_block_header.timestamp`
3. **Witness signature**: `witness.signing_key == full_block->get_signing_key()` (unless `skip_witness_signature`)
4. **Valid slot**: `slot_num > 0` (block timestamp maps to a valid slot) (unless `skip_witness_schedule_check`)
5. **Correct witness**: `witness.owner == get_scheduled_witness(slot_num)` (unless `skip_witness_schedule_check`)

None of them compares the timestamp with the local clock: the future-time limit and the early-block hold are node policy in `chain_plugin::accept_block` (see Entry Points and Skip Flags by Source).

#### Phase 5: Block Size Validation (`database.cpp:2525-2531`)
- After HF12: `block_size <= gprops.get_maximum_block_size()`
- If block_size < `HIVE_MIN_BLOCK_SIZE`: only an `elog` message, the block is not rejected

#### Phase 6: Witness Hardfork Version Check (`database.cpp:2533-2549`)
- First sets the dgpo current witness to the block's witness, so evaluators know who included the transactions (mostly for POW operations) (`database.cpp:2533-2537`)
- `process_header_extensions(block)`: updates the witness object's `running_version` and hardfork vote from the block header extensions (`database.cpp:2539-2540`, `database_witness.cpp:247-328`). Since 1.28.10 it also carries the HF29 switch `STAMP_BLOCK_EXTENSION`, defined and inactive on mainnet (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet)): a block carries a `state_stamp` header extension with the merkle root of the state stamps published since the previous block that carried one, and every node checks that root against its own collection; a block with no stamps to publish carries none (`database_witness.cpp:291-298, 308-327`; producer `libraries/plugins/witness/block_producer.cpp:113-126`). Before HF29 a block with this extension is rejected (`database_witness.cpp:293-294`). Stamps and their state object: Part 05.
- After HF5.54: witness must be running `>= current_hardfork_version`

#### Phase 7: Transaction Application (`database.cpp:2551-2561`)
```cpp
for( const auto& trx : full_block->get_full_transactions() )
{
    apply_transaction( trx, skip );
    ++_current_trx_in_block;
}
```

No per-transaction undo sessions — entire block is atomic. If any transaction fails, the entire block fails.

#### Phase 8: End of Transactions Notification (`database.cpp:2563-2571`)
- `block_ctrl->on_end_of_transactions()` — flow control callback; **for P2P blocks this releases the P2P thread's promise** (see Block Flow Control)

#### Phase 9: Global State Updates (`database.cpp:2573-2590`)
```
1. update_global_dynamic_data(block)    — head block, participation, aslot, missed blocks
2. update_signing_witness(witness, block) — witness last_aslot / last_confirmed_block_num
3. LIB update:
     if skip_undo_block: set_last_irreversible_block_num(head)  — replay/pre-checkpoint mode
     else: update_last_irreversible_block(no fork-switch callback)
4. create_block_summary(full_block)     — TaPoS reference data (ring buffer of 65536 entries)
5. clear_expired_transactions()
6. clear_expired_orders()
7. clear_expired_delegations()
8. update_witness_schedule()            — every 21 blocks
9. update_median_feed()
10. update_virtual_supply()
```

#### Phase 10: Blockchain Processing (`database.cpp:2592-2615`)
**Order is consensus-critical:**
```
1.  clear_null_account_balance()
2.  consolidate_treasury_balance()
3.  process_funds()                    — inflation distribution
4.  process_conversions()              — HBD↔HIVE conversions
5.  process_comment_cashout()          — author/curation rewards
6.  process_vesting_withdrawals()      — power-down payments
7.  process_savings_withdraws()
8.  process_subsidized_accounts()
9.  pay_liquidity_reward()
10. update_virtual_supply()
11. account_recovery_processing()
12. expire_escrow_ratification()
13. process_decline_voting_rights()
14. process_proposals()                — DHF proposal payments
15. process_delayed_voting()
16. remove_expired_governance_votes()
17. process_recurrent_transfers()
18. rc().handle_expired_delegations()
19. rc().finalize_block()
20. process_hardforks()                — check if hardfork should activate
```

#### Phase 11: Finalization (`database.cpp:2617-2627`)
```
1. notify_post_apply_block()
2. migrate_irreversible_state()        — move newly irreversible blocks to block log
3. Update _last_pushed_block_number and _last_pushed_block_time atomics
```

After `_apply_block` returns, the surrounding `chain_plugin::push_block` runs `notify_finish_push_block` (where the witness plugin emits fast confirms and refreshes production data; since 1.28.10 not for a block refused or kept unchecked) and `on_end_of_apply_block`, and the pending transactions are reapplied when `without_pending_transactions` returns (see below); since 1.28.10 `db.check_free_memory()` runs last, after that reapplication, and replay calls it after every block. It may auto-grow the shared memory file, since 1.28.10 also when no single free block of the reserve size is left (`chain_plugin.cpp:1376-1400`, `:1585-1586`; `database.cpp:2398-2441`).

### Transaction Application Chain

**`apply_transaction()`** -> sets skip flags -> **`_apply_transaction()`** (`database.cpp:2896-2953`):

1. **Status check**: a missing TX_STATUS is logged as a warning, and asserted only in builds with `USE_ALTERNATE_CHAIN_ID` (`database.cpp:2898-2906`)
2. **Duplicate check**: `is_known_transaction(trx_id, true)`, i.e. against `transaction_index` only, not the pending index (unless `skip_transaction_dupe_check`) (`database.cpp:2915-2918`)
3. **Validate**: calls `validate_transaction()` which checks:
   - Expiration time (HF28: separate max-sig-expiration vs max-execution-expiration)
   - TaPoS: `trx.ref_block_prefix == tapos_block_summary.block_id._hash[1]`
   - Operation structure validation: `full_transaction->validate()`
   - Authority/signature verification via `hive::protocol::verify_authority()`
4. **Create transaction_object**: record in transaction index for duplicate detection (also skipped with `skip_transaction_dupe_check`, `database.cpp:2924-2937`)
5. **Notify**: `notify_pre_apply_transaction()`, then `rc().reset_tx_info( *full_transaction )`, which since 1.28.10 takes the full transaction and copies the RC payer cached in it (`database.cpp:2939-2940`, `rc/rc_utility.cpp:1028-1035`, `full_transaction.cpp:270-286`; Part 15, section "Transaction pipeline integration")
6. **Apply operations**:
   ```cpp
   for (const auto& op : trx.operations)
   {
       _my->apply_operation(op);  // evaluator registry dispatch
       ++_current_op_in_trx;
   }
   ```
7. **Finalize**: `rc().finalize_transaction()`, `notify_post_apply_transaction()`

New transactions enter the pending pool via `process_non_fast_confirm_transaction()` (`database.cpp:660-686`): since 1.28.10 it first applies the signature-count cap below (`database.cpp:663`), then asserts the tx is NOT a fast confirm, enforces `tx_size <= get_maximum_block_size() - 256` (size limit is tied to the witness-voted block size, not `HIVE_MAX_TRANSACTION_SIZE`: comments :671-673), sets `TX_STATUS_UNVERIFIED`, and `_push_transaction` applies it inside nested undo sessions and adds it to `_pending_tx`; a transaction whose `check_privilege()` is set goes to the front of `_popped_tx` instead, so it is reapplied first after the next block (`database.cpp:824-871`, `:849-854`). Since 1.28.10 `chain_plugin_impl::push_transaction` then also returns whether the transaction is to be relayed (`chain_plugin.cpp:1241-1242`; held transactions: see Pending Transaction Reapplication).

**Signature-count cap (since 1.28.10; node policy, not block validity).** Every transaction push path (API or P2P) refuses a transaction that carries more signatures than (the number of required posting, active, owner and other authorities + `HIVE_MAX_SIG_CHECK_ACCOUNTS`) * `HIVE_MAX_AUTHORITY_MEMBERSHIP` + the number of required witnesses: 126 * 40 = 5,040 for a transaction that requires one authority. The required authorities are counted only for a transaction with more than 125 * 40 = 5,000 signatures (`full_transaction.cpp:482-506`, `full_transaction.hpp:195-212`; `protocol/config.hpp:357`, `:373-377`, where `HIVE_MAX_AUTHORITY_MEMBERSHIP` is 41 in `HIVE_CONVERTER_BUILD` builds). The check runs in `process_non_fast_confirm_transaction()` (`database.cpp:663`), `chain_plugin_impl::push_transaction()` and `determine_encoding_and_accept_transaction()` (`chain_plugin.cpp:1233`, `:2539`), and the net layer applies it to a P2P transaction before handing it to the chain (`libraries/net/node.cpp:7937`). A transaction in a block is judged by the authority check alone.

### Operation Application

**`database_impl::apply_operation()`** (`database.cpp:2973-2995`):
1. Create operation notification
2. `notify_pre_apply_operation()`
3. If HF20+: `rc().handle_operation_discount(op)` — RC discounts
4. **`_evaluator_registry.get_evaluator(op).apply(op)`** — dispatch to specific evaluator
5. `notify_post_apply_operation()`

### Skip Flags

Defined in `database.hpp:207-222`:

| Flag | Bit | Purpose |
|------|-----|---------|
| `skip_nothing` | 0 | Full validation |
| `skip_witness_signature` | 1<<0 | Reindexing |
| `skip_transaction_signatures` | 1<<1 | Non-witness nodes (P2P blocks) |
| `skip_transaction_dupe_check` | 1<<2 | Reindexing; also pending-pool path (separate in-memory index); since 1.28.10 `apply_block` clears it for blocks less than 25 h before the node's clock (`database.cpp:2334-2337`) |
| `skip_fork_db` | 1<<3 | Unused: no node code sets or reads it (commented out at `chain_plugin.cpp:1339`) |
| `skip_block_size_check` | 1<<4 | Pre-checkpoint (`chain_plugin.cpp:1340`); read only by the block producer's size assert (`block_producer.cpp:73-74`), so it has no effect on transactions or on applying a block |
| `skip_tapos_check` | 1<<5 | Reindexing; fast confirms |
| `skip_authority_check` | 1<<6 | Reindexing |
| `skip_merkle_check` | 1<<7 | Reindexing (NOT skipped pre-checkpoint) |
| `skip_undo_history_check` | 1<<8 | Pre-checkpoint (`chain_plugin.cpp:1344`) and production enabled at startup, such as stale production (`witness_plugin.cpp:687-691`); a replay does not set it (`chain_plugin.cpp:1535-1550`) |
| `skip_witness_schedule_check` | 1<<9 | Reindexing |
| `skip_validate` | 1<<10 | Pre-checkpoint, pending reapplication |
| `skip_validate_invariants` | 1<<11 | Replay |
| `skip_undo_block` | 1<<12 | Replay, pre-checkpoint, queen ("keeps head block == LIB"; also short-circuits LIB calculation to LIB=head, `database.cpp:2577-2578`) |
| `skip_block_log` | 1<<13 | Replay; `update_last_irreversible_block` has a legacy-LIB branch for it (`database.cpp:3289-3299`), but replay also sets `skip_undo_block` (`chain_plugin.cpp:1535-1537`), so `_apply_block` sets LIB to the head block instead (`database.cpp:2577-2578`) and the branch is not reached |

### Pending Transaction Reapplication

After a block is applied, previously pending transactions are re-tested. `without_pending_transactions` / `pending_transactions_restorer` (`db_with.hpp:58-282`) clears the pending pool before block work and restores it afterwards (in the destructor):

- **Order**: popped transactions (`_popped_tx`: recovered from fork switches, plus privileged new transactions, see Transaction Application Chain) are reapplied first, then prior pending transactions (`db_with.hpp:222-230`)
- **In-sync gate**: reapplication only *executes* transactions when the block being processed is within `HIVE_UP_TO_DATE_MARGIN__PENDING_TXS` = 20s of now (`protocol/config.hpp:435`, `db_with.hpp:95-99`; in `IS_TEST_NET` builds `in_sync` is always true); otherwise everything is just postponed (kept without execution)
- **Time budget**: execution stops after `HIVE_PENDING_TRANSACTION_EXECUTION_LIMIT` = 200ms (`protocol/config.hpp:422`); since 1.28.10 the limit is the database member `_pending_tx_execution_limit`, which holds that constant except in testnet debug builds, where it is empty and there is no budget (`database.hpp:755-759`; checked at `db_with.hpp:128-129`); remaining transactions are **postponed** - kept in the pool unexecuted
- **Mempool cap**: postponed transactions are dropped entirely once `_pending_tx_size >= _max_mempool_size` (`max-mempool-size` option, default 100M; `chain_plugin.cpp:1893`, `db_with.hpp:177-195`)
- **Outcome counters**: expired / known (already in block) / applied / failed (RC or other exception) / postponed / dropped; all but `known` are fed to block stats (`db_with.hpp:101-106`, `:249`)
- **Skip flags**: the node's current skip flags plus `skip_validate | skip_transaction_signatures | skip_transaction_dupe_check` (`get_node_skip_flags() | ...`), with documented reasoning: validation can't become invalid, signatures are witness's job to recheck, TaPoS deliberately NOT skipped so fork switches drop cross-fork transactions, duplicates checked against the in-memory pending index (:198-216)
- If the pool is unexpectedly non-empty at restore time, a `NOTIFYALERT!` is logged; builds with `USE_ALTERNATE_CHAIN_ID` (testnet and mirrornet) abort (`db_with.hpp:77-91`)
- **Held transactions** (since 1.28.10): a transaction from a peer that is not worth relaying when the node accepts it, because it is not privileged and the pending transactions relayed ahead of it exceed the relay limit `(rc-flood-level + 1) * maximum_block_size * rc-flood-relay-percent / 100` (`rc-flood-relay-percent` default 75), is held: kept in pending but not relayed (`database.cpp:688-710`, `:734-743`; `chain_plugin.cpp:1895-1898`). The restorer keeps the held transactions that are still pending, in their order, and after reapplication releases to the P2P layer, oldest first, those it reapplied, while the relayed pending stays within the relay limit; held transactions that left pending are reported as not released (`db_with.hpp:108-127`, `:238-247`; `database.cpp:745-776`)

---

## Fork Database and Resolution

### Fork Database Structure

**`fork_item`** (`fork_database.hpp:26-59`):
```cpp
struct fork_item {
    weak_ptr<fork_item>   prev;         // Link to parent block
    bool                  invalid;       // Flagged if block found to be bad; blocks linking on top of it are rejected
    bool                  unchecked;       // since 1.28.10: producer not checked (see Unchecked blocks below)
    bool                  release_pending; // since 1.28.10: stored unchecked, not handed over to be relayed since
    uint64_t              stored_order;    // since 1.28.10: order in which the fork DB stored it, oldest lowest
    std::shared_ptr<full_block_type> full_block;
};
```

**Multi-index container** with four indices since 1.28.10 (`fork_database.hpp:206-218`):
1. `block_id` - hashed unique, fast lookup by block hash
2. `by_previous` - hashed non-unique, find children of a parent
3. `block_num` - ordered non-unique, range queries by height
4. `by_unchecked_block_num` (since 1.28.10) - ordered non-unique, the block number of an unchecked block and 0 for any other

Since 1.28.10 both hashed indices use `block_id_hash`, a hasher that holds a `util::seeded_hash`: SipHash-1-3 under a key drawn at random when the hasher is constructed (`fork_database.hpp:195-204`, `seeded_hash.hpp:10-31`).

**Two-level indexing**:
- `_index` - linked blocks (connected to main chain back to LIB)
- `_unlinked_index` - orphaned blocks (parent not yet received); since 1.28.10 such a block is stored unchecked and checked when it links (see `sync_block_writer::push_block()` below)

**Unchecked blocks (since 1.28.10, node policy).** A block stored without its producer checked, because its parent is not stored yet or a rule of the fork-point check that depends on the state does not let it pass, carries `unchecked`: it is no vote of the witness it names (Witness Approval Sources) and is not relayed while unchecked. Unchecked blocks, linked and unlinked alike, are bounded per index to 4 per height (`MAX_UNCHECKED_BLOCKS_PER_HEIGHT`), 128 in all (`MAX_UNCHECKED_BLOCKS`) and 32 heights above the head (`MAX_UNCHECKED_BLOCK_HEIGHT_ABOVE_HEAD`). A block more than 32 above the head is dropped at once; otherwise, to make room, the oldest-stored unchecked block that no stored block builds on, and that is neither the head nor the new block's parent, is removed, taken from the new block's height when that height is full and from all unchecked blocks when the total is reached, and without one the new block is dropped without an exception (`fork_database.hpp:99-105`, `:159-171`; `fork_database.cpp:92-136`, `:160-161`, `:178-179`).

**Removed branches (since 1.28.10, node policy).** `discard_branch()` and `refuse_branch()` remove a block together with every block built on it, linked or not (`remove_branch()`); the removed ids are remembered (the last 1024, `MAX_DISCARDED_BLOCK_IDS`), except after an application failure that may not repeat (`is_lasting_failure()`, `sync_block_writer.cpp:21-31`), and a block built on a remembered one is refused on arrival until that block is stored again (`fork_database.hpp:106-125`; `fork_database.cpp:318-340`, `:618-644`, `:182-184`).

**Maximum size**: the window member `_max_size`, 1024 at start (`fork_database.hpp:308`); the header also declares `MAX_BLOCK_REORDERING = 1024` (`fork_database.hpp:98`), which no code uses. After every applied block `store_block` sets the window to `head - LIB + 1` (`sync_block_writer.cpp:81`; see Undo History and Reorg Depth Limits). For LIB calculation the fork DB builds, on each call, a map of the last block generated by each witness (`get_last_block_generated_by_each_witness`, `fork_database.cpp:420-440`; since 1.28.10 unchecked blocks and producer names longer than `HIVE_MAX_ACCOUNT_NAME_LENGTH` are left out).

### Fork Resolution: Longest Chain Rule

**`fork_database::_push_block()`** (`fork_database.cpp:138-192`):

```cpp
// too-old guard: block below the cache window (head - _max_size). Since 1.28.7
// this throws unlinkable_block_exception (previously a plain FC_ASSERT). :149-152
HIVE_ASSERT(item->get_block_num() > std::max<int64_t>(0, int64_t(_head->get_block_num()) - _max_size),
            unlinkable_block_exception, "attempting to push a block that is too old");
// Link to parent; since 1.28.10 an unchecked block that does not link is dropped,
// without an exception, when the unlinked index has no room for it (fork_database.cpp:160-161)
auto itr = index.find(item->previous_id());
HIVE_ASSERT(itr != index.end(), unlinkable_block_exception, "block does not link to known chain");  // :162
FC_ASSERT(!(*itr)->invalid);   // can't build on a block flagged bad
item->prev = *itr;
// since 1.28.10: an unchecked block that links is judged by the caller's link check
// (stored checked or unchecked, or removed with its branch), and an unchecked block
// is stored only within the bounds on unchecked blocks (fork_database.cpp:166-179)

_index.insert(item);
// since 1.28.10: a stored block leaves the remembered discarded ids (fork_database.cpp:182-184)

// Longest chain rule: higher block_num wins
if (!_head || item->get_block_num() > _head->get_block_num())
    _head = item;
```

The rule is simple: **highest block number wins**. Fork DB's `_head` pointer always tracks the tallest chain. The `unlinkable_block_exception` is translated to a graphene::net exception so the P2P layer can fetch missing ancestors (`p2p_plugin.cpp:240-247`); since 1.28.10 so is the chain's `block_body_mismatch_exception` (`p2p_plugin.cpp:248-253`, `:263-267`). Since 1.28.10 the public `push_block()` refuses, before storing it, a block whose producer name is longer than `HIVE_MAX_ACCOUNT_NAME_LENGTH` (16) with `block_validate_exception`, and returns no head when the block was dropped (`fork_database.cpp:48-90`).

**1.28.7 fork tolerance:** since 1.28.7 the too-old guard (`fork_database.cpp:149-152`) throws `unlinkable_block_exception`, as the missing-parent guard (`fork_database.cpp:162`) already did. The too-old case was previously a generic `FC_ASSERT`, which the p2p layer read as the peer having sent an *invalid* block and reacted by disconnecting it. With one-block irreversibility the cache window is only a couple blocks deep, so a routine micro-fork could cascade into a network-wide disconnect storm (observed 2026-07-09). Treating a too-old block as *unlinkable* instead routes it through normal sync/fork reconciliation (at 1.28.7 for blocks delivered live). Companion 1.28.7 change: the `apply_block`/`push_block` rethrows capture only the block's num+id, not the full block, because that exception can be sent to the offending peer inside a `closing_connection_message` and a nested full block exceeds the serializer's unpack recursion limit (`database.cpp:2375`, `chain_plugin.cpp:1394`). Since 1.28.8 the net layer (node policy) also skips a sync block it cannot link without disconnecting any peer, disconnects only the peer that delivered a rejected live block, and after 5 rejected blocks that led to a disconnect within 60 s (one entry per rejected block, even when a sync-mode rejection drops several peers) keeps further peers whose blocks it rejects, disconnecting those once the head has not advanced for 60 s (`node.cpp:6943-6958`, `:7094-7110`, `:7680-7708`, `:6837-6841`, `:10886-10900`, `:2781-2798`, `:12401-12405`; `net/include/graphene/net/config.hpp:1151-1152`, `:1193`). Since 1.28.10 (node policy): a live block the chain refuses or keeps unchecked is neither cached nor advertised and costs the delivering peer nothing, and once a peer's refused live blocks reach 20, or its live and sync blocks kept unchecked 40, within its 60 s window, its live blocks that do not build on the head are ignored without being handed to the chain until the window restarts, and so are its sync blocks once the unchecked count is reached (`node.cpp:7478-7515`, `:6877-6886`, `:6192-6203`; `net/include/graphene/net/config.hpp:1168-1185`); a sync block refused for its producer disconnects the delivering peer, behind the invalid-block breaker, and keeps its node key, and its listening endpoint when that endpoint has the address of the connection, from any connection slot for 3600 s (`node.cpp:6995-7019`, `:6729-6744`; `net/include/graphene/net/config.hpp:1161-1166`); a block copy whose body does not match its header is blamed only on the peer that sent it, and the block is fetched from other peers: that peer is disconnected, behind a separate breaker of 5 disconnects per 60 s, except that a live copy of a block not above the head only demotes it as a block source (`node.cpp:7649-7679`, `:6959-6969`, `:7111-7157`; `net/include/graphene/net/config.hpp:1154-1159`).

### `sync_block_writer::push_block()` - Fork Decision (`sync_block_writer.cpp:380-558`)

Since 1.28.10, before a block is stored (node policy; `sync_block_writer.cpp:388-430`):
- a block built on a block remembered as discarded (see Fork Database Structure) is refused without an exception, with every block built on it (`refuse_block_on_discarded_block()`, `sync_block_writer.cpp:307-320`)
- unless `skip_merkle_check`, a body that does not match the header's `transaction_merkle_root`, with the known-bad-root exceptions of Phase 3, throws `block_body_mismatch_exception` and nothing is stored (`check_merkle_root()`, `sync_block_writer.cpp:109-122`)
- a block built on the state head whose producer signature does not match its witness's signing key in the state is refused without an exception when its flow control says so: P2P live blocks yes, sync and self-produced blocks no (they fail when applied), never under `skip_witness_signature` (`sync_block_writer.cpp:392-401`; `block_flow_control.hpp:196-197`, `:277`, `:306`)
- a block of another branch that is not stored yet is checked, also below the last checkpoint, against the state at its fork point F (where its branch leaves our chain, read through the undo states) and the stored blocks of its branch (`fork_block_checker::check()`, `fork_block_check.hpp:89-161`, `fork_block_check.cpp:1042-1157`; called by `check_fork_block()`, `sync_block_writer.cpp:143-167`). Verdicts: `unswitchable` (the branch leaves our chain below LIB, below the blocks kept or where the undo states do not reach, or the check throws) and `violates` (no key is recovered from the producer signature, the producer name is longer than an account name, the slot is not after its parent's, the slot is another witness's within the schedule groups checked exactly, or the witness has no witness object at F and no key-changing operation of the branch names it) -> not stored and its id remembered, for `unswitchable` with the branch's stored blocks above F removed (`refuse_fork_block()`, `sync_block_writer.cpp:184-198`); `unchecked` (a rule that depends on the state, or only estimates the branch's state, does not let it pass: for example its signing key on the branch is unknown or does not match, or 8 checked blocks of other branches are stored at its height) -> stored unchecked; `passed` -> stored as any block (verdicts: `fork_block_check.hpp:19-47`). A block whose parent is not stored is stored unchecked and checked when it links (`store_in_fork_db()`, `sync_block_writer.cpp:211-261`)

`chain_plugin::push_block` runs these tests first in `push_block_without_state_change()` (`sync_block_writer.cpp:322-378`), which settles there a block it refuses or stores unchecked without a state change; any other block goes on to `push_block`, for which:

1. Insert into fork DB; `on_fork_db_insert()` fires (`store_in_fork_db()`, `sync_block_writer.cpp:256-261`); since 1.28.10 a block that the bounds on unchecked blocks drop ends with `on_fork_unchecked()` (`:450-455`)
2. **Double-production detection**: if the fork DB holds more than one block at the height of the head that `push_block` returned, log "block num collision" with the witnesses and timestamps involved; since 1.28.10 once per height and with at most 8 witnesses listed (`sync_block_writer.cpp:262-287`)
3. If the resulting fork DB head is **not higher** than the state head: `on_fork_ignore()` (since 1.28.10 `on_fork_unchecked()` for a block stored unchecked), return - the block is retained in the fork DB but not applied (`sync_block_writer.cpp:458-467`)
4. Collect the chain of blocks from the new head down to the state head's height (`sync_block_writer.cpp:469-487`; since 1.28.10 a missing parent on the way refuses the branch, :476-485). If the bottom of that chain links to the state head: **no fork switch**, apply the collected blocks oldest-first (`on_fork_normal()`). This handles "linking in previously unlinked blocks": several blocks can be applied from one push when an orphaned subtree just became connected. While applying multiple blocks, `_fork_db.set_head()` keeps the fork DB head in sync per block (`sync_block_writer.cpp:529-531`); the flow-control pointer is only passed for the specific block that triggered the push (`sync_block_writer.cpp:517`, `:538`); since 1.28.10 a block of that run other than the pushed one whose producer signature does not match is removed with every block built on it, without failing the pushed block (:518-526)
5. Otherwise: `switch_forks()` (`sync_block_writer.cpp:488-504`), which calls `on_fork_apply()` once the switch goes ahead; returns true (caller's `accept_block` returns "forked"). Since 1.28.10, when `switch_forks()` refuses the switch: `on_fork_refuse()` and false, without an exception (`:492-499`)
6. If applying a block fails: the failed block **and every fork-DB block built on it, linked or not** (since 1.28.10, `discard_branch()`, `fork_database.cpp:618-644`) are removed and, when the failure may repeat, the id of every removed block is remembered (`fork_database.cpp:641-642`; see Fork Database Structure), then the exception propagates (`sync_block_writer.cpp:548-555`)

### Fork Switch

**`sync_block_writer::switch_forks()`** (`sync_block_writer.cpp:585-753`; since 1.28.10 it returns whether the switch went ahead):

1. **Find common ancestor**: `_fork_db.fetch_branch_from(new_head_id, current_head_id)` returns the two diverging branches (`fork_database.cpp:464-510`: equalize heights walking the taller branch down, then walk both in parallel until the parent matches; since 1.28.10 nothing when a branch cannot be followed down because its lower blocks are no longer stored). Since 1.28.10, before anything is popped, the switch is refused when there are no branches or the common block is below the last irreversible block, the higher of the fork DB's oldest block and the state LIB (`sync_block_writer.cpp:590-614`, `:560-563`): the new branch's blocks and every block built on them are removed, the original fork-DB head is restored, and false is returned after a "Not switching to fork" log (`refuse_switch()`, :565-583); only past these tests is `on_fork_apply()` called (:616-617)
2. **Pop old fork**: `pop_block_extended(old_branch.back()->previous_id())` — reverses blocks one-by-one through the undo stack; popped blocks' transactions land in `_popped_tx`
3. **Notify**: `_db.notify_switch_fork(current_head_block_num)`
4. **Apply new fork** oldest-to-newest via `apply_block_extended`; for the block that triggered the switch, its flow control is passed so its promise releases even if a later block fails ("the block was good after all", comment `sync_block_writer.cpp:661-663`)
5. **Error recovery** (`sync_block_writer.cpp:686-747`): on failure, the failed block and, since 1.28.10, every block built on it, of the new branch or not, are removed from the fork DB (`discard_branch()`, :694-697). Then revert to the old fork **only if BOTH**:
   - since 1.28.10 `get_last_irreversible_block_num() <= common_block_number`, the higher of the fork-DB and the state LIB (an irreversibility test against the common ancestor; `sync_block_writer.cpp:560-563`), AND
   - `_fork_db.get_head()->get_block_num() < original_head_block_number` — we are now on a shorter chain than where we started
   
   (conditions at `sync_block_writer.cpp:705-706`; the in-code comment `sync_block_writer.cpp:699-704` spells out the three possibilities). Revert = pop back to the common ancestor and re-apply the old branch. **The exception is rethrown when the failed block is the pushed block** (`sync_block_writer.cpp:746`), even after a successful revert, so the caller sees the failure. Since 1.28.10 the failure of any other block of the branch, which is always the case in a switch a fast confirm triggers (it has no pushed block), is not rethrown: the switch returns true if the pushed block was applied and stays applied, else false after a "Not switching to fork" log (:690-693, :733-745).

### Pop Block

**`database::pop_block()`** (`database.cpp:877-917`):
```cpp
void database::pop_block()
{
    _pending_tx_session.reset();
    auto full_head_block = _block_writer->get_block_reader().fetch_block_by_id(head_id);
    HIVE_ASSERT(full_head_block, pop_empty_chain, "there are no blocks to pop");
    _block_writer->pop_block();   // Move fork DB head pointer back
    undo();                        // Reverse all state changes via undo stack
    // Recover popped transactions into _popped_tx for later re-evaluation
    _popped_tx.insert(_popped_tx.begin(), full_head_block->get_full_transactions()...);
}
```

`pop_block_extended(end_block)` (`database.cpp:919+`) pops repeatedly until the head equals `end_block` and returns the resulting head number.

**`fork_database::pop_block()`** (`fork_database.cpp:26-34`):
```cpp
FC_ASSERT(_head, "cannot pop an empty fork database");
auto prev = _head->prev.lock();
FC_ASSERT(prev, "popping head block would leave fork DB empty");
_head = prev;  // Simply move head pointer back
```

---

## Irreversibility

### Last Irreversible Block (LIB) Calculation

**Threshold**: `HIVE_IRREVERSIBLE_THRESHOLD = 75 * HIVE_1_PERCENT = 7500` (75%, `protocol/config.hpp:380`)

```cpp
// database.cpp:3287, :3308
offset = (HIVE_100_PERCENT - HIVE_IRREVERSIBLE_THRESHOLD) * num_witnesses / HIVE_100_PERCENT;  // 21 -> 5
witnesses_required_for_irreversibility = num_witnesses - offset;                               // 21 -> 16
```

With 21 witnesses: 16 must approve.

**`update_last_irreversible_block(optional<switch_forks_t> sf)`** (`database.cpp:3250-3358`) — the `sf` parameter is key:
- Called in `_apply_block` right after `update_signing_witness` and before the per-block processes (`create_block_summary` through `process_hardforks`, `database.cpp:2582-2615`) and `migrate_irreversible_state` (`database.cpp:2624`), with **no callback** (`std::optional<switch_forks_t>()`, `database.cpp:2580`); a block applied with `skip_undo_block` sets LIB to head instead (`database.cpp:2577-2578`)
- Called from fast-confirm processing **with** a fork-switch callback (`database.cpp:3239`, callback built in `chain_plugin.cpp:1245-1287`)

Algorithm variants, in order:

1. **Early phase** (before `HIVE_START_MINER_VOTING_BLOCK` = `HIVE_BLOCKS_PER_DAY * 30` = 864,000 on mainnet, `protocol/config.hpp:176`): `LIB = head - 21` (`database.cpp:3256-3266`)
2. **Replay with `skip_block_log`** (no fork DB): legacy algorithm, `nth_element` over the scheduled witnesses' `last_confirmed_block_num`, LIB = the value at the offset position, i.e. the highest block confirmed by >= 16 of them (`database.cpp:3289-3299`)
3. **Normal**: collect scheduled witnesses from the *irreversibility* schedule (see below), delegate to `_block_writer->find_new_last_irreversible_block(...)` (`database.cpp:3278-3285`, `:3301-3313`)

If the new LIB candidate lies **on another fork** (`database.cpp:3319-3345`):
- If that fork's head is *lower* than the current head: **postpone**: "there may be other places in the code that assume the head block number never decreases" (`database.cpp:3322-3330`)
- If `sf` provided (fast-confirm path): execute the fork switch through the callback; when, since 1.28.10, `switch_forks` refuses the switch, nothing is popped and LIB stays where it was; when the switch fails partway, the callback still returns the old LIB, but each block applied before the failure has already updated LIB in `_apply_block` (`database.cpp:2576-2580`), and once LIB has passed the common block the node does not switch back (`sync_block_writer.cpp:705-706`) (`chain_plugin.cpp:1279-1286`, `database.cpp:3332-3337`)
- If `sf` absent (called from `_apply_block`): **defer** the switch: "we'll just delay the fork switch until the next time we get a new block or a fast-confirm operation" (`database.cpp:3338-3344`)

Finally: `set_last_irreversible_block_num(std::min(new_lib, head_block_num()))`: **LIB never exceeds the head that state has actually processed** (relevant mid-fork-switch, `database.cpp:3347-3348`), and fast-confirm map entries at or below the new LIB are erased (`database.cpp:3350-3355`). The function returns the *old* LIB value, which the caller feeds to `migrate_irreversible_state`.

### Witness Approval Sources

A witness "approves" a block in two ways (`sync_block_writer.cpp:769-802`):
1. **Block generation** (implicit): the fork DB yields each witness's highest-numbered linked block it holds (the unlinked cache is not included, `fork_database.cpp:420-440`; since 1.28.10 neither are unchecked blocks nor blocks whose producer name is longer than `HIVE_MAX_ACCOUNT_NAME_LENGTH`); producing a block implicitly approves all its ancestors
2. **Fast confirm** (explicit, HF26+): `witness_block_approve_operation` votes for a specific block ID

Per witness only the **highest block number** of the two counts (`sync_block_writer.cpp:785-801`); since 1.28.10, when the witness also has a produced block in the fork DB, its fast confirm takes that block's place only if the approved block is a linked block of the fork DB (`:788-794`).

### `find_new_last_irreversible_block()` (`sync_block_writer.cpp:755-864`)

1. Build `number_of_approvals_by_block_id`: each scheduled witness's single best approved block (`sync_block_writer.cpp:778-802`)
2. For each fork tip (`_fork_db.fetch_heads()`; since 1.28.10 ordered by block number, then block id, `fork_database.cpp:399-418`): walk backwards, accumulating approvals (an approval of block N counts for all its ancestors); stop at `old_last_irreversible` or when the running candidate is already higher (`sync_block_writer.cpp:804-849`)
3. The first block on a walk reaching >= 16 approvals becomes the candidate if there is none yet or its tip is higher than the current candidate's tip, or, since 1.28.10, as high and checked while the current candidate's tip is unchecked (`sync_block_writer.cpp:824-841`)
4. `found_on_another_fork` = the candidate is not the same object as the same-numbered block on the main branch (:858-861)

### Fast Confirm Mechanism (HF26+)

Fast confirms are transactions containing exactly one `witness_block_approve_operation`:
```cpp
struct witness_block_approve_operation {
    account_name_type witness;
    block_id_type     block_id;
};
```

**Generation** (witness plugin, `on_finish_push_block` handler, `witness_plugin.cpp:236-328`) - after every successfully pushed block, when ALL of:
- HF26 active
- `note.block_num > _last_fast_confirmation_block_number` (guards against re-confirming during fork-switch reapplication, comment `witness_plugin.cpp:240-241`)
- production enabled AND p2p enabled
- block timestamp within `HIVE_UP_TO_DATE_MARGIN__FAST_CONFIRM` = **60s** of now (`protocol/config.hpp:433`): no fast confirms while syncing
- since 1.28.10, the block is on the main branch: its number is at most the state head's and the block reader returns its id for that number, so a block only stored on another branch is not confirmed (`is_on_main_branch()`, `witness_plugin.cpp:222-234`, tested at :247)

For each witness in the **irreversibility schedule** (= future schedule after HF26) that is locally represented (configured in `witness` list; the filter also takes *all* of them in queen mode, but queen mode disables P2P, so the p2p condition above stops generation there: `witness_plugin.cpp:245`, `:260`, `:675`; `queen_plugin.cpp:279`) **except the block's own producer** (the block itself is their approval):
- Build the op; TaPoS references **the LIB block** (rather than head, to maximize cross-fork validity; head only while LIB is 0; `witness_plugin.cpp:290-295`); expiration = head time + `HIVE_MAX_TIME_UNTIL_EXPIRATION/2` = 30 min; HF26 serialization; signed with the witness signing key (`witness_plugin.cpp:285-302`)
- Push locally via `chain_plugin.push_transaction` and broadcast, since 1.28.10 via `p2p_plugin.broadcast_transaction_without_waiting` (`witness_plugin.cpp:305-310`)

Runtime toggle: `enable_fast_confirm()` / `disable_fast_confirm()` (atomic; exposed for testing via witness plugin API, `witness_plugin.cpp:553-566`).

**Network propagation (node policy).** Fast confirms travel as transaction items (inventory flooding; no message type of their own). Since 1.28.10 the net layer and the p2p plugin handle them specially: the net layer drops a fast confirm not of the accepted shape (below) and queues no worker-pool key recovery for any fast confirm (`libraries/net/node.cpp:7920-7950`), advertises fast confirms from a per-peer queue ahead of other transaction inventory (`node.cpp:2642-2682`; within `GRAPHENE_NET_MAXIMUM_QUEUED_FAST_CONFIRM_INVENTORY_BYTES`, `net/include/graphene/net/config.hpp:551`), and records one the chain ignored as a failed item, neither fetched again while the failed list keeps it nor relayed (`node.cpp:8078-8087`); the p2p plugin hands them to `chain_plugin::queue_transaction` tagged with the delivering peer's node key (`p2p_plugin.cpp:282-304`), and the writer serves them from the fast-confirm lane (see Chain Plugin Thread Model and Write Queues). The chain-side treatment is in `chain_plugin_impl::push_transaction` (`chain_plugin.cpp:1229-1293`):

```cpp
if( not db.is_fast_confirm_transaction( full_transaction ) )
    db.process_non_fast_confirm_transaction( ... );   // normal pending-pool path
else
    db.process_fast_confirm_transaction( full_transaction, sf );  // in-memory only
```

`is_fast_confirm_transaction` (`database.cpp:645-649`): exactly one operation and its variant tag is `witness_block_approve_operation`. Since 1.28.10 every push path first requires, of any transaction that holds a `witness_block_approve_operation`, the shape the node accepts for a fast confirm: that operation alone, exactly one signature and at most `max_fast_confirm_transaction_size` = 1,024 packed bytes, so a transaction that combines it with other operations is refused (`require_acceptable_fast_confirm_shape()`, `full_transaction.cpp:463-480`, `full_transaction.hpp:175-193`; called at `chain_plugin.cpp:1232`, `:2538`, `:2551` and `database.cpp:3173`). The `sf` lambda passed in (`chain_plugin.cpp:1245-1287`) wraps `sync_block_writer::switch_forks` in `without_pending_transactions` with an `existing_block_flow_control` - **a fast confirm alone can trigger a fork switch** when a supermajority confirms a block on another fork (since 1.28.10 unless `switch_forks` refuses it, see Fork Switch).

**Processing** (`process_fast_confirm_transaction()`, `database.cpp:3168-3243`; since 1.28.10 it returns whether the approval was recorded), in this order since 1.28.10:
1. Check the shape (above), assert HF26 active and that the transaction is a fast confirm (`database.cpp:3173-3175`)
2. Ignore if the witness is not in the irreversibility schedule (`database.cpp:3183-3193`)
3. Since 1.28.10: ignore an approval of a block at or below LIB (`database.cpp:3195-3201`), and refuse with an exception an approval of a block more than 3 above the head that the block reader does not know (`:3205-3211`)
4. Ignore if the witness already approved an equal-or-higher block (per-witness monotonicity, `database.cpp:3212-3224`)
5. `validate_transaction(full_transaction, skip_tapos_check)`: full validation (expiration, signature against witness authority) except TaPoS, because the approving witness may be on a different fork (comment `database.cpp:3226-3231`); since 1.28.10 it runs only for an approval that passed the steps above. One submitted through the API that was ignored is still validated in full and `chain_plugin::accept_transaction` then throws, while one from a peer is dropped without an error (`chain_plugin.cpp:499-507`, `:2498-2507`; `database.cpp:3245-3248`)
6. Record in the in-memory `_last_fast_approved_block_by_witness` map (`database.cpp:3234`)
7. `update_last_irreversible_block(sf)` - may advance LIB **and/or switch forks** immediately
8. `migrate_irreversible_state(old_lib)` - flush any newly irreversible blocks

Since 1.28.10 the writer relays a fast confirm exactly when it was recorded (`chain_plugin.cpp:497-507`).

**Key design decisions**:
- Fast confirms are **never included in blocks** — the evaluator is unreachable: `witness_block_approve_evaluator::do_apply()` contains `HIVE_CHAIN_UNREACHABLE_CODE_ASSERT(false)` (`hive_evaluator.cpp:652-657`)
- They never enter the pending pool or the transaction index, so they cost no RC and don't affect block assembly
- This allows LIB to advance *between* blocks, not just when blocks are applied

### Irreversibility Propagation

**`migrate_irreversible_state(old_last_irreversible)`** (`database.cpp:3360-3391`):

When LIB advanced from `old_lib` to `new_lib`:

1. **Move blocks to block log**: `_block_writer->store_block(new_lib, head_block_num)` (`sync_block_writer.cpp:46-82`):
   - Asserts fork DB head == state head
   - Collects main-branch fork items from blocklog head+1 to new_lib (each must exist — `FC_ASSERT` otherwise), appends them to block storage, records the last one as `last_irreversible_block_data` in state, flushes head storage
   - **Trims fork DB**: `_fork_db.set_max_size(state_head - new_lib + 1)` removes every block below the new LIB from both linked and unlinked indices; the LIB block stays as the oldest entry, which the fork DB reports as its LIB (`fork_database.cpp:239-271`, `:646-653`)
2. **Commit state**: `commit(new_lib)` — deletes undo data for all blocks ≤ new_lib; those state changes become permanent
3. **Notifications** (only if LIB actually advanced): `get_comments_handler().on_irreversible_block(new_lib)`, then `notify_irreversible_block(i)` for each block from old_lib+1 to new_lib (`database.cpp:3373-3383`)
4. On any error: log + `theApp.generate_interrupt_request()`: **the node shuts down rather than continue with inconsistent irreversible state** (`database.cpp:3386-3390`)

---

## Participation Tracking

### Mechanism

The `dynamic_global_property_object` tracks participation via:
- `recent_slots_filled` — 128-bit shift register (1 = block produced, 0 = missed)
- `participation_count` — running count of 1-bits (0-128)
- `current_aslot`: absolute slot number since genesis (advanced by `missed_blocks+1` per block, `database.cpp:3099`)

### Update Logic (`database.cpp:3086-3100`)

```cpp
for( uint32_t i = 0; i < missed_blocks + 1; i++ )
{
    // Remove oldest bit (MSB) from count if it was 1
    dgp.set_participation_count( dgp.get_participation_count() - (fc::uint128_high_bits(dgp.get_recent_slots_filled()) & 0x8000000000000000ULL ? 1 : 0) );
    // Shift left (drop oldest), add new bit (1 for actual block, 0 for miss)
    dgp.set_recent_slots_filled( ( dgp.get_recent_slots_filled() << 1 ) + ( i == 0 ? 1 : 0 ) );
    dgp.set_participation_count( dgp.get_participation_count() + ( i == 0 ? 1 : 0 ) );
}
```

### Participation Rate

```cpp
// database.cpp:639-643
uint32_t database::witness_participation_rate()const
{
    const dynamic_global_property_object& dpo = get_dynamic_global_properties();
    return uint64_t(HIVE_100_PERCENT) * fc::uint128_popcount(dpo.get_recent_slots_filled()) / 128;
}
```

Returns a value in basis points (0-10000). Example: 128/128 = 100%, 64/128 = 50%.

The witness plugin checks this against `_required_witness_participation` (default 33%) before producing a block. If participation drops too low, witnesses stop producing (safety against extending a minority fork). Queen mode instead requests the node's shutdown on low participation (since 1.28.11 through the interrupt flag; `queen_plugin.cpp:199-202`).

---

## Undo History and Reorg Depth Limits

Two distinct limits bound how far the node can roll back:

1. **`HIVE_MAX_UNDO_HISTORY` = 10,000** (`protocol/config.hpp:368`). Enforced in `update_global_dynamic_data()` unless `skip_undo_history_check` is set (`database.cpp:3102-3109`):
   ```cpp
   HIVE_ASSERT( _dgp.get_head_block_number() - get_last_irreversible_block_num() < HIVE_MAX_UNDO_HISTORY,
                undo_database_exception,
                "The database does not have enough undo history to support a blockchain with so many missed blocks. "
                "Please add a checkpoint if you would like to continue applying blocks beyond this point." );
   ```
   Every reversible block keeps an undo session alive in chainbase; this caps that growth. **Behavior when exceeded**: the block being applied fails with `undo_database_exception`, so the node stops following the chain. This happens when LIB stalls (e.g. participation below 75% so irreversibility cannot advance) for ~10,000 blocks (~8.3 hours if every slot is filled, longer with missed slots). **Escape hatches**: (a) configure a `checkpoint`: pre-checkpoint blocks carry `skip_undo_history_check` and `skip_undo_block` (`chain_plugin.cpp:1334-1350`); (b) witnesses running `enable-stale-production` get `skip_undo_history_check` in their production skip flags, so only for the blocks they produce (`witness_plugin.cpp:691`, `:532-533`); (c) replay does not set it, but the check passes there (LIB pinned to head via `skip_undo_block`, `database.cpp:2577-2578`).

2. **Fork DB `MAX_BLOCK_REORDERING` = 1024** (`fork_database.hpp:98`), declared but used by no code; the window is the member `_max_size`, 1024 at start (`fork_database.hpp:308`): the fork DB rejects a block at or below `head - _max_size` as *unlinkable* (`fork_database.cpp:149-152`; since 1.28.7 - see Fork Resolution), and after every applied block and every accepted fast confirm (one from an unscheduled witness, one not newer than that witness's last, and since 1.28.10 one for a block at or below LIB, returns earlier, `database.cpp:3183-3224`) `store_block` sets `_max_size` to `head - LIB + 1` (`sync_block_writer.cpp:81`, called from `migrate_irreversible_state`, `database.cpp:3368`), so blocks below LIB are dropped and refused. This bounds the *practical* reorg depth to head - LIB, normally a handful of blocks; the window has no fixed cap and grows with head - LIB while irreversibility stalls, until limit 1 applies.

---

## Block Log

### Block Storage Modes (`block-log-split` option)

`block-log-split` (`chain_plugin.cpp:1892`, default **9999**) selects the storage backend (`block_storage_i::create_storage`, :1938):

| Value | Meaning |
|-------|---------|
| `-1` | Legacy single monolithic `block_log` file (`LEGACY_SINGLE_FILE_BLOCK_LOG`) |
| `0` | **No block log at all** — memory-only `single_block_storage` keeping the head block (state-only node) |
| `N > 0` | Split log: 1M-block part files, **pruned** to the N most recent complete parts plus the head part (`block_log_wrapper.cpp:852-856`, `:864-892`) |
| `9999` (default) | = `MAX_FILES_OF_SPLIT_BLOCK_LOG` (`block_storage_interface.hpp:9`) — split but effectively unpruned (9999 parts ≈ 10B blocks) |

### On-Disk Format

The block log is an append-only binary file:

```
+---------+------------------+---------+------------------+-----+
| Block 1 | Pos+Flags of B1  | Block 2 | Pos+Flags of B2  | ... |
+---------+------------------+---------+------------------+-----+
```

- Each block is serialized (possibly compressed)
- Followed by 8 bytes, one 64-bit integer: bits 0-47 file offset of block start, bits 48-55 number of the zstd dictionary, bit 56 set when a dictionary was used, bit 63 set when the block is compressed, bits 57-62 unused (`detail/block_attributes.hpp:20-35`, written at `block_log.cpp:347-360`; the block's artifacts entry starts with the same 8 bytes, `block_log_artifacts.cpp:71-96`). The compressed data does not carry the dictionary number, so a reader must take it from here (`block_log_compression.cpp:40-42`, `:127-133`)
- Last 8 bytes of file point to head block start — enables backward traversal
- Files: `block_log` (monolithic) or `block_log_part.0001`-style part files (4-digit zero-padded, `block_log.cpp:65-73`)

### Block Log Artifacts (Index File)

The `.artifacts` file provides O(1) random access by block number.

**Header** (`block_log_artifacts.cpp:46-69`):
```cpp
struct artifact_file_header {
    uint32_t head_block_num;
    char git_version[41];
    uint8_t format_major_version;      // Currently 1.1
    uint8_t format_minor_version;
    uint8_t dirty_close;               // Corruption flag
    uint32_t tail_block_num;
    uint32_t generating_interrupted_at_block;  // Resume checkpoint
};
```

**Per-block entry** (`block_log_artifacts.cpp:82-166`):
```cpp
struct artifact_file_chunk {
    uint64_t block_log_offset : 48;     // File position
    uint64_t dictionary_no : 8;         // Compression dictionary number
    uint64_t custom_dict_used : 1;
    uint64_t gap : 6;
    uint64_t is_compressed : 1;         // 0=raw, 1=zstd
    uint64_t stripped_block_id[2];      // Block ID without block_num portion (16 bytes)
};
```

Total per-block entry size: 8 + 16 = 24 bytes. Artifacts can be regenerated from the block log if missing or corrupted (each part file has its own artifacts).

### Compression

- **Algorithm**: ZSTD (Zstandard) — `block_log_compression.cpp`
- **Level**: the zstd library's default (`ZSTD_CLEVEL_DEFAULT`): `full_block_type::compress_block()` passes no level (`full_block.cpp:237-241`, `block_log_compression.cpp:25`, `:32`). The option `block-log-compression-level` (default 15, `chain_plugin.cpp:1883`) is stored in `block_log_impl::zstd_level` (`block_log.cpp:121`, `:670`) and never read; the offline tool `compress_block_log` applies its own `--zstd-level`, default 15 (`programs/util/compress_block_log.cpp:135-139`, `:439`)
- **Custom dictionaries**: Pre-trained per million-block range, stored in `block_compression_dictionaries.cpp`
- **Optimization**: Magicless format, no content size flag, no checksum (all save space)
- **Performance**: a code comment gives compression and decompression times of about 3.5 ms and 65 microseconds at level 15, from tests around block 63M, without saying per what (`block_log.cpp:118-120`)

### Split Block Log Layout

- **Naming**: `block_log_part.0001` through `block_log_part.9999`
- **Size**: `BLOCKS_IN_SPLIT_BLOCK_LOG_FILE` = 1,000,000 blocks per part on mainnet, 400 on testnet (`block_log.hpp:11-15`)
- **Part N contains blocks** `[(N-1)*1M + 1, N*1M]` (`block_log_wrapper.hpp:105-114`)
- At startup only the head part is opened for writing and every earlier part read-only (`block_log_wrapper.cpp:764-767`); after a part rotation the previous head part is only flushed and stays open as it was, and nothing is written to it again (`:837-851`)

### Migration: Monolithic → Split (automatic at startup)

When the node opens block storage (`block_log_wrapper::common_open_and_init`, `block_log_wrapper.cpp:644-795`):

1. Scan the blockchain directory for `block_log_part.*` files (`block_log_wrapper.cpp:661-666`)
2. **No part files found**: if a legacy `block_log` exists, **auto-split it** via `try_splitting_monolithic_log_file` (`block_log_wrapper.cpp:668-698`, `:531-553`). How much is split depends on context (`block_log_wrapper.cpp:671-689`):
   - replay or snapshot load pending → split the *entire* source log
   - otherwise → split only up to the **state head block** so log and state match; if state is empty, derive from source
   - pruned configs split only the newest `N+1` parts' worth
   If there is no monolithic file either (or splitting is not allowed or fails), a fresh empty part file is created (`block_log_wrapper.cpp:699-710`)
3. **Part files found**: determine the required tail part from config/pruning/replay needs (`block_log_wrapper.cpp:713-744`), then `force_parts_exist` (`block_log_wrapper.cpp:555-619`) checks continuity (no gaps in part numbering); missing needed parts can be regenerated by splitting the monolithic file *if it is still present*, but never overwriting an existing isolated part ("blocking part", `block_log_wrapper.cpp:583-603`); otherwise startup throws with the explicit missing-file range
4. **Open** all needed parts; for every adjacent pair, assert that the first block of part N links by `previous` ID to the last block of part N-1 (`block_log_wrapper.cpp:755-794`); corrupted/mismatched part sets are rejected with a runtime error

The split routine itself (`split_block_log()`, `split_block_log.cpp:11-113`): opens the monolithic log read-only, computes head/tail part numbers, refuses if conflicting part files exist in the output dir (:51-59), then copies **raw** (compressed) block data in batches of `BLOCKS_IN_BATCH_IO_MODE` = 10,000 blocks (400 testnet) using `multi_read_raw_block_data`/`multi_append_raw` — no decompress/recompress — with the head block handled separately (:93-108). The monolithic file is left in place (it is the operator's to delete).

**Manual tooling**: `block_log_util --split` performs the same conversion offline; `--merge-block-logs` does the reverse (split parts → monolithic), with `--block-number` to cap the merge (`block_log_util.cpp:1378, :1383-1388`).

### Runtime Rotation and Pruning

On append (`block_log_wrapper::internal_append`, `block_log_wrapper.cpp:825-862`): when the just-written block was the last of its part, the next append creates `block_log_part.<N+1>` (flushing the previous head part first). If pruning is configured (`_block_log_split > 0`) and more than N complete parts now precede the new head part, the parts below the kept range are removed (`prune_parts_below()`, `block_log_wrapper.cpp:852-856`, `:864-892`): since 1.28.10 they are found by a directory scan, so a part that was never opened (for example one left from before a snapshot load) is deleted at once with its artifacts, while an opened part is atomically detached and handed to a **garbage collector** which closes and deletes the part file + its artifacts only when no other thread (e.g. an API reader) still holds a reference (`dispose_garbage`, :135-161; final forced attempt at close, with `FC_ASSERT` if an API thread still uses it).

Reads of pruned blocks by number (`get_block_by_number`) fail with an explicit message: "Block ${num} has been pruned (oldest stored block is ${old}). Consider disabling pruning or increasing block-log-split value (currently ${part_count})." (`block_log_wrapper.cpp:302-327`).

### Read Operations

**By block number** (`block_log.cpp:494-518`):
1. Route to the right part: `get_block_log_corresponding_to(block_num)` (`block_log_wrapper.cpp:450-459`), which returns null for pruned/unknown parts
2. Look up position and attributes in that part's artifacts file
3. Read raw bytes from the log at that offset
4. Decompress if needed (check `is_compressed` flag)
5. Return `full_block_type`

**Batch read** for efficiency:
- `read_block_range_by_num()` reads a range within one part with a single `pread` (`block_log.cpp:552-611`); the wrapper loops it per part for ranges crossing a part boundary (`block_log_wrapper.cpp:461-488`); it serves `fetch_block_range`, e.g. the block API's `get_block_range` (`block_api.cpp:101`)
- `multi_read_raw_block_data()` reads the raw (still compressed) data of a range in a single I/O operation (`block_log.cpp:531-550`); the split routine uses it (`split_block_log.cpp:83`), and the wrapper's version reads only from the part holding the first block (`block_log_wrapper.cpp:215-224`). P2P serves blocks one at a time by id (`p2p_plugin.cpp:328-332`); since 1.28.10 the net layer queues only the requested ids and looks each block up when it nears the front of the peer's send queue (at most `GRAPHENE_NET_BLOCK_MESSAGES_PREPARED_AHEAD` = 4 ahead), and a request for more than 2000 blocks ends the connection (`libraries/net/node.cpp:5452-5496`, `libraries/net/peer_connection.cpp:195-202`, `:467-470`; `net/include/graphene/net/config.hpp:625`, `:811`, `:830`)
- `process_blocks()` iterates ranges across parts for replay (`block_log_wrapper.cpp:256-278`)

---

## Key Discoveries

1. **Fast confirms never enter blocks**: The `witness_block_approve_evaluator::do_apply()` always asserts false. These transactions are processed entirely out-of-band via `process_fast_confirm_transaction()`, which updates an in-memory map and immediately re-checks LIB.

2. **Fast confirms alone can trigger fork switches**: since 1.28.10 they also have a writer lane of their own, after blocks and before other transactions, and the net layer advertises them ahead of other transaction inventory (see Fast Confirm Mechanism). Their power is in processing: `update_last_irreversible_block` is only given a fork-switch callback on the fast-confirm path; when LIB lands on another (equal-or-longer) fork, the switch executes immediately, unless (since 1.28.10) `switch_forks` refuses it. The same situation discovered during `_apply_block` is deferred to the next block or fast confirm (`database.cpp:3332-3344`).

3. **The single-writer architecture is the concurrency model**: once the node runs, one `write_queue` thread performs every state mutation (replay and snapshot loading run earlier, in `plugin_startup`, before `work()` starts the writer, `chain_plugin.cpp:2281-2285`, `:2314-2320`, `:2363`, `:1758`; except the debug node API's write methods, which run on the API thread under the write lock; see Chain Plugin Thread Model and Write Queues); P2P blocks and generation requests use a priority queue over transactions (since 1.28.10 with a fast-confirm lane between the two); in live mode the writer yields the write lock every 500ms (1000ms on witness nodes) for readers. Promise-release points differ by source: P2P threads resume at TXS_EXECUTED (before housekeeping/pending reapplication), the witness thread at APPLIED (so it never sees stale head state).

4. **`queen_mode` is a testnet-only instant-production mode**: the queen plugin (cannot initialize on mainnet builds) disables P2P, makes the witness plugin represent *all* scheduled witnesses (bypassing the configured-witness check), and produces a block from inside the writer thread the moment pending transactions fill the target size/count — a benchmark/CI tool producing blocks as fast as they can be filled rather than every 3s.

5. **Block application is fully atomic**: No per-transaction undo sessions during block application. The comment in code explicitly states: "We do not need to push the undo state for each transaction because they either all apply and are valid or the entire block fails to apply."

6. **Known bad merkle roots are tolerated**: `shared_db_merkle` map contains block numbers with known incorrect merkle roots from historical chain data. These are accepted to maintain replay compatibility.

7. **The future witness schedule (HF26+) drives irreversibility**: `get_witness_schedule_object_for_irreversibility()` returns the *future* schedule after HF26 (`database.cpp:3160-3166`). Both LIB counting and fast-confirm eligibility use it; fast-confirm generation also signs for future-scheduled local witnesses.

8. **Participation safety**: If participation rate drops below a configurable threshold (default 33%), witnesses stop producing blocks entirely. The `recent_slots_filled` 128-bit register provides a 6.4-minute rolling window.

9. **Post-HF17: No more PoW miners**: `HIVE_MAX_MINER_WITNESSES_HF17 = 0`. The timeshare slot is now the sole entry point for non-top-20 witnesses, selected via virtual time fair queuing.

10. **XORshift shuffle is deterministic but non-trivially manipulable**: Seeded by `head_block_time << 32`, the shuffle changes every 21 blocks. A witness can't choose their position in the next round because the seed depends on the previous round's timing.

11. **Two distinct rollback depth limits**: the fork DB window (`_max_size`, 1024 at start, then set to head-LIB+1 after every applied block; the declared `MAX_BLOCK_REORDERING` = 1024 is not used) bounds in-memory reorg depth to head-LIB; `HIVE_MAX_UNDO_HISTORY` = 10,000 bounds head-LIB itself: once head - LIB reaches 10,000 blocks (about 8.3 hours if every slot is filled) each further block fails with `undo_database_exception` and the node stops following the chain (`database.cpp:3102-3109`; a checkpoint bypasses it, stale-production flags only for the node's own blocks).

12. **Block production has a 750ms lag tolerance**: If a witness is more than 750ms late for their slot, it recomputes its production data for the next future slot and skips the missed one to avoid producing stale blocks.

13. **Produced blocks are broadcast before they are applied**: `witness_generate_block_flow_control::on_fork_db_insert()` fires the P2P broadcast at fork-DB insertion (since 1.28.10 without waiting for the P2P thread, `broadcast_block_without_waiting()`), while the producing node is still applying the block to its own state - minimizing propagation latency.

14. **Split block log migration is automatic and incremental**: at startup, a missing/partial set of part files is generated from a still-present monolithic `block_log` (raw copy, no recompression), split only as far as the state head so log and state stay consistent; pruning configs delete the oldest part (file + artifacts) at runtime via a use-count-aware garbage collector.

15. **Pending reapplication is budgeted, not exhaustive**: after each block, reapplication runs only if the block is <20s old, executes at most 200ms of transactions, postpones the rest, and drops postponed transactions beyond the mempool cap (`max-mempool-size`, default 100M, i.e. 100 MiB). Popped transactions (from fork switches, plus privileged new transactions) are reapplied first. TaPoS is deliberately *not* skipped so cross-fork transactions die on reapplication. Since 1.28.10 reapplication also keeps the held transactions (from peers, accepted but not relayed past the relay limit) and releases the reapplied ones for relay, oldest first, while the relayed pending stays within that limit (see Pending Transaction Reapplication).

---

## Code References

| Component | File | Key Methods/Lines |
|-----------|------|-------------------|
| Writer thread & queues | `chain_plugin.cpp` | loop `start_write_processing()` :592-890, queues :253-352, visitor :432-566, entry points :2401-2619, clock check `check_time_in_block()` :2631-2665 |
| Fast confirm routing | `chain_plugin.cpp` | `push_transaction()` :1229-1293 (incl. fork-switch lambda :1245-1287) |
| push_block pipeline | `chain_plugin.cpp` | `push_block()` :1326-1407, `_push_block()` :1409-1429, checkpoint flags :1334-1350 |
| Replay - reindex | `chain_plugin.cpp` | `reindex_internal()` :1532-1607 |
| Replay — IRB writer | `irreversible_block_writer.cpp` | `store_block()` no-op :19-21 |
| Flow control | `block_flow_control.hpp` | phases :135-146; subclasses :223-328 |
| Flow control impl | `block_flow_control.cpp` | transitions :60-121, promise points :249-307, sync stats gate :314-324 |
| Block application | `database.cpp` | `_apply_block()` :2443-2628, `apply_block_extended()` :2377-2396, `validate_block_header()` :3028-3050 |
| Transaction application | `database.cpp` | `_apply_transaction()` :2896-2953, `validate_transaction()` :2780-2894, pending entry :660-686 |
| Operation dispatch | `database.cpp` | `apply_operation()` :2973-2995 |
| Pending reapplication | `db_with.hpp` | `pending_transactions_restorer` :58-282 |
| Witness scheduling | `witness_schedule.cpp` | `update_witness_schedule4()` :218-503, shuffle :479-495, HF26 dual schedule :510-547, version tally `tally_witness_versions()` :46-85 (since 1.28.10) |
| Slot mapping | `database.cpp` | `get_scheduled_witness()` :1141-1147, `get_slot_time()` :1149-1172, `get_slot_at_time()` :1174-1180 |
| Missed blocks / witness stats | `database_witness.cpp` | `update_witness_missed_blocks()` :343-365, `update_signing_witness()` :203-213 |
| Participation | `database.cpp` | `update_global_dynamic_data()` :3060-3110, `witness_participation_rate()` :639-643 |
| Undo history cap - enforcement | `database.cpp` | :3102-3109 |
| Undo history cap - constant | `protocol/config.hpp` | 368 |
| Fork DB | `fork_database.cpp` | `_push_block()` :138-192, `pop_block()` :26-34, `set_max_size()` :239-271, witness map :420-440, `fetch_branch_from()` :464-510, `fetch_heads()` :399-418; since 1.28.10 unchecked-block bounds :92-136, `discard_branch()` / `remove_branch()` :618-644 |
| Fork decision & switch | `sync_block_writer.cpp` | `push_block()` :380-558, `switch_forks()` :585-753, `store_block()` :46-82; since 1.28.10 `push_block_without_state_change()` :322-378 |
| Fork-point check (since 1.28.10) | `fork_block_check.cpp` | `fork_block_checker::check()` :1042-1157 |
| LIB calculation | `database.cpp` | `update_last_irreversible_block()` :3250-3358 |
| LIB determination | `sync_block_writer.cpp` | `find_new_last_irreversible_block()` :755-864 |
| Fast confirm processing | `database.cpp` | `is_fast_confirm_transaction()` :645-649, `process_fast_confirm_transaction()` :3168-3243 |
| Fast confirm generation | `witness_plugin.cpp` | `on_finish_push_block()` :236-328, toggle :553-566 |
| Irreversibility migration | `database.cpp` | `migrate_irreversible_state()` :3360-3391 |
| Witness plugin | `witness_plugin.cpp` | production data :330-387, loop :389-487, `maybe_produce_block()` :489-546, queen mode :590-597 |
| Block producer | `block_producer.cpp` | `_generate_block()` :32-87, hardfork votes :89-111, state stamp `add_state_stamp()` :113-126 (since 1.28.10), `apply_pending_transactions()` :128-233, queen fill :235-270 |
| Queen plugin | `queen_plugin.cpp` | production trigger :98-127, slot scan :162-223, init/testnet guard :268-297 |
| P2P handlers | `p2p_plugin.cpp` | `handle_block()` :180-280, `submit_transaction()` :282-304 (since 1.28.10) |
| Block log wrapper / split | `block_log_wrapper.cpp` | open/auto-split :644-795, `force_parts_exist()` :555-619, rotation+GC :825-892, pruned reads :302-327 |
| Split routine | `split_block_log.cpp` | `split_block_log()` :11-113 |
| Block log core | `block_log.cpp` | naming :45-73, `append_raw()` :339-368, `read_block_by_num()` :494-518 |
| Block log artifacts | `block_log_artifacts.cpp` | header :46-69, chunk :82-166 |
| Storage constants — block log | `block_log.hpp` | 11-15 |
| Storage constants — interface | `block_storage_interface.hpp` | 9 |
| Global properties | `detail/state/global_property_object.hpp` | `dynamic_global_property_object` :29-293 (members private behind getters/setters since 1.28.8; Part 05, section "dynamic_global_property_object (Singleton)") |

---

## Discrepancies and Potential Issues

1. **`update_signing_witness` aslot formula, verified correct, but misleading** (resolved): `new_block_aslot = dpo.get_current_aslot() + get_slot_at_time(new_block.timestamp)` (`database_witness.cpp:203-213`) looks like double-counting since `update_global_dynamic_data` already advanced `current_aslot` past this block. It is not: at this point head_block_time equals the new block's timestamp, so `get_slot_at_time(new_block.timestamp)` returns **0** (`when < get_slot_time(1)` -> 0, `database.cpp:1174-1180`) and the addition is a no-op. The formula only behaves nontrivially if call order ever changed: worth a comment upstream, but not a bug.

2. **Known bad merkle map is a consensus escape hatch**: `shared_db_merkle` allows blocks with incorrect merkle roots to be accepted. This is necessary for replay but means historical data integrity has known exceptions.

3. **Fork switch error recovery is conditional**: after a failed fork switch, reverting to the old fork happens only when *both* (a) an irreversibility test against the common ancestor passes and (b) the chain is now shorter than where it started (`sync_block_writer.cpp:705-706`). If the partially-applied new fork is already at least as long, or the irreversibility test fails, there is no revert. When the failed block is the pushed block the exception is rethrown (:746), so the pushing peer's block is reported failed even when the node recovered to a consistent state; since 1.28.10 the failure of any other block of the branch is not rethrown (the switch returns true or false), and a switch whose common block is below the last irreversible block, or whose branch cannot be followed down, is refused before anything is popped (see Fork Switch).

4. **Fast confirm TaPoS skip**: fast confirms intentionally skip TaPoS validation because the approving witness may reference a block on a different fork (`database.cpp:3226-3232`); generation softens this by referencing the LIB block in TaPoS (`witness_plugin.cpp:290-295`). They still carry full signature validation (since 1.28.10 a fast confirm from a peer that the chain would ignore is not validated, while one submitted through the API is, `chain_plugin.cpp:502-506`, `database.cpp:3245-3248`), a 30-minute expiration, and per-witness block-number monotonicity, but structurally remain weaker-validated than block transactions.

5. **Fast confirms are invisible to transaction dedup infrastructure**: they never enter `transaction_index` (`is_known_transaction` stays false). Since 1.28.10 the P2P layer's "is item known" check answers only for blocks and returns false for every other item type (`p2p_plugin.cpp:162-173`), so for fast confirms dedup lies in the net layer (message cache, inventory records, and the failed-item list, which since 1.28.10 also records a fast confirm the chain ignored, `node.cpp:8078-8087`) and in the per-witness monotonicity check; an ordinary transaction is still refused as a duplicate when it is pushed (`database.cpp:826`). Harmless in practice (re-processing is an ignored no-op) but a structural oddity.

6. **Stale comment in the writer loop**: the design comment (`chain_plugin.cpp:655-666`) describes a 10ms sleep after yielding the write lock; no such sleep exists in the loop body (`chain_plugin.cpp:671-865`): the thread goes straight back to the queues, takes the next item and requests the write lock again, and waits on the condition variable only when all write queues are empty (`chain_plugin.cpp:687-730`). Behavior is fine; the comment overstates idle time.

---

## Open Questions

1. **Net-layer propagation details for fast confirms**: the graphene::net inventory/flooding mechanics (item caching, expiry of never-indexed transaction items) were not traced into `libraries/net`. How long a fast confirm circulates and how peers throttle re-requests is unverified (the chain-side handling is fully documented above). The 1.28.8 net-layer changes to advertisement and duplicate checks judge block ids against chain state and do not touch transaction items (`classify_advertised_block_id()`, `node.cpp:6162-6184` at 1.28.11). Partly answered at 1.28.11 (node policy): a fast confirm the node relays stays in the transaction message cache, from which peers fetch it, for 90 s after it is cached (1 min of inventory + 30 s, within 128 MiB; `node.cpp:660-662`, `net/include/graphene/net/config.hpp:1318-1319`, `:763`); one the chain ignored stays on the failed-item list, not fetched again, for 15 to about 30 min: entries older than 15 min are pruned when the peer-list loop runs, at least every 15 min (`node.cpp:8078-8087`, `:3051-3054`, `:3057-3060`; `net/include/graphene/net/config.hpp:1331`, `:172`); fast confirms are advertised ahead of other transaction inventory (`node.cpp:2642-2682`). How peers throttle re-requests is still not traced.

2. **`single_block_storage` (block-log-split=0) operational limits**: with no block log, how the node serves sync requests to peers (presumably it cannot) and what API methods degrade was not traced (`single_block_storage.cpp` unexamined). Partly answered at 1.28.11: the storage keeps the LIB block and, since 1.28.10, the ids and timestamps of the newest 65,536 irreversible blocks, which it knows but cannot read; its tail is the LIB block (`single_block_storage.cpp:11`, `:111-122`, `:161-198`; `recent_block_ids.hpp:17-69`). A peer whose head is more than 20 blocks below that tail is rejected at hello, and a request for block ids that would need blocks below the tail ends the connection with an explanation (`fork_db_block_reader.cpp:236-356`; `node.cpp:4445-4465`, `:4832-4868`; `net/include/graphene/net/config.hpp:464`). Which API methods degrade is still not traced.

3. **`fork_database::get_last_block_generated_by_each_witness()` cost profile**: the map is rebuilt per LIB evaluation (`fork_database.cpp:420-440`). Answered by reading the code at 1.28.11: each call walks every linked fork-DB block in block-number order under the fork-DB read lock and builds a new `std::map`, with no caching (since 1.28.10 it skips unchecked blocks and over-long producer names), so its cost grows linearly with the number of linked fork-DB blocks, which span the head - LIB + 1 heights of the window (see Undo History and Reorg Depth Limits).
