# Backend architecture

The backend is one FastAPI process that scrapes SteamGifts with the user's
session cookie, enriches each game from the Steam store API, decides which
giveaways to enter and enters them on a schedule. This document explains how
its parts fit and why they are shaped the way they are. For the list of
modules, models and jobs, see
[Backend components](../reference/backend-components.md); for the HTTP
surface, see the [API reference](../reference/api.md).

## What the backend does

It serves one user. It signs in to SteamGifts with a `PHPSESSID`, caches the
giveaway listings in SQLite, fetches review scores, genres and release dates
from Steam, and enters the giveaways that match the user's settings. It also
tracks wins, scores giveaways for traps, and exposes everything over a REST
API and a WebSocket that the React frontend consumes.

There is no authentication and no multi-process concurrency, by design: one
process, one user, one SQLite database, on a trusted network. That choice
keeps the code simple, and it is why the scheduler, the cool-down and the
event bus can all be in-process singletons.

## Layers

Dependencies point downward, with one exception named below. A router
validates, calls a service and shapes the response; a service holds the
logic; a repository holds the queries.

```mermaid
flowchart TD
    api["api/ (routers, schemas, dependencies)"] --> services["services/"]
    api -->|"manual triggers"| workers["workers/ (jobs and their bootstrap)"]
    workers --> services
    services --> repositories["repositories/"]
    services --> utils["utils/ (SteamGifts and Steam clients)"]
    repositories --> models["models/"]
    services --> core["core/ (config, events, time, exceptions)"]
    api --> db["db/session.py"]
    workers --> db
```

*Requests and jobs enter at the top through two different doors and share
everything from `services/` down.*

The diagram shows the main flow, not every import. Every layer also imports
`core/`. `api/` and `workers/` also reach `models/` and `utils/` directly
(`api/dependencies.py` builds the HTTP clients), and `workers/win_check.py`
uses a repository.

One dependency points upward and is not drawn: `SchedulerService` imports
`scheduler_manager` from `workers/scheduler.py` and, inside the method that
places the job, `run_win_check` from `workers/win_check.py`. Pausing, resuming
and placing the win-check job are scheduler operations that the API reaches
through a service.

The split exists so that the automatic path and the manual path cannot drift
apart. The rule that decides whether a giveaway is entered lives in a service;
the scheduled job, the manual trigger and the preview endpoint all call it.

## Two entry points

### Requests

`api/main.py` mounts the routers under `/api/v1` and the WebSocket under
`/ws/events`. For each request, `api/dependencies.py` opens a database session
and builds the services the route asked for, with HTTP clients that are closed
when the request ends.

Read-only giveaway routes use `get_giveaway_read_service`, whose SteamGifts
client is never started. Starting a SteamGifts client fetches the homepage for
the XSRF token, so a browse request built on the full service would cost a
request to SteamGifts every time. The read service makes that impossible
instead of relying on each route to avoid it.

### Jobs

Background work runs on APScheduler through one wrapper, `scheduler_manager`
in `workers/scheduler.py`. Two jobs exist:

- `automation_cycle` is an interval job that runs every
  `scan_interval_minutes`. It is registered at startup when
  `automation_enabled` is set, and by `POST /scheduler/start`. Changing the
  interval in the settings reschedules the running job in place.
