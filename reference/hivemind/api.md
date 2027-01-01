# Hivemind: API Methods (cheat sheet)

Anchor `1.28.12` (`d280197685`). Depth: findings
parts 05 (bridge), 06 (legacy), 07 (hive/
search/REST). Routers: `postgrest/utilities/get_api_method.sql`.
Since 1.28.10, when the setting `hivemind.lite_intercept` is `on`, `dispatch`
first offers every call to `lite_posts.intercept` (a function hivemind does not
install) and returns its non-NULL result (findings part 01, section 10.3).

**Common rules**: params validated by `validate_json_arguments` (positional
arrays map via expected-args KEY ORDER; lenient number typing); post-list
`limit` default `least(20, max_posts_per_call)`, validated against the
`hivemind_app.max_posts_per_call` GUC (default 20): an out-of-range value raises
`<name> = N outside valid range [lo:hi]` (since 1.28.10 an open bound prints
empty: `[0:]`), it is never clamped (`valid_number`);
observer optional unless stated; every vote list in a response holds at most
1000 votes: post objects' `active_votes` is cut there, the `_v2` post methods
(since 1.28.10) carry `observer_vote` / `top_votes` instead (Response objects),
and database_api.list_votes, bridge.list_votes and the REST vote routes page
past it (findings part 06, Key Discovery 3).

