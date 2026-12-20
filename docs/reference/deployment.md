# Deployment

The container image, its ports, its volume, the environment variables the
application reads and the data directory. The image is built from the
`Dockerfile` at the repository root and published by
`.github/workflows/docker-publish.yml`.

## Image

The image is `ghcr.io/kernelcoffee/steamselfgifter`, built for `linux/amd64`
and `linux/arm64`. It is published only after the full test suite passes.

| Tag | Published when | Meaning |
|---|---|---|
| `latest` | a git tag `vX.Y.Z` is pushed | The last tagged release |
| `X.Y.Z` | a git tag `vX.Y.Z` is pushed | One exact release |
| `X.Y` | a git tag `vX.Y.Z` is pushed | The newest release of that minor version |
| `X` | a git tag `vX.Y.Z` is pushed | The newest release of that major version |
| `nightly` | a push to `master`, and the daily run at 04:00 UTC | The latest `master` build |
| `master` | a push to `master` | The latest `master` build |
| `<sha>` | every build | One exact commit |

## Ports

| Port | Where | Reachable from outside | Serves |
|---|---|---|---|
| `80` | container (`EXPOSE 80`) | when published with `-p` | nginx: the web interface, `/api/` and `/ws/` |
| `8000` | container, bound to `127.0.0.1` | no | uvicorn, the backend that nginx proxies to |
| `8080` | host, in `docker-compose.yml` | yes | maps to container port `80` |

The health endpoint is `GET /api/v1/system/health`. The `Dockerfile` defines no
`HEALTHCHECK`; `docker-compose.yml` runs `curl -f
http://localhost/api/v1/system/health` every 30 s (timeout 10 s, 3 retries,
start period 40 s).

## Volume

| Started with | Mount | Kind | Holds |
|---|---|---|---|
| `docker-compose.yml` | `./config:/config:Z` | bind mount of `./config` | The data directory |
| the `docker run` command of [Run SteamSelfGifter in a container](../how-to/run-in-a-container.md) | `steamselfgifter-data:/config` | named volume | The data directory |

## Environment variables

The entrypoint reads `PUID` and `PGID`. The backend reads the other variables
through `backend/src/core/config.py`; names are not case-sensitive, and a
`.env` file in the working directory is read as well.

| Name | Default | Effect |
|---|---|---|
| `PUID` | unset | Runs the backend as this uid and `chown -R`s `/config` to it at start; unset runs the backend as root |
| `PGID` | the value of `PUID` | The gid used with `PUID`; ignored when `PUID` is unset |
| `ENVIRONMENT` | `development` | `development` or `production`; `docker-compose.yml` sets `production` |
| `DEBUG` | `true` | Debug mode; `docker-compose.yml` sets `false` |
| `DATABASE_URL` | `sqlite+aiosqlite:///<data directory>/steamselfgifter.db` | The SQLAlchemy database URL |
| `LOG_FILE` | `<data directory>/app.log` | Path of the log file |
| `LOG_LEVEL` | `INFO` | Log level |
| `ALLOWED_ORIGINS` | `["http://localhost:3000", "http://localhost:8000", "http://localhost:8080"]` | CORS origins, given as a JSON list |
| `API_V1_PREFIX` | `/api/v1` | Path prefix of the API |
| `SCHEDULER_TIMEZONE` | `UTC` | Time zone of the scheduler |

## Data directory

`get_data_dir()` returns `/config` when that directory exists and `./data`,
relative to the working directory, otherwise.

| Where | Path | Created by |
|---|---|---|
| In the container | `/config` | the `Dockerfile` (`mkdir -p /config`) |
| Run from source | `./data`, relative to the directory the backend is started from | the application, at logging setup (`core/logging.py`), when it is missing |

| File | Holds |
|---|---|
| `steamselfgifter.db` | The SQLite database: settings, the SteamGifts session, giveaways, games, entries and activity logs |
| `app.log` | The application log |
