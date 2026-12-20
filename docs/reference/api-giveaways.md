# Giveaways API

The operations that list, search, sync, enter, hide and inspect SteamGifts
giveaways, and the auto-join engine's preview, registry and lens.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

| Operation | Summary | Calls SteamGifts |
|---|---|---|
| [`GET /giveaways`](#get-giveaways) | List giveaways, filtered by search text or entry status | Reads the XSRF token when a PHPSESSID is stored |
| [`GET /giveaways/active`](#get-giveawaysactive) | Active giveaways, or the saved auto-join policy's candidates among them | No |
| [`GET /giveaways/dlc`](#get-giveawaysdlc) | Active DLC giveaways, or the saved policy's candidates among them | No |
| [`GET /giveaways/eligible`](#get-giveawayseligible) | The saved auto-join policy's enter candidates with their decisions | No |
| [`GET /giveaways/entered`](#get-giveawaysentered) | Giveaways the user has entered | Reads the XSRF token when a PHPSESSID is stored |
| [`GET /giveaways/expiring`](#get-giveawaysexpiring) | Giveaways ending within a number of hours | Reads the XSRF token when a PHPSESSID is stored |
| [`POST /giveaways/preview`](#post-giveawayspreview) | Dry-run an unsaved auto-join policy | No |
| [`GET /giveaways/registry`](#get-giveawaysregistry) | The auto-join rules as data | No |
| [`GET /giveaways/search/{query}`](#get-giveawayssearchquery) | Search giveaways by game name | Reads the XSRF token when a PHPSESSID is stored |
| [`GET /giveaways/stats`](#get-giveawaysstats) | Giveaway counts | Reads the XSRF token when a PHPSESSID is stored |
| [`POST /giveaways/sync`](#post-giveawayssync) | Scan SteamGifts listing pages into the database | Yes: the listing pages, after the XSRF token read |
| [`GET /giveaways/wishlist`](#get-giveawayswishlist) | Active wishlist giveaways, or the saved policy's candidates among them | No |
| [`GET /giveaways/won`](#get-giveawayswon) | Giveaways the user has won | Reads the XSRF token when a PHPSESSID is stored |
| [`GET /giveaways/{code}`](#get-giveawayscode) | One giveaway by code | Reads the XSRF token when a PHPSESSID is stored |
| [`POST /giveaways/{code}/check-safety`](#post-giveawayscodecheck-safety) | Score a giveaway page for trap language | Yes: the giveaway page, after the XSRF token read |
| [`POST /giveaways/{code}/comment`](#post-giveawayscodecomment) | Post a comment on a giveaway page | Yes: the comment request, after the XSRF token read |
| [`POST /giveaways/{code}/enter`](#post-giveawayscodeenter) | Enter a giveaway | Yes: the entry request, after the XSRF token read |
| [`POST /giveaways/{code}/hide`](#post-giveawayscodehide) | Hide a giveaway in this application | Reads the XSRF token when a PHPSESSID is stored |
| [`POST /giveaways/{code}/hide-on-steamgifts`](#post-giveawayscodehide-on-steamgifts) | Hide a giveaway's game on SteamGifts | Yes: the giveaway page and the hide request, after the XSRF token read |
| [`POST /giveaways/{code}/remove-entry`](#post-giveawayscoderemove-entry) | Remove the local entry record | Reads the XSRF token when a PHPSESSID is stored |
| [`POST /giveaways/{code}/unhide`](#post-giveawayscodeunhide) | Unhide a giveaway in this application | Reads the XSRF token when a PHPSESSID is stored |

## Game data

Listing routes that fill the `game_*` fields of the
[Giveaway](#giveaway-object) read the games table and, for a game that is not
cached or is older than its refresh age, may send a request to the Steam store
API and write the game row. A failed lookup does not fail the request: for a
game with no cached row the giveaway's `game_*` fields are `null`; for a game
with a cached row, when Steam fails or is in cool-down, the cached values are
returned.

## GET /giveaways

Lists giveaways from the database, newest discovered first unless a filter
changes the order. Sends: one request to SteamGifts when a PHPSESSID is stored
(it reads the XSRF token); requests to Steam for games not cached or older than
their refresh age (see [Game data](#game-data)). Writes: game rows from those
requests.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `search` | string | none | | Game name text; takes precedence over `is_entered` |
| `is_entered` | boolean | none | | Entry status filter |
| `active_only` | boolean | `false` | | With `is_entered=true`, leaves out giveaways that ended; ignored otherwise |
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `offset` | integer | `0` | at least 0 | Records to skip; ignored with `search` or `is_entered=true` |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | The matching giveaways, `game_*` fields filled from the game cache |
| `count` | integer | Number of items in `giveaways` |

```json
{
  "giveaways": [
    {
      "code": "AbCd1",
      "url": "https://www.steamgifts.com/giveaway/AbCd1/",
      "game_id": 620,
      "game_name": "Portal 2",
      "price": 50,
      "copies": 1,
      "entries": 250,
      "end_time": "2026-03-15T12:00:00Z",
      "is_hidden": false,
      "is_entered": false,
      "is_wishlist": true,
      "is_dlc": false,
      "is_won": false,
      "is_safe": true,
      "safety_score": 100,
      "id": 123,
      "discovered_at": "2026-03-14T10:00:00Z",
      "entered_at": null,
      "won_at": null,
      "game_thumbnail": "https://cdn.cloudflare.steamstatic.com/steam/apps/620/header.jpg",
      "game_genres": ["Action", "Adventure"],
      "game_review_score": 9,
      "game_total_reviews": 50000,
      "game_review_summary": "Overwhelmingly Positive",
      "eligibility_reason": "score_below_min",
      "eligibility_checked_at": "2026-03-14T10:05:00Z",
      "eligibility_detail": {"score": 6, "min_score": 7},
      "win_chance": 0.4,
      "eligibility_label": "Review score 6 is below your minimum 7",
      "eligibility_kind": "filter"
    }
  ],
  "count": 1
}
```

**Filters**

The filters are checked in this order and the first that applies is used:
`search` (a non-empty value), then `is_entered=true`, then `is_entered=false`,
then no filter.

| Filter | Result | Order | Parameters honored |
|---|---|---|---|
| `search` non-empty | Giveaways whose game name contains the text, case-insensitive | newest created first | `limit` |
| `is_entered=true` | Entered giveaways | `entered_at`, newest first | `limit`, `active_only` |
| `is_entered=false` | Active, not entered, not hidden giveaways; no auto-join policy applied | `price` descending, then `id` ascending | `limit`, `offset` |
| none | Every giveaway, expired ones included | `discovered_at`, newest first | `limit`, `offset` |

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /giveaways/active

Lists active giveaways (`end_time` set and in the future, not hidden, soonest
ending first, entered giveaways included); with `lens=autojoin` it lists
instead what the saved auto-join policy would enter from that pool. Sends:
requests to Steam for games not cached or older than their refresh age,
without `lens` only (see [Game data](#game-data)). Writes: game rows from
those requests.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `min_score` | integer | none | 0 to 10 | Minimum review score of the cached game; a giveaway with no cached game fails a value above 0 |
| `is_safe` | boolean | none | | Only giveaways whose stored `is_safe` equals the value |
| `min_chance` | number | none | 0.01 to 100 | Minimum win chance in percent (`copies * 100 / entries`); a giveaway with `entries` 0 always passes |
| `ending_within` | integer | none | at least 1 | Only giveaways ending within this many minutes |
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `offset` | integer | `0` | at least 0 | Records to skip |
| `lens` | string | none | one of `autojoin` | Return the saved policy's live candidates instead of the plain list |

**Response without `lens`**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Active giveaways, `game_*` fields filled |
| `count` | integer | Number of items in `giveaways` |

```json
{
  "giveaways": [],
  "count": 0
}
```

**Response with `lens=autojoin`**

`200`

The pool is the active giveaways that are not entered and not hidden and that
pass `min_score`, `is_safe`, `min_chance` and `ending_within`, whatever the
`limit` and `offset`. The saved auto-join policy is evaluated over it now.
The pool is re-sorted by `price` descending then `id` ascending and the enter
candidates are returned in entry order, sliced by `offset` and `limit`. The
points budget and the per cycle cap are not applied. The `game_*` fields come
from the game cache only and are `null` for a game that is not cached.

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [candidate](#candidate-object) | Enter candidates in entry order, sliced by `offset` and `limit` |
| `count` | integer | Every enter candidate in the pool, before slicing |
| `lens` | string | Always `autojoin` |
| `budget_applied` | boolean | Always `false` |

```json
{
  "giveaways": [],
  "count": 0,
  "lens": "autojoin",
  "budget_applied": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `CONFIG_002` | With `lens`, the stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed; the message names the setting |

## GET /giveaways/wishlist

Lists active giveaways flagged `is_wishlist`, soonest ending first; with
`lens=autojoin` it lists instead what the saved auto-join policy would enter
from that pool. Sends: requests to Steam for games not cached or older than
their refresh age, without `lens` only (see [Game data](#game-data)). Writes:
game rows from those requests; with `lens`, the settings row with its defaults
when the database has none.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `min_chance` | number | none | 0.01 to 100 | Minimum win chance in percent; a giveaway with `entries` 0 always passes |
| `ending_within` | integer | none | at least 1 | Only giveaways ending within this many minutes |
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `offset` | integer | `0` | at least 0 | Records to skip |
| `lens` | string | none | one of `autojoin` | Return the saved policy's live candidates instead of the plain list |

**Response without `lens`**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Wishlist giveaways, `game_*` fields filled |
| `count` | integer | Number of items in `giveaways` |

```json
{
  "giveaways": [],
  "count": 0
}
```

**Response with `lens=autojoin`**

`200`

Evaluated, ordered and sliced as for [`GET /giveaways/active`](#get-giveawaysactive).

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [candidate](#candidate-object) | Enter candidates in entry order, sliced by `offset` and `limit` |
| `count` | integer | Every enter candidate in the pool, before slicing |
| `lens` | string | Always `autojoin` |
| `budget_applied` | boolean | Always `false` |

```json
{
  "giveaways": [],
  "count": 0,
  "lens": "autojoin",
  "budget_applied": false
}
```

**Filters**

The pool is the giveaways with `is_wishlist` true, not hidden, whose
`end_time` is unset or in the future, passing `min_chance` and
`ending_within`. Entered giveaways are included without `lens` and left out
with it.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `CONFIG_002` | With `lens`, the stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed; the message names the setting |

## GET /giveaways/dlc

Lists active giveaways flagged `is_dlc` (the SteamGifts DLC listing, which
holds DLC for games the user owns), soonest ending first; with
`lens=autojoin` it lists instead what the saved auto-join policy would enter
from that pool. Sends: requests to Steam for games not cached or older than
their refresh age, without `lens` only (see [Game data](#game-data)). Writes:
game rows from those requests; with `lens`, the settings row with its defaults
when the database has none.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `min_chance` | number | none | 0.01 to 100 | Minimum win chance in percent; a giveaway with `entries` 0 always passes |
| `ending_within` | integer | none | at least 1 | Only giveaways ending within this many minutes |
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `offset` | integer | `0` | at least 0 | Records to skip |
| `lens` | string | none | one of `autojoin` | Return the saved policy's live candidates instead of the plain list |

**Response without `lens`**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | DLC giveaways, `game_*` fields filled |
| `count` | integer | Number of items in `giveaways` |

```json
{
  "giveaways": [],
  "count": 0
}
```

**Response with `lens=autojoin`**

`200`

Evaluated, ordered and sliced as for [`GET /giveaways/active`](#get-giveawaysactive).

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [candidate](#candidate-object) | Enter candidates in entry order, sliced by `offset` and `limit` |
| `count` | integer | Every enter candidate in the pool, before slicing |
| `lens` | string | Always `autojoin` |
| `budget_applied` | boolean | Always `false` |

```json
{
  "giveaways": [],
  "count": 0,
  "lens": "autojoin",
  "budget_applied": false
}
```

**Filters**

The pool is the giveaways with `is_dlc` true, not hidden, whose `end_time` is
unset or in the future, passing `min_chance` and `ending_within`. Entered
giveaways are included without `lens` and left out with it.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `CONFIG_002` | With `lens`, the stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed; the message names the setting |

## GET /giveaways/eligible

Returns the enter candidates of the saved auto-join policy over the active,
not entered giveaways (hidden ones included in the pool), in entry order,
each with its live decision. The points budget and the per cycle cap are not
applied and no points balance is fetched. Reads the database only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | 1 to 100 | Maximum candidates returned |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `candidates` | array of [candidate](#candidate-object) | Enter candidates in entry order, at most `limit` |
| `count` | integer | Every enter candidate, before slicing |
| `pool` | integer | Giveaways evaluated: active and not entered, hidden included |
| `counts` | object | Number of pool giveaways per live decision code, `code` to integer; the values sum to `pool`. The codes are listed in [Eligibility rules](backend-components.md#eligibility-rules) |
| `budget_applied` | boolean | Always `false` |

```json
{
  "candidates": [],
  "count": 12,
  "pool": 40,
  "counts": {"eligible": 12, "score_below_min": 20, "hidden": 8},
  "budget_applied": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `CONFIG_002` | The stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed; the message names the setting |

## GET /giveaways/entered

Lists entered giveaways, most recently entered first; the result is the same
as `GET /giveaways?is_entered=true`. Sends: one request to SteamGifts when a
PHPSESSID is stored (it reads the XSRF token); requests to Steam for games not
cached or older than their refresh age (see [Game data](#game-data)). Writes:
game rows from those requests.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `active_only` | boolean | `false` | | Leave out giveaways whose `end_time` is unset or past |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Entered giveaways, `game_*` fields filled |
| `count` | integer | Number of items in `giveaways` |

```json
{
  "giveaways": [],
  "count": 0
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /giveaways/expiring

Lists giveaways that end within the next `hours`, soonest first, leaving out
hidden and entered giveaways; the `game_*` fields are not filled and are
`null` in every item. Sends: one request to SteamGifts when a PHPSESSID is
stored (it reads the XSRF token); nothing to Steam.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `hours` | integer | `24` | 1 to 168 | Window, in hours from now |
| `limit` | integer | `20` | 1 to 100 | Maximum results |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Giveaways with `end_time` between now and now plus `hours` |
| `count` | integer | Number of items in `giveaways` |
| `hours` | integer | The `hours` value used |

```json
{
  "giveaways": [],
  "count": 0,
  "hours": 24
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/preview

Evaluates an unsaved auto-join policy over the active, not entered giveaways
(hidden ones included in the pool) and returns the enter candidates in entry
order. The body replaces all seven policy settings; the budget settings
(`autojoin_start_at`, `autojoin_stop_at`, `max_entries_per_cycle`,
`auto_hide_unsafe`) are read from the stored settings but the budget is not
applied, and no setting is changed. Reads the database only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | 1 to 100 | Maximum candidates returned |

**Request body**

The fields and their validation are those of `PUT /settings` for the same
names. Unknown keys are ignored.

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `autojoin_min_price` | integer | required | at least 0 | Minimum giveaway price in points |
| `autojoin_min_score` | integer or null | required | 0 to 10 | Minimum review score; `null` turns the filter off, `0` still needs cached game data |
| `autojoin_min_reviews` | integer or null | required | at least 0 | Minimum review count; `null` turns the filter off, `0` still needs cached game data |
| `autojoin_max_game_age` | integer or null | required | at least 1 | Maximum game age in years; `null` means no limit |
| `excluded_genres` | array of string | required | at most 50 items of at most 64 characters | Steam genres to skip; items are stripped, empty ones dropped, case-insensitive duplicates removed |
| `included_genres` | array of string | required | same as `excluded_genres` | Steam genres of which the game must carry one; empty means any |
| `autojoin_priorities` | array of priority item | required | at most 3 items, each `type` at most once | Ordered priority list |

A priority item is one of:

| Item | Fields |
|---|---|
| Wishlist | `{"type": "wishlist"}` |
| DLC | `{"type": "dlc"}` |
| Ending soon | `{"type": "ending_soon", "threshold_minutes": <integer 5 to 10080>}` |

An item takes no other key.

```json
{
  "autojoin_min_price": 10,
  "autojoin_min_score": 7,
  "autojoin_min_reviews": 1000,
  "autojoin_max_game_age": null,
  "excluded_genres": ["Sports"],
  "included_genres": [],
  "autojoin_priorities": [
    {"type": "wishlist"},
    {"type": "ending_soon", "threshold_minutes": 60}
  ]
}
```

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `candidates` | array of [candidate](#candidate-object) | Enter candidates in entry order, at most `limit` |
| `count` | integer | Every enter candidate, before slicing |
| `pool` | integer | Giveaways evaluated: active and not entered, hidden included |
| `counts` | object | Number of pool giveaways per live decision code, `code` to integer; the values sum to `pool`. The codes are listed in [Eligibility rules](backend-components.md#eligibility-rules) |
| `budget_applied` | boolean | Always `false` |

```json
{
  "candidates": [],
  "count": 12,
  "pool": 40,
  "counts": {"eligible": 12, "score_below_min": 20, "hidden": 8},
  "budget_applied": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 422 | Validation errors | A body field is missing or `null` where not allowed, or fails a rule above (an unknown, repeated or over-long priority list, a genre list item over 64 characters, more than 50 genres) |

## GET /giveaways/registry

Returns the auto-join engine's rules as data: gates, filters, outcomes,
priority types and the settings limits. The decision codes are listed in
[Eligibility rules](backend-components.md#eligibility-rules). Sends nothing to
SteamGifts or Steam and does not touch the database.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `gates` | array of rule | Gates in precedence order; a priority never lifts them |
| `filters` | array of filter | Filters in precedence order |
| `outcomes` | array of rule | The enter state and the budget outcomes |
| `priority_types` | array of priority type | Priority types in registry order |
| `limits` | object | Bounds the settings form must respect |

A rule (`gates`, `outcomes` item):

| Field | Type | Description |
|---|---|---|
| `code` | string | Decision code |
| `label` | string | The decision in the user's terms |

A filter (`filters` item):

| Field | Type | Description |
|---|---|---|
| `code` | string | Decision code |
| `label` | string | The decision in the user's terms |
| `setting` | string or null | The settings field the filter reads; `null` when it has none of its own |

A priority type (`priority_types` item):

| Field | Type | Description |
|---|---|---|
| `type` | string | Value of `type` in an `autojoin_priorities` item |
| `label` | string | Short name |
| `description` | string | One-line description |
| `exempt_from_filters` | boolean | Whether a giveaway matching it skips the filters |
| `params` | array of object | The item's parameters; empty when it has none |
| `params[].name` | string | Parameter name |
| `params[].min` | integer | Smallest value |
| `params[].max` | integer | Largest value |
| `params[].default` | integer | Default value |

`limits`:

| Field | Type | Description |
|---|---|---|
| `limits.genre_max_items` | integer | Largest number of genres in `excluded_genres` or `included_genres` |
| `limits.genre_max_length` | integer | Longest genre name in characters |
| `limits.max_priority_items` | integer | Largest length of `autojoin_priorities` |

```json
{
  "gates": [
    {"code": "expired", "label": "Giveaway has ended"},
    {"code": "hidden", "label": "Hidden"},
    {"code": "entered", "label": "Already entered"},
    {"code": "unsafe", "label": "Flagged unsafe or borderline by the safety check"}
  ],
  "filters": [
    {"code": "price_below_min", "label": "Price below minimum", "setting": "autojoin_min_price"},
    {"code": "genre_excluded", "label": "Game genre is excluded", "setting": "excluded_genres"},
    {"code": "genre_not_included", "label": "No genre on your included list", "setting": "included_genres"},
    {"code": "no_game_data", "label": "No Steam game data cached", "setting": null},
    {"code": "score_below_min", "label": "Review score below minimum", "setting": "autojoin_min_score"},
    {"code": "reviews_below_min", "label": "Too few reviews", "setting": "autojoin_min_reviews"},
    {"code": "game_too_old", "label": "Game older than allowed (or release date unknown)", "setting": "autojoin_max_game_age"}
  ],
  "outcomes": [
    {"code": "eligible", "label": "Joinable"},
    {"code": "budget_floor", "label": "Not entered last cycle: points floor"},
    {"code": "cycle_cap", "label": "Not entered last cycle: per cycle cap"},
    {"code": "points_accumulating", "label": "Not entered last cycle: accumulating points"}
  ],
  "priority_types": [
    {
      "type": "wishlist",
      "label": "Wishlist",
      "description": "Games on your Steam wishlist",
      "exempt_from_filters": true,
      "params": []
    },
    {
      "type": "dlc",
      "label": "DLC",
      "description": "DLC for games you own, from the DLC listing",
      "exempt_from_filters": true,
      "params": []
    },
    {
      "type": "ending_soon",
      "label": "Ending soon",
      "description": "Giveaways ending within the threshold, soonest first",
      "exempt_from_filters": false,
      "params": [{"name": "threshold_minutes", "min": 5, "max": 10080, "default": 60}]
    }
  ],
  "limits": {"genre_max_items": 50, "genre_max_length": 64, "max_priority_items": 3}
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /giveaways/search/{query}

Lists giveaways whose game name contains `query`, case-insensitive, newest
created first; the `game_*` fields are not filled and are `null` in every
item. Sends: one request to SteamGifts when a PHPSESSID is stored (it reads the
XSRF token); nothing to Steam.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `query` | string | Text to find in the game name |

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | 1 to 100 | Maximum results |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Matching giveaways |
| `count` | integer | Number of items in `giveaways` |
| `query` | string | The `query` value used |

```json
{
  "giveaways": [],
  "count": 0,
  "query": "portal"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /giveaways/stats

Returns counts over the giveaways table. Sends: one request to SteamGifts when
a PHPSESSID is stored (it reads the XSRF token); nothing to Steam.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total` | integer | Every giveaway row |
| `active` | integer | Rows whose `end_time` is set and in the future |
| `entered` | integer | Rows with `is_entered` true |
| `hidden` | integer | Rows with `is_hidden` true |
| `wins` | integer | Rows with `is_won` true |
| `win_rate` | number | `wins * 100 / entered`, unrounded; `0.0` when `entered` is 0 |

```json
{
  "total": 100,
  "active": 75,
  "entered": 25,
  "hidden": 5,
  "wins": 2,
  "win_rate": 8.0
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/sync

Scans up to `pages` pages of the SteamGifts giveaway listing
(`GET https://www.steamgifts.com/giveaways/search?page=N`, the plain listing:
no wishlist or DLC filter) and stores what it finds. Sends: one request to
SteamGifts for the XSRF token when a PHPSESSID is stored, then one per page;
requests to Steam for the games of the scanned giveaways that are not cached.
Writes: giveaway rows (new ones created, known ones updated: `end_time`,
`entries`, `game_id` when it was unset, the `is_wishlist` and `is_dlc` flags
when set by the scan) and game rows.

**Request body**

The body is optional.

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `pages` | integer | `3` | 1 to 10 | Listing pages to scan |

```json
{ "pages": 3 }
```

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `new_count` | integer | Giveaways created |
| `updated_count` | integer | Giveaways already known and updated |
| `total_scanned` | integer | `new_count + updated_count` |

```json
{
  "new_count": 5,
  "updated_count": 3,
  "total_scanned": 8
}
```

**Cases**

The scan stops at the first page that matches one of these rows.

| Page | Effect |
|---|---|
| Short (fewer than 50 giveaways) | The scan stops |
| Empty | The scan stops |
| Fails to download | The scan ends quietly: the route still answers `200` with the counts of what was stored before it |
| Parses to zero rows without the no-results marker | The scan stops; a `warning` entry of type `error` is added to the activity log |

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |
| 500 | `detail` text: `Sync failed: <exception text>` | Any other exception raised while syncing, for example a database error |

## GET /giveaways/won

Lists won giveaways, most recently won first, with the total number of wins.
Sends: one request to SteamGifts when a PHPSESSID is stored (it reads the XSRF
token); requests to Steam for games not cached or older than their refresh age
(see [Game data](#game-data)). Writes: game rows from those requests.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `50` | 1 to 200 | Maximum results |
| `offset` | integer | `0` | at least 0 | Records to skip |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways` | array of [Giveaway](#giveaway-object) | Won giveaways, `game_*` fields filled |
| `count` | integer | Number of items in `giveaways` |
| `total_wins` | integer | Every won giveaway, ignoring `limit` and `offset` |

```json
{
  "giveaways": [],
  "count": 0,
  "total_wins": 2
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /giveaways/{code}

Returns one giveaway by its SteamGifts code, with the `game_*` fields filled
from the game cache. Sends: one request to SteamGifts when a PHPSESSID is
stored (it reads the XSRF token); requests to Steam for a game not cached or
older than its refresh age (see [Game data](#game-data)). Writes: the game row
from that request.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

`data` is one [Giveaway](#giveaway-object).

```json
{
  "code": "AbCd1",
  "url": "https://www.steamgifts.com/giveaway/AbCd1/",
  "game_id": 620,
  "game_name": "Portal 2",
  "price": 50,
  "copies": 1,
  "entries": 250,
  "end_time": "2026-03-15T12:00:00Z",
  "is_hidden": false,
  "is_entered": true,
  "is_wishlist": false,
  "is_dlc": false,
  "is_won": false,
  "is_safe": true,
  "safety_score": 100,
  "id": 123,
  "discovered_at": "2026-03-14T10:00:00Z",
  "entered_at": "2026-03-14T11:00:00Z",
  "won_at": null,
  "game_thumbnail": "https://cdn.cloudflare.steamstatic.com/steam/apps/620/header.jpg",
  "game_genres": ["Action", "Adventure"],
  "game_review_score": 9,
  "game_total_reviews": 50000,
  "game_review_summary": "Overwhelmingly Positive",
  "eligibility_reason": null,
  "eligibility_checked_at": null,
  "eligibility_detail": null,
  "win_chance": 0.4,
  "eligibility_label": null,
  "eligibility_kind": null
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Giveaway with code '<code>' not found` | No giveaway has this code |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/check-safety

Fetches the giveaway page (`GET https://www.steamgifts.com/giveaway/{code}/`),
scores its description and comments for trap language and returns the
verdict. Sends: one request to SteamGifts for the XSRF token when a PHPSESSID
is stored, then the page request. Writes: `is_safe`, `safety_score` and
`safety_checked_at` on the giveaway row when a giveaway with this code exists;
without a row the verdict is returned and nothing is stored.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `verdict` | string | `safe`, `borderline` or `unsafe` |
| `is_safe` | boolean | True only when `verdict` is `safe` |
| `safety_score` | integer | 0 to 100, higher is safer |
| `details` | array of string | Regular-expression source of each matched trap pattern: the description's matches first, then the comments' matches not already listed |
| `warning_comments` | integer | Comments that contain trap language |

```json
{
  "verdict": "safe",
  "is_safe": true,
  "safety_score": 85,
  "details": ["\\bbot\\s+trap\\b", "\\btrap\\b"],
  "warning_comments": 1
}
```

**Outcomes**

| Verdict | Safety score | `is_safe` |
|---|---|---|
| `safe` | 85 or more | true |
| `borderline` | 50 to 84 | false |
| `unsafe` | below 50 | false |

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Safety check failed: <exception text>` | Any exception while checking: the page answers 404 (`Giveaway not found: <code>`), answers another non-200 status, or the request fails |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/comment

Posts a comment on the SteamGifts giveaway page (`POST
https://www.steamgifts.com/giveaway/{code}/`); the comment counts as posted
when the response page contains the comment text. Sends: one request to
SteamGifts for the XSRF token when a PHPSESSID is stored, then the comment
request. Writes: nothing to the database; the code is not checked against the
local giveaways.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `comment` | string | `Thanks!` | | Comment text |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Comment posted successfully` |
| `code` | string | The giveaway code |
| `comment` | string | The comment text sent |

```json
{
  "message": "Comment posted successfully",
  "code": "AbCd1",
  "comment": "Thanks!"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Failed to post comment on giveaway <code>` | The request failed with a SteamGifts error (no stored session, a non-200 answer, a connection failure), or the response page does not contain the comment text |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/enter

Enters a giveaway on SteamGifts and records the entry. Sends: one request to
SteamGifts for the XSRF token when a PHPSESSID is stored, and
`POST https://www.steamgifts.com/ajax.php` (`do=entry_insert`) unless an entry
row for the giveaway already exists. Writes: an entry row and `is_entered` and
`entered_at` on the giveaway on success; an entry row with status `failed` on
a SteamGifts error or refusal; after a successful entry, the `win_check` job
scheduled for five minutes after the giveaway's `end_time` when no such job
exists or the existing one runs later.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Request body**

The body is optional.

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `entry_type` | string | `manual` | one of `manual`, `auto`, `wishlist` | Recorded on the entry row |

```json
{ "entry_type": "manual" }
```

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `success` | boolean | Always `true` |
| `points_spent` | integer | Points the entry row records |
| `message` | string | `Successfully entered giveaway` |
| `entry_id` | integer | Id of the [Entry](api-entries.md#entry-object) row |

```json
{
  "success": true,
  "points_spent": 50,
  "message": "Successfully entered giveaway",
  "entry_id": 456
}
```

**Cases**

When an entry row already exists for the giveaway, whatever its status, no
`ajax.php` request is sent and that row decides the answer.

| Entry row | Answer |
|---|---|
| Status `success` | `200` |
| Any other status | `400`, see **Errors** |

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Giveaway with code '<code>' not found` | No giveaway has this code |
| 400 | `detail` text: `Entry failed` | The attempt made by this request fails (SteamGifts answers a failure, or the request to SteamGifts raises a SteamGifts error, including a missing or expired session); a failed entry row is stored with the failure message, which the answer does not carry |
| 400 | `detail` text: the `error_message` of the existing entry row, or `Entry failed` when it has none | The giveaway already has an entry row whose status is not `success` (for example the failed row of an earlier attempt); no entry request is sent to SteamGifts |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/hide

Sets `is_hidden` on the giveaway in the database. Sends: one request to
SteamGifts when a PHPSESSID is stored (it reads the XSRF token), and nothing
else. Writes: the giveaway row.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Giveaway hidden` |
| `code` | string | The giveaway code |

```json
{
  "message": "Giveaway hidden",
  "code": "AbCd1"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Giveaway with code '<code>' not found` | No giveaway has this code |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/unhide

Clears `is_hidden` on the giveaway in the database. Sends: one request to
SteamGifts when a PHPSESSID is stored (it reads the XSRF token), and nothing
else. Writes: the giveaway row.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Giveaway unhidden` |
| `code` | string | The giveaway code |

```json
{
  "message": "Giveaway unhidden",
  "code": "AbCd1"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Giveaway with code '<code>' not found` | No giveaway has this code |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/hide-on-steamgifts

Hides every giveaway of this giveaway's game on SteamGifts. Sends: one request
to SteamGifts for the XSRF token when a PHPSESSID is stored, then
`GET https://www.steamgifts.com/giveaway/{code}/` to read the game id, then
`POST https://www.steamgifts.com/ajax.php` (`do=hide_giveaways_by_game_id`).
Writes: `is_hidden` on the giveaway row when a giveaway with this code exists;
without a row the game is still hidden on SteamGifts and nothing is written.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Game hidden on SteamGifts` |
| `code` | string | The giveaway code |

```json
{
  "message": "Game hidden on SteamGifts",
  "code": "AbCd1"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Failed to hide giveaway <code> on SteamGifts` | The giveaway page answers other than 200 or holds no game id, or the hide request fails with a SteamGifts error (no stored session, a non-200 answer) |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | The home page request or the giveaway page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## POST /giveaways/{code}/remove-entry

Deletes the entry record of a giveaway and clears `is_entered` and
`entered_at` on it; only the database changes, and no request is sent to
SteamGifts to withdraw the entry. Sends: one request to SteamGifts when a
PHPSESSID is stored (it reads the XSRF token), and nothing else. Writes: the
giveaway row; the entry row is deleted.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `code` | string | SteamGifts giveaway code |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Entry removed` |
| `code` | string | The giveaway code |

```json
{
  "message": "Entry removed",
  "code": "AbCd1"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Giveaway with code '<code>' not found or not entered` | No giveaway has this code, or its `is_entered` is false |
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the home page request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## Candidate object

The item of `candidates` in [`GET /giveaways/eligible`](#get-giveawayseligible)
and [`POST /giveaways/preview`](#post-giveawayspreview), and of `giveaways` in
the `lens=autojoin` responses: a [Giveaway](#giveaway-object) plus the live
decision of the auto-join engine.

The table holds every field of the [Giveaway object](#giveaway-object) plus
the rows listed. The `eligibility_*` fields hold the last automation cycle's
stored values. The `game_*` fields come from the game cache and are `null` for
a game that is not cached. `decision` is computed now from the policy and is
not stored.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `decision` | object | No | The live decision |
| `decision.code` | string | No | Decision code; always `eligible` for a candidate |
| `decision.label` | string | No | The decision in the user's terms; `Joinable` for `eligible` |
| `decision.detail` | object | No | `priority`, `rank` and `lifted_by`, with the values of the three fields below |
| `decision.priority` | string or null | Yes | Type of the first priority item the giveaway matches; `null` when none |
| `decision.rank` | integer | No | Index of that item in the priority list; the list's length when none matches |
| `decision.lifted_by` | string or null | Yes | Type of the first exempt priority item (`wishlist`, `dlc`) the giveaway matches, which skipped the filters; `null` when it passed them |

## Giveaway object

A giveaway, returned by the listing operations of this file, by
[`GET /giveaways/{code}`](#get-giveawayscode) and, with a decision, as a
[candidate](#candidate-object). Datetimes are UTC, ISO 8601, trailing `Z`.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `code` | string | No | SteamGifts giveaway code |
| `url` | string | No | SteamGifts giveaway URL |
| `game_id` | integer | Yes | Steam app id, when known |
| `game_name` | string | No | Name of the game |
| `price` | integer | No | Points required to enter |
| `copies` | integer | No | Number of copies given away |
| `entries` | integer | No | Entry count at the last scan; `0` when none yet or unknown |
| `end_time` | string (datetime) | Yes | When the giveaway ends |
| `is_hidden` | boolean | No | Hidden by the user |
| `is_entered` | boolean | No | The user has entered it |
| `is_wishlist` | boolean | No | The game is on the user's Steam wishlist, as set by the last wishlist scan |
| `is_dlc` | boolean | No | Listed in the DLC listing (DLC for games the user owns) |
| `is_won` | boolean | No | The user has won it |
| `is_safe` | boolean | Yes | Stored safety verdict: true safe, false not safe, `null` not checked |
| `safety_score` | integer | Yes | Stored safety score, 0 to 100, higher is safer |
| `id` | integer | No | Internal giveaway id |
| `discovered_at` | string (datetime) | No | When the giveaway was first stored |
| `entered_at` | string (datetime) | Yes | When the user entered it |
| `won_at` | string (datetime) | Yes | When the user won it |
| `game_thumbnail` | string | Yes | Steam header image URL; the Steam CDN URL for the app id when the game row has no image |
| `game_genres` | array of string | Yes | Steam genres of the cached game; `null` when the game is not cached or its genres were never fetched |
| `game_review_score` | integer | Yes | Steam review score, 0 to 9 |
| `game_total_reviews` | integer | Yes | Total number of reviews |
| `game_review_summary` | string | Yes | Review summary such as `Overwhelmingly Positive`; `null` when the score or the review count is unknown |
| `eligibility_reason` | string | Yes | Decision code recorded by the last automation cycle; `null` before any cycle evaluated the giveaway. The codes are listed in [Eligibility rules](backend-components.md#eligibility-rules) |
| `eligibility_checked_at` | string (datetime) | Yes | When `eligibility_reason` was recorded |
| `eligibility_detail` | object | Yes | The values behind `eligibility_reason`, such as `{"score": 6, "min_score": 7}` |
| `win_chance` | number | No | Win chance in percent from `copies` and `entries` at the last scan, rounded as described below the table |
| `eligibility_label` | string | Yes | `eligibility_reason` rendered with `eligibility_detail`; `null` when never evaluated |
| `eligibility_kind` | string | Yes | Family of `eligibility_reason`: `enter`, `gate`, `filter` or `budget`; `null` when never evaluated or the code is unknown |

`win_chance` is `100` when `entries` is 0 or the result reaches 100, otherwise
`copies * 100 / entries` rounded to 2 decimals, or to 4 decimals (at least
`0.0001`) below 1.
