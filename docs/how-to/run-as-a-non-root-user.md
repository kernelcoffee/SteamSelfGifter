# Run SteamSelfGifter as a non-root user

Run the backend as your own user id and group id, so that the database and the logs in `/config` belong to you instead of root. This guide is for anyone running the container on Docker.

## Before you start

- A way to start the container: [Run SteamSelfGifter in a container](run-in-a-container.md).
- `podman` and `podman compose` take the same arguments.
- Path B: a terminal at the root of the repository.

## Steps

1. Read your uid and gid, and write them in place of `<uid>` and `<gid>` below.

   ```bash
   id -u
   id -g
   ```

Then choose one path, the one that matches how you start the container.

**Path A: `docker run`**

1. Remove the running container, if there is one.

   ```bash
   docker rm -f steamselfgifter
   ```

2. Start it with the command of [Run SteamSelfGifter in a container](run-in-a-container.md), Path A, with the two flags `-e PUID=<uid> -e PGID=<gid>` added before the image name.

   ```bash
   docker run -d \
     --name steamselfgifter \
     -p 8080:80 \
     -v steamselfgifter-data:/config \
     -e PUID=<uid> \
     -e PGID=<gid> \
     ghcr.io/kernelcoffee/steamselfgifter:latest
   ```

**Path B: compose**

1. In `docker-compose.yml`, uncomment the two lines under `environment` and set your ids.

   ```yaml
   - PUID=<uid>
   - PGID=<gid>
   ```

2. Replace the container.

   ```bash
   docker compose up -d --force-recreate
   ```

## Check that it worked

1. The entrypoint logs the ids.

   ```bash
   docker logs steamselfgifter 2>&1 | grep entrypoint
   ```

   ```text
   entrypoint: backend will run as uid=<uid> gid=<gid>
   ```

2. The files in `/config` carry those ids.

   ```bash
   docker exec steamselfgifter ls -ln /config
   ```

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| No `entrypoint:` line in the logs | `PUID` is unset; `PGID` alone is ignored | Set `PUID`, and `PGID` if it differs |
| Files in `/config` are still owned by root | The container was not replaced after the change | Run the replace step again |
| Files on the host belong to an unexpected user on rootless podman | `PUID` is set, and container-root already maps to your host user | On rootless podman, leave `PUID` and `PGID` unset: unset them and replace the container |

See the [deployment reference](../reference/deployment.md#environment-variables) for both variables.
