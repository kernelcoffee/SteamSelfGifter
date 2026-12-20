# WebSocket API

One WebSocket endpoint on which the server pushes events about scans,
automation cycles, entries and the SteamGifts session.

The endpoint is not an HTTP operation and is not under the base URL
`/api/v1`. The response envelope and the error shapes of the
[API reference](api.md) do not apply to it.

## WS /ws/events

Connect to `ws://<host>/ws/events` (`wss://` behind TLS). The server accepts
the connection without authentication or parameters and adds it to the set
of connected clients. From then on every event the server broadcasts is sent
to the client as one JSON text message. Nothing is sent when the connection
opens, and events sent before it opened are not replayed.

Messages from the client: the server reads each text message and discards it,
without a reply. They have no effect other than keeping the read loop
running. A binary frame ends the connection: the server closes it.

Disconnect: when the client closes the connection, the server removes it from
the set of connected clients. A client for which sending an event fails is
removed from the set during that broadcast. The server closes a connection only
on a binary frame and sends no keepalive.

## Event envelope

Every event is a JSON object with these keys:

| Key | Type | Description |
|---|---|---|
| `type` | string | The event type, see [Event types](#event-types) |
| `data` | object | The payload of the event |
| `timestamp` | string (datetime) | Time the event was built: `YYYY-MM-DDTHH:MM:SS.ffffff`; the fraction is absent when the microseconds are zero |

Datetimes of this file are UTC, ISO 8601, no `Z` suffix.

## Event types

| Type | Sent by | When | Payload keys |
|---|---|---|---|
| `automation_cycle_completed` | The `automation_cycle` job and [`POST /scheduler/run`](api-scheduler.md#post-schedulerrun) | A cycle ran to its end; not sent when the cycle was skipped for lack of a session | The result object of [`POST /scheduler/run`](api-scheduler.md#post-schedulerrun) |
| `automation_cycle_failed` | The `automation_cycle` job and [`POST /scheduler/run`](api-scheduler.md#post-schedulerrun) | The cycle raised; the exception is raised again afterwards | `error` |
| `scan_completed` | [`POST /scheduler/scan`](api-scheduler.md#post-schedulerscan) | A scan ran to its end; not sent when the scan was skipped for lack of a session | The result object of [`POST /scheduler/scan`](api-scheduler.md#post-schedulerscan) |
| `scan_failed` | [`POST /scheduler/scan`](api-scheduler.md#post-schedulerscan) | The scan raised; the exception is raised again afterwards | `error` |
| `processing_completed` | [`POST /scheduler/process`](api-scheduler.md#post-schedulerprocess) | The entry processing ran; not sent when it was skipped (no session, or auto-join disabled) | The result object of [`POST /scheduler/process`](api-scheduler.md#post-schedulerprocess) |
| `entry_success` | `POST /scheduler/process`, `POST /scheduler/run` and the `automation_cycle` job | One giveaway was entered | `giveaway_code`, `game_name`, `points_spent` |
| `entry_failed` | `POST /scheduler/process`, `POST /scheduler/run` and the `automation_cycle` job | Entering one giveaway raised an exception; an entry that returned nothing without raising sends no event | `giveaway_code`, `error` |
| `win_check_failed` | The `win_check` job | A win check failed | `error` |
| `session_invalid` | Any operation that returns the `SG_004` error | A request ends with the `401` response of a rejected SteamGifts session | `reason`, `error_code` |

`error` is the text of the exception. For `win_check_failed` the PHPSESSID
and XSRF token are replaced in it, and when the stored secrets cannot be
read it is the exception class name only. `reason` of `session_invalid` is
the message of the error and `error_code` its code, `SG_004` for every
rejected session the SteamGifts client reports.

Events are sent only while at least one client is connected.

### `automation_cycle_failed`

```json
{
  "type": "automation_cycle_failed",
  "data": { "error": "Connection error" },
  "timestamp": "2026-12-19T09:30:12.481233"
}
```

### `scan_failed`

```json
{
  "type": "scan_failed",
  "data": { "error": "Failed to fetch homepage: 503" },
  "timestamp": "2026-12-19T09:32:40.102937"
}
```

### `entry_success`

```json
{
  "type": "entry_success",
  "data": {
    "giveaway_code": "aB3dE",
    "game_name": "Portal 2",
    "points_spent": 5
  },
  "timestamp": "2026-12-19T09:34:51.330218"
}
```

### `entry_failed`

```json
{
  "type": "entry_failed",
  "data": {
    "giveaway_code": "xY9zQ",
    "error": "Not enough points"
  },
  "timestamp": "2026-12-19T09:34:59.018442"
}
```

### `win_check_failed`

```json
{
  "type": "win_check_failed",
  "data": { "error": "ReadTimeout" },
  "timestamp": "2026-12-19T10:00:03.552671"
}
```

### `session_invalid`

```json
{
  "type": "session_invalid",
  "data": {
    "reason": "Could not extract XSRF token - session expired or invalid",
    "error_code": "SG_004"
  },
  "timestamp": "2026-12-19T09:41:17.906123"
}
```
