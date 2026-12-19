# System API

Health checks, application information and the activity log.

Paths are relative to the base URL `/api/v1`, except `GET /` and
`GET /health`, which are served outside it. The response envelope and the
error shapes are described in the [API reference](api.md). Datetimes of this
file are UTC, ISO 8601, no `Z` suffix.

| Operation | Summary |
|---|---|
| [`GET /`](#get-) | Application name, version and status (outside the base URL) |
| [`GET /health`](#get-health) | Liveness check (outside the base URL) |
| [`GET /system/health`](#get-systemhealth) | Health status inside the response envelope |
| [`GET /system/info`](#get-systeminfo) | Application name, version, debug flag and database URL |
| [`GET /system/logs`](#get-systemlogs) | Page of activity logs, filtered |
| [`DELETE /system/logs`](#delete-systemlogs) | Delete every activity log |
| [`GET /system/logs/export`](#get-systemlogsexport) | Download all activity logs as JSON or CSV |

## GET /

Returns the application identity from the backend configuration. The path is
not under the base URL `/api/v1` and the body is not wrapped in the response
envelope. It sends no request and writes nothing.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `app` | string | `app_name` of the configuration; default `"SteamSelfGifter"` |
| `version` | string | `version` of the configuration; `"2.2.0"` by default |
| `status` | string | Always `"running"` |
| `environment` | string | `"development"` (default) or `"production"`, from the `ENVIRONMENT` environment variable |
| `docs` | string | Always `"/docs"` |

```json
{
  "app": "SteamSelfGifter",
  "version": "2.2.0",
  "status": "running",
  "environment": "production",
  "docs": "/docs"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /health

Returns a fixed body when the process answers. The path is not under the base
URL `/api/v1` and the body is not wrapped in the response envelope. It checks
nothing else: not the database, the scheduler nor SteamGifts.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `status` | string | Always `"ok"` |

```json
{
  "status": "ok"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /system/health

Returns a health status whose values are fixed values except `timestamp`; the
route checks nothing (not the database, the scheduler nor SteamGifts).

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `status` | string | Always `"healthy"` |
| `timestamp` | string (datetime) | Current time, with microseconds |
| `version` | string | Always `"0.1.0"`; it is not the configuration `version` that `GET /` returns |

```json
{
  "status": "healthy",
  "timestamp": "2026-12-19T14:02:11.482913",
  "version": "0.1.0"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /system/info

Returns application information. `app_name` and `version` are fixed values;
`debug_mode` and `database_url` come from the backend configuration.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `app_name` | string | Always `"SteamSelfGifter"` |
| `version` | string | Always `"0.1.0"`; it is not the configuration `version` that `GET /` returns |
| `debug_mode` | boolean | The `debug` setting of the configuration; `true` by default |
| `database_url` | string | The `database_url` of the configuration as it is, with its file path: `sqlite+aiosqlite:////config/steamselfgifter.db` when the directory `/config` exists, `sqlite+aiosqlite:///./data/steamselfgifter.db` otherwise |

```json
{
  "app_name": "SteamSelfGifter",
  "version": "0.1.0",
  "debug_mode": true,
  "database_url": "sqlite+aiosqlite:////config/steamselfgifter.db"
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /system/logs

Returns one page of the activity log, newest first (`created_at` descending).
All filters combine with AND. It reads the database only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `limit` | integer | `50` | 1 to 500 | Rows per page |
| `offset` | integer | `0` | at least 0 | Rows to skip |
| `level` | string | none | | Exact, case-sensitive match on the level: `info`, `warning` or `error`. An empty value (`level=`) applies no filter; any other value that is not a stored level matches no row and is not an error |
| `event_type` | string | none | | Exact, case-sensitive match on the event type, for example `scan`, `entry`, `error`, `config`, `scheduler`, `win`. An empty value (`event_type=`) applies no filter; any other value that is not a stored event type matches no row |
| `search` | string | none | | Case-insensitive substring match on `message` |
| `from_date` | date | none | `YYYY-MM-DD` | Logs created on or after 00:00 of this day, UTC |
| `to_date` | date | none | `YYYY-MM-DD` | Logs created before 00:00 of the day after this date, so the whole day is included |

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `logs` | array of object | The page, possibly empty |
| `logs[].id` | integer | Log id |
| `logs[].level` | string | `info`, `warning` or `error` |
| `logs[].event_type` | string | Event category |
| `logs[].message` | string | Log message |
| `logs[].created_at` | string (datetime) or null | Creation time |
| `count` | integer | Number of rows matching the filters, not the size of the page |
| `limit` | integer | The `limit` used |
| `offset` | integer | The `offset` used |

The `details` column of a log is not part of this response; it is in
[`GET /system/logs/export`](#get-systemlogsexport).

```json
{
  "logs": [
    {
      "id": 412,
      "level": "info",
      "event_type": "scan",
      "message": "Scan complete: 6 new, 42 updated",
      "created_at": "2026-12-19T13:30:12.481203"
    }
  ],
  "count": 412,
  "limit": 50,
  "offset": 0
}
```

**Errors**

| Status | Body | When |
|---|---|---|
| 422 | Validation errors | `from_date` or `to_date` is not a date |

## DELETE /system/logs

Deletes every activity log, whatever its level, event type or age; the deletion
cannot be limited by a filter and is not undone. Other tables are not touched.
Writes: deletes every row of the activity log table and commits. Events: none.

**Response**

`200`

| Field | Type | Description |
|---|---|---|
| `deleted` | integer | Number of rows deleted; `0` when the table was empty |

```json
{
  "deleted": 150
}
```

**Errors**

None beyond the common errors in [api.md](api.md).

## GET /system/logs/export

Returns every activity log, newest first, as a file download; the body is the
file itself, not wrapped in the response envelope. Unlike `GET /system/logs`,
each row carries `details` and no filter or paging applies. Reads the database
only.

**Query parameters**

| Name | Type | Default | Constraints | Description |
|---|---|---|---|---|
| `format` | string | `json` | | `csv` selects CSV (exact, lowercase). Any other value, including `CSV`, an empty string and `xml`, is treated as `json`: it is not rejected |

**Response**

`200`

| `format` | Content-Type | Body |
|---|---|---|
| `csv` | `text/csv; charset=utf-8` | A header row `id,level,event_type,message,details,created_at`, then one row per log. With no logs the body is empty, with no header row |
| anything else | `application/json` | A JSON array, indented by 2 spaces, of objects with the keys below. With no logs the body is `[]` |

The header `Content-Disposition: attachment; filename=logs_<YYYYMMDD_HHMMSS>.<csv|json>`
is set on both, with the UTC time of the request.

| Field | Type | Description |
|---|---|---|
| `id` | integer | Log id |
| `level` | string | `info`, `warning` or `error` |
| `event_type` | string | Event category |
| `message` | string | Log message |
| `details` | string or null | The stored details, a JSON text, or `null` (empty field in CSV) |
| `created_at` | string (datetime) or null | Creation time |

```json
[
  {
    "id": 412,
    "level": "info",
    "event_type": "entry",
    "message": "Processing completed: 2 entered, 0 failed, 35P spent",
    "details": "{\"entered\": 2, \"failed\": 0}",
    "created_at": "2026-12-19T13:31:40.020117"
  }
]
```

**Errors**

None beyond the common errors in [api.md](api.md).
