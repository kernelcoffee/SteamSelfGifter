# Backend components

Every layer, model, service, worker and job of `backend/src/`, one table per
family. Paths are relative to `backend/src/`. For how the parts fit and why,
see [Backend architecture](../explanation/backend-architecture.md).

## Layers

| Directory | Responsibility | Modules |
|---|---|---|
| `api/` | HTTP and WebSocket surface, request validation, dependency wiring, error shaping | `main.py`, `dependencies.py`, `middleware.py`, `routers/`, `schemas/` |
| `api/routers/` | One router per family | `analytics.py`, `entries.py`, `games.py`, `giveaways.py`, `scheduler.py`, `settings.py`, `system.py`, `websocket.py` |
| `api/schemas/` | Pydantic request and response models | `common.py`, `entry.py`, `game.py`, `giveaway.py`, `settings.py` |
| `services/` | Business logic | see [Services](#services) |
| `repositories/` | Database queries, one class per model | see [Repositories](#repositories) |
| `utils/` | External HTTP clients and HTML parsers | see [External clients](#external-clients) |
| `models/` | SQLAlchemy models | see [Models](#models) |
| `workers/` | Scheduled and manually triggered jobs | see [Workers](#workers) |
| `core/` | Configuration, events, exceptions, logging, text and time helpers | see [Core](#core) |
| `db/` | Async engine, session factory, startup migration | `session.py`, `seeds/` (an empty package) |
| `alembic/` | Migration environment and revisions, configured by `alembic.ini` beside it | `env.py`, `script.py.mako`, `README`, `versions/` |

## Models

All models are in `models/`. `Base` and `TimestampMixin` are in
`models/base.py`.

| Model | Table | Columns |
|---|---|---|
| `Giveaway` | `giveaways` | `id`, `code`, `url`, `game_id`, `game_name`, `price`, `copies`, `entries`, `end_time`, `is_hidden`, `is_entered`, `is_wishlist`, `is_dlc`, `is_won`, `won_at`, `is_safe`, `safety_score`, `safety_checked_at`, `eligibility_reason`, `eligibility_checked_at`, `eligibility_detail`, `discovered_at`, `entered_at` |
| `Game` | `games` | `id`, `name`, `type`, `release_date`, `review_score`, `total_positive`, `total_negative`, `total_reviews`, `is_bundle`, `bundle_content`, `game_id`, `genres`, `categories`, `last_refreshed_at`, `header_image`, `description`, `price` |
| `Entry` | `entries` | `id`, `giveaway_id`, `points_spent`, `entry_type`, `status`, `entered_at`, `error_message` |
| `ActivityLog` | `activity_logs` | `id`, `level`, `event_type`, `message`, `details`, `created_at` |
| `Settings` | `settings` | `id`, `phpsessid`, `user_agent`, `xsrf_token`, `safety_check_enabled`, `auto_hide_unsafe`, `autojoin_enabled`, `autojoin_start_at`, `autojoin_stop_at`, `autojoin_min_price`, `autojoin_min_score`, `autojoin_min_reviews`, `autojoin_max_game_age`, `excluded_genres`, `included_genres`, `autojoin_priorities`, `scan_interval_minutes`, `max_entries_per_cycle`, `automation_enabled`, `max_scan_pages`, `entry_delay_min`, `entry_delay_max`, `log_retention_days`, `last_synced_at` |
| `SchedulerState` | `scheduler_state` | `id`, `last_scan_at`, `next_scan_at`, `total_scans`, `total_entries`, `total_errors` |

`Giveaway`, `Game`, `Entry`, `Settings` and `SchedulerState` also carry the
columns of `TimestampMixin`. `Settings` and `SchedulerState` hold one row
each.

## Services

| Module | Class | Role |
|---|---|---|
| `services/giveaway_service.py` | `GiveawayService` | Composes the three mixins below into the giveaway service |
| `services/giveaway_sync.py` | `GiveawaySyncMixin` | Scrape and cache: `sync_giveaways`, `sync_wins`, `sync_entered_giveaways` |
| `services/giveaway_entry.py` | `GiveawayEntryMixin` | Entering, safety scoring and sweep, hiding on SteamGifts, comments, `fetch_points` |
| `services/giveaway_query.py` | `GiveawayQueryMixin` | Listings, search, stats, `decide_cycle`, `record_outcomes`, `preview_policy`, enrichment with game data |
| `services/eligibility.py` | (functions and registries) | The auto-join decision: `GATES`, `FILTERS`, `OUTCOMES`, `PRIORITY_TYPES`, `decide`, `gate_of`, `order_key`, `CycleBudget`, `plan_cycle`, `explain`, `registry_as_data` |
| `services/game_service.py` | `GameService` | Steam game cache, `refresh_stale_games`, genre counts, the shared `SteamCooldown` |
| `services/settings_service.py` | `SettingsService` | Read and write the settings row |
| `services/notification_service.py` | `NotificationService` | Activity log entries; its `broadcast_event` builds an event dictionary and sends nothing |
| `services/scheduler_service.py` | `SchedulerService` | Scheduler control, scheduler state and stats, win-check scheduling |

## Repositories

| Module | Class | Model |
|---|---|---|
| `repositories/base.py` | `BaseRepository` | generic CRUD |
| `repositories/giveaway.py` | `GiveawayRepository` | `Giveaway` |
| `repositories/game.py` | `GameRepository` | `Game` |
| `repositories/entry.py` | `EntryRepository` | `Entry` |
| `repositories/settings.py` | `SettingsRepository` | `Settings` |
| `repositories/activity_log.py` | `ActivityLogRepository` | `ActivityLog` |

## External clients

| Module | Class | Talks to |
|---|---|---|
| `utils/steamgifts_client.py` | `SteamGiftsClient` | SteamGifts pages: listings, won, entered, entering, hiding, the XSRF token |
| `utils/steamgifts_parser.py` | (functions) | Nothing: pure parsers from SteamGifts HTML to plain data |
| `utils/steam_client.py` | `SteamClient`, `RateLimiter` | Steam store `appdetails` and `GetAppReviews` |

## Workers

| Module | Functions | Role |
|---|---|---|
| `workers/context.py` | `automation_context`, `AutomationContext` | Session, settings and service stack for a job |
| `workers/automation.py` | `automation_cycle`, `sync_wins_only` | The full cycle; the wins-only trigger |
| `workers/processor.py` | `_process_entries`, `process_giveaways`, `enter_single_giveaway` | The entry loop; its manual trigger; one manual entry |
| `workers/scanner.py` | `scan_giveaways`, `quick_scan` | Manual scans: every listing, or one page |
| `workers/win_check.py` | `run_win_check` | The win-check job |
| `workers/scheduler.py` | `SchedulerManager`, `scheduler_manager` | Wrapper over APScheduler: start, stop, pause, resume, add and remove jobs |

## Scheduled jobs

| Job id | Function | Trigger | Registered by |
|---|---|---|---|
| `automation_cycle` | `workers.automation.automation_cycle` | Interval, every `scan_interval_minutes` | `lifespan` in `api/main.py` when `automation_enabled`; `POST /scheduler/start`; rescheduled by `PUT /settings` |
| `win_check` | `workers.win_check.run_win_check` | One date: 5 minutes after the end of the soonest-ending giveaway that is entered, not won and not yet ended | `SchedulerService.schedule_next_win_check`, called by `automation_cycle`, `process_giveaways` and `run_win_check`; moved earlier by `SchedulerService.update_win_check_for_new_entry` after an entry made in `api/routers/giveaways.py` |

## Manual triggers

All under `/api/v1/scheduler`.

| Endpoint | Calls |
|---|---|
| `POST /run` | `automation_cycle` |
| `POST /scan` | `scan_giveaways` |
| `POST /scan/quick` | `quick_scan` |
| `POST /process` | `process_giveaways` |
| `POST /sync-wins` | `sync_wins_only` |
| `POST /enter/{giveaway_code}` | `enter_single_giveaway` |

## Core

| Module | Holds |
|---|---|
| `core/config.py` | `Settings` (app name, version, `database_url`, `api_v1_prefix`, `allowed_origins`, log settings, `scheduler_timezone`) and `get_data_dir()` |
| `core/events.py` | `EventManager` and the `event_manager` instance behind `/ws/events` |
| `core/exceptions.py` | `AppError` and its subclasses, which `api/middleware.py` turns into error responses |
| `core/logging.py` | Logging setup |
| `core/text.py` | `ascii_lower`, the fold used for genre matching |
| `core/time.py` | `utcnow`, `from_timestamp`, `to_naive_utc`, `isoformat_z` |

## Eligibility rules

All in `services/eligibility.py`. Gates and filters are in the order they are
applied; outcomes are in the order of the `OUTCOMES` registry. The label is
the text `REASON_LABELS` and `GET /giveaways/registry` serve.

| Kind | Code | Label | Setting |
|---|---|---|---|
| Gate | `expired` | Giveaway has ended | none |
| Gate | `hidden` | Hidden | none |
| Gate | `entered` | Already entered | none |
| Gate | `unsafe` | Flagged unsafe or borderline by the safety check | none |
| Filter | `price_below_min` | Price below minimum | `autojoin_min_price` |
| Filter | `genre_excluded` | Game genre is excluded | `excluded_genres` |
| Filter | `genre_not_included` | No genre on your included list | `included_genres` |
| Filter | `no_game_data` | No Steam game data cached | none of its own; applies when `autojoin_min_score`, `autojoin_min_reviews` or `autojoin_max_game_age` is set |
| Filter | `score_below_min` | Review score below minimum | `autojoin_min_score` |
| Filter | `reviews_below_min` | Too few reviews | `autojoin_min_reviews` |
| Filter | `game_too_old` | Game older than allowed (or release date unknown) | `autojoin_max_game_age` |
| Outcome | `eligible` | Joinable | none |
| Outcome | `budget_floor` | Not entered last cycle: points floor | `autojoin_stop_at` |
| Outcome | `cycle_cap` | Not entered last cycle: per cycle cap | `max_entries_per_cycle` |
| Outcome | `points_accumulating` | Not entered last cycle: accumulating points | `autojoin_start_at` |

The priority types an item of `autojoin_priorities` can name, from
`PRIORITY_TYPES`:

| Type | Label | Exempt from filters | Parameters | Order inside its group |
|---|---|---|---|---|
| `wishlist` | Wishlist | yes | none | price, highest first |
| `dlc` | DLC | yes | none | price, highest first |
| `ending_soon` | Ending soon | no | `threshold_minutes` | end time, soonest first |

## Fallbacks and literals

Values the code uses when a setting is empty or 0, and one value written in
the code without a named constant.

| Value | Is | Applied in | Effect |
|---|---|---|---|
| `scan_interval_minutes` fallback | 30 minutes | `api/main.py`, `api/routers/scheduler.py`, `api/routers/settings.py` | Interval of the `automation_cycle` job |
| `max_scan_pages` fallback | 3 | `workers/automation.py`, `workers/scanner.py` | Pages read from each SteamGifts listing |
| `entry_delay_min` fallback | 5 seconds | `workers/processor.py` | Shortest pause between two entries |
| `entry_delay_max` fallback | 15 seconds | `workers/processor.py` | Longest pause between two entries |
| `max_entries_per_cycle` fallback | 10 | `services/eligibility.py` | Entry attempts allowed per cycle |
| `autojoin_min_price` fallback | 0 | `services/eligibility.py` | No minimum price |
| `autojoin_start_at` fallback | 0 | `services/eligibility.py` | Entering starts at any balance |
| `autojoin_stop_at` fallback | 0 | `services/eligibility.py` | The balance may be spent down to 0 |
| `log_retention_days` fallback | 0 | `workers/automation.py` | Activity logs are not pruned |
| Safety sweep batch | 10 | `workers/automation.py` | Never-checked giveaways scored per cycle |

## Constants

| Name | Value | Defined in | Effect |
|---|---|---|---|
| `GAME_REFRESH_BATCH_SIZE` | 10 | `workers/automation.py` | Cached games refreshed from Steam per cycle |
| `STALE_AFTER_DAYS` | 7 | `models/game.py` | Age after which a cached game is stale |
| `STEAM_RATE_LIMIT_COOLDOWN_SECONDS` | 180 | `services/game_service.py` | Pause on Steam requests after a 429 |
| `REVIEW_RETRY_DELAY` | 6 hours | `services/game_service.py` | Wait before retrying a failed review lookup on a row without reviews |
| `SAFETY_RECHECK_HOURS` | 24 | `services/giveaway_entry.py` | Age up to which a stored safety verdict is reused |
| `WIN_CHECK_JOB_ID` | `win_check` | `services/scheduler_service.py` | Id of the win-check job |
| `THRESHOLD_MIN` | 5 minutes | `services/eligibility.py` | Smallest ending-soon threshold |
| `THRESHOLD_MAX` | 10080 minutes | `services/eligibility.py` | Largest ending-soon threshold |
| `THRESHOLD_DEFAULT` | 60 minutes | `services/eligibility.py` | Default ending-soon threshold |
| `GENRE_LIST_MAX_ITEMS` | 50 | `services/eligibility.py` | Largest include or exclude genre list |
