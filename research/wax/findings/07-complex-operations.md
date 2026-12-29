# Wax Part 07 - Complex Operations & Hive Apps

**Anchor:** wax `2.1.0` (`6ec4f0b3cb`).
**Scope:** wax's high-level operation builders - the convenience layer over raw proto
operations (part 02). Two families: `complex_operations/` (builders that compose one or
more *protocol* operations) and `hive_apps_operations/` (builders for the `custom_json`
"apps" layer: follow, community, rc). Both plug into `pushOperation` via the
`OperationBase.finalize` contract from part 02.
The TypeScript builder sources are identical at 2.0.2 and 2.1.0.

---

## 1. The mechanism (recap)

Every high-level builder extends `OperationBase` (`operation_base.ts:8-10`) and
implements `finalize(sink): Iterable<operation>`. `Transaction.pushOperation` detects an
`OperationBase` (by the `finalize` method) and pushes each produced proto operation
(part 02, `detailed/transaction.ts:248-264`). So a builder is just a typed, fluent way to produce
the same raw operations you could hand-write - it adds no new protocol capability, only
ergonomics and correctness.

`IOperationSink` (`operation_base.ts:4-6`) gives `finalize` access to the wax api (for
asset coercion, serialization helpers, etc.).

TypeScript exports the builder classes from the package root
(`ts/wasm/lib/detailed/index.ts:7-8`), and you construct them yourself: the foundation and
chain interfaces have no factory methods for them
(`ts/wasm/lib/detailed/interfaces.ts:597-1139`,`:1243-1367`). Two builders read the chain
first and come from static async factories, `AccountAuthorityUpdateOperation.createFor` and
`LegacyVoteOperation.for` (section 2). No language has a builder that creates an account: push the
raw `account_create`, or `claim_account` and later `create_claimed_account`.

---

## 2. complex_operations/ - composing protocol operations

Catalog (`ts/wasm/lib/detailed/complex_operations/`):

| Builder | Produces | Notes |
|---------|----------|-------|
| `BlogPostOperation` / `ReplyOperation` (`comment.ts:336`,`:316`) on their base `CommentOperation` (`:136`), which is not exported | `comment_operation` (+ optional `comment_options_operation`) | manages `json_metadata` (keys below) and beneficiaries via comment-options extensions (`comment.ts:155-165`,`:303-307`). It keeps the beneficiaries in the order you give them (`comment.ts:236-238`,`:292-310`), while the protocol wants them sorted by account name: sort them first, or `validate()` rejects the transaction (`hive:libraries/protocol/hive_operations.cpp:168-176`) |
| `AccountAuthorityUpdateOperation` (`account_update.ts:58`) | `account_update2` only | `await AccountAuthorityUpdateOperation.createFor(chain, account)` reads the account from the chain (`:73-89`); decomposed into role classes (section 2.1) |
| `DefineRecurrentTransferOperation` / `RecurrentTransferRemovalOperation` (`recurrent_transfer.ts:91`,`:117`) | `recurrent_transfer_operation` | removal = amount 0; pair/extension support (`:67`,`:83`,`:121-125`) |
| `WitnessSetPropertiesOperation` (`witness_set_properties.ts:53`) | `witness_set_properties_operation` | serializes the props map via the core (section 2.2) |
| `LegacyVoteOperation` (`legacy_vote_operation.ts:11`) | `vote_operation` | `await LegacyVoteOperation.for(chain, voter, author, permlink, weightPercent)` converts a pre-HF28 vote percent into the weight that uses the same mana since HF28, starting from the `current_mana` stored in the account object, without the mana regenerated since then (`:25-83`; hive-core Part 04, section vote_evaluator) |
| `UpdateProposalOperation` (`update_proposal.ts:38`) | `update_proposal_operation` | `endDate` becomes the `update_proposal_end_date` extension (`:62-73`) |

The defining trait: a single builder can emit **multiple** operations. `CommentOperation`
is the clearest case - one `.finalize()` may push both `comment_operation` and
`comment_options_operation` (`comment.ts:149-165`), so "post with beneficiaries" is one
fluent object, not two manual operations. The second one is left out when no option was
given or the options equal the chain's defaults (`comment.ts:157-165`).

