# API reference

The HTTP and WebSocket interface of the SteamSelfGifter backend. This page
holds what every operation shares (the base URL, the response envelope and the
error shapes) and lists every operation; each family of operations is
described in its own file.

## Base URL

| Item | Value |
|---|---|
| Base URL of the operations | `/api/v1` |
| Served outside the base URL | `GET /`, `GET /health`, `WS /ws/events` |
| Authentication | None: no operation takes credentials |
| OpenAPI document | `/openapi.json`, with Swagger UI at `/docs` and ReDoc at `/redoc` |

A path is matched exactly, trailing slash included: `GET /api/v1/games/` is
served and `GET /api/v1/games` is not. A path that matches no operation
answers `404` with `{"detail": "Not Found"}`; there is no redirect from one
form to the other. A served path called with a method it does not serve
answers `405` with `{"detail": "Method Not Allowed"}`.

The OpenAPI document describes the paths, the parameters and the request
bodies. It declares no field of a success response, so the shapes of `data`
are described only here.

## Success envelope

Every operation answers a success with this JSON object, except `GET /` and
`GET /health`, which return a bare object, and `GET /system/logs/export`,
which returns a file.

| Field | Type | Description |
|---|---|---|
| `success` | boolean | Always `true` |
| `data` | object or array | The result of the operation, described in its entry |
| `meta.timestamp` | string | Time of the response: UTC, ISO 8601 with a trailing `Z`; the microseconds are left out when they are zero |

```json
{
  "success": true,
  "data": {
    "status": "healthy"
  },
  "meta": {
    "timestamp": "2026-01-12T18:00:00.123456Z"
  }
}
```

The entries show `data` only. Datetimes inside `data` are UTC; some fields
carry a trailing `Z` and some do not, and each entry's example shows the form
of its fields.

## Side effects

The opening paragraph of each entry ends with the side effects of the
operation: `Sends:` (requests to SteamGifts or Steam), `Writes:` (database
rows) and `Events:` (WebSocket events). An entry with none of them says that
the operation reads the database only.

One write is not repeated in the entries. The settings row and the scheduler
state row exist once each; an operation that reads one of them on a database
that does not hold it creates it with the default values.

## Errors

An error has one of three bodies. The **Errors** part of each entry says which
status and which body an operation returns, and when.

### `detail` text

Returned when a route rejects the request itself.

```json
{
  "detail": "Giveaway with code 'AbCd1' not found"
}
```

### `error` object

Returned when the application raises an error while it handles the request.

| Field | Type | Description |
|---|---|---|
| `error.message` | string | Text of the error |
| `error.code` | string | One of the codes below |
| `error.details` | object | Extra data that depends on the error; `{}` when there is none |

```json
{
  "error": {
    "message": "An unexpected error occurred",
    "code": "SYS_001",
    "details": {
      "type": "OperationalError"
    }
  }
}
```

The codes the operation entries cite:

| Code | Status | Meaning |
|---|---|---|
| `SG_004` | 401 | SteamGifts rejects the stored session: it answers the home page request with a status other than 200 (`details.status_code`), or the page holds no XSRF token (`details.reason` is `xsrf_token_not_found`). The event `session_invalid` is also sent on the WebSocket |
| `SG_002` | 502 | A request to SteamGifts fails in transport (connection, timeout, read error) after the retries; `details.url` is the address requested |
| `STEAM_003` | 429 | The Steam store API is rate limiting and the game is not cached; `details.retry_after_seconds` is the time left |
| `CONFIG_002` | 500 | A stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed |
| `SYS_001` | 500 | An exception no handler knows; `details.type` is the name of its class |

### Validation errors

Returned with status `422` when a path parameter, a query parameter or a
request body fails its declared type, bounds or pattern. `detail` is a list
with one item per failure.

