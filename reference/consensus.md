# Hive Consensus Mechanisms Reference

Source: hive-core release 1.28.11 (`523aafd5cd`).

---

## Block Production

A witness plugin polls every 200ms to check if it is the scheduled producer for the current slot.

1. Convert current time to slot number (`get_slot_at_time`)
2. Look up scheduled witness for that slot (`get_scheduled_witness`)
3. Verify private signing key is available for that witness
4. Check participation rate meets minimum threshold
5. Assemble pending transactions into a block (iterate `_pending_tx`, skip expired/oversized, re-validate each in an undo session)
6. Sign the block (signing key must match the witness's on-chain `signing_key`)
7. Push block into fork database (may trigger fork switch)
8. Broadcast block via P2P
9. If HF26+ and other local witnesses are configured, broadcast fast-confirm transactions; since 1.28.10 only for a block on the main branch, not for one only stored on another branch (`witness_plugin.cpp:222-234`, `:247`)

| Parameter | Value |
|-----------|-------|
| Block interval | 3 seconds (`HIVE_BLOCK_INTERVAL`) |
| Production poll interval | 200ms |
| Max acceptable production lag | 750ms |
| Time buffer added to "now" | 500ms |
| Max block size | Governed by `gprops.maximum_block_size` (median of the scheduled witnesses' votes, copied from the schedule's `median_props`) |

---

## Witness Schedule

Each round consists of 21 witnesses. The schedule is recalculated every 21 blocks (~63 seconds).

| Category | Count (post-HF17) | Selection |
|----------|-------------------|-----------|
| Elected (top voted) | 20 | Highest approval votes from `by_vote_name` index |
| Timeshare (runner-up) | 1 | Virtual-time fair queuing from `by_schedule_time` index |
| Miner (PoW) | 0 | Removed at HF17 |

**Schedule recalculation steps:**

1. Select top 20 elected witnesses (skip disabled -- empty signing key)
2. Select 1 timeshare witness via virtual-time scheduling (`virtual_scheduled_time = last_update + (LAP_LENGTH - position) / (votes + 1)`)
3. Update the virtual times of the witnesses step 2 went through (the chosen one included); on overflow reset all virtual times
4. Version tally (post-HF5.54): since 1.28.10, rounds whose head block time is at or after 2026-11-12T00:00:00Z (from time 0 in `IS_TEST_NET` builds) are tallied by `tally_witness_versions()` from each scheduled witness's running version, hardfork version vote and hardfork time vote: `majority_version` is the highest running version that at least `hardfork_required_witnesses` (17, `HIVE_HARDFORK_REQUIRED_WITNESSES`, `protocol/config.hpp:227`) of them run, counting newer versions too, and the next hardfork is the (version, time) vote that at least that many cast, or the current hardfork version without one (`witness_schedule.cpp:36-43`, `:46-85`, `:341-348`, `:381-409`); since 1.28.10 `majority_version` is also an input of `remove_proposal`'s checks (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet), `VALIDATE_ALL_PROPOSAL_IDS`)
5. Shuffle the 21 witnesses using a deterministic Fisher-Yates shuffle with XORshift PRNG seeded by `head_block_time << 32`
6. Compute the median witness properties over the scheduled witnesses, each property sorted separately, element `size()/2` (account creation fee, max block size, HBD interest rate, account subsidy budget/decay; `witness_schedule.cpp:124-216`)
7. After HF26: two schedules are maintained (current + future); the future schedule is pre-computed so the next round is known one round in advance, and its median properties take effect when it is promoted; the dgpo copies `maximum_block_size` and `hbd_interest_rate` at promotion (since HF28; before HF28 when the median is computed) (`witness_schedule.cpp:213-214`, `:502`, `:527-538`)

**Slot-to-witness mapping:** `current_shuffled_witnesses[current_aslot % num_scheduled_witnesses]` (21 on mainnet, `database.cpp:1141-1147`) where `current_aslot` is the absolute slot number since genesis (includes missed slots).

**Voting:** Approval voting; each account votes for up to 30 witnesses, weighted by governance vote power (vesting shares minus delayed votes, plus the votes proxied to the account).

---

## Block Application Sequence

When a node receives a block, `_apply_block()` executes these phases in consensus-critical order:

1. **Pre-block setup** -- notify plugins, reset RC block info, store block metadata
2. **Genesis processing** (block 1 only) -- create genesis accounts, apply all hardforks up to genesis time
3. **Merkle root validation** -- recompute from transactions, assert match (known historical exceptions tolerated); since 1.28.10 the same check, with the same exceptions, also runs before a block is stored in the fork DB, a mismatch there throwing `block_body_mismatch_exception` (`sync_block_writer.cpp:109-122`)
4. **Block header validation:**
   - Chain continuity: `head_block_id == block.previous`
   - Timestamp monotonicity: `head_block_time < block.timestamp`
   - Witness signature matches on-chain signing key
   - Slot is valid and witness matches schedule