In `json_metadata` the comment builders always write `app` (default: the name and version of
the wax package) and `format` (default `markdown+html`), and, when given, `tags` (without
duplicates), `image`, `links`, `author` (from `alternativeAuthor`) and `description`, next to
the keys of the `jsonMetadata` you pass. They validate none of it
(`comment.ts:140-142`,`:171-175`,`:206-234`).

The recurrent transfer builder fills in what you leave out: `executions` 2, `recurrence` 24
(hours) and an empty `memo` (`recurrent_transfer.ts:77-79`; the same numbers in Python and Rust,
`python/wax/wax/complex_operations/recurrent_transfer.py:18-19`,
`rust/wax/src/base/complex_operations/recurrent_transfer.rs:12-13`). For a new transfer that makes two
payments, the first one in the block that includes the operation, the second 24 hours later. If a
transfer with the same sender, recipient and pair id exists, the operation changes that one: it pays
nothing at once, and the values you left out are set to these defaults
(`hive:libraries/chain/hive_evaluator_transfer.cpp:1004-1024`). The builder does not check
`executions`. Since 2.1.0 `tx.validate()` accepts 1, which a node still
rejects when the operation creates a transfer and, before HF29, on every path (hive-core
Part 04, section recurrent_transfer_evaluator).

### 2.1 Authority updates via role classes

`AccountAuthorityUpdateOperation.finalize` (`account_update.ts:161-165`) iterates a set
of **role categories** and concatenates their output:
```ts
for (const role of this.instancesPerContainerName.values())
  operations.push(...role.finalize(sink));
```
The classes live in `complex_operations/role_classes/` (`level_base.ts`,
`role_category_base.ts`, `categories/`). There is one category, `"hive"`, with four levels
(`hive_authority/index.ts:13-23`): owner / active / posting, each managing a weight
threshold and key/account auths, and memo, a single public key. This turns the
fiddly authority-math of an `account_update2` into a fluent `op.role("owner").add(...)` /
`op.role("active").remove(...)` style API (`account_update.ts:111-118`).

The category emits one `account_update2_operation` with only the changed levels, never an
`account_update_operation` (`hive_authority/index.ts:104-129`). Finalizing throws a
`WaxError` when nothing changed (`account_update.ts:167-168`), when a changed authority has
more than `HIVE_MAX_AUTHORITY_MEMBERSHIP` members, or when the weights of its members stay
below its threshold (`hive_authority/index.ts:83-102`,`:113-118`). A role without members skips the
weight check (`hive_authority/index.ts:91-92`). A level marked with `enforceModifications()` counts
as changed although its value is the same (`hive_role_authority_definition.ts:30-41`);
`op.enforceOwnerRoleAuthorisation()` uses that to make the operation require the owner authority
(`account_update.ts:99-103`). The TypeScript method that
sets the threshold is spelled `setTreshold` (`hive_role_authority_definition.ts:190`).

