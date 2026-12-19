# Settings API

Reads and writes the single application settings row, manages the SteamGifts
credentials, and tests the session and the configuration.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

| Operation | Summary |
|---|---|
| [`GET /settings`](#get-settings) | Return the settings |
| [`PUT /settings`](#put-settings) | Update any subset of the settings |
| [`DELETE /settings/credentials`](#delete-settingscredentials) | Clear the PHPSESSID and XSRF token and restore the default user agent |
| [`POST /settings/credentials`](#post-settingscredentials) | Store a PHPSESSID and optionally a user agent |
| [`POST /settings/reset`](#post-settingsreset) | Restore the defaults of the configuration, keeping credentials |
| [`POST /settings/test-session`](#post-settingstest-session) | Test the stored PHPSESSID against SteamGifts |
| [`POST /settings/validate`](#post-settingsvalidate) | Check the stored configuration for errors and warnings |

Secrets in responses: `GET /settings`, `PUT /settings`,
`POST /settings/credentials` and `POST /settings/reset` return the
[Settings](#settings-object) object with `phpsessid` and `xsrf_token` in
full, unmasked, as stored, or `null` when unset. No other route of this
family returns either value.

## GET /settings

Returns the settings row. Reads the database only.

**Response**

`200`

The [Settings](#settings-object) object.

```json
{
  "autojoin_min_price": 10,
  "autojoin_min_score": 7,
  "autojoin_min_reviews": 1000,
  "autojoin_max_game_age": null,
  "excluded_genres": ["Sports", "Racing"],
  "included_genres": [],
  "autojoin_priorities": [
    { "type": "wishlist" },
    { "type": "ending_soon", "threshold_minutes": 60 }
  ],
  "phpsessid": "<PHPSESSID>",
  "user_agent": "Mozilla/5.0 (X11; Linux x86_64; rv:82.0) Gecko/20100101 Firefox/82.0",
  "xsrf_token": "<XSRF_TOKEN>",
  "safety_check_enabled": true,
  "auto_hide_unsafe": true,
  "autojoin_enabled": true,
  "autojoin_start_at": 350,
  "autojoin_stop_at": 200,
  "scan_interval_minutes": 30,
  "max_entries_per_cycle": 10,
  "automation_enabled": true,
  "max_scan_pages": 3,
  "entry_delay_min": 8,
  "entry_delay_max": 12,
  "log_retention_days": 30,
  "id": 1,
  "last_synced_at": null,
  "created_at": "2026-11-02T18:04:51.220318",
  "updated_at": "2026-12-18T21:12:40.907115"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 500 | `error` object, code `CONFIG_002` | A stored `autojoin_priorities`, `excluded_genres` or `included_genres` value cannot be parsed (only a manual database edit can cause it); the message names the column and the parse error and points to `PUT /settings` and `POST /settings/reset` as the repair |

## PUT /settings

Writes the fields present in the body to the settings row and returns the
whole row. A field that is absent is left unchanged. Writes: the settings row;
the `automation_cycle` job is rescheduled when the body contains
`scan_interval_minutes` (see **Rescheduling**).

**Request body**

All fields are optional.

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `phpsessid` | string or null | none | | SteamGifts session cookie; stored as given, not stripped |
| `user_agent` | string or null | none | | User agent for SteamGifts requests |
| `xsrf_token` | string or null | none | | Anti-CSRF token |
| `safety_check_enabled` | boolean or null | none | | |
| `auto_hide_unsafe` | boolean or null | none | | |
| `autojoin_enabled` | boolean or null | none | | |
| `autojoin_start_at` | integer or null | none | at least 0 | |
| `autojoin_stop_at` | integer or null | none | at least 0 | |
| `autojoin_min_price` | integer or null | none | at least 0 | |
| `autojoin_min_score` | integer or null | none | 0 to 10 | `null` turns the filter off |
| `autojoin_min_reviews` | integer or null | none | at least 0 | `null` turns the filter off |
| `autojoin_max_game_age` | integer or null | none | at least 1 | `null` removes the limit |
| `excluded_genres` | array of string or null | none | see [Settings object](#settings-object) | `[]` clears the list |
| `included_genres` | array of string or null | none | see [Settings object](#settings-object) | `[]` clears the list |
| `autojoin_priorities` | array of object or null | none | see [Settings object](#settings-object) | `[]` means no priorities |
| `scan_interval_minutes` | integer or null | none | at least 1 | |
| `max_entries_per_cycle` | integer or null | none | at least 1 | |
| `automation_enabled` | boolean or null | none | | |
| `max_scan_pages` | integer or null | none | at least 1 | |
| `entry_delay_min` | integer or null | none | at least 0 | |
| `entry_delay_max` | integer or null | none | at least 0 | |
| `log_retention_days` | integer or null | none | at least 0 | |

```json
{
  "autojoin_enabled": true,
  "autojoin_min_price": 50,
  "autojoin_min_reviews": null,
  "scan_interval_minutes": 45,
  "included_genres": ["RPG", "Strategy"],
  "autojoin_priorities": [
    { "type": "dlc" },
    { "type": "ending_soon", "threshold_minutes": 90 }
  ]
}
```

**Response**

`200`

The [Settings](#settings-object) object after the update, as in
[`GET /settings`](#get-settings).

**Null values**

A field sent as explicit `null`:

| Field | Effect of `null` |
|---|---|
| `phpsessid`, `xsrf_token`, `autojoin_min_score`, `autojoin_min_reviews`, `autojoin_max_game_age` | Stored as null (filter off or credential cleared) |
| `autojoin_priorities` | Treated as absent: unchanged |
| every other field | Rejected with 400 `<field> cannot be null` |

**Rescheduling**

When the body contains `scan_interval_minutes`, the scheduler is running and
the `automation_cycle` job exists, that job is rescheduled to an interval of
the stored `scan_interval_minutes` minutes (30 if it is `0` or null), without
waiting for a restart. Other fields have no side effect.

The job is rescheduled after the write and before the response is validated.
When the answer is the `400` raised by that validation, the write is rolled
back and the job keeps the new interval until the next reschedule or scheduler
start.

**Errors**

| Status | Body | When |
|---|---|---|
| 400 | `detail` text: `No fields provided for update` | The body has no field, or only `autojoin_priorities: null` |
| 400 | `detail` text: `<field> cannot be null` | An explicit `null` for a field that does not accept it |
| 400 | `detail` text: `entry_delay_min must be <= entry_delay_max` | The resulting minimum delay exceeds the maximum; the value not in the body is taken from the stored row |
| 400 | `detail` text: `<validation message>` | The resulting row fails the Settings schema, for example `autojoin_stop_at` greater than `autojoin_start_at`; the detail is the multi-line pydantic error text, which contains `autojoin_stop_at must be <= autojoin_start_at`; the write is rolled back |
| 422 | Validation errors | A genre list or priority list breaks the rules in the [Settings object](#settings-object) section, or a field is out of its bounds |
| 500 | `error` object, code `CONFIG_002` | A stored policy column cannot be parsed and the body does not replace it; nothing is written |

## DELETE /settings/credentials

Sets `phpsessid` and `xsrf_token` to null and `user_agent` to the default
`Mozilla/5.0 (X11; Fedora; Linux x86_64; rv:82.0) Gecko/20100101 Firefox/82.0`.
Other settings are not touched. Writes: the settings row.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `message` | string | `Credentials cleared successfully` |

```json
{ "message": "Credentials cleared successfully" }
```

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /settings/credentials

Stores the PHPSESSID, stripped of surrounding whitespace, and replaces
`user_agent` when one is given and not empty. `xsrf_token` is not changed.
Writes: the settings row. The session is not verified (see
[`POST /settings/test-session`](#post-settingstest-session)).

**Request body**

| Field | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `phpsessid` | string | required | at least 1 character, not blank after stripping | SteamGifts session cookie |
| `user_agent` | string or null | none | | Kept unchanged when null or empty |

```json
{
  "phpsessid": "<PHPSESSID>",
  "user_agent": "Mozilla/5.0 (X11; Linux x86_64; rv:82.0) Gecko/20100101 Firefox/82.0"
}
```

**Response**

`200`

The [Settings](#settings-object) object after the update, as in
[`GET /settings`](#get-settings).

**Errors**

| Status | Body | When |
|---|---|---|
| 422 | Validation errors | `phpsessid` is empty or only whitespace (`phpsessid cannot be empty`) |
| 500 | `error` object, code `CONFIG_002` | A stored policy column cannot be parsed; nothing is written |

## POST /settings/reset

Writes the defaults listed under **Defaults** and returns the whole row.
`phpsessid`, `user_agent` and `xsrf_token` are written back unchanged. Writes:
the settings row.

**Response**

`200`

The [Settings](#settings-object) object after the reset, as in
[`GET /settings`](#get-settings).

**Defaults**

| Field | Value after reset |
|---|---|
| `autojoin_enabled` | `false` |
| `autojoin_start_at` | `350` |
| `autojoin_stop_at` | `200` |
| `autojoin_min_price` | `10` |
| `autojoin_min_score` | `7` |
| `autojoin_min_reviews` | `1000` |
| `excluded_genres` | `[]` |
| `included_genres` | `[]` |
| `autojoin_priorities` | `[{"type": "wishlist"}]` |
| `scan_interval_minutes` | `30` |
| `max_entries_per_cycle` | `10` |
| `automation_enabled` | `false` |
| `max_scan_pages` | `3` |
| `entry_delay_min` | `8` |
| `entry_delay_max` | `12` |

`safety_check_enabled`, `auto_hide_unsafe`, `autojoin_max_game_age` and
`log_retention_days` keep their current values. The `automation_cycle` job is
not rescheduled.

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /settings/test-session

Tests the stored PHPSESSID by loading the SteamGifts home page with it.
Sends: when a PHPSESSID is stored, one request to SteamGifts (the home page,
for the user), preceded by a second home page request for the XSRF token when
none is stored. Writes: the new XSRF token to the settings row when SteamGifts
returns one different from the stored one.

**Response**

`200`

The answer is always a `200`; a failed test is reported in the body and sends
no `session_invalid` WebSocket event.

| Field | Type | Description |
|---|---|---|
| `valid` | boolean | The session is accepted by SteamGifts |
| `username` | string | SteamGifts username; present only when `valid` is true |
| `points` | integer | Current SteamGifts points; present only when `valid` is true |
| `error` | string | Reason; present only when `valid` is false |

Valid session:

```json
{ "valid": true, "username": "gifter42", "points": 312 }
```

No PHPSESSID stored (no request is sent):

```json
{ "valid": false, "error": "PHPSESSID not configured" }
```

Invalid or expired session:

```json
{ "valid": false, "error": "Could not find points - session expired or invalid" }
```

The `error` text is the message of the failure: the text of an
authentication error (for example
`Failed to fetch user info: 403` or
`Could not extract XSRF token - session expired or invalid`),
`SteamGifts error: <message>` for another SteamGifts error, or
`Connection error: <message>` for any other exception.

**Errors**

None beyond the common errors in [api.md](api.md).

## POST /settings/validate

Checks the stored settings and returns the problems found. Reads the database
only.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `is_valid` | boolean | `true` when `errors` is empty |
| `errors` | array of string | Blocking problems |
| `warnings` | array of string | Non-blocking problems |

```json
{
  "is_valid": false,
  "errors": [
    "SteamGifts PHPSESSID not configured",
    "Cannot enable automation without PHPSESSID"
  ],
  "warnings": []
}
```

**Checks**

| Check | Result when it fails |
|---|---|
| No `phpsessid` stored | error `SteamGifts PHPSESSID not configured` |
| `autojoin_enabled` and a policy column (`autojoin_priorities`, `excluded_genres`, `included_genres`) cannot be parsed | one error per column, with the parse message |
| `autojoin_enabled` and `autojoin_min_price` is null | warning `autojoin_min_price not set, will use 0` |
| `automation_enabled` and no `phpsessid` stored | error `Cannot enable automation without PHPSESSID` |
| `entry_delay_min` and `entry_delay_max` both non-zero and minimum above maximum | error `entry_delay_min (<n>) > entry_delay_max (<n>)` |

**Errors**

None beyond the common errors in [api.md](api.md).

## Settings object

The settings row, returned by `GET /settings`, `PUT /settings`,
`POST /settings/credentials` and `POST /settings/reset`.

The Writable column marks the fields `PUT /settings` accepts. Datetimes are
UTC, ISO 8601, no `Z`.

| Field | Type | Nullable | Default | Writable | Description |
|---|---|---|---|---|---|
| `autojoin_min_price` | integer | No | `10` | Yes | Minimum giveaway price in points; at least 0 |
| `autojoin_min_score` | integer | Yes | `7` | Yes | Minimum Steam review score, 0 to 10; `null` turns the filter off, `0` still needs cached game data |
| `autojoin_min_reviews` | integer | Yes | `1000` | Yes | Minimum number of reviews, at least 0; `null` turns the filter off, `0` still needs cached game data |
| `autojoin_max_game_age` | integer | Yes | `null` | Yes | Maximum game age in years, at least 1; `null` is no limit |
| `excluded_genres` | array of string | No | `[]` | Yes | Genre names that auto-join skips; see the rules below |
| `included_genres` | array of string | No | `[]` | Yes | Genre names of which the cached game must carry at least one; `[]` is any genre; see the rules below |
| `autojoin_priorities` | array of object | No | `[{"type": "wishlist"}]` | Yes | Ordered auto-join priority list; see the rules below |
| `phpsessid` | string | Yes | `null` | Yes | SteamGifts session cookie, returned in full |
| `user_agent` | string | No | `Mozilla/5.0 (X11; Fedora; Linux x86_64; rv:82.0) Gecko/20100101 Firefox/82.0` | Yes | User agent for SteamGifts requests |
| `xsrf_token` | string | Yes | `null` | Yes | Anti-CSRF token, returned in full |
| `safety_check_enabled` | boolean | No | `true` | Yes | Check giveaways for traps before auto-entering |
| `auto_hide_unsafe` | boolean | No | `true` | Yes | Hide unsafe giveaways on SteamGifts automatically |
| `autojoin_enabled` | boolean | No | `false` | Yes | Enter giveaways automatically |
| `autojoin_start_at` | integer | No | `350` | Yes | Start entering when points >= this value; at least 0 |
| `autojoin_stop_at` | integer | No | `200` | Yes | Stop entering when points <= this value; at least 0, and not above `autojoin_start_at` |
| `scan_interval_minutes` | integer | No | `30` | Yes | Minutes between scans; at least 1 |
| `max_entries_per_cycle` | integer | No | `10` | Yes | Cap on entry attempts per cycle; at least 1 |
| `automation_enabled` | boolean | No | `false` | Yes | Master switch for automation |
| `max_scan_pages` | integer | No | `3` | Yes | Maximum SteamGifts pages scanned per cycle; at least 1 |
| `entry_delay_min` | integer | No | `8` | Yes | Minimum delay between entries in seconds; at least 0, and not above `entry_delay_max` |
| `entry_delay_max` | integer | No | `12` | Yes | Maximum delay between entries in seconds; at least 0 |
| `log_retention_days` | integer | No | `30` | Yes | Activity logs older than this many days are pruned, `0` keeps them forever; at least 0 |
| `id` | integer | No | `1` | No | Always `1` |
| `last_synced_at` | string (datetime) | Yes | `null` | No | Last sync with SteamGifts; always `null` |
| `created_at` | string (datetime) | No | | No | When the row was created |
| `updated_at` | string (datetime) | No | | No | When the row was last modified |

**Genre lists.** `excluded_genres` and `included_genres` are normalised by
the first six rules in this order, then the rest apply when auto-join filters
a giveaway.

| Rule | Effect |
|---|---|
| Item type | Each item must be a string |
| Whitespace | Items are stripped of surrounding whitespace |
| Empty items | Dropped |
| Length | An item longer than 64 characters is rejected |
| Duplicates | Removed, keeping the first spelling; names are compared without regard to the case of ASCII letters only (`RPG` equals `rpg`; `É` and `é` are different names) |
| Count | More than 50 remaining items are rejected |
| Excluded list | A giveaway whose cached game carries any excluded genre is skipped; unknown genres pass |
| Included list | With a non-empty included list the cached game must carry at least one included genre; a game with no cached genres fails it |
| Matching | Genre names are compared without regard to the case of ASCII letters only |
| Genre on both lists | Skipped |
| Priority items | Wishlist and DLC priority items skip both lists |

**Priority list.** `autojoin_priorities` holds at most 3 items, each of a
distinct `type`; giveaways that match an item are entered in list order, the
rest afterwards by price. Unknown keys are rejected. The item shapes:

| `type` | Other keys | Matches | Filters |
|---|---|---|---|
| `wishlist` | none | Giveaways of games on the Steam wishlist | Skipped |
| `dlc` | none | DLC for owned games, from the DLC listing | Skipped |
| `ending_soon` | `threshold_minutes`: integer, required, 5 to 10080 | Giveaways with at most that many minutes left, soonest first | Applied |

```json
[
  { "type": "wishlist" },
  { "type": "ending_soon", "threshold_minutes": 60 }
]
```
