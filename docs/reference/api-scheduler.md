# Scheduler API

Controls the background scheduler and triggers its jobs by hand: the full
automation cycle, a scan, entry processing, a win sync and a single entry.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

| Operation | Summary |
|---|---|
| [`GET /scheduler/status`](#get-schedulerstatus) | Running and paused state and the scheduled jobs |
| [`POST /scheduler/start`](#post-schedulerstart) | Start the scheduler and schedule the automation cycle |
| [`POST /scheduler/stop`](#post-schedulerstop) | Stop the scheduler |
| [`POST /scheduler/pause`](#post-schedulerpause) | Pause all jobs |
| [`POST /scheduler/resume`](#post-schedulerresume) | Resume paused jobs |
| [`POST /scheduler/run`](#post-schedulerrun) | Run one full automation cycle now |
| [`POST /scheduler/scan`](#post-schedulerscan) | Scan regular, wishlist and DLC giveaways now |
| [`POST /scheduler/scan/quick`](#post-schedulerscanquick) | Scan one page of regular giveaways |
| [`POST /scheduler/process`](#post-schedulerprocess) | Enter eligible giveaways now |
| [`POST /scheduler/sync-wins`](#post-schedulersync-wins) | Read the SteamGifts won page |
| [`POST /scheduler/enter/{giveaway_code}`](#post-schedulerentergiveaway_code) | Enter one giveaway |

## Manual triggers

The six manual triggers (`run`, `scan`, `scan/quick`, `process`, `sync-wins`
and `enter/{giveaway_code}`) share these properties:

- They run to completion inside the request and return the result of the
  operation as `data`. They run whether or not the scheduler is running
  or paused.
- Each opens its own database session and, when a `phpsessid` is stored in the
  settings, a SteamGifts client and a Steam client. Starting the SteamGifts
  client sends one `GET https://www.steamgifts.com/` to read the XSRF token.
- When no `phpsessid` is stored, no request is sent. Every trigger except
  `enter/{giveaway_code}` answers `200` with `skipped: true` and
  `reason: "not_authenticated"`; `enter/{giveaway_code}` answers `400`.
- A SteamGifts page that cannot be fetched during a scan ends that scan
  without an error: the counts cover the pages read before it.
- A giveaway's game that is not cached, or is stale by age, is fetched from
  Steam during a scan (one `appdetails` request, plus a reviews request for
  games). While Steam rate-limiting is in effect, no Steam request is sent.

## GET /scheduler/status

Returns the state of the scheduler and its scheduled jobs. Sends no request
and writes nothing.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `running` | boolean | `true` between `start` and `stop` |
| `paused` | boolean | `true` after `pause` until `resume` or `stop` |
| `job_count` | integer | Number of scheduled jobs |
| `jobs` | array of object | One object per job |
| `jobs[].id` | string | Job id: `automation_cycle`, or `win_check` for the one-shot win check |
| `jobs[].name` | string | Name of the function the job runs |
| `jobs[].next_run` | string (datetime) | Next run |
| `jobs[].trigger` | string | Text form of the trigger, for example `interval[0:30:00]` or `date[2026-12-19 18:05:00 UTC]` |

Datetimes of this file are UTC, ISO 8601, with a trailing `Z`.

```json
{
  "running": true,
  "paused": false,
  "job_count": 2,
  "jobs": [
    {
      "id": "automation_cycle",
      "name": "automation_cycle",
      "next_run": "2026-12-19T14:30:00.123456Z",
      "trigger": "interval[0:30:00]"
    },
    {
      "id": "win_check",
      "name": "run_win_check",
      "next_run": "2026-12-19T18:05:00Z",
      "trigger": "date[2026-12-19 18:05:00 UTC]"
    }
  ]
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `SYS_001` | A job was added while the scheduler is stopped, for example when `POST /scheduler/run` or `POST /scheduler/process` enters a giveaway while the scheduler is stopped (it adds the `win_check` job); `details.type` is `AttributeError`; the error lasts until `POST /scheduler/start` |

## POST /scheduler/start

Starts the scheduler and registers the `automation_cycle` job at the interval
`scan_interval_minutes` of the settings (`30` when that value is `0`), removing
an existing `automation_cycle` job first, so calling it on a running scheduler
resets the interval. It does not change the `automation_enabled` setting, and a
paused scheduler stays paused. Reads the database only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `"Scheduler started with automation cycle"` |
| `running` | boolean | `true` |
| `cycle_interval_minutes` | integer | Interval of the `automation_cycle` job |
| `safety_check_enabled` | boolean | The `safety_check_enabled` setting |

```json
{
  "message": "Scheduler started with automation cycle",
  "running": true,
  "cycle_interval_minutes": 30,
  "safety_check_enabled": true
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /scheduler/stop

Shuts the scheduler down without waiting for running jobs: a scheduled
`automation_cycle` or `win_check` run in progress is cancelled, and all jobs are
dropped from the scheduler state. A run started by `POST /scheduler/run` or
another manual trigger is not a scheduler job and continues. Stopping a
scheduler that is not running does nothing and answers `200`.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `"Scheduler stopped"` |
| `running` | boolean | `false` |

```json
{
  "message": "Scheduler stopped",
  "running": false
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /scheduler/pause

Pauses all jobs: they stay scheduled and do not run until `resume`. A job
already running is not interrupted. Pausing a paused scheduler answers `200`
with `paused: true`.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `"Scheduler paused"` |
| `paused` | boolean | `true` |

```json
{
  "message": "Scheduler paused",
  "paused": true
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Scheduler is not running` | The scheduler is not running |

## POST /scheduler/resume

Resumes a paused scheduler.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `"Scheduler resumed"` |
| `paused` | boolean | `false` |

```json
{
  "message": "Scheduler resumed",
  "paused": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Scheduler is not running` | The scheduler is not running |
| 400 | `detail` text: `Scheduler is not paused` | The scheduler is running and not paused |

## POST /scheduler/run

Runs one automation cycle, the job the scheduler runs at each interval, in the
nine steps under **Steps**; a step that raises is recorded as `error` in its
own object while the next steps still run. Sends: the requests of the steps.
Writes: giveaways with their safety verdicts, game rows, entries and activity
log rows; step 9 deletes activity log rows; the `win_check` job is rescheduled
after step 8 enters at least one giveaway. Events: `entry_success` for each
entry of step 8 and `entry_failed` for each attempt of step 8 that raised, then
`automation_cycle_completed` with the whole result object as its data, or
`automation_cycle_failed` with `{"error": "<message>"}` when the cycle raises
after the authentication check.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `scan` | object | Regular scan |
| `scan.new` | integer | Giveaways created; `0` when the step failed |
| `scan.updated` | integer | Giveaways updated; `0` when the step failed |
| `scan.pages` | integer | Page cap used; present only when the step succeeded |
| `scan.skipped` | boolean | `false` |
| `scan.error` | string | Present only when the step raised |
| `wishlist` | object | Wishlist scan: `new`, `updated`, `skipped` (`false`), and `error` only when the step raised |
| `dlc` | object | DLC scan: same keys as `wishlist`. Absent when the cycle is skipped as not authenticated |
| `wins` | object | Win sync |
| `wins.new_wins` | integer | Wins newly detected; `0` when the step failed |
| `wins.skipped` | boolean | `false` |
| `wins.error` | string | Present only when the step raised |
| `entered_sync` | object | Entered sync. Absent when the cycle is skipped as not authenticated |
| `entered_sync.synced` | integer | Giveaways newly marked as entered, and giveaways not stored that are created as entered |
| `entered_sync.skipped` | boolean | `false` |
| `entered_sync.error` | string | Present only when the step raised |
| `safety_sweep` | object | Safety sweep. Absent when the cycle is skipped as not authenticated |
| `safety_sweep.checked` | integer | Giveaways scored |
| `safety_sweep.safe`, `.borderline`, `.unsafe` | integer | Verdict counts; present only when the sweep ran |
| `safety_sweep.errors` | integer | Giveaways whose check raised; present only when the sweep ran |
| `safety_sweep.skipped` | boolean | `true` when `safety_check_enabled` is off |
| `safety_sweep.reason` | string | `"safety_check_disabled"` when skipped |
| `safety_sweep.error` | string | Present only when the sweep raised |
| `game_refresh` | object | Stale game refresh. Absent when the cycle is skipped as not authenticated |
| `game_refresh.refreshed` | integer | Games refreshed |
| `game_refresh.skipped` | boolean | `true` while Steam rate-limiting is in effect |
| `game_refresh.reason` | string | `"steam_rate_limited"` when skipped |
| `game_refresh.retry_after_seconds` | integer | Seconds left of the Steam cool-down; present only when skipped |
| `game_refresh.error` | string | Present only when the step raised |
| `entries` | object | Entry processing; the object of [`POST /scheduler/process`](#post-schedulerprocess), or one of the two below |
| `entries.skipped` | boolean | `true` when `autojoin_enabled` is off |
| `entries.reason` | string | `"autojoin_disabled"` when skipped |
| `entries.error` | string | Present only when the step raised; the other keys keep the default `0` values `eligible`, `entered`, `failed`, `points_spent` and `skipped: false` |
| `log_prune` | object | Log pruning. Absent when the cycle is skipped as not authenticated |
| `log_prune.deleted` | integer | Activity logs deleted; `0` when `log_retention_days` is `0` |
| `log_prune.retention_days` | integer | The `log_retention_days` setting |
| `log_prune.error` | string | When the step raised, the only key of `log_prune` |
| `cycle_time` | number | Seconds for the whole cycle, two decimals; `0` when skipped |
| `skipped` | boolean | `true` only when no `phpsessid` is stored |
| `reason` | string | `"not_authenticated"` when skipped; absent otherwise |

When `skipped` is `true`, `scan`, `wishlist`, `wins` and `entries` carry their
zero values (`new: 0`, `updated: 0`, `new_wins: 0`, `eligible: 0`,
`entered: 0`, `failed: 0`, `points_spent: 0`, `skipped: false`) and no step ran.

```json
{
  "scan": {"new": 4, "updated": 31, "pages": 3, "skipped": false},
  "wishlist": {"new": 1, "updated": 2, "skipped": false},
  "dlc": {"new": 0, "updated": 6, "skipped": false},
  "wins": {"new_wins": 0, "skipped": false},
  "entered_sync": {"synced": 0, "skipped": false},
  "safety_sweep": {
    "checked": 5, "safe": 4, "borderline": 1, "unsafe": 0, "errors": 0,
    "skipped": false
  },
  "game_refresh": {"refreshed": 10, "skipped": false},
  "entries": {
    "eligible": 3,
    "entered": 2,
    "failed": 0,
    "points_spent": 35,
    "points_available": 142,
    "skipped_budget": 1,
    "skipped": false,
    "decisions": {"budget_floor": 1, "entered": 2, "expired": 14},
    "candidates": 17,
    "processing_time": 21.4
  },
  "log_prune": {"deleted": 0, "retention_days": 30},
  "cycle_time": 58.12,
  "skipped": false
}
```

**Steps**

| Step | Result key | SteamGifts and Steam requests |
|---|---|---|
| 1. Regular scan | `scan` | `GET /giveaways/search` for up to `max_scan_pages` pages (`3` when `0`); Steam lookups for new games |
| 2. Wishlist scan | `wishlist` | the same pages with `type=wishlist` |
| 3. DLC scan | `dlc` | the same pages with the DLC filter |
| 4. Win sync | `wins` | `GET /giveaways/won`, page 1 |
| 5. Entered sync | `entered_sync` | `GET /giveaways/entered`, page 1 |
| 6. Safety sweep | `safety_sweep` | `GET /giveaway/{code}/` for up to 10 unchecked giveaways; to hide a giveaway judged unsafe when `auto_hide_unsafe` is set, `GET /giveaway/{code}/` to read the game id, then `POST /ajax.php` |
| 7. Stale game refresh | `game_refresh` | up to 10 cached games refetched from Steam |
| 8. Entry processing | `entries` | see [`POST /scheduler/process`](#post-schedulerprocess); skipped when `autojoin_enabled` is off |
| 9. Log pruning | `log_prune` | none; deletes activity logs older than `log_retention_days` |

Activity log rows written by the steps: the giveaway scan step writes one
`scan` row when it completes; the wishlist and DLC scan steps write none; the
win sync step writes one `win` row when it finds at least one new win; entry
processing writes `entry` events. A scan step also writes one row (level
`warning`, event type `error`) when a SteamGifts results page yields no giveaway
and no "no results" marker.

A wishlist or DLC scan that reads its listing to the end clears the wishlist
or DLC flag of the stored giveaways absent from it.

No event is sent when the cycle is skipped. When the cycle raises after the
authentication check, the request fails with `500`.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Automation cycle failed: <message>` | An exception escapes the cycle: the database fails, or the SteamGifts session is rejected while the client starts (the XSRF token cannot be read) |

## POST /scheduler/scan

Scans SteamGifts for giveaways and stores them: `max_scan_pages` pages
(`3` when `0`) of regular giveaways, then the same number of pages of wishlist
giveaways, then of DLC giveaways. Giveaways are created or updated, a complete
wishlist or DLC scan clears the wishlist or DLC flag of giveaways absent from
it, and a failing wishlist or DLC scan is logged and counted as `0` without
failing the request. Sends: `GET /giveaways/search` once per page read (the
sync stops at the first empty or short page) and Steam lookups for games not yet
cached. Writes: giveaways and game rows; a `scan` activity log row when the scan starts and
when it completes; one row (level `warning`, event type `error`) when a
SteamGifts results page yields no giveaway and no "no results" marker. Events:
`scan_completed` with the response data on success; `scan_failed` with
`{"error": "<message>"}` when the scan raises; none when the scan is skipped as
not authenticated.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `new` | integer | Regular giveaways created |
| `updated` | integer | Regular giveaways updated |
| `wishlist_new` | integer | Wishlist giveaways created; absent when skipped |
| `wishlist_updated` | integer | Wishlist giveaways updated; absent when skipped |
| `dlc_new` | integer | DLC giveaways created; absent when skipped |
| `dlc_updated` | integer | DLC giveaways updated; absent when skipped |
| `pages_scanned` | integer | The page cap used for each of the three scans, not the number of pages read; `0` when skipped |
| `scan_time` | number | Seconds the scan took, two decimals; `0` when skipped |
| `skipped` | boolean | `true` when no `phpsessid` is stored |
| `reason` | string | `"not_authenticated"` when skipped; absent otherwise |

```json
{
  "new": 6,
  "updated": 42,
  "wishlist_new": 1,
  "wishlist_updated": 3,
  "dlc_new": 0,
  "dlc_updated": 8,
  "pages_scanned": 3,
  "scan_time": 12.37,
  "skipped": false
}
```

Skipped result:

```json
{
  "new": 0,
  "updated": 0,
  "pages_scanned": 0,
  "scan_time": 0,
  "skipped": true,
  "reason": "not_authenticated"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Scan failed: <message>` | An exception escapes the scan: the database fails, or the SteamGifts session is rejected while the client starts |

## POST /scheduler/scan/quick

Scans one page of regular giveaways and does not scan the wishlist or DLC
listings. Sends: one `GET /giveaways/search` and Steam lookups for games not
yet cached. Writes: the giveaways it creates or updates, game rows, and one activity log
row (level `warning`, event type `error`) when the SteamGifts results page
yields no giveaway and no "no results" marker. Events: none.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `new` | integer | Giveaways created |
| `updated` | integer | Giveaways updated |
| `pages_scanned` | integer | `1`; `0` when skipped |
| `scan_time` | number | Seconds the scan took, two decimals; `0` when skipped |
| `skipped` | boolean | `true` when no `phpsessid` is stored |
| `reason` | string | `"not_authenticated"` when skipped; absent otherwise. A skipped result also carries `new: 0` and `updated: 0` |

```json
{
  "new": 2,
  "updated": 48,
  "pages_scanned": 1,
  "scan_time": 1.84,
  "skipped": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Quick scan failed: <message>` | An exception escapes the scan: the database fails, or the SteamGifts session is rejected while the client starts |

## POST /scheduler/process

Enters the giveaways the auto-join engine selects, in one pass. It needs
`autojoin_enabled`; without it nothing is done. Sends: `GET https://www.steamgifts.com/`
for the points balance, `POST /ajax.php` (`do=entry_insert`) for each attempt,
and, with `safety_check_enabled`, `GET /giveaway/{code}/` when the stored safety
verdict is missing or older than 24 hours. Writes: the decision on
each evaluated giveaway, an entry with status `success` or `failed` for each
attempt, and one row of the activity log for the pass; the `win_check`
job is rescheduled when at least one giveaway was entered. Events:
`entry_success` (`giveaway_code`, `game_name`, `points_spent`) for each entered
giveaway; `entry_failed` (`giveaway_code`, `error`) for each attempt that
raised; `processing_completed` with the response data.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `eligible` | integer | Candidates the engine selected; `0` on a skipped result |
| `entered` | integer | Attempts that returned an entry: giveaways entered, and candidates that already hold an entry row |
| `failed` | integer | Attempts that did not enter: a rejection by SteamGifts, a safety rejection, a safety check that raised or an exception |
| `points_spent` | integer | Sum of the points of the entries made |
| `skipped` | boolean | `true` for the skipped results below |
| `reason` | string | Present only when skipped: `"not_authenticated"`, `"autojoin_disabled"`, `"invalid_autojoin_priorities"`, `"invalid_excluded_genres"`, `"invalid_included_genres"`, `"points_unavailable"` or `"points_below_start_threshold"` |
| `points_available` | integer | Balance read before entering. Present when the balance was read: on a `points_below_start_threshold` result and on every non-skipped result |
| `skipped_budget` | integer | Candidates skipped by the `autojoin_stop_at` floor. Non-skipped results only |
| `decisions` | object | Count of the evaluated giveaways by decision code (`eligible`, `entered`, `expired`, `hidden`, `unsafe`, `price_below_min`, `genre_excluded`, `genre_not_included`, `no_game_data`, `score_below_min`, `reviews_below_min`, `game_too_old`, `budget_floor`, `cycle_cap`, `points_accumulating`, and others the engine defines). Absent on `not_authenticated`, `autojoin_disabled` and `invalid_*` results. After an entry loop, it is recounted with the outcomes of the loop |
| `candidates` | integer | Number of giveaways evaluated. Same presence as `decisions` |
| `processing_time` | number | Seconds, two decimals. Present only when the entry loop ran (at least one candidate) |

```json
{
  "eligible": 3,
  "entered": 2,
  "failed": 1,
  "points_spent": 35,
  "points_available": 142,
  "skipped_budget": 0,
  "skipped": false,
  "decisions": {"entered": 2, "unsafe": 1, "expired": 14},
  "candidates": 17,
  "processing_time": 21.4
}
```

**Cases**

Keys by result:

| Result | Keys |
|---|---|
| Skipped, `not_authenticated`, `autojoin_disabled`, `invalid_*` | `eligible`, `entered`, `failed`, `points_spent`, `skipped`, `reason` |
| Skipped, `points_unavailable` | the above plus `decisions`, `candidates` |
| Skipped, `points_below_start_threshold` | the above plus `points_available`, `decisions`, `candidates` |
| No candidate | `eligible: 0`, `entered`, `failed`, `points_spent`, `points_available`, `skipped_budget`, `skipped: false`, `decisions`, `candidates` |
| Entry loop ran | the previous keys plus `processing_time` |

**Steps**

| Step | Effect |
|---|---|
| 1 | Reads the auto-join policy from the settings; an unreadable `autojoin_priorities`, `excluded_genres` or `included_genres` value enters nothing |
| 2 | Reads the points balance (`GET https://www.steamgifts.com/` for the header); when it cannot be read, nothing is entered |
| 3 | Evaluates every active, unentered giveaway and stores the decision on it, even when nothing will be entered |
| 4 | When the balance is below `autojoin_start_at`, stops |
| 5 | Walks the candidates in entry order; a candidate is skipped when `max_entries_per_cycle` attempts were made, or when entering would take the balance below `autojoin_stop_at`; between two attempts it waits a random time between `entry_delay_min` and `entry_delay_max` seconds (`5` and `15` when `0`) |
| 6 | For each attempt it sends `POST /ajax.php` (`do=entry_insert`) and records an entry with status `success` or `failed`; with `safety_check_enabled`, it first reads the stored safety verdict, or fetches `GET /giveaway/{code}/` when the verdict is missing or older than 24 hours; an unsafe giveaway is hidden (on SteamGifts with `POST /ajax.php` when `auto_hide_unsafe` is set) and not entered; a borderline one is skipped and left visible |
| 7 | When at least one giveaway was entered, reschedules the `win_check` job; a summary row is written to the activity log (`entry` event) |

`processing_completed` is sent also for the early stops of steps 1, 2 and 4; it
is not sent when the result is skipped with `not_authenticated` or
`autojoin_disabled`.

A candidate that already holds an entry row of any status (for example the
failed entry of an earlier pass) is not sent to SteamGifts: it counts in
`entered`, adds that row's `points_spent` (`0` for a failed row) and sends
`entry_success`.

The pass writes one activity log row: an error row for the stop of step 1 or
step 2, an `entry` row for the stop of step 4, an `entry` row when there is no
candidate, and the summary `entry` row when the entry loop ran. An attempt that
raised writes one error row as well.

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Processing failed: <message>` | An exception escapes the processing: the database fails, or the SteamGifts session is rejected while the client starts |

## POST /scheduler/sync-wins

Reads page 1 of the SteamGifts won page and records the wins: a won giveaway
already stored and not yet marked is marked won with its `won_at`, and a won
giveaway not stored is created, with `price` `0`, as entered and won. A page that
cannot be fetched ends the request with an error after the wins read before it
are committed. Sends: `GET /giveaways/won`, and no Steam request. Writes: the
giveaways marked or created as won. Events: none.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `new_wins` | integer | Wins newly recorded; `0` when skipped |
| `skipped` | boolean | `true` when no `phpsessid` is stored |
| `reason` | string | `"not_authenticated"` when skipped; absent otherwise |

```json
{
  "new_wins": 1,
  "skipped": false
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `detail` text: `Win sync failed: <message>` | The won page cannot be fetched (a transport error or a status other than `200`), or any other exception escapes |

## POST /scheduler/enter/{giveaway_code}

Enters one giveaway by its code, with entry type `manual`; the giveaway must
already be stored. No safety check, points, budget or `autojoin_enabled` check
applies, and when an entry already exists for the giveaway, whatever its status,
no request is sent and that entry's `points_spent` is returned with
`success: true`. Sends: one `POST https://www.steamgifts.com/ajax.php`
(`do=entry_insert`, with the XSRF token). Writes: an entry with status `success`
and the giveaway's `price` as `points_spent`, with the giveaway marked as
entered, or an entry with status `failed` and `points_spent` `0`. Events: none.

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `giveaway_code` | string | SteamGifts giveaway code, for example `AbCd1` |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `success` | boolean | `true` |
| `points_spent` | integer | Points of the entry |
| `error` | null | Always `null` |

```json
{
  "success": true,
  "points_spent": 15,
  "error": null
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `Not authenticated` | No `phpsessid` is stored |
| 400 | `detail` text: `Entry failed` | The giveaway code is not stored, SteamGifts rejected the entry (for example not enough points), or the request to SteamGifts failed |
| 400 | `detail` text: `<exception text>` | Another exception was raised while entering |
| 401 | `error` object, code `SG_004` | SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | The request to SteamGifts fails in transport (connection, timeout, read error) after the retries |
| 500 | `error` object, code `SYS_001` | A non-application exception is raised before the entry is attempted, such as a database failure while opening the context; message `An unexpected error occurred`, `details.type` is the exception class |