5. **Block size validation** (post-HF12) -- block size must not exceed `gprops.maximum_block_size`
6. **Witness hardfork version check** (post-HF5.54) -- witness must run current hardfork version; before it, `process_header_extensions` records the running version and hardfork vote reported in the block's header extensions, and since 1.28.10 it also carries the HF29 switch `STAMP_BLOCK_EXTENSION`, defined and inactive on mainnet (Part 01, section HF29 (Defined Since 1.28.8, Inactive on Mainnet); `database.cpp:2539-2549`, `database_witness.cpp:247-328`)
7. **Transaction application** -- each transaction applied sequentially; entire block is atomic (no per-tx undo sessions)
8. **Global state updates** -- head block, participation, aslot, signing witness stats, LIB advancement, TaPoS summaries, expired tx/order/delegation cleanup, witness schedule, median feed, virtual supply
9. **Blockchain processing** (order is consensus-critical): null account clearing, treasury consolidation, inflation distribution, HBD conversions, comment cashout, power-down payments, savings withdrawals, subsidized accounts, liquidity reward (no-op since HF12), virtual supply update, account recovery processing, escrow ratification expiry, declined voting rights, DHF proposal payments, delayed voting, expired governance votes, recurrent transfers, RC expired delegations, RC finalization, hardfork activation check
10. **Finalization** -- notify plugins, migrate irreversible state to block log

---

## Fork Resolution

The fork database is an in-memory structure tracking competing chain tips. Its window is the member `_max_size`: **1024 blocks** at start, then set to head - LIB + 1 after every applied block and every accepted fast confirm, so it has no fixed 1024 cap (in normal validation head - LIB stays below `HIVE_MAX_UNDO_HISTORY`, `database.cpp:3102-3109`; Part 06, section Undo History and Reorg Depth Limits); `MAX_BLOCK_REORDERING` (1024) is declared but used by no code (Part 06, sections Fork Database Structure and Undo History and Reorg Depth Limits).

**Longest chain rule:** The fork DB head always points to the block with the highest block number. When a new block extends a different fork than the current head:

1. Find common ancestor by walking both branches backward; since 1.28.10, before anything is popped, the switch is refused when a branch cannot be followed down or the common ancestor is below the last irreversible block (the higher of the fork DB's and the state's): the new branch's blocks and every block built on them are removed, the original fork-DB head is restored and no exception is thrown (`sync_block_writer.cpp:590-614`, `:560-563`, `:576-583`)
2. Pop the old fork (reverse state changes via undo stack, recover transactions into `_popped_tx`)
3. Apply new fork blocks from oldest to newest
4. If applying the new fork fails: the failed block and every block built on it are removed from the fork DB (since 1.28.10 also those outside the new branch); the node reverts to the old branch only when an irreversibility test against the common ancestor passes and the chain is shorter than where it started (`sync_block_writer.cpp:705-706`); the exception is rethrown when the failed block is the pushed block; since 1.28.10 the failure of another block of the branch, always the case in a switch a fast confirm triggers, is not rethrown, and the switch returns true only when the pushed block was applied and stays applied (`sync_block_writer.cpp:690-697`, `:733-746`; Part 06, section Fork Switch, step 5, and its Discrepancies item 3)

