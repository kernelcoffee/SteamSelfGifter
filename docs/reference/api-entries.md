# Entries API

Read the history of giveaway entries (manual, automatic, wishlist and DLC
attempts, successful or not), their totals and the points they cost.

Paths are relative to the base URL `/api/v1`. The response envelope and the
error shapes are described in the [API reference](api.md).

| Operation | Summary |
|---|---|
| [`GET /entries/`](#get-entries) | Filtered, paginated entries, each with a summary of its giveaway |
| [`GET /entries/failed`](#get-entriesfailed) | Most recent failed entries |
| [`GET /entries/giveaway/{giveaway_id}`](#get-entriesgiveawaygiveaway_id) | The entry made for one giveaway |
| [`GET /entries/history`](#get-entrieshistory) | Most recent entries, each with game name and giveaway code |
| [`GET /entries/points/total`](#get-entriespointstotal) | Points spent on all entries and on successful ones |
| [`GET /entries/recent`](#get-entriesrecent) | Most recent entries |
| [`GET /entries/stats`](#get-entriesstats) | Entry counts, points and success rate |
| [`GET /entries/successful`](#get-entriessuccessful) | Most recent successful entries |
| [`GET /entries/{entry_id}`](#get-entriesentry_id) | One entry |

Every route here reads the database and sends no request to the Steam store
API. When a `phpsessid` is stored in the settings, each route first fetches the
SteamGifts home page to read the XSRF token, before the handler runs; with no
stored `phpsessid` nothing is sent.

The routes return entries in three forms, named below by their `data` item:

| Form | Fields of an item |
|---|---|
| Entry | The seven fields of the [Entry object](#entry-object), with no giveaway |
| Entry with giveaway summary | The [Entry object](#entry-object) fields plus a `giveaway` object ([Giveaway summary object](#giveaway-summary-object)) |
| History item | `entry` (an [Entry](#entry-object)), `game_name`, `game_id`, `giveaway_code` |

## GET /entries/

Returns one page of entries, newest first by the time the record was
created, each with a summary of its giveaway read in the same query. The
filters combine with AND. Sends: one request to SteamGifts when a PHPSESSID is
stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `status` | string | none | one of `success`, `failed`, `pending` | Only entries with this status |
| `entry_type` | string | none | one of `manual`, `auto`, `wishlist`, `dlc` | Only entries of this type |
| `giveaway_id` | integer | none | | Only entries for this giveaway |
| `from_date` | date | none | `YYYY-MM-DD` | Only entries created on or after this date |
| `to_date` | date | none | `YYYY-MM-DD` | Only entries created on or before this date |
| `limit` | integer | `50` | 1 to 200 | Page size |
| `offset` | integer | `0` | at least 0 | Rows to skip |

**Response**

`200`

Each item of `entries` is an entry with a `giveaway` [Giveaway summary
object](#giveaway-summary-object). The `giveaway` key is absent when no
giveaway row matches the entry's `giveaway_id`.

| Field | Type | Description |
|---|---|---|
| `entries` | array of [Entry](#entry-object) plus `giveaway` | The page |
| `count` | integer | Total number of entries that match the filters, not the page size |
| `limit` | integer | The `limit` used |
| `offset` | integer | The `offset` used |

```json
{
  "entries": [
    {
      "giveaway_id": 123,
      "points_spent": 50,
      "entry_type": "auto",
      "status": "success",
      "error_message": null,
      "id": 456,
      "entered_at": "2026-03-14T11:00:00",
      "giveaway": {
        "id": 123,
        "code": "AbCd1",
        "url": "https://www.steamgifts.com/giveaway/AbCd1/portal-2",
        "game_name": "Portal 2",
        "game_id": 620,
        "price": 50,
        "copies": 1,
        "end_time": "2026-03-15T18:00:00Z"
      }
    }
  ],
  "count": 137,
  "limit": 50,
  "offset": 0
}
```

**Filters**

`from_date` and `to_date` are calendar dates (`YYYY-MM-DD`) compared with the
record creation time (`created_at`), not with `entered_at`. Both bounds are
inclusive of the whole day: `from_date` keeps entries created at or after
`00:00:00` of that date, and `to_date` keeps entries created before `00:00:00`
of the next day. The times are naive UTC. A `to_date` earlier than
`from_date` returns no entries. A `giveaway_id` of `0` is treated as no
filter.

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/failed

Returns the most recent entries whose status is `failed`, newest first by
creation time, at most `limit`. Items are entries without giveaway; they
carry `error_message`. Sends: one request to SteamGifts when a PHPSESSID is
stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `50` | 1 to 200 | Maximum number of entries |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `entries` | array of [Entry](#entry-object) | Failed entries |
| `count` | integer | Length of `entries` |

```json
{
  "entries": [
    {
      "giveaway_id": 124,
      "points_spent": 0,
      "entry_type": "auto",
      "status": "failed",
      "error_message": "Insufficient points",
      "id": 457,
      "entered_at": "2026-03-14T11:05:00"
    }
  ],
  "count": 1
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/giveaway/{giveaway_id}

Returns the entry recorded for one giveaway, without giveaway summary:
`entries` holds that entry, or is empty when none exists. Sends: one request
to SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `giveaway_id` | integer | Giveaway ID (the database ID, not the giveaway code) |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `entries` | array of [Entry](#entry-object) | Zero or one entry |
| `count` | integer | Length of `entries` |
| `giveaway_id` | integer | The `giveaway_id` of the request |

```json
{
  "entries": [
    {
      "giveaway_id": 123,
      "points_spent": 50,
      "entry_type": "manual",
      "status": "success",
      "error_message": null,
      "id": 456,
      "entered_at": "2026-03-14T11:00:00"
    }
  ],
  "count": 1,
  "giveaway_id": 123
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 500 | `error` object, code `SYS_001` | Two entries exist for the giveaway (the lookup expects at most one); `error.message` is `An unexpected error occurred` and `error.details.type` is `MultipleResultsFound` |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/history

Returns the most recent entries, newest first by creation time, each paired
with the name, App ID and code of its giveaway. The page is read first and
the giveaways are looked up after it: an entry whose giveaway row is missing
is left out, so `count` can be lower than `limit`. Sends: one request to
SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `20` | 1 to 100 | Number of entries read |

**Response**

`200`

Each item of `entries` is a history item.

| Field | Type | Description |
|---|---|---|
| `entries` | array of object | History items |
| `entries[].entry` | [Entry](#entry-object) | The entry, without giveaway |
| `entries[].game_name` | string | Name of the game of the giveaway |
| `entries[].game_id` | integer or null | Steam App ID of the game |
| `entries[].giveaway_code` | string | Giveaway code |
| `count` | integer | Length of `entries` |

```json
{
  "entries": [
    {
      "entry": {
        "giveaway_id": 123,
        "points_spent": 50,
        "entry_type": "manual",
        "status": "success",
        "error_message": null,
        "id": 456,
        "entered_at": "2026-03-14T11:00:00"
      },
      "game_name": "Portal 2",
      "game_id": 620,
      "giveaway_code": "AbCd1"
    }
  ],
  "count": 1
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/points/total

Returns the sum of `points_spent` over all entries, whatever their status,
and over the entries with status `success`; each is 0 when there is no
matching entry. Sends: one request to SteamGifts when a PHPSESSID is stored
(it reads the XSRF token).

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total_points_spent` | integer | Points over all entries, failed and pending included |
| `successful_points_spent` | integer | Points over entries with status `success` |

```json
{
  "total_points_spent": 4250,
  "successful_points_spent": 4100
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/recent

Returns the most recent entries, newest first by creation time, at most
`limit`, whatever their status. Items are entries without giveaway. Sends: one
request to SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `10` | 1 to 50 | Maximum number of entries |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `entries` | array of [Entry](#entry-object) | Recent entries |
| `count` | integer | Length of `entries` |

```json
{
  "entries": [
    {
      "giveaway_id": 123,
      "points_spent": 50,
      "entry_type": "manual",
      "status": "success",
      "error_message": null,
      "id": 456,
      "entered_at": "2026-03-14T11:00:00"
    }
  ],
  "count": 1
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/stats

Returns totals over all entries. Sends: one request to SteamGifts when a
PHPSESSID is stored (it reads the XSRF token).

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `total` | integer | Number of entries |
| `successful` | integer | Entries with status `success` |
| `failed` | integer | Entries with status `failed` |
| `total_points_spent` | integer | Points over all entries |
| `manual_entries` | integer | Entries of type `manual` |
| `auto_entries` | integer | Entries of type `auto` |
| `wishlist_entries` | integer | Entries of type `wishlist` |
| `success_rate` | number | `successful` divided by `total`, as a percentage from 0 to 100; 0 when there is no entry |

Entries of type `dlc` count in `total` and `total_points_spent` and in none of
the three type counts. Entries with status `pending` count in `total` and
`total_points_spent` and in neither `successful` nor `failed`.

```json
{
  "total": 100,
  "successful": 85,
  "failed": 15,
  "total_points_spent": 4250,
  "manual_entries": 25,
  "auto_entries": 60,
  "wishlist_entries": 15,
  "success_rate": 85.0
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/successful

Returns the most recent entries whose status is `success`, newest first by
creation time, at most `limit`. Items are entries without giveaway. Sends: one
request to SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `50` | 1 to 200 | Maximum number of entries |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `entries` | array of [Entry](#entry-object) | Successful entries |
| `count` | integer | Length of `entries` |

```json
{
  "entries": [
    {
      "giveaway_id": 123,
      "points_spent": 50,
      "entry_type": "manual",
      "status": "success",
      "error_message": null,
      "id": 456,
      "entered_at": "2026-03-14T11:00:00"
    }
  ],
  "count": 1
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## GET /entries/{entry_id}

Returns one entry by its record ID, without giveaway. Sends: one request to
SteamGifts when a PHPSESSID is stored (it reads the XSRF token).

**Path parameters**

| Name | Type | Description |
|---|---|---|
| `entry_id` | integer | Entry record ID |

**Response**

`200`

`data` is one [Entry](#entry-object).

```json
{
  "giveaway_id": 123,
  "points_spent": 50,
  "entry_type": "manual",
  "status": "success",
  "error_message": null,
  "id": 456,
  "entered_at": "2026-03-14T11:00:00"
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 401 | `error` object, code `SG_004` | A PHPSESSID is stored and SteamGifts answers the home page request with a status other than 200, or the page holds no XSRF token (the session is rejected); the `session_invalid` WebSocket event is sent as well |
| 404 | `detail` text: `Entry with ID {entry_id} not found` | No entry has this record ID |
| 502 | `error` object, code `SG_002` | A PHPSESSID is stored and the request to SteamGifts fails in transport (connection, timeout, read error) after the retries |

## Entry object

One attempt to enter a giveaway, returned by every operation of this family
except `GET /entries/points/total` and `GET /entries/stats`;
`GET /entries/history` nests it as `entry`.

The fields are listed in the order they appear in the JSON. The API does not
return `created_at` and `updated_at`. `entered_at` is UTC, ISO 8601, no `Z`.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `giveaway_id` | integer | No | Database ID of the giveaway entered |
| `points_spent` | integer | No | Points the entry cost |
| `entry_type` | string | No | One of `manual`, `auto`, `wishlist`, `dlc` |
| `status` | string | No | One of `success`, `failed`, `pending` |
| `error_message` | string | Yes | Why the attempt failed; null when it did not |
| `id` | integer | No | Entry record ID |
| `entered_at` | string (datetime) | No | When the attempt was made, for example `2026-03-14T11:00:00`; fractional seconds appear when stored |

## Giveaway summary object

The `giveaway` object of each entry returned by `GET /entries/`. It is not the
[Giveaway](api-giveaways.md#giveaway-object) object and holds these keys only.
`end_time` is UTC, ISO 8601, trailing `Z`.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `id` | integer | No | Giveaway ID |
| `code` | string | No | Giveaway code |
| `url` | string | No | Giveaway URL |
| `game_name` | string | No | Game name |
| `game_id` | integer | Yes | Steam App ID |
| `price` | integer | No | Cost in points |
| `copies` | integer | No | Number of copies |
| `end_time` | string (datetime) | Yes | End of the giveaway |