**Account ids**: since 1.28.10 hivemind's account ids are HAF's account ids
(hivemind numbered accounts itself at 1.28.6) and -1 means "no account" (0 at
1.28.6), so get_profile(s) `id` and every order by account id (voter id,
by_voter_comment's author id, query_json_metadata) follow HAF ids. A database
created by 1.28.6 (or 1.28.8) that holds accounts cannot be upgraded in place:
the upgrade raises "... a full resync is required" (findings part 02, sections
1.3 Accounts and 7. Upgrade machinery).

## bridge (36: 25 at 1.28.6, 11 since 1.28.10)

| Method | Required | Notes |
|--------|----------|-------|
| get_ranked_posts | sort | sorts trending/hot/created/payout/payout_comments/muted x scopes all/`my`/community/tag (24 fns); observer REQUIRED iff tag='my'; muted_reasons_filter: an array of reason numbers 0-4, not a mask; since 1.28.10 truncate_body d=0 (full body), min 0 |
| get_account_posts | sort, account | sorts blog/comments/feed/posts/replies/payout; `blog` leaves out community posts the account did not reblog (condenser's get_discussions_by_blog keeps them), `posts` includes them; since 1.28.10 truncate_body, include_own (feed only: adds the account's own blog entries) and community (posts/comments only; must exist, '' = all), the last two raising "unexpected keyword argument" with another sort |
| get_account_posts_by_tag | account, tag | separate utility fn; truncate_body since 1.28.10 |
| get_post / get_post_header | author, permlink | canonical post object / minimal header |
| get_posts | posts | since 1.28.10; 1-100 [author, permlink] pairs, observer, top_votes d=0 [0,10]; an array in request order of `get_post_v2` objects (full body), JSON null where a pair has no live post; not bound by max_posts_per_call |
| normalize_post | post{author,permlink} | UNVALIDATED alias of get_post |
| get_discussion | author, permlink | OBJECT keyed `author/permlink` + replies arrays; muted_reasons_filter; at most 4000 posts, cut in post-id order (2000 at 1.28.6), a fixed cap, not the GUC; since 1.28.10 a cut leaves `replies` listing only keys present; with an observer, a post whose author the observer muted (directly or through a followed mute list) is left out with every reply below it, `{}` when it is the requested post; neither this nor the cut is marked in the response |
| get_ranked_posts_v2, get_account_posts_v2, get_account_posts_by_tag_v2, get_post_v2, get_discussion_v2 | as the counterpart | since 1.28.10; the counterpart's params + top_votes d=0 [0,10] (placed before truncate_body in the first three, so positional arguments from there on bind differently than in v1; last in the other two); posts without `active_votes` (Response objects) |
| list_votes | author, permlink | since 1.28.10; votes of one live post by voter id after `start` (an existing account, exclusive; a page's last voter is the next start), observer-muted voters left out; limit d=100 [1,1000]; `bridge_list_votes` presentation |
| get_profile / get_profiles | account / accounts[] | id/name/created/active/post_count/rep_log10/stats/profile-metadata (+context with an observer); `id` is the HAF account id since 1.28.10; accounts[] max 1000, `[]` for an empty list since 1.28.10; any missing account raises -32602 whose message lists `{"<name>": "account does not exist"}` |
| query_json_metadata | key, value | since 1.28.10; names of accounts after `last`, in account-id order, whose posting_json_metadata (type "posting") or json_metadata ("active"; default both) parses as JSON and holds `value` at `key` (a string, or a list of strings = JSON path): as a JSON string or, when its text is numeric or true/false, also as that number or boolean; limit d=100 [1,100] |
| get_relationship_between_accounts | account1, account2 | 5 EXISTS booleans over the 5 follow tables |
| get_follow_list | observer | follow_type: blacklisted/follow_blacklist/muted/follow_muted; an absent follow_type raises "Unsupported follow_type" [inferred: its `WHEN NULL` default never matches in the PL/pgSQL simple CASE] |
| does_user_follow_any_lists | observer | checks ONLY follow_blacklisted |
| account_notifications / post_notifications | account / author+permlink | min_score d=25 [0,100]; limit d=100 [1,100]; last_id exclusive desc pagination; 90-day floor; since 1.28.10 account_notifications also takes `type` (array of type names; an unknown one raises) and `community` (must exist; '' = all; notifications with neither post nor community stay), and an entry gains a `community` key (its stored community, else its post's) when non-empty |
| unread_notifications | account | lastread -> block via raw hive.blocks_view; count above min_score |
| get_community / get_community_context | name / name+account | + team roles / own role+subscription |
| list_communities | - | last/limit(d=100)/query/sort/observer |
| list_subscribers | community | ORDER BY name ASC, limit d=100 |
| list_all_subscriptions | account | account's communities + role |
| list_community_roles | community | paged, limit d=50 [1,1000] |
| get_community_moderation_log | community | since 1.28.10; the community's moderation-log entries, optionally of one `action_type` (set_role, set_title, mute_post, unmute_post, pin_post, unpin_post, flag_post) |
| get_account_moderation_stats | account | since 1.28.10; `stats` counts every entry targeting the account (not paged), `actions` pages those entries; optionally in one `community` |
| get_moderator_activity | account | since 1.28.10; the entries the account performed, optionally in one `community` |
| list_pop_communities | - | by new subscriptions, limit d=25 max 25 |
| get_trending_topics | - | community ranks + fallback tags, limit d=10 max 25 |
| get_payout_stats | - | payout_stats_view matview, limit d=250 |
| list_muted_reasons_enum | - | static map of the five reason names to their numbers 0-4 |

The three moderation-log methods read `hive_moderation_log`, which the sync
fills (findings part 05, Method catalog); they page newest first by
(created_at, id) from `last_id` (an unknown id raises), limit d=100 [1,1000].

## condenser_api (23 = 21 live + 2 stubs)

| Method | Notes |
|--------|-------|
| get_content / get_content_replies | full condenser object (`_content_additions=True`); replies capped 5000 |
| get_discussions_by_{created,hot,trending}, get_post/comment_discussions_by_payout | shared ranked fns; community = `hive-` prefix; **payout sorts have NO community branch**; filter_tags rejected; truncate_body param |
| get_discussions_by_blog / by_feed / by_comments; get_replies_by_last_update | delegate to account-posts fns |
| get_discussions_by_author_before_date | own live_posts_view query |
| get_blog / get_blog_entries | full posts vs entry stubs |
| get_followers / get_following | param `follow_type` in {blog, ignore}; limit d=1000; get_following reads at most 10,000 follow (or mute) rows, in no defined order, before `start` and the name sort, so paging cannot be relied on beyond that; get_followers has no such cap |
| get_follow_count | follower/following counters |
| get_reblogged_by | rebloggers of a post |
| get_active_votes | list_votes `active_votes` presentation |
| get_account_reputations | bare array {account, reputation RAW}; limit d=1000 |
| get_trending_tags | per-category stats; limit d=250 |
| get_state / get_account_votes | **STUBS** - raise deprecation errors (an account's votes: REST `/accounts/{account}/votes`, since 1.28.10) |

## follow_api (7 - all delegations)

get_account_reputations (wrapped `{"reputations":[{name, reputation}]}`),
get_blog, get_blog_entries, get_follow_count, get_reblogged_by, get_followers,
get_following (param named `type`, not `follow_type`).

## tags_api (11 = 10 delegations + 1 stub)

get_content_replies + get_discussion (condenser get_content WITHOUT additions -
NOT bridge get_discussion), get_discussions_by_blog/comments/
author_before_date/created/hot/trending, get_post/comment_discussions_by_payout,
get_account_votes (**stub**).

## database_api (3)

| Method | Notes |
|--------|-------|
| find_votes | author+permlink -> {"votes": [...]} database presentation, cap 1000 |
| list_votes | start = 3-element array; order by_comment_voter (a post's votes by voter id) / by_voter_comment (a voter's votes by the post's (author id, permlink id) since 1.28.10, by post id at 1.28.6), both from the start inclusive; limit d=1000 [1,1000] |
| find_comments | array of [author, permlink] pairs, at most 1000 (more raise); malformed pairs silently skipped; muted posts and pairs naming no live post left out; a repeated pair returned once per occurrence; in request order since 1.28.10 |

## hive (2) - parameterless introspection

`hive.get_info` (hivemind version/git rev+date, database_head_block, patch
level), `hive.db_head_state` (db_head_block/time/age). Both read no parameter,
but only `hive.db_head_state` is on the home() whitelist of methods that may
omit `params`: `hive.get_info` without `params` gets "this method requires
parameters". REST twins: GET `/version` (since 1.28.10; `hivemind_version`,
`hivemind_git_rev`, `hivemind_git_date`, `database_schema_version`) and GET
`/sync-status` (since 1.28.8; `last_block_num`, `last_block_time`; raises
SQLSTATE 55000 while HAF's `hive.is_instance_ready()` is false, a test that
depends on HAF's pruning mode: HAF KB findings part 03, section 4) (findings
part 07, Key Discovery 5).

## search-api (4: 1 at 1.28.6, 3 since 1.28.10; alias `search_api`)

`find_text(pattern, sort relevance|created, author?, start_*, limit, observer,
truncate_body)` - REQUIRES pg_search (raises otherwise); ParadeDB BM25 over
top-level posts; plpython query compiler (quotes, +/-, title:/body:). At
1.28.12 the compiler lowercases plain words, +/- terms and unquoted field values
and backslash-escapes every ASCII punctuation character in them, escapes `\`
and `"` in quoted phrases (in a phrase that stands alone, without `title:` or
`body:`, a backslash takes the next character literally), and drops a term, phrase or field value without a letter, digit or
Unicode So symbol; a pattern with nothing left returns `[]`. Sort relevance =
BM25 score then post id, created = post id, both descending; `limit`
d=least(20, max_posts_per_call) [1, max_posts_per_call]. Since 1.28.10 the
start post (`start_author`/`start_permlink`) is an exclusive keyset over all
matches, and one the search would not return raises "start post does not match
the search pattern".
`find_similar(author, permlink, limit, observer, truncate_body)` (since
1.28.10): up to `limit` (same default and range) top-level posts ranked by
pg_search `more_like_this` over the title and body of the given live post,
without that post and the observer's muted authors; `[]` when the post is not
top-level; no paging; also REQUIRES pg_search.
`find_text_v2` / `find_similar_v2` (since 1.28.10): the same arguments plus
`top_votes` d=0 [0,10] before `truncate_body`; posts without `active_votes`
(Response objects). All four return bridge post objects (findings part 07, Key
Discovery 4).

## REST (GET, via the rewriter)

32 GET routes (2 at 1.28.6, 5 at 1.28.8), one function per file under
`hive/db/sql_scripts/endpoints/`, 1:1 with the 32 REST rules of
`rewrite_rules.conf` and the 32 OpenAPI paths (findings part 07, REST surface
recap). Parameters are hyphenated (`page-size`, `start-author`,
`truncate-body`). 21 routes are wrappers that pass their parameters to a
JSON-RPC method through `dispatch`: an absent parameter is an absent argument,
the method's defaults and ranges apply (`page-size` is its `limit`), and its
errors come back as plain PostgREST errors (findings part 07, Key Discovery 1).
The seven post routes (`/posts`, `/posts/{author}/{permlink}`, `.../discussion`,
`.../replies`, `.../similar`, `/accounts/{account}/posts`, `/search/posts`) take
`votes=full|summary|none` (default `full`; `summary` calls the `_v2` method with
`top_votes` 10, `none` the `_v2` method without it); `/posts`,
`/accounts/{account}/posts`, `/search/posts` and `.../similar` also take
`truncate-body`. Rows since 1.28.10 unless marked:

| Route | Notes |
|-------|-------|
| /accounts/{account}/operations | at 1.28.6 too; delegates to hafah_backend; observer's muted list excluded; REVERSED page numbering (first call NULL = newest); Cache-Control 1 yr when the requested `to-block` is set and at or below HAF's irreversible block, else 2 s (so also without `to-block`) |
| /blog/reblogs (at 1.28.6 too), /blog/votes | native PostgREST signature (`"start-author"` style args): sort, tag, observer (required), `page-size` (default 20, at most max_posts_per_call, out of range raises; `limit` at 1.28.6), start-author/start-permlink; the posts of one ranked feed page without the observer's muted authors, in feed order, with `reblogged` or `voted` / `vote_percent` |
| /accounts/{account}/pending-author-rewards, .../pending-curation-rewards (both since 1.28.8) | HBD-denominated reward bases (liquid, vesting, direct), not payouts: of the account's unpaid, undeleted posts (author, beneficiaries, curators), or of its votes on such posts updated within 8 days of hivemind's head block; the HF21 50% curation share is hardcoded |
| /version, /sync-status (the latter since 1.28.8) | REST twins of `hive.*` (section hive above) |
| /accounts/{account}/relationships | `accounts` = up to 100 comma-separated names; per distinct name, in listed order, the 5 booleans of bridge.get_relationship_between_accounts |
| /accounts/{account}/votes, /posts/{author}/{permlink}/votes | the account's votes newest first (cursor `before` + `start-author`/`start-permlink`), or the post's votes by voter id after `start-voter`; `page-size` d=20 [1,1000] |
| /posts/{author}/{permlink}/replies | every reply of the thread at any depth, from bridge.get_discussion (whose 4000-post cap and, with an `observer`, mute filter apply), by `created` then author/permlink; keyset `start-author`/`start-permlink`; `page-size` d=least(20, max_posts_per_call), at most max_posts_per_call |
| /accounts/{account}/ + profile, followers, following, follow-lists/{type}, follows-any-lists, subscriptions, notifications, notifications/unread, posts | wrappers of bridge.get_profile, condenser_api.get_followers / get_following (`type` = follow_type), bridge.get_follow_list, bridge.does_user_follow_any_lists, bridge.list_all_subscriptions, bridge.account_notifications (`type` = comma-separated names), bridge.unread_notifications, bridge.get_account_posts |
| /posts, /posts/{author}/{permlink}, .../discussion, .../header, .../reblogged-by | wrappers of bridge.get_ranked_posts, bridge.get_post, bridge.get_discussion, bridge.get_post_header, condenser_api.get_reblogged_by |
| /communities, /communities/{name}, .../subscribers, .../roles | wrappers of bridge.list_communities, get_community, list_subscribers, list_community_roles |
| /search/posts, /posts/{author}/{permlink}/similar | wrappers of search-api.find_text (`q` = pattern) and find_similar |
| /tags/trending | wrapper of bridge.get_trending_topics, NOT condenser_api.get_trending_tags |
| / (GET) | at 1.28.6 too; the OpenAPI 3.1.0 document (dynamic no-arg `home()` overload; 32 paths; STABLE since 1.28.10); through the rewriter, since 1.28.10 GET `/` reaches PostgREST as a POST to `/rpc/home` with an empty form body, and which `home` overload answers was not verified (findings part 07, Key Discovery 2) |

## Response objects (bridge vs condenser)

| Aspect | bridge object | condenser object |
|--------|---------------|------------------|
| author_reputation | `rep_log10` (display scale: 25 for abs(raw) below 10^9, -65.00..115.00 overall, not capped at 100) | RAW bigint |
| empty category | '' | 'undefined' |
| moderation | stats{hide, gray, total_votes, flag_weight, muted_reasons (array of reason numbers incl. the runtime 3/4, left out when empty), is_pinned}; blacklists + reputation-0/1 markers | none |
| community | community/community_title/author_role/author_title | none |
| replies title | 'RE: ' + root_title | own title |
| paidout rshares | kept | zeroed (additions mode) |
| extra (additions mode) | - | author_rewards, root_author/permlink, allow_*, net_votes, vote_rshares=(rshares+abs)/2 |
| votes | `active_votes` (rshares+voter), at most 1000; since 1.28.10 the `_v2` methods and get_posts return instead `observer_vote` ({rshares, percent} of the observer's vote, else null) and, when `top_votes` > 0, `top_votes` (up to that many {voter, rshares, percent} by abs(rshares) descending, observer-muted voters left out) | `active_votes`, at most 1000 (active_votes presentation in additions mode, else condenser) |

Vote presentations: condenser (percent TEXT), database_api (full),
bridge (rshares+voter), active_votes (condenser keys with a numeric percent,
+ time, weight), bridge_list_votes (since 1.28.10, bridge.list_votes: voter,
rshares, percent, weight, time, rep_log10 reputation).
