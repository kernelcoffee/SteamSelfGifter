# Update the SteamSelfGifter container

Replace a running SteamSelfGifter container with a newer image, keeping your data. This guide is for anyone who started the container with [Run SteamSelfGifter in a container](run-in-a-container.md).

## Before you start

- A running container named `steamselfgifter`.
- `podman` and `podman compose` take the same arguments.
- Paths B and C: a terminal at the root of the repository.
- To follow a tag other than `latest`, pick it from the list in the [deployment reference](../reference/deployment.md#image). Path A: write it in place of `latest` in the `docker pull` command and in the `docker run` command. Path B: write it in the `image:` line of `docker-compose.yml`. Path C builds from the checkout and follows no tag.

## Steps

Choose one path, the one that matches how you started the container.

**Path A: `docker run`**

1. Pull the newer image.

   ```bash
   docker pull ghcr.io/kernelcoffee/steamselfgifter:latest
   ```

2. Remove the old container. The volume `steamselfgifter-data` stays.

   ```bash
   docker rm -f steamselfgifter
   ```

3. Start it again with the command of [Run SteamSelfGifter in a container](run-in-a-container.md), Path A.

**Path B: compose with the published image**

1. To follow a tag other than the one in `docker-compose.yml`, edit its `image:` line.

2. Pull the newer image.

   ```bash
   docker compose pull
   ```

3. Replace the container.

   ```bash
   docker compose up -d --force-recreate
   ```

**Path C: compose, built from source**

1. Get the newer source.

   ```bash
   git pull
   ```

2. Rebuild the image and replace the container.

   ```bash
   docker compose up -d --build --force-recreate
   ```

## Check that it worked

1. The container's start time is recent.

   ```bash
   docker ps --filter name=steamselfgifter --format '{{.Names}} {{.Status}}'
   ```

2. The health endpoint answers.

   ```bash
   curl -f http://localhost:8080/api/v1/system/health
   ```

3. Your settings are still there: open <http://localhost:8080> and go to **Settings**.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| `container name "/steamselfgifter" is already in use` | The old container was not removed | Run `docker rm -f steamselfgifter` and start again |
| The status still shows the old uptime after `docker compose up -d` | The engine kept the old container (some engines, such as podman-compose, do) | Add `--force-recreate`, as in the steps |
| Settings are empty after the update | The new container mounts another volume or directory | Use the same `-v` value as before, or run compose from the same directory so `./config` is the same |
| The pull reports that the tag is not found | The tag does not exist | Pick a tag from the [deployment reference](../reference/deployment.md#image) |
