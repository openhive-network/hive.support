# Wax Reference - Operations & Builders

How wax models and builds operations. Deep detail: `findings/02-operations-surface.md`,
`findings/07-complex-operations.md`. For each operation's fields/semantics, use the
hive-core reference (`../operations.md`).

## The operation model

- Operations are the **`proto2` `operation` oneof**
  (`hive:libraries/protocol/proto/operation.proto:103-197`), a mirror of hive-core's `operation`
  static_variant.
- proto field number = C++ static_variant index **+ 1** (virtual operations: **+ 50**); order
  before the virtual band is **consensus-critical** (do not reorder).
- An operation value is a oneof: an object with exactly one `*_operation` field, e.g.
  `{ vote_operation: { voter, author, permlink, weight } }`.
- `json_name` per field (`<name>_operation`) is that key. HF26 JSON (the API shape) has it as
  `{ "type": "vote_operation", "value": {...} }`, which `pushOperation` does not take
  (`core/val_protocol.hpp:43-86`).

## The surface: 91 operations

| Band | proto fields | Count | Broadcastable? |
|------|--------------|-------|----------------|
| Regular | 1-50 (gaps at 36/39) | **48** | yes, except those in `../operations.md`, section Disabled Operations |
| Virtual | 100-142 | **43** | no (chain-emitted; a push throws in TypeScript, `validate()` rejects them in Python) |

**Omitted vs hive-core's 50 regular**: `custom_binary` (proto `.disabled`),
`set_reset_account` (never-used placeholder). No SMT ops in the bundled hive since 2.1.0
(compiled out at 2.0.2).

**`delegate_rc`** (field 38, since 2.1.0) passes `tx.validate()`, but a node accepts it only from
HF29 (`HIVE_HARDFORK_1_29_DELEGATE_RC_OPERATION`, inactive on mainnet): until then delegate RC
with `ResourceCreditsOperation` (below). Rules: hive-core Part 02, section RC Delegation
Operation. 2.0.2 has 90 operations, 47 of them regular.

## Building & pushing

| | TypeScript | Python |
|--|------------|--------|
| Value shape | object `{ vote_operation: {...} }` | protobuf message `vote(...)`, not a dict (`from` / `to` are `from_account` / `to_account`) |
| Push (raw or builder) | `tx.pushOperation(op)` -> `this` | `tx.push_operation(op)` -> `Self` |
| proto -> C++ | `cpp_create_operation_handle(op, true)` | `create_wax_operation(dict, is_protobuf=True)`, wax makes the dict (`_private/transaction.py:152-159`) |
| Account creation: no builder | push the raw `account_create_operation`, or `claim_account_operation` and later `create_claimed_account_operation` | the same as messages, e.g. `account_create(...)` |

`pushOperation` keeps a JS/Python proto `operations[]` array **and** the C++ transaction
handle in sync. Operation types are exported from the package root (TS) /
`wax.proto.operations` (Python).

- A push does not validate: hived's rules run in `tx.validate()`, which TypeScript's
  `addSignature()` and Python's `sign()` call first (`detailed/transaction.ts:396-404`,
  `_private/transaction.py:112-115`).
- If a push throws in TypeScript, discard the transaction: the operation is already in the array
  but not in the handle (`detailed/transaction.ts:242-246`; Part 02, section Building and pushing
  an operation - TypeScript).
- An authority in a raw operation holds maps, not the pairs of the API shape:
  `{ weight_threshold: 1, account_auths: {}, key_auths: { "STM...": 1 } }`
  (`core/val_protocol.hpp:366-410`).
- Rust (since 2.1.0; crates `hiveio-wax`, `hiveio-wax-macros`, `hiveio-wax-signers-beekeeper`):
  `tx.push_operation(chain.create_operation(Value::VoteOperation(vote)))` for a raw operation,
  `tx.push_complex_operation(&foundation, builder)` for a builder
  (`rust/wax/src/base/transaction.rs:78-109`).

## High-level builders

Both extend `OperationBase` (`finalize(sink): Iterable<operation>`); pushed via
`pushOperation`. One builder may emit several operations. The two tables list every builder
(`complex_operations/index.ts:1-6`, `hive_apps_operations/index.ts:1-4`).

### complex_operations/ (compose protocol ops)

| Builder | Emits |
|---------|-------|
| `BlogPostOperation` / `ReplyOperation` | `comment` (with `json_metadata`), + `comment_options` if an option is not the default. Sort beneficiaries by account name first, or `validate()` rejects them (`comment.ts:155-166`; `hive:libraries/protocol/hive_operations.cpp:168-176`) |
| `AccountAuthorityUpdateOperation` | `account_update2` only (via role classes: owner/active/posting/memo). `clear()` locks a role (no members, threshold 1). The owner role refuses the second change within an hour, which hived accepts: push that one as a raw operation (Part 07, section Authority updates via role classes). Created by the async static `createFor(chain, account)` (`hive_authority/index.ts:104-129`; `hive_role_authority_definition.ts:203-211`) |
| `DefineRecurrentTransferOperation` / `RecurrentTransferRemovalOperation` | `recurrent_transfer` (removal = amount 0). Defaults: 2 executions, one every 24 hours, empty memo (`recurrent_transfer.ts:77-79`). A new transfer pays at once; an operation that changes an existing one does not |
| `WitnessSetPropertiesOperation` | `witness_set_properties` (binary props encoding). Raw chain units: `hbdInterestRate` is in basis points (`800` = 8 %). Fee and exchange rate are packed with the NAI symbol; the chain also accepts the legacy one, so a decoder has to handle both (`core/types.hpp:105-106`; `core/foundation.cpp:1372-1417`) |
| `LegacyVoteOperation` | `vote`. The async static `for(chain, voter, author, permlink, weightPercent)` turns a pre-HF28 percent into the weight that uses the same mana, from the stored `current_mana`, without the mana regenerated since then (`legacy_vote_operation.ts:25-83`) |
| `UpdateProposalOperation` | `update_proposal` |

### hive_apps_operations/ (custom_json apps)

Pattern: **stage** (builder methods append to `body`) -> **`authorize(postingAuths,
auths?)`** (wraps each into `custom_json_operation { id, json, required_auths,
required_posting_auths }`) -> **`finalize`** returns the ops (none without `authorize`).

| Builder | `id` | Methods (examples) |
|---------|------|--------------------|
| `FollowOperation` | `follow` | `followBlog`, `unfollowBlog`, `muteBlog`, `blacklistBlog`, `reblog` (following list <= 100) |
| `CommunityOperation` | `community` | `subscribe`, `setRole`, `mutePost`, `pinPost`, `flagPost`, `updateProps` |
| `ResourceCreditsOperation` | `rc` | `delegate`, `removeDelegation` (RC delegation) |

**Only `rc` is chain-interpreted**; `follow`/`community` are hivemind-layer. JSON uses a
bigint->string replacer (fc `as_int64`).

Both families are pure client-side ergonomics - identical bytes to hand-built operations.
Rust has every builder above. Python has no comment, reply or legacy vote builder and calls the
witness one `WitnessSetProperties`; import from the modules, not the package root. Python's `json`
text of an app operation differs from that of TypeScript and Rust: compare parsed values (Part 07,
section Python parallel).
