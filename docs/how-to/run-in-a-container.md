# Run SteamSelfGifter in a container

Start SteamSelfGifter from the published image, or from the repository's compose file, so that the web interface answers at <http://localhost:8080>. This guide is for anyone who has a container runtime and wants to run the application.

## Before you start

- Docker, or a runtime that takes the same arguments. `podman` and `podman compose` take the same arguments.
- The interface has no login: read the [security model](../explanation/security.md) before you publish the port.

## Steps

Choose one path.

**Path A: `docker run` with the published image**

1. Start the container. The data is stored in the volume `steamselfgifter-data`.

   ```bash
   docker run -d \
     --name steamselfgifter \
     -p 8080:80 \
     -v steamselfgifter-data:/config \
     ghcr.io/kernelcoffee/steamselfgifter:latest
   ```

**Path B: compose with the published image**

1. Clone the repository and go to its root.

   ```bash
   git clone https://github.com/kernelcoffee/SteamSelfGifter.git
   cd SteamSelfGifter
   ```

2. Pull the image and start the container. The data is stored in `./config`, next to `docker-compose.yml`.

   ```bash
   docker compose up -d
   ```

**Path C: compose, built from source**

1. Clone the repository and go to its root.

   ```bash
   git clone https://github.com/kernelcoffee/SteamSelfGifter.git
   cd SteamSelfGifter
   ```

2. Build the image from the `Dockerfile` and start the container. The data is stored in `./config`, next to `docker-compose.yml`.

   ```bash
   docker compose up -d --build
   ```

## Check that it worked

1. List the container; its status is `Up`.

   ```bash
   docker ps --filter name=steamselfgifter
   ```

2. Ask the health endpoint; it answers with JSON.

   ```bash
   curl -f http://localhost:8080/api/v1/system/health
   ```

3. Open <http://localhost:8080> in a browser; the Dashboard appears.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| `port is already allocated` or `address already in use` for `8080` | Another program uses host port `8080` | Change the host side of `-p 8080:80` (or of `"8080:80"` in `docker-compose.yml`), for example to `8081:80`, and open that port |
| `container name "/steamselfgifter" is already in use` | A container with that name exists | Remove it with `docker rm -f steamselfgifter`, or follow [Update the SteamSelfGifter container](update-the-container.md) |
| `permission denied` on `/config` with a bind mount on an SELinux host | The mount lacks the `:Z` label | Write the mount as `./config:/config:Z`, as in `docker-compose.yml` |
| With `podman`, `http://localhost:8080` answers "connection reset" while the container is `Up` | The request goes to the IPv6 loopback address, which the published port does not serve | Use `http://127.0.0.1:8080` |
| `curl` cannot connect right after start | The backend is still starting | Wait 40 s and run the health check again; the compose healthcheck allows that start period |

The [deployment reference](../reference/deployment.md) lists the image tags, the ports, the volume and the environment variables.