- `win_check` is a one-shot job that `SchedulerService` places shortly after
  the next entered giveaway ends (see [Win checks](#win-checks)).

Every job opens `automation_context()` (`workers/context.py`), which yields a
session, the settings and the full service stack, and closes both HTTP clients
on every path. A job cannot borrow the services of the request that scheduled
it, because that request has long since closed its session and its clients.
Without a `PHPSESSID` the context still yields, with `authenticated` false and
no client started, so every job has the same skip path.

The manual triggers under `/scheduler` are thin wrappers over the same
functions: `/run` calls `automation_cycle` itself, and `/process` calls the
entry loop the cycle uses. There is one engine, reached two ways.

## The automation cycle

One run of `automation_cycle()` in `workers/automation.py`:

```mermaid
flowchart TD
    start["automation_cycle"] --> auth{"ctx.authenticated?"}
    auth -- no --> skip["return skipped: not_authenticated"]
    auth -- yes --> scan["sync_giveaways: regular, wishlist, DLC"]
    scan --> wins["sync_wins"]
    wins --> entered["sync_entered_giveaways"]
    entered --> sweep["sweep_unchecked_safety, if safety_check_enabled"]
    sweep --> refresh["refresh_stale_games, unless Steam is cooling down"]
    refresh --> auto{"autojoin_enabled?"}
    auto -- yes --> entries["_process_entries"]
    entries --> wincheck["schedule_next_win_check, if anything was entered"]
    auto -- no --> prune["prune_old_logs"]
    wincheck --> prune
    prune --> done["broadcast automation_cycle_completed"]
```

*Each step up to the entries prepares data the entry step reads; the order is
the point.*

Each step runs in its own `try`. A failure is recorded under that step's key
in the result (`results["scan"]["error"]`, for example) and the cycle goes on,
because a SteamGifts page that fails to load should not stop the wins sync or
the log pruning. The result dictionary is returned to `POST /scheduler/run`
and broadcast as `automation_cycle_completed`.

The order matters. The three scans come first so the cache is current. Wins
and entered giveaways are synced next so the gates see what is already
entered. The safety sweep and the game refresh run before the entries so that
verdicts and genres are stored by the time giveaways are judged.

The wishlist and DLC listings are always scanned, with the same page cap as
the regular scan (`max_scan_pages`). The `is_wishlist` and
`is_dlc` flags they maintain feed both the badges in the UI and the priority
list.

## The entry loop

`_process_entries` in `workers/processor.py` is the only place giveaways are
entered automatically. It fails closed: an invalid stored priority or genre
list, or a points balance that cannot be fetched, enters nothing.

It decides the whole candidate pool first (`decide_cycle`) and stores the
reason on each giveaway, whatever the balance. Stored decisions therefore
never go stale, and the UI can say why a giveaway was not entered even in a
cycle that entered nothing.

The budget follows the points actually spent, not the points planned.
`CycleBudget` skips a candidate that would take the balance below
`autojoin_stop_at` and allows at most `max_entries_per_cycle` attempts. A
failed attempt spends nothing, so a cheaper giveaway later in the list is
still tried. Nothing is entered while the balance is below
`autojoin_start_at`.

Entries are sequential, with a random pause between attempts
(`entry_delay_min` to `entry_delay_max` seconds) and none before the first. The pauses are a safety feature: parallel or back-to-back
entries are what gets an account rate-limited.

## Eligibility

`services/eligibility.py` is the only definition of the auto-join decision.
There is no SQL mirror: the cycle, the preview endpoint, the auto-join view of
the Giveaways page and the label on each giveaway all go through it. A second
copy of the rules in SQL would have to be kept identical by hand.

A giveaway passes through five stages:

1. **Gates**, which nothing lifts: a giveaway that has ended, is hidden, is
   already entered or was flagged by the safety check is never entered.
2. **Priority match** against the user's ordered `autojoin_priorities`.
3. **Exemption**: a giveaway that matches a wishlist or DLC item anywhere in
   the list skips the filters.
4. **Filters** on the price, the genres and the cached game data; the first
   one that fails is the reason stored.
5. **Ordering**: by the rank of the matched priority; inside the ending-soon
   group, soonest first; then giveaways that also match a wishlist or DLC
   item further down the list; then highest price first.

The budget is not a filter. It is applied to the ordered list afterwards and
produces its own outcomes. Every gate, filter, outcome and priority type is
listed, in the order it is applied, under
[Eligibility rules](../reference/backend-components.md#eligibility-rules).

The rules live in the `GATES`, `FILTERS` and `OUTCOMES` tuples and in
`PRIORITY_TYPES`. `REASON_LABELS` and the data served by
`GET /giveaways/registry` are derived from them, so a new rule is one entry
there, and the frontend reads the registry instead of mirroring it.

Unknown data is treated conservatively. When a score, reviews or age
threshold is set, a giveaway with no cached game fails (`no_game_data`). An
unknown genre passes the exclude list and fails a non-empty include list. Only Steam store genres are
available: Steam's user-voted tags are not in the `appdetails` response.

## Safety checks

Trap giveaways are caught in two places, both inside the cycle and both only
when `safety_check_enabled` is set.

`sweep_unchecked_safety` scores a small batch of never-checked giveaways per
cycle, soonest-ending first, so that most giveaways already carry a verdict
when the entry loop considers them. The entry loop then enters through
`enter_giveaway_with_safety_check`, which reuses a fresh stored verdict or
checks the page. With the setting off, the sweep is skipped and the loop
enters without a check.

A verdict is `safe`, `borderline` or `unsafe`. Safe enters. Borderline is
skipped and left for the user to review. Unsafe is hidden, on SteamGifts too
when `auto_hide_unsafe` is set and in this app only otherwise. A safety check
that fails skips the giveaway for the cycle rather than assuming it is safe.

The check is inline instead of a separate background job because a separate
job races the entry loop: a giveaway could be entered before its verdict
arrived. One extra page fetch per entry is small beside the pause between
entries.

## Game data and the Steam cool-down

Game rows are a cache of the Steam store. `Game.needs_refresh` and
`GameRepository.get_stale_games` share one definition of stale: never
refreshed, older than `STALE_AFTER_DAYS`, or `genres IS NULL`, which marks
rows cached before genres were stored. The values of the constants named in
this section are under
[Constants](../reference/backend-components.md#constants).

Two paths refresh the cache, and they are deliberately different. The
read-through fetch during a scan uses the narrower `is_stale_by_age`, and
`refresh_stale_games` refreshes a bounded batch per cycle
(`GAME_REFRESH_BATCH_SIZE`), oldest first. If the scan refetched every row
without genres, an upgrade would send a burst of requests to Steam; the
bounded batch drains the backlog over cycles instead.

Any Steam 429 starts a process-wide cool-down
(`STEAM_RATE_LIMIT_COOLDOWN_SECONDS` in `services/game_service.py`). While it
runs, no Steam request is sent: cached rows are served, uncached apps get no
row, and the batch refresh reports `skipped` with `steam_rate_limited`.
Requests sent inside Steam's per-IP throttle extend it, which is why the
backend pauses instead of retrying.

A failed review lookup never overwrites the reviews of an existing row with
zeros, and what happens to the row's refresh time depends on the failure.
After a 429 it is left alone, so a stale row is retried once the cool-down
ends. After any other failure, a row that holds reviews keeps them and counts
as refreshed, and a row that holds none is made due again after
`REVIEW_RETRY_DELAY` rather than at once, so rows whose reviews keep failing
rotate instead of holding every slot of the batch. A new
row whose review lookup failed is stored with no refresh time, so it is stale
from the start and the batch refresh retries it.

## Win checks

A win can only appear after a giveaway ends, so polling the won page on an
interval would mostly find nothing. `schedule_next_win_check` instead places
one `win_check` job a few minutes after the end of the soonest-ending
giveaway that is entered, not won and still running; the margin leaves
SteamGifts time to draw the winner. When the job runs
(`run_win_check` in `workers/win_check.py`) it syncs the won page and
schedules the next one. With no entered giveaway pending, the job is removed.
An entry made through the API moves the job earlier when the new giveaway
ends sooner (`update_win_check_for_new_entry`).

A failed win check is written to the activity log and broadcast as
`win_check_failed`, and the next check is still scheduled.

## Live updates

`event_manager` in `core/events.py` is an in-process publish and subscribe
hub. The workers publish through `event_manager.broadcast_event(type, data)`,
and the session-expired handler in `api/middleware.py` publishes
`session_invalid`; every client connected to `/ws/events` receives
`{type, data, timestamp}`. A client that
fails to receive an event is dropped. Because the hub lives in the process,
it works only as long as the backend is a single process.

## Time

SQLite has no timezone support, so the database stores naive UTC datetimes,
and the models, repositories and services take the "now" they write or
compare from `utcnow()` in `core/time.py`. A naive local time compared with a
stored value would be silently wrong on a host that is not in UTC.

Two places use an aware `datetime.now(UTC)` instead. The workers use it only
to measure how long a run took. `api/routers/analytics.py` uses it for the
cut-off times it passes to its queries, which is an inconsistency with the
rule above and not a second convention.

## Database and migrations

The database path comes from `get_data_dir()` in `core/config.py`: `/config`
when that directory exists (the container volume), `./data` otherwise.
`init_db()` in `db/session.py` runs Alembic's upgrade at startup, so a new
version migrates its own database. The revisions live in
`backend/src/alembic/versions/`.