**Key behaviors:**
- Since 1.28.10 (node policy) a block of another branch is checked, before it is stored, against the state at its fork point (where its branch leaves our chain) and the stored blocks of its branch: a block whose branch cannot be switched to (it leaves our chain below LIB, below the blocks kept or where the undo states do not reach) or that cannot be valid on any branch from that fork point is not stored, and its id is remembered so that blocks built on it are refused too; a block that a rule depending on the state does not let pass is stored unchecked; any other is stored (`sync_block_writer.cpp:402-429`, `fork_block_check.hpp:19-47`; Part 06, section `sync_block_writer::push_block()` - Fork Decision)
- Unlinked (orphan) blocks are stored separately until their parent arrives; since 1.28.10 (node policy) they are stored unchecked and checked when they link. An unchecked block counts as no approval by the witness it names (Irreversibility below) and is not relayed; unchecked blocks are bounded, in the linked and in the unlinked index each, to 4 per height, 128 in all and 32 heights above the head (`fork_database.hpp:99-105`; Part 06, section Fork Database Structure)
- A block below the fork-DB window (too old) is rejected as *unlinkable*, not invalid (since 1.28.7): the peer keeps its connection and the block is reconciled through normal sync, instead of being disconnected as if it had relayed a bad block (at 1.28.7 for blocks delivered live; since 1.28.8 also for sync blocks, and the net layer's disconnect rules for rejected blocks changed; node policy, Part 06, section Fork Resolution: Longest Chain Rule)
- Since 1.28.10 (node policy) a live block the chain refuses or keeps unchecked is neither cached nor advertised, and the delivering peer is neither blamed nor credited for it; a sync block refused for its producer disconnects the delivering peer (behind the invalid-block disconnect breaker) and keeps it from any connection slot for 3600 s (`libraries/net/node.cpp:7501-7515`, `:6995-7019`; `net/include/graphene/net/config.hpp:1161-1166`; Part 06, section Fork Resolution: Longest Chain Rule)
- LIB advancement can force a fork switch if 75% of witnesses approve blocks on a non-main fork (since 1.28.10 unless `switch_forks` refuses it; LIB then stays where it was, `chain_plugin.cpp:1283-1285`)

---

## Irreversibility

A block becomes irreversible (Last Irreversible Block / LIB) when 75% of scheduled witnesses have approved it.

| Parameter | Value |
|-----------|-------|
| Irreversibility threshold | 75% of scheduled witnesses |
| Required approvals (21 witnesses) | 16 of 21 |
| Early phase rule (before block 864,000) | LIB = head - 21 |

**Witness approval sources** (one vote per scheduled witness, for the higher-numbered of its last produced block and its last fast-confirmed block, `sync_block_writer.cpp:781-802`; since 1.28.10 a witness's fast confirm takes the place of its produced block only when the approved block is a linked block of the fork DB, `sync_block_writer.cpp:788-794`):
- **Implicit:** Producing a block approves all ancestor blocks (since 1.28.10 not a block stored unchecked, `fork_database.cpp:428-430`)
- **Explicit (HF26+ fast confirm):** `witness_block_approve_operation` approves a specific block ID

**Fast confirm details:**
- Processed out-of-band via P2P, never included in blocks (the evaluator always asserts false)
- TaPoS is skipped (approving witness may be on a different fork)
- Immediately triggers LIB recalculation -- LIB can advance between blocks
- Stored in an in-memory map (`_last_fast_approved_block_by_witness`)
- Since 1.28.10 (node policy) every push path takes a transaction holding a `witness_block_approve_operation` only in the fast-confirm shape: that operation alone, exactly one signature and at most 1,024 packed bytes (`full_transaction.hpp:175-193`, `full_transaction.cpp:463-480`)
- An approval is ignored when its witness is not on the irreversibility schedule or it is not newer than the witness's recorded approval, and since 1.28.10 also when the approved block is at or below LIB; since 1.28.10 an approval of a block more than 3 above the head that the node does not know is refused with an exception, and the transaction, signature included, is validated only after these checks pass, except that an ignored one submitted through the API is still validated and the API call then fails (`database.cpp:3168-3243`; `chain_plugin.cpp:499-507`, `:2498-2507`)
- Since 1.28.10 the writer relays a fast confirm exactly when it was recorded (`chain_plugin.cpp:497-507`)

**When LIB advances:**
1. Blocks from old LIB+1 to new LIB are appended to the block log, and the fork DB is trimmed to `head - new_LIB + 1` blocks (this trim runs after every applied block and every accepted fast confirm)
2. Undo data for those blocks is deleted (state becomes permanent)
3. Plugins are notified for each newly irreversible block

---

## Block Log

The block log is the append-only on-disk archive of irreversible blocks.

**On-disk format:**
- Each block is serialized (optionally ZSTD-compressed), followed by 8 bytes, one 64-bit integer: bits 0-47 the file offset of the block's start, bits 48-55 the number of the zstd dictionary, bit 56 set when a dictionary was used, bit 63 set when the block is compressed, bits 57-62 unused (`detail/block_attributes.hpp:20-35`). The compressed data does not carry the dictionary number, so a reader must take it from here (`block_log_compression.cpp:40-42`)
- Last 8 bytes of the file point to the head block, enabling backward traversal

**Artifacts file** (`.artifacts`) provides O(1) random access by block number:
- 24 bytes per block: 48-bit offset, compression dictionary number, compressed flag, stripped block ID
- Can be regenerated from the block log if corrupted

| Parameter | Value |
|-----------|-------|
| Compression algorithm | ZSTD (magicless, no checksum) |
| Compression level | the zstd library's default; the option `block-log-compression-level` (default 15) is stored but not used (`full_block.cpp:237-241`, `block_log_compression.cpp:25`, `:32`; `block_log.cpp:121`, `:670`) |
| Compression time (code comment) | ~3.5 ms at level 15, from tests around block 63M; the comment does not say per what |
| Decompression time (code comment) | ~65 us, same comment |
| Split file size | 1,000,000 blocks per part file (400 in `IS_TEST_NET` builds, `block_log.hpp:8-16`) |
| Split file naming | `block_log_part.0001` through `block_log_part.9999` |
| Batch I/O size | 10,000 blocks (400 in `IS_TEST_NET` builds) |

**Participation tracking:** A 128-bit shift register (`recent_slots_filled`) tracks produced vs. missed blocks over the last 128 slots (~6.4 minutes). Witnesses stop producing if the participation rate drops below the configured threshold (witness plugin default 33%).
