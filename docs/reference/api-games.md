# Games API

Read the local cache of Steam games, DLC and bundles, and refresh it from the
Steam store API.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

Starting the Steam client for a request sends nothing. The table says which
routes can send a request to the Steam store API (`appdetails`, and for apps of
type `game` also the review summary).

| Operation | Summary | Can call Steam |
|---|---|---|
| [`GET /games/`](#get-games) | List cached games, filtered | No |
| [`POST /games/bulk-cache`](#post-gamesbulk-cache) | Cache up to 50 games by App ID | Yes |
| [`GET /games/genres`](#get-gamesgenres) | Genres of cached games with counts | No |
| [`GET /games/highly-rated`](#get-gameshighly-rated) | Cached games above a score and review count | No |
| [`POST /games/refresh-stale`](#post-gamesrefresh-stale) | Refresh the oldest stale cached games | Yes |
| [`GET /games/search/{query}`](#get-gamessearchquery) | Search cached games by name | No |
| [`GET /games/stats`](#get-gamesstats) | Counts of cached games by type | No |
| [`GET /games/{app_id}`](#get-gamesapp_id) | One game, read through the cache | Yes |
| [`POST /games/{app_id}/refresh`](#post-gamesapp_idrefresh) | Refresh one game from Steam | Yes |

## Steam cool-down

When Steam answers either request with HTTP 429, or the `appdetails` request
with HTTP 200 and a `null` body, the backend starts a cool-down of 180 seconds
shared by every request and worker of the process. While it is active no
request is sent to Steam: `GET /games/{app_id}` serves the cache,
`POST /games/{app_id}/refresh` reports `rate_limited` and
`POST /games/refresh-stale` refreshes nothing.

A cached row is stale by age when `last_refreshed_at` is null or older than
7 days.

## GET /games/

Returns cached games, at most `limit`. Reads the database only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `type` | string | none | | Exact match on the game `type` (`game`, `dlc`, `bundle`); any other value returns an empty list |
| `min_score` | integer | none | 0 to 10 | Games with `review_score` at least this value and `total_reviews` at least `min_reviews` |
| `min_reviews` | integer | none | at least 0 | Minimum `total_reviews`; see `min_score` |
| `search` | string | none | | Case-insensitive substring match on `name`; `%` and `_` in the text act as SQL wildcards |
| `limit` | integer | `50` | 1 to 200 | Maximum number of games |

**Response**

`200`

`data.games` holds the matching games and `count` is their number. No
ordering is applied.

| Field | Type | Description |
|---|---|---|
| `games` | array of [Game](#game-object) | Matching games |
| `count` | integer | Length of `games` |

```json
{
  "games": [
    {
      "id": 620,
      "name": "Portal 2",
      "type": "game",
      "release_date": "2011-04-18",
      "review_score": 9,
      "total_positive": 150000,
      "total_negative": 5000,
      "total_reviews": 155000,
      "is_bundle": false,
      "bundle_content": null,
      "game_id": null,
      "description": null,
      "price": null,
      "genres": ["Action", "Adventure"],
      "categories": ["Single-player", "Steam Achievements"],
      "last_refreshed_at": "2026-03-14T12:00:00Z"
    }
  ],
  "count": 1
}
```

**Filters**

The filters do not combine. The first one that applies is used, in this order:

1. `search`; an empty `search` counts as absent.
2. `min_score` or `min_reviews` (either one; a missing one counts as 0).
3. `type`.
4. No filter.

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /games/bulk-cache

Fetches from Steam the games of the given App IDs that are not cached or are
stale by age, and saves them; an empty array returns at once without a
request. Sends: one `appdetails` request per such App ID (and a review request
for each app of type `game`), one after the other. Writes: the fetched games.

**Request body**

The body is a JSON array of integers, not an object.

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| (array) | array of integer | required | 0 to 50 items | Steam App IDs |

```json
[620, 400, 730]
```

**Response**

`200`

`cached` counts the App IDs for which a row was available after the attempt.
That includes a stale row served as it was because Steam was rate limiting,
did not serve the app or failed. An App ID that is not cached and that Steam
does not serve is not counted. Fresh cached rows are skipped and not counted.

| Field | Type | Description |
|---|---|---|
| `cached` | integer | Number of App IDs counted as described above |
| `total_requested` | integer | Length of the array; absent when the array is empty |
| `message` | string | `Cached {cached} of {total_requested} games`, or `No app IDs provided` for an empty array |

```json
{
  "cached": 2,
  "total_requested": 3,
  "message": "Cached 2 of 3 games"
}
```

```json
{
  "cached": 0,
  "message": "No app IDs provided"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Maximum 50 app IDs per request` | The array holds more than 50 items |
| 500 | `detail` text: `Bulk cache failed: <error>` | An exception escapes the batch, for example when the final database commit fails; a failure on one App ID is logged and skipped |

## GET /games/genres

Returns the distinct Steam genre names across cached games, each with the
number of cached games that carry it. Games whose `genres` is null or empty
add nothing, and a game counts once per genre. Reads the database only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `genres` | array of object | Sorted by `count` descending, then `name` ascending (binary order) |
| `genres[].name` | string | Steam genre name |
| `genres[].count` | integer | Number of cached games whose `genres` contain `name` |

```json
{
  "genres": [
    { "name": "Action", "count": 12 },
    { "name": "Indie", "count": 9 }
  ]
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /games/highly-rated

Returns cached games whose `review_score` and `total_reviews` are both at or
above the given minimums, at most `limit`. No ordering is applied. Reads the
database only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `min_score` | integer | `8` | 0 to 10 | Minimum `review_score` |
| `min_reviews` | integer | `1000` | at least 0 | Minimum `total_reviews` |
| `limit` | integer | `50` | 1 to 200 | Maximum number of games |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `games` | array of [Game](#game-object) | Matching games |
| `count` | integer | Length of `games` |
| `min_score` | integer | The `min_score` used |
| `min_reviews` | integer | The `min_reviews` used |

```json
{
  "games": [
    {
      "id": 620,
      "name": "Portal 2",
      "type": "game",
      "release_date": "2011-04-18",
      "review_score": 9,
      "total_positive": 150000,
      "total_negative": 5000,
      "total_reviews": 155000,
      "is_bundle": false,
      "bundle_content": null,
      "game_id": null,
      "description": null,
      "price": null,
      "genres": ["Action", "Adventure"],
      "categories": ["Single-player", "Steam Achievements"],
      "last_refreshed_at": "2026-03-14T12:00:00Z"
    }
  ],
  "count": 1,
  "min_score": 8,
  "min_reviews": 1000
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /games/refresh-stale

Refreshes from Steam up to `limit` stale cached games, oldest refresh first
(never refreshed first). A game is stale when `last_refreshed_at` is null or
older than 7 days, or when `genres` is null. Sends: an `appdetails` request for
each game and, for type `game`, a review request. Writes: the result for each
game, committed once at the end.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `10` | 1 to 50 | Maximum number of stale games to attempt |

**Response**

`200`

The response is the same shape in every case.

| Field | Type | Description |
|---|---|---|
| `refreshed` | integer | Number of games refreshed with data from Steam |
| `message` | string | `Refreshed {refreshed} stale games` |

```json
{
  "refreshed": 7,
  "message": "Refreshed 7 stale games"
}
```

**Outcomes**

`refreshed` counts each game for which Steam returned data and whose row was
stamped as refreshed.

| Game | Counted | Effect |
|---|---|---|
| Review request failed (other than by rate limit) and the row already holds reviews | Yes | Stored reviews are kept and the other fields are updated |
| Steam does not serve the game | No | Marked checked: `last_refreshed_at` is set to now and null `genres` and `categories` become `[]` |
| Review request failed (other than by rate limit) and the row holds no reviews | No | The `appdetails` fields are saved, the game is due again after 6 hours and the batch continues |
| Request to Steam failed (other than by rate limit) | No | The batch continues |

On a rate limit, from either request, the batch stops at once, keeps what was
saved so far, starts the [cool-down](#steam-cool-down) and returns the count
reached before the stop, which can be above 0. A batch skipped because the
cool-down is active returns `0` without a request and always gives `refreshed`
0. The response does not tell a skipped batch from a batch with nothing stale:
both give `refreshed` 0 and the same message.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Refresh failed: <error>` | An exception escapes the batch, for example a database error |

## GET /games/search/{query}

Returns cached games whose name contains `query`, case-insensitive, at most
`limit`. No ordering is applied, and `%` and `_` in `query` act as SQL
wildcards. Reads the database only.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `query` | string | Text to find in the game name; a path segment, it cannot contain `/` |

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | 1 to 100 | Maximum number of games |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `games` | array of [Game](#game-object) | Matching games |
| `count` | integer | Length of `games` |
| `query` | string | The decoded `query` |

```json
{
  "games": [
    {
      "id": 620,
      "name": "Portal 2",
      "type": "game",
      "release_date": "2011-04-18",
      "review_score": 9,
      "total_positive": 150000,
      "total_negative": 5000,
      "total_reviews": 155000,
      "is_bundle": false,
      "bundle_content": null,
      "game_id": null,
      "description": null,
      "price": null,
      "genres": ["Action", "Adventure"],
      "categories": ["Single-player", "Steam Achievements"],
      "last_refreshed_at": "2026-03-14T12:00:00Z"
    }
  ],
  "count": 1,
  "query": "portal"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /games/stats

Returns the number of cached games in total and for each of the types `game`,
`dlc` and `bundle`. Reads the database only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total` | integer | Number of rows in the cache, whatever their type; it can exceed the sum of the three below when rows hold another type |
| `games` | integer | Rows with `type` `game` |
| `dlc` | integer | Rows with `type` `dlc` |
| `bundles` | integer | Rows with `type` `bundle` |

```json
{
  "total": 500,
  "games": 450,
  "dlc": 40,
  "bundles": 10
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /games/{app_id}

Returns one game by Steam App ID, reading through the cache. Sends: an
`appdetails` request and, for type `game`, a review request, in the cases
below. Writes: the game row saved from Steam's answer.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `app_id` | integer | Steam App ID |

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `force_refresh` | boolean | `false` | | Ask Steam even when the cached row is fresh |

**Response**

`200`

`data` is one [Game](#game-object).

```json
{
  "id": 620,
  "name": "Portal 2",
  "type": "game",
  "release_date": "2011-04-18",
  "review_score": 9,
  "total_positive": 150000,
  "total_negative": 5000,
  "total_reviews": 155000,
  "is_bundle": false,
  "bundle_content": null,
  "game_id": null,
  "description": null,
  "price": null,
  "genres": ["Action", "Adventure"],
  "categories": ["Single-player", "Steam Achievements"],
  "last_refreshed_at": "2026-03-14T12:00:00Z"
}
```

**Cases**

Whether Steam is asked:

| Case | Steam request | Result |
|---|---|---|
| Row cached, `force_refresh` false, row not stale by age | No | The cached row |
| Row cached and stale by age, or `force_refresh` true; cool-down active | No | The cached row |
| Not cached; cool-down active | No | `429` `STEAM_003` |
| Row cached and stale by age, or `force_refresh` true; no cool-down | `appdetails`, and the review request for type `game` | The saved row |
| Not cached; no cool-down | `appdetails`, and the review request for type `game` | The saved row |

After a request that Steam does not serve, throttles or fails:

- A cached row is returned as it was, with 200. When Steam does not serve the
  app, the row is marked checked first (`last_refreshed_at` set to now, null
  `genres` and `categories` set to `[]`). When Steam throttles the request,
  the cool-down starts.
- With no cached row: Steam not serving the app or failing gives 404, and a
  throttle on `appdetails` gives 429 `STEAM_003`. A throttle or failure of
  the review request alone still saves the row from `appdetails` and returns
  it with 200, with `total_reviews` 0.

A recent row whose `genres` is null is served from the cache without a
request; `POST /games/refresh-stale` backfills it.

**Errors**

| Status | Body | When |
|---|---|---|
| 404 | `detail` text: `Game with App ID {app_id} not found` | No row is cached and Steam did not return one: it does not serve the app, or the request failed other than by rate limit |
| 429 | `error` object, code `STEAM_003` | No row is cached and the cool-down is active, or `appdetails` was throttled by Steam on this request; `error.message` is `Steam is rate limiting requests, retry in {n} s` with `n` the seconds left in the cool-down, and `error.details` holds `app_id` and `retry_after_seconds` |

## POST /games/{app_id}/refresh

Asks Steam for one game and saves the result, whether or not the cached row
is fresh. Sends: an `appdetails` request and, for type `game`, a review
request, and nothing while the [cool-down](#steam-cool-down) is active.
Writes: the game row, committed after any attempt that reached Steam and
returned data, and also when Steam does not serve the app and a cached row
exists (the row is marked as checked and unavailable).

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `app_id` | integer | Steam App ID |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `refreshed` | boolean | `true` only for the `refreshed` outcome |
| `message` | string | One of the four messages of the outcome table |
| `last_refreshed_at` | string (datetime) or null | Null unless `refreshed` |
| `retry_after_seconds` | integer or null | Seconds left in the cool-down; null unless `rate_limited` |

```json
{
  "refreshed": true,
  "message": "Game data refreshed successfully",
  "last_refreshed_at": "2026-03-14T12:00:00Z",
  "retry_after_seconds": null
}
```

```json
{
  "refreshed": false,
  "message": "Steam is rate limiting requests, retry in 120 s",
  "last_refreshed_at": null,
  "retry_after_seconds": 120
}
```

```json
{
  "refreshed": false,
  "message": "Game with App ID 999999 not found on Steam",
  "last_refreshed_at": null,
  "retry_after_seconds": null
}
```

```json
{
  "refreshed": false,
  "message": "Steam request failed, cached data kept",
  "last_refreshed_at": null,
  "retry_after_seconds": null
}
```

**Outcomes**

The route answers `200` with the same four keys whatever happened;
`refreshed` and `message` tell the outcome.

| Outcome | `refreshed` | `message` | `last_refreshed_at` | `retry_after_seconds` | Cause |
|---|---|---|---|---|---|
| `refreshed` | `true` | `Game data refreshed successfully` | the row's refresh time, set to now | `null` | Steam answered |
| `rate_limited` | `false` | `Steam is rate limiting requests, retry in {n} s` | `null` | `n` | The cool-down was active, or Steam throttled a request |
| `unavailable` | `false` | `Game with App ID {app_id} not found on Steam` | `null` | `null` | `appdetails` returned no data |
| `failed` | `false` | `Steam request failed, cached data kept` | `null` | `null` | A request failed other than by rate limit |

- `refreshed` also covers a review request that failed (other than by rate
  limit) on a row that holds cached reviews (`total_reviews` above 0): the
  cached reviews are kept and the row is stamped.
- `rate_limited` covers the cool-down being active (no request sent), Steam
  throttling `appdetails`, and Steam throttling the review request after the
  `appdetails` fields were saved. The row, when saved, keeps its old
  `last_refreshed_at`.
- `unavailable`: a cached row is marked checked (`last_refreshed_at` set to
  now, null `genres` and `categories` set to `[]`); the response still gives
  `null`. Nothing is created for an App ID that was never cached.
- `failed` covers `appdetails` failing other than by rate limit, and the review
  request failing other than by rate limit on a row with no cached reviews. In
  the second case the `appdetails` fields are saved (a new row is created) and
  the row is not stamped fresh. A row that already existed is due again after
  6 hours; a row created by this request has `last_refreshed_at` null, so it is
  stale at once and the next stale refresh takes it.

`last_refreshed_at` is `null` in every response except `refreshed`.
`retry_after_seconds` is present in every response and is `null` except for
`rate_limited`.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Refresh failed: <error>` | An exception escapes the refresh, for example a database error |

## Game object

A game, DLC or bundle of the local cache, returned by `GET /games/`,
`GET /games/highly-rated`, `GET /games/search/{query}` and
`GET /games/{app_id}`.

Datetimes are UTC, ISO 8601, with a trailing `Z`. The cache also stores
`header_image`, which the API does not return.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `id` | integer | No | Steam App ID |
| `name` | string | No | Name; `Unknown` when Steam sent none |
| `type` | string | No | Type as Steam reports it, normally `game`, `dlc` or `bundle` |
| `release_date` | date | Yes | `YYYY-MM-DD`, set when Steam gives a parseable date for a released app; otherwise null |
| `review_score` | integer | No | Steam's summary score, 0 to 9 (0: fewer than ten reviews; 9: Overwhelmingly Positive); 0 when unknown |
| `total_positive` | integer | No | Number of positive reviews; 0 when unknown |
| `total_negative` | integer | No | Number of negative reviews; 0 when unknown |
| `total_reviews` | integer | No | Total reviews; 0 when unknown |
| `is_bundle` | boolean | No | Whether `type` is `bundle` |
| `bundle_content` | array of integer | Yes | App IDs in the bundle; `[]` or null as saved |
| `game_id` | integer | Yes | Parent game App ID, set for DLC when Steam names it |
| `description` | string | Yes | Description text |
| `price` | integer | Yes | Price in US cents |
| `genres` | array of string | Yes | Steam genre names; null means not fetched yet, `[]` means Steam returned none or does not serve the app |
| `categories` | array of string | Yes | Steam category names, with the same null and `[]` meaning as `genres` |
| `last_refreshed_at` | string (datetime) | Yes | Null when the row has never been refreshed |