> **Trap:** `clear()` locks a role, it does not open it. It removes every member and sets the
> threshold to 1 (`hive_role_authority_definition.ts:203-211`), so no signature can satisfy the role.
> The comment on `isNullAuthority`, which `clear()` refers to, says the opposite ("everyone can access
> your account", `hive_role_authority_definition.ts:214`), and neither wax nor hived rejects the
> operation: hived checks only the number of members and that the named accounts exist
> (hive-core Part 03, entry account_update2_operation; Part 04). Python's `clear()` does the same
> (`python/wax/wax/complex_operations/role_classes/hive_authority/hive_role_authority_definition.py:232-238`).
> A cleared posting role can be set
> again with the active key; a cleared active role only with the owner key and an operation that also
> carries `owner` (`op.enforceOwnerRoleAuthorisation()`), because without it the operation requires the
> active authority (`hive:libraries/protocol/include/hive/protocol/hive_operations.hpp:88-95`) and
> since HF28 an owner signature does not count for that (hive-core Part 01, Key Discovery 14). A cleared
> owner role cannot be set again: what remains is account recovery,
> which needs the recovery account's help and the previous owner authority, for 30 days after the
> change (hive-core Part 16, section Account-Recovery Lifecycle).

> **Trap:** the owner role checks hived's limit of two owner changes per hour the wrong way round. hived
> refuses a change only when the last two are both less than `HIVE_OWNER_UPDATE_LIMIT` (one hour) old
> (since HF26, `hive:libraries/chain/util/owner_update_limit_mgr.cpp:12-23`). The role methods throw
> "... twice an hour" when the last change is less than an hour old and the one before it is older, which
> hived accepts, and pass when both are recent, which hived refuses (`hive_authority/index.ts:41-51`;
> `python/wax/wax/complex_operations/role_classes/hive_authority/hive_account_category.py:144-150`;
> `rust/wax/src/chain/complex_operations/account_update.rs:587-603`; the same at 2.0.2). So the second
> owner change within an hour needs a raw `account_update2_operation`. An operation that carries `owner`
> only for the authorisation counts as an owner change too
> (`hive:libraries/chain/hive_evaluator_account.cpp:358-367`).

### 2.2 Witness properties

`WitnessSetPropertiesOperation.finalize` (`witness_set_properties.ts:89-102`) emits
`{ witness_set_properties_operation: this.witnessProps }`, where the props map is
serialized via the core `cpp_serialize_witness_set_properties` (`foundation.hpp:118`,
called by `WaxBaseApi.serializeWitnessProps`, `base_api.ts:188-202`).
Witness props are a typed key/value set
(signing key, HBD interest rate, account creation fee, ...) that must be binary-encoded -
the builder hides that encoding. Two things it does not hide:

- **Units.** The numbers are raw chain values, which the comments of the TypeScript type do not say:
  `hbdInterestRate` is in basis points, so `800` is 8 % and `8` sets 0.08 % without an error
  (`witness_set_properties.ts:39-42`,`:80`; `core/types.hpp:105-106`); the two account subsidy
  values are scaled as well (`core/types.hpp:107-110`).
- **Asset form.** The fee and the exchange rate are packed with the 4-byte NAI symbol, 12 bytes for
  an asset and 24 for a price (`core/foundation.cpp:1372-1417`). The chain also accepts the longer
  legacy symbol (hive-core Part 02, section Witness Operations), so a decoder of props has to handle
  both.

---

## 3. hive_apps_operations/ - the custom_json apps layer

These build the **off-chain / app-layer** `custom_json` operations. Base class
`HiveAppsOperation<ChildT, BodyT>` (`hive_apps_operations/factory.ts:7`) implements a
two-stage **stage -> authorize** pattern:

1. **Stage.** Fluent methods append JSON entries to `this.body` (`factory.ts:13`). E.g.
   `FollowOperation.followBlog(follower, blog, ...)` pushes
   `["follow", { follower, following, what: ["blog"] }]` (`follow.ts:52-68`,`:80`).
2. **Authorize / commit.** `authorize(requiredPostingAuths, requiredAuths?)`
   (`factory.ts:32-54`) wraps each staged body into a `custom_json_operation`:
   ```ts
   { custom_json_operation: { id: this.id, json: JSON.stringify(body, bigintReplacer),
                              required_auths, required_posting_auths } }
   ```
   then clears the stage. It throws `"Missing authority"` if neither auth list is set
   (`factory.ts:36-37`). The abstract `id` (`factory.ts:20`) is the custom_json id.
3. `finalize` (`factory.ts:59-61`) returns the accumulated `custom_json` operations.

Catalog:

| Builder | `id` | Examples |
|---------|------|----------|
| `FollowOperation` (`follow.ts:49`) | `"follow"` | `followBlog` / `unfollowBlog` / `muteBlog` / `blacklistBlog` / `reblog` (`follow.ts:80-314`); `EFollowActions` enum (`:31-47`); following list capped at 100 (`:55-56`) |
| `CommunityOperation` (`community.ts:120`) | `"community"` (`:121`) | `flagPost` / `mutePost` / `unmutePost` / `pinPost` / `unpinPost` / `subscribe` / `unsubscribe` / `setRole` / `setUserTitle` / `updateProps`, the ten actions of `ECommunityOperationActions` (`:98-109`,`:144-355`) |
| `ResourceCreditsOperation` (`rc.ts:12`) | `"rc"` (`:13`) | RC delegation: `delegate` / `removeDelegation`, which delegates 0 (`:27-55`) |

> **Consensus note (cross-KB):** of these app ids, **only `"rc"` is interpreted by the
> chain** (RC delegation; see `reference/rc.md` and the hive-core key fact "Only `\"rc\"`
> custom_json ID is chain-interpreted"). `follow` and `community` are **hivemind /
> social-API** conventions - the blockchain stores them verbatim as opaque `custom_json`
> and checks only that the text is valid JSON within the size limit
> (`reference/operations.md`, section custom_json_operation), not what it says.
> wax builds well-formed bodies, but their *meaning* is
> an app-layer contract, not consensus.
>
> Since 2.1.0 the same RC delegation can also be pushed as a raw `delegate_rc_operation`
> (part 02, `ts/protobuf_patterns/proto/operation.d.ts:134`), but no builder emits it:
> `ResourceCreditsOperation` still produces the `"rc"` `custom_json` (`rc.ts:30-38`), the only
> form a node accepts before HF29 (hive-core Part 02, section RC Delegation Operation).

### Serialization quirk

`authorize` stringifies with a replacer that turns `bigint` into a decimal string
(`factory.ts:45`). The comment explains why: it relies on the node's fc JSON serializer
`as_int64` directive (stringified numbers), which it calls a possibly temporary solution
until wax has a custom nested-object stringifier (`factory.ts:43-44`) - worth remembering
when debugging large-number fields.

---

## 4. Python parallel

Python ships the same two families - `python/wax/wax/complex_operations/` and
`python/wax/wax/hive_apps_operations/` (seen in the package layout, part 01) - over the
identical C++ core, and `tx.push_operation()` takes a builder like a raw operation
(`python/wax/wax/_private/transaction.py:161-169`). Import the builders from their modules;
the package root does not export them. The apps builders are the same three
(`python/wax/wax/hive_apps_operations/__init__.py:1-9`), but `complex_operations/` has only:

- `AccountAuthorityUpdateOperation` (`python/wax/wax/complex_operations/account_update.py:39`),
  created with `await AccountAuthorityUpdateOperation.create_for(chain, account)` and edited
  with `op.roles.active.add(...)`
- `DefineRecurrentTransferOperation` and `RecurrentTransferRemovalOperation`
  (`python/wax/wax/complex_operations/recurrent_transfer.py:106`,`:137`)
- `UpdateProposalOperation` (`python/wax/wax/complex_operations/update_proposal_operation.py:47`)
- `WitnessSetProperties`, without the `Operation` suffix
  (`python/wax/wax/complex_operations/witness_set_properties.py:39`)

There is no comment, post or reply builder and no legacy vote builder: push the `comment`
and `comment_options` messages of `wax.proto.operations` yourself.

Since 2.1.0 the amount of a recurrent transfer and the daily pay of a proposal are accepted
in any asset form, for example `"1.000 HBD"` or a NAI object
(`python/wax/wax/_private/models/asset.py:124-154`), where 2.0.2 took only the protobuf
message. A proposal `end_date` given as a datetime with a time zone is converted to UTC
(`python/wax/wax/complex_operations/update_proposal_operation.py:82-89`), where 2.0.2 kept
its clock time.

The fluent surface differs idiomatically (Python builders vs
TS classes), but the protocol operations they produce are identical because both serialize
through the shared `foundation`. The `json` text of an apps `custom_json` is the exception:
Python's differs from TypeScript's in the spacing and in the key order of the `follow` and
`delegate_rc` actions and of the `props` of a community `updateProps`; it writes non-ASCII
characters as `\uXXXX`, and it does not trim the texts of a community action, which TypeScript does
for all but those in `props` (`community.ts:123-126`). The Rust builders are written to give
TypeScript's text, the trimming included
(`rust/wax/src/base/hive_apps_operations/community.rs:345-347`,`:399-401`;
`rust/wax/src/base/hive_apps_operations/follow.rs:394-397`). So compare the parsed value, not the text
(`factory.ts:45`, `follow.ts:58-65`, `rc.ts:30-38`, `community.ts:290-304`;
`python/wax/wax/hive_apps_operations/factory.py:74-77`,
`python/wax/wax/hive_apps_operations/follow.py:26-32`,
`python/wax/wax/hive_apps_operations/rc.py:23-38`,
`python/wax/wax/hive_apps_operations/community.py:183-192`).

### Rust (since 2.1.0)

The Rust crate `hiveio-wax` (library name `wax`, with the companion crates
`hiveio-wax-macros` and `hiveio-wax-signers-beekeeper`; no 2.1.0 on crates.io yet, part 01,
section 1) has every TypeScript builder, the comment and legacy
vote ones included (`rust/wax/src/base/complex_operations.rs:6-15`,
`rust/wax/src/chain/complex_operations.rs:10-14`,
`rust/wax/src/base/hive_apps_operations.rs:6-16`). They are pushed with
`tx.push_complex_operation(&foundation, builder)`, because `push_operation` takes a single
`Operation` (`rust/wax/src/base/transaction.rs:79-109`), and the two that read the chain are
created with `create_for(&chain, ...)`
(`rust/wax/src/chain/complex_operations/account_update.rs:81-84`,
`rust/wax/src/chain/complex_operations/legacy_vote_operation.rs:30-36`).

---

## 5. Notable findings

1. **Two convenience layers, no new protocol power.** `complex_operations` compose raw
   protocol operations; `hive_apps_operations` compose `custom_json`. Both are pure
   client-side ergonomics - the bytes are identical to hand-built operations.
2. **One builder can emit several operations** (`CommentOperation` -> comment +
   comment_options), which is the main reason to prefer them over raw `pushOperation`.
3. **Stage -> authorize is explicit** for apps ops (`factory.ts:32-54`): you must call
   `authorize(...)` to attach required auths and materialize the `custom_json`, or
   nothing is produced.
4. **Only `rc` is interpreted by the chain** among the app ids (and RC is no consensus rule before
   HF29, hive-core Part 08, section Non-Consensus Status); `follow`/`community` are hivemind-layer
   conventions whose content the chain does not check. A wrong follow body is a client/app
   bug, not a chain rejection, as long as it is valid JSON.
5. **Authority math is encapsulated** in `role_classes`, and witness-property binary
   encoding in `WitnessSetPropertiesOperation` - the two most error-prone raw operations
   get the most builder support.
6. **bigint JSON workaround** (`factory.ts:45`) leans on fc's `as_int64` - flagged
   in-source as possibly temporary.

---

## 6. Code References

| Topic | File:line |
|-------|-----------|
| OperationBase contract | `ts/wasm/lib/detailed/operation_base.ts:4-10` |
| complex_operations catalog | `ts/wasm/lib/detailed/complex_operations/` |
| Comment (+options, subclasses) | `complex_operations/comment.ts:136`,`:149-165`,`:316`,`:336` |
| Account authority update + roles | `complex_operations/account_update.ts:58`,`:161-165`; `complex_operations/role_classes/`; `hive_authority/index.ts:13-23`,`:83-129` |
| Recurrent transfer (define/removal) | `complex_operations/recurrent_transfer.ts:58`,`:91`,`:117-125` |
| Witness set properties | `complex_operations/witness_set_properties.ts:53`,`:89-102`; `core/foundation.hpp:118`; `base_api.ts:188-202` |
| Legacy vote / update proposal | `complex_operations/legacy_vote_operation.ts:11`,`:25-83`; `complex_operations/update_proposal.ts:38`,`:62-73` |
| HiveAppsOperation base (stage/authorize) | `hive_apps_operations/factory.ts:7`,`:32-61` |
| Follow builder | `hive_apps_operations/follow.ts:49`,`:52-68`,`:80`,`:303` |
| Community / RC builders | `hive_apps_operations/community.ts:98-121`, `hive_apps_operations/rc.ts:12-55` |
| Python builders | `python/wax/wax/complex_operations/`, `python/wax/wax/hive_apps_operations/` |
| Rust builders (since 2.1.0) | `rust/wax/src/base/complex_operations/`, `rust/wax/src/chain/complex_operations/`, `rust/wax/src/base/hive_apps_operations/` |

---

## 7. Open Questions (for later parts / zoom)

- **Rust builder details.** Section 4 covers which Rust builders exist and how they are
  created and pushed; their defaults and error cases were not compared with the TypeScript
  builders.
