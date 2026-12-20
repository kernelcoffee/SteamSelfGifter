# Security model

SteamSelfGifter has no authentication, by design: it is built to run on a
trusted home network, for one person. This page says what that choice exposes
and what follows from it for whoever deploys the application.

## No authentication

The web interface, the HTTP API and the WebSocket endpoint take no
credentials. Anyone who can reach the port controls the bot: they can change
the settings, start scans and entries, and read the stored SteamGifts session,
which `GET /api/v1/settings` returns in full.

The application is a single-user tool for a home network, and it leaves access
control to that network. The cost of the choice is that the network boundary
is the only protection, so keeping the port out of reach is the deployer's
job.

## What the session is worth

The `PHPSESSID` cookie is a logged-in SteamGifts session. Whoever holds it can
act as the account on SteamGifts until the session expires: enter giveaways,
spend points, post comments.

The session is stored in plain text in the SQLite database of the data
directory (`/config` in the container; see
[Deployment](../reference/deployment.md)). The directory is therefore a
secret as a whole: a copy of it, a backup of it or a commit of it carries the
session.

## What follows for a deployment

- The port stays inside the home network. It is not published to the
  internet.
- Remote access goes through something that authenticates before the
  application is reached: a reverse proxy with authentication (Authelia, basic
  auth) or a private network (WireGuard, Tailscale).
- The data directory is kept out of version control and out of anything
  shared.

## Inside the container

The backend runs as root inside the container unless `PUID` is set, in which
case it runs as an unprivileged user with that id. With rootless podman,
root inside the container is the host user who started it. With Docker, where
root inside the container is root on the host, running as a chosen user keeps
the files of the data directory owned by that user (see
[Run as a non-root user](../how-to/run-as-a-non-root-user.md)).