| Field | Type | Description |
|---|---|---|
| `detail[].type` | string | Kind of failure, for example `greater_than_equal` |
| `detail[].loc` | array | Where the value was: `path`, `query` or `body`, then the name |
| `detail[].msg` | string | Text of the failure |
| `detail[].input` | any | The value received |
| `detail[].ctx` | object | The bound or pattern that failed; absent for some kinds |

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["query", "limit"],
      "msg": "Input should be greater than or equal to 1",
      "input": "0",
      "ctx": {
        "ge": 1
      }
    }
  ]
}
```

### Common errors

The entries do not repeat these two. The first applies to every operation
that takes a parameter or a body, the second to every operation.

| Status | Body | When |
|---|---|---|
| 422 | Validation errors | A parameter or the body fails its declared type, bounds or pattern |
| 500 | `error` object, code `SYS_001` | An exception no handler knows |

## Operations

### Settings

The settings row and the SteamGifts session. Described in [api-settings.md](api-settings.md).

| Operation | Summary |
|---|---|
| [`GET /settings`](api-settings.md#get-settings) | Return the settings |
| [`PUT /settings`](api-settings.md#put-settings) | Update any subset of the settings |
| [`DELETE /settings/credentials`](api-settings.md#delete-settingscredentials) | Clear the PHPSESSID and XSRF token and restore the default user agent |
| [`POST /settings/credentials`](api-settings.md#post-settingscredentials) | Store a PHPSESSID and optionally a user agent |
| [`POST /settings/reset`](api-settings.md#post-settingsreset) | Restore the defaults of the configuration, keeping credentials |
| [`POST /settings/test-session`](api-settings.md#post-settingstest-session) | Test the stored PHPSESSID against SteamGifts |
| [`POST /settings/validate`](api-settings.md#post-settingsvalidate) | Check the stored configuration for errors and warnings |

### Giveaways

The cached giveaways: listings, entering, hiding, safety checks and the auto-join decision. Described in [api-giveaways.md](api-giveaways.md).

| Operation | Summary |
|---|---|
| [`GET /giveaways`](api-giveaways.md#get-giveaways) | List giveaways, filtered by search text or entry status |
| [`GET /giveaways/active`](api-giveaways.md#get-giveawaysactive) | Active giveaways, or the saved auto-join policy's candidates among them |
| [`GET /giveaways/dlc`](api-giveaways.md#get-giveawaysdlc) | Active DLC giveaways, or the saved policy's candidates among them |
| [`GET /giveaways/eligible`](api-giveaways.md#get-giveawayseligible) | The saved auto-join policy's enter candidates with their decisions |
| [`GET /giveaways/entered`](api-giveaways.md#get-giveawaysentered) | Giveaways the user has entered |
| [`GET /giveaways/expiring`](api-giveaways.md#get-giveawaysexpiring) | Giveaways ending within a number of hours |
| [`POST /giveaways/preview`](api-giveaways.md#post-giveawayspreview) | Dry-run an unsaved auto-join policy |
| [`GET /giveaways/registry`](api-giveaways.md#get-giveawaysregistry) | The auto-join rules as data |
| [`GET /giveaways/search/{query}`](api-giveaways.md#get-giveawayssearchquery) | Search giveaways by game name |
| [`GET /giveaways/stats`](api-giveaways.md#get-giveawaysstats) | Giveaway counts |
| [`POST /giveaways/sync`](api-giveaways.md#post-giveawayssync) | Scan SteamGifts listing pages into the database |
| [`GET /giveaways/wishlist`](api-giveaways.md#get-giveawayswishlist) | Active wishlist giveaways, or the saved policy's candidates among them |
| [`GET /giveaways/won`](api-giveaways.md#get-giveawayswon) | Giveaways the user has won |
| [`GET /giveaways/{code}`](api-giveaways.md#get-giveawayscode) | One giveaway by code |
| [`POST /giveaways/{code}/check-safety`](api-giveaways.md#post-giveawayscodecheck-safety) | Score a giveaway page for trap language |
| [`POST /giveaways/{code}/comment`](api-giveaways.md#post-giveawayscodecomment) | Post a comment on a giveaway page |
| [`POST /giveaways/{code}/enter`](api-giveaways.md#post-giveawayscodeenter) | Enter a giveaway |
| [`POST /giveaways/{code}/hide`](api-giveaways.md#post-giveawayscodehide) | Hide a giveaway in this application |
| [`POST /giveaways/{code}/hide-on-steamgifts`](api-giveaways.md#post-giveawayscodehide-on-steamgifts) | Hide a giveaway's game on SteamGifts |
| [`POST /giveaways/{code}/remove-entry`](api-giveaways.md#post-giveawayscoderemove-entry) | Remove the local entry record |
| [`POST /giveaways/{code}/unhide`](api-giveaways.md#post-giveawayscodeunhide) | Unhide a giveaway in this application |

### Games

The cache of Steam game data. Described in [api-games.md](api-games.md).

| Operation | Summary |
|---|---|
| [`GET /games/`](api-games.md#get-games) | List cached games, filtered |
| [`POST /games/bulk-cache`](api-games.md#post-gamesbulk-cache) | Cache up to 50 games by App ID |
| [`GET /games/genres`](api-games.md#get-gamesgenres) | Genres of cached games with counts |
| [`GET /games/highly-rated`](api-games.md#get-gameshighly-rated) | Cached games above a score and review count |
| [`POST /games/refresh-stale`](api-games.md#post-gamesrefresh-stale) | Refresh the oldest stale cached games |
| [`GET /games/search/{query}`](api-games.md#get-gamessearchquery) | Search cached games by name |
| [`GET /games/stats`](api-games.md#get-gamesstats) | Counts of cached games by type |
| [`GET /games/{app_id}`](api-games.md#get-gamesapp_id) | One game, read through the cache |
| [`POST /games/{app_id}/refresh`](api-games.md#post-gamesapp_idrefresh) | Refresh one game from Steam |

### Entries

The history of giveaway entries. Described in [api-entries.md](api-entries.md).

| Operation | Summary |
|---|---|
| [`GET /entries/`](api-entries.md#get-entries) | Filtered, paginated entries, each with a summary of its giveaway |
| [`GET /entries/failed`](api-entries.md#get-entriesfailed) | Most recent failed entries |
| [`GET /entries/giveaway/{giveaway_id}`](api-entries.md#get-entriesgiveawaygiveaway_id) | The entry made for one giveaway |
| [`GET /entries/history`](api-entries.md#get-entrieshistory) | Most recent entries, each with game name and giveaway code |
| [`GET /entries/points/total`](api-entries.md#get-entriespointstotal) | Points spent on all entries and on successful ones |
| [`GET /entries/recent`](api-entries.md#get-entriesrecent) | Most recent entries |
| [`GET /entries/stats`](api-entries.md#get-entriesstats) | Entry counts, points and success rate |
| [`GET /entries/successful`](api-entries.md#get-entriessuccessful) | Most recent successful entries |
| [`GET /entries/{entry_id}`](api-entries.md#get-entriesentry_id) | One entry |

### Analytics

Aggregated numbers for the dashboard and the statistics pages. Described in [api-analytics.md](api-analytics.md).

| Operation | Summary |
|---|---|
| [`GET /analytics/dashboard`](api-analytics.md#get-analyticsdashboard) | Everything the dashboard shows, in one request; tests the SteamGifts session |
| [`GET /analytics/entries/summary`](api-analytics.md#get-analyticsentriessummary) | Entry counts, success rate and points, optionally for a period |
| [`GET /analytics/entries/trends`](api-analytics.md#get-analyticsentriestrends) | Entries, points and wins per day over 7, 30 or 365 days |
| [`GET /analytics/games/summary`](api-analytics.md#get-analyticsgamessummary) | Counts of cached games by type, and how many are stale |
| [`GET /analytics/giveaways/summary`](api-analytics.md#get-analyticsgiveawayssummary) | Giveaway counts, wins and win rate, optionally for a period |
| [`GET /analytics/overview`](api-analytics.md#get-analyticsoverview) | All-time giveaway and entry statistics |
| [`GET /analytics/points`](api-analytics.md#get-analyticspoints) | Points spent in total, by entry status and by entry type |
| [`GET /analytics/recent-activity`](api-analytics.md#get-analyticsrecent-activity) | Entries created in the last N hours |
| [`GET /analytics/scheduler/summary`](api-analytics.md#get-analyticsschedulersummary) | Scheduler counters and scan times |

### Scheduler

The automation job and the manual triggers. Described in [api-scheduler.md](api-scheduler.md).

| Operation | Summary |
|---|---|
| [`GET /scheduler/status`](api-scheduler.md#get-schedulerstatus) | Running and paused state and the scheduled jobs |
| [`POST /scheduler/start`](api-scheduler.md#post-schedulerstart) | Start the scheduler and schedule the automation cycle |
| [`POST /scheduler/stop`](api-scheduler.md#post-schedulerstop) | Stop the scheduler |
| [`POST /scheduler/pause`](api-scheduler.md#post-schedulerpause) | Pause all jobs |
| [`POST /scheduler/resume`](api-scheduler.md#post-schedulerresume) | Resume paused jobs |
| [`POST /scheduler/run`](api-scheduler.md#post-schedulerrun) | Run one full automation cycle now |
| [`POST /scheduler/scan`](api-scheduler.md#post-schedulerscan) | Scan regular, wishlist and DLC giveaways now |
| [`POST /scheduler/scan/quick`](api-scheduler.md#post-schedulerscanquick) | Scan one page of regular giveaways |
| [`POST /scheduler/process`](api-scheduler.md#post-schedulerprocess) | Enter eligible giveaways now |
| [`POST /scheduler/sync-wins`](api-scheduler.md#post-schedulersync-wins) | Read the SteamGifts won page |
| [`POST /scheduler/enter/{giveaway_code}`](api-scheduler.md#post-schedulerentergiveaway_code) | Enter one giveaway |

### System

Health, application information and the activity logs. Described in [api-system.md](api-system.md).

| Operation | Summary |
|---|---|
| [`GET /`](api-system.md#get-) | Application name, version and status (outside the base URL) |
| [`GET /health`](api-system.md#get-health) | Liveness check (outside the base URL) |
| [`GET /system/health`](api-system.md#get-systemhealth) | Health status inside the response envelope |
| [`GET /system/info`](api-system.md#get-systeminfo) | Application name, version, debug flag and database URL |
| [`GET /system/logs`](api-system.md#get-systemlogs) | Page of activity logs, filtered |
| [`DELETE /system/logs`](api-system.md#delete-systemlogs) | Delete every activity log |
| [`GET /system/logs/export`](api-system.md#get-systemlogsexport) | Download all activity logs as JSON or CSV |

### WebSocket

Live events pushed to connected clients. Described in [api-websocket.md](api-websocket.md).

| Endpoint | Summary |
|---|---|
| [`WS /ws/events`](api-websocket.md#ws-wsevents) | Every event the backend sends, in one envelope |

## Shared objects

Objects that several operations return, each described once.

| Object | Described in |
|---|---|
| Giveaway | [Giveaway object](api-giveaways.md#giveaway-object) |
| Candidate | [Candidate object](api-giveaways.md#candidate-object) |
| Game | [Game object](api-games.md#game-object) |
| Entry | [Entry object](api-entries.md#entry-object) |
| Settings | [Settings object](api-settings.md#settings-object) |
