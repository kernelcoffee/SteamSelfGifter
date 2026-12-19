# Analytics API

Read-only statistics computed from the giveaway, entry, game and scheduler
tables, plus one aggregated dashboard route.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

| Operation | Summary |
|---|---|
| [`GET /analytics/dashboard`](#get-analyticsdashboard) | Everything the dashboard shows, in one request; tests the SteamGifts session |
| [`GET /analytics/entries/summary`](#get-analyticsentriessummary) | Entry counts, success rate and points, optionally for a period |
| [`GET /analytics/entries/trends`](#get-analyticsentriestrends) | Entries, points and wins per day over 7, 30 or 365 days |
| [`GET /analytics/games/summary`](#get-analyticsgamessummary) | Counts of cached games by type, and how many are stale |
| [`GET /analytics/giveaways/summary`](#get-analyticsgiveawayssummary) | Giveaway counts, wins and win rate, optionally for a period |
| [`GET /analytics/overview`](#get-analyticsoverview) | All-time giveaway and entry statistics |
| [`GET /analytics/points`](#get-analyticspoints) | Points spent in total, by entry status and by entry type |
| [`GET /analytics/recent-activity`](#get-analyticsrecent-activity) | Entries created in the last N hours |
| [`GET /analytics/scheduler/summary`](#get-analyticsschedulersummary) | Scheduler counters and scan times |

## Terms

Terms used in the entries below:

- "Percent" is a number from `0` to `100`, not rounded; it is `0.0` when the
  denominator is `0`.
- "Points spent" on an entry is its `points_spent` column.
- Entry status is one of `success`, `failed`, `pending`. Entry type is one of
  `manual`, `auto`, `wishlist`, `dlc`.
- Datetimes are UTC, ISO 8601, no `Z`.

## GET /analytics/dashboard

Returns the data of the main dashboard: the result of the same session test as
[`POST /settings/test-session`](api-settings.md#post-settingstest-session), and
all other values from the database. Sends: at least two requests to SteamGifts
when a PHPSESSID is stored (one reads the XSRF token, then the session test;
three when no XSRF token is stored). Writes: the XSRF token to the settings
row when SteamGifts returned a different one.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `session.configured` | boolean | A PHPSESSID is stored |
| `session.valid` | boolean | The session test succeeded; `false` when no PHPSESSID is stored |
| `session.username` | string or null | SteamGifts username; `null` unless the session is valid |
| `session.error` | string or null | Error text of the session test; `null` when the session is valid |
| `points.current` | integer or null | SteamGifts points from the session test; `null` unless the session is valid |
| `entries.total` | integer | All entries, any status |
| `entries.today` | integer | Entries created since 00:00 UTC today, any status |
| `entries.entered_30d` | integer | Giveaways currently marked as entered whose `entered_at` is within the last 30 days |
| `entries.wins_30d` | integer | Giveaways currently marked as won whose `won_at` is within the last 30 days |
| `entries.win_rate` | number | `wins_30d / entered_30d * 100`; `0.0` when `entered_30d` is `0` |
| `giveaways.active` | integer | Giveaways with an `end_time` in the future, hidden ones included |
| `giveaways.entered` | integer | Giveaways flagged as entered, all time |
| `giveaways.wins` | integer | Giveaways flagged as won, all time |
| `safety.checked` | integer | Giveaways whose `is_safe` is set |
| `safety.safe` | integer | Giveaways with `is_safe` true |
| `safety.unsafe` | integer | Giveaways with `is_safe` false |
| `safety.unchecked` | integer | Giveaways whose `is_safe` is null |
| `scheduler.running` | boolean | Always `false` |
| `scheduler.paused` | boolean | Always `false` |
| `scheduler.last_scan` | string (datetime) or null | End of the last scan |
| `scheduler.next_scan` | string (datetime) or null | Next scheduled scan |

```json
{
  "session": {
    "configured": true,
    "valid": true,
    "username": "gifter42",
    "error": null
  },
  "points": { "current": 312 },
  "entries": {
    "total": 418,
    "today": 6,
    "entered_30d": 97,
    "wins_30d": 2,
    "win_rate": 2.0618556701030926
  },
  "giveaways": { "active": 231, "entered": 380, "wins": 7 },
  "safety": { "checked": 540, "safe": 515, "unsafe": 25, "unchecked": 12 },
  "scheduler": {
    "running": false,
    "paused": false,
    "last_scan": "2026-12-19T09:30:12.481233",
    "next_scan": "2026-12-19T10:00:12.481233"
  }
}
```

With no PHPSESSID stored, `session` is
`{"configured": false, "valid": false, "username": null, "error": "PHPSESSID not configured"}`
and `points.current` is `null`. With a stored PHPSESSID that SteamGifts
rejects on the request sent before the session test, the answer is the `401`
below, not a `200` with `session.valid` false.

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/entries/summary

Returns entry statistics, for all entries or for those created within a
period. Sends: one request to SteamGifts when a PHPSESSID is stored (it reads
the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `period` | string | none | | `day`, `week`, `month`, `year` or `all`; any other value is not rejected, it is treated as `all` |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_entries` | integer | Entries counted, any status |
| `successful_entries` | integer | Entries with status `success` |
| `failed_entries` | integer | Entries with status `failed` |
| `success_rate` | number | Percent of entries with status `success` |
| `total_points_spent` | integer | Sum of `points_spent` over the counted entries, any status |
| `average_points_per_entry` | number | `total_points_spent / total_entries`; `0` when there are no entries |
| `by_type` | object | Entries per type: `manual`, `auto`, `wishlist` (integers); `dlc` entries are counted in the totals and the points but in no key, so the three can sum to less than `total_entries` |

```json
{
  "total_entries": 97,
  "successful_entries": 91,
  "failed_entries": 6,
  "success_rate": 93.81443298969072,
  "total_points_spent": 1204,
  "average_points_per_entry": 12.412371134020619,
  "by_type": { "manual": 4, "auto": 85, "wishlist": 8 }
}
```

**Period values**

| Value | Entries counted |
|---|---|
| `day` | Created since 00:00 UTC today |
| `week` | Created in the last 7 days |
| `month` | Created in the last 30 days |
| `year` | Created in the last 365 days |
| `all`, empty, omitted | All entries |

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/entries/trends

Returns one row per day for the last 7, 30 or 365 days, today included, with
the entries created and the giveaways won on that day. Days without activity
are present with zeros. Sends: one request to SteamGifts when a PHPSESSID is
stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `period` | string | `month` | one of `week`, `month`, `year` | Window length: `week` is 7 days, `month` 30, `year` 365; any other value is rejected with the common 422 |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `period` | string | The `period` of the request |
| `trends` | array of object | One item per day, oldest first, 7, 30 or 365 items |

Each item of `trends`:

| Field | Type | Description |
|---|---|---|
| `date` | date | UTC day, `YYYY-MM-DD`; the last item is today |
| `entries` | integer | Entries created that day, any status |
| `successful` | integer | Of those, with status `success` |
| `failed` | integer | Of those, with status `failed` |
| `points_spent` | integer | Sum of `points_spent` of the `success` entries only |
| `wins` | integer | Giveaways whose `won_at` falls on that day |

```json
{
  "period": "week",
  "trends": [
    { "date": "2026-12-13", "entries": 12, "successful": 11, "failed": 1, "points_spent": 340, "wins": 0 },
    { "date": "2026-12-14", "entries": 0, "successful": 0, "failed": 0, "points_spent": 0, "wins": 0 },
    { "date": "2026-12-15", "entries": 9, "successful": 9, "failed": 0, "points_spent": 215, "wins": 1 },
    { "date": "2026-12-16", "entries": 14, "successful": 12, "failed": 2, "points_spent": 388, "wins": 0 },
    { "date": "2026-12-17", "entries": 10, "successful": 10, "failed": 0, "points_spent": 260, "wins": 0 },
    { "date": "2026-12-18", "entries": 11, "successful": 11, "failed": 0, "points_spent": 297, "wins": 0 },
    { "date": "2026-12-19", "entries": 6, "successful": 6, "failed": 0, "points_spent": 150, "wins": 0 }
  ]
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/games/summary

Returns counts over the cached games table. Reads the database only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_games` | integer | All rows of the games table, whatever their type |
| `games` | integer | Rows of type `game` |
| `dlc` | integer | Rows of type `dlc` |
| `bundles` | integer | Rows of type `bundle` |
| `stale_games` | integer | Rows never refreshed, refreshed more than 7 days ago, or with `genres` null |

```json
{
  "total_games": 1840,
  "games": 1702,
  "dlc": 131,
  "bundles": 7,
  "stale_games": 58
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /analytics/giveaways/summary

Returns giveaway statistics, for all giveaways or for those discovered within
a period. Sends: one request to SteamGifts when a PHPSESSID is stored (it
reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `period` | string | none | | `day`, `week`, `month`, `year` or `all`; any other value is treated as `all` |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_giveaways` | integer | Giveaways counted |
| `active_giveaways` | integer | Giveaways with an `end_time` in the future; without a period, hidden ones are included, with a period they are not |
| `entered_giveaways` | integer | Giveaways flagged as entered |
| `hidden_giveaways` | integer | Giveaways flagged as hidden |
| `expiring_24h` | integer | Giveaways ending within the next 24 hours that are neither hidden nor entered; independent of `period` |
| `wins` | integer | Giveaways flagged as won |
| `win_rate` | number | `wins / entered_giveaways * 100`; `0.0` when none are entered |

```json
{
  "total_giveaways": 1530,
  "active_giveaways": 231,
  "entered_giveaways": 380,
  "hidden_giveaways": 64,
  "expiring_24h": 47,
  "wins": 7,
  "win_rate": 1.8421052631578947
}
```

**Period values**

The values of `period` are the ones of
[`GET /analytics/entries/summary`](#get-analyticsentriessummary), applied to
the time the giveaway was discovered (`discovered_at`) instead of the time an
entry was created.

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/overview

Returns all-time giveaway and entry statistics. Sends: one request to
SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `giveaways.total` | integer | All giveaways |
| `giveaways.active` | integer | Giveaways with an `end_time` in the future, hidden ones included |
| `giveaways.entered` | integer | Giveaways flagged as entered |
| `giveaways.hidden` | integer | Giveaways flagged as hidden |
| `entries.total` | integer | All entries, any status |
| `entries.successful` | integer | Entries with status `success` |
| `entries.failed` | integer | Entries with status `failed` |
| `entries.success_rate` | number | Percent of entries with status `success` |
| `entries.total_points_spent` | integer | Sum of `points_spent` over all entries |
| `by_type` | object | Entries per type: `manual`, `auto`, `wishlist` (integers); `dlc` entries are counted in the totals and the points but in no key, so the three can sum to less than `entries.total` |

```json
{
  "giveaways": { "total": 1530, "active": 231, "entered": 380, "hidden": 64 },
  "entries": {
    "total": 418,
    "successful": 392,
    "failed": 26,
    "success_rate": 93.77990430622009,
    "total_points_spent": 5104
  },
  "by_type": { "manual": 21, "auto": 371, "wishlist": 26 }
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/points

Returns the points spent on entries. Sends: one request to SteamGifts when a
PHPSESSID is stored (it reads the XSRF token).

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_points_spent` | integer | Sum of `points_spent` over all entries |
| `successful_points_spent` | integer | Sum over the entries with status `success` |
| `failed_points_spent` | integer | Sum over the entries with status `failed` |
| `average_points_per_entry` | number | `total_points_spent` divided by the number of entries; `0.0` when there are none |
| `entries_by_type` | object | Entries per type: `manual`, `auto`, `wishlist` (integers); a count, not points; `dlc` entries are in no key, so the three can sum to less than the number of entries |

```json
{
  "total_points_spent": 5104,
  "successful_points_spent": 5104,
  "failed_points_spent": 0,
  "average_points_per_entry": 12.210526315789474,
  "entries_by_type": { "manual": 21, "auto": 371, "wishlist": 26 }
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/recent-activity

Returns counts over the entries created in the last `hours` hours. Sends: one
request to SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `hours` | integer | `24` | 1 to 168 | Look-back window in hours |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `period_hours` | integer | The `hours` of the request |
| `entries.total` | integer | Entries created within the window, at most 100 (the 100 most recent) |
| `entries.successful` | integer | Of those, with status `success` |
| `entries.failed` | integer | Of those, with status `failed` |
| `entries.points_spent` | integer | Sum of `points_spent` of the `success` entries among them |

```json
{
  "period_hours": 24,
  "entries": { "total": 13, "successful": 12, "failed": 1, "points_spent": 318 }
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /analytics/scheduler/summary

Returns the counters and scan times stored in the scheduler state row.
Reads the database only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_scans` | integer | Scans completed |
| `total_entries` | integer | Giveaways entered by the scheduler |
| `total_errors` | integer | Errors recorded by the scheduler |
| `last_scan_at` | string (datetime) or null | End of the last scan |
| `next_scan_at` | string (datetime) or null | Next scheduled scan |

```json
{
  "total_scans": 212,
  "total_entries": 371,
  "total_errors": 3,
  "last_scan_at": "2026-12-19T09:30:12.481233",
  "next_scan_at": "2026-12-19T10:00:12.481233"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).
