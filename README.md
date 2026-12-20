# SteamSelfGifter

[![Tests](https://github.com/kernelcoffee/SteamSelfGifter/actions/workflows/test.yml/badge.svg)](https://github.com/kernelcoffee/SteamSelfGifter/actions/workflows/test.yml)
[![Docker](https://github.com/kernelcoffee/SteamSelfGifter/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/kernelcoffee/SteamSelfGifter/actions/workflows/docker-publish.yml)
[![Python Version](https://img.shields.io/badge/python-3.14-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

SteamSelfGifter is an automated bot for entering Steam game giveaways on SteamGifts.com. It features a modern web interface for managing your giveaway entries, tracking wins, and configuring automation settings.

![SteamSelfGifter dashboard](docs/screenshots/dashboard.png)

## Features

- **Web Dashboard**: Modern React-based UI for monitoring and control
- **Priority List**: An ordered list (up to three items) of wishlist, DLC and ending-soon giveaways decides what is entered first. Wishlist and DLC items skip the filters; ending-soon (window 5 minutes to 1 week, default 60 minutes, soonest first) obeys them. An empty list means everything obeys the filters, in price order. The default is wishlist only
- **Smart Auto-join**: Automatically enters giveaways based on customizable criteria:
  - Minimum price threshold
  - Minimum review score
  - Minimum number of reviews
  - Included and excluded genres: only enter games in genres you list, and skip games in genres you don't want (exclusion wins when a genre is in both lists; wishlist and DLC giveaways are still entered when they are in your priority list). Genres come from the Steam store API; Steam's user-voted tags are not available through it, so filtering is by genre only
- **Safety Detection**: Detects and avoids trap/scam giveaways with background safety checks
- **Win Tracking**: Track your wins and win rate statistics
- **Real-time Updates**: WebSocket-based live notifications
- **Analytics Dashboard**: View entry statistics and trends
- **Activity Logs**: View detailed logs of all bot activity

## Screenshots

**Browse and filter giveaways** — by review score, win chance, time remaining, and safety, with live entry counts and win odds on every card:

![Giveaways page](docs/screenshots/giveaways.jpg)

**Analytics** — entry statistics, giveaway coverage, and win rate at a glance:

![Analytics page](docs/screenshots/analytics.png)

## Quick start

```bash
docker run -d \
  --name steamselfgifter \
  -p 8080:80 \
  -v steamselfgifter-data:/config \
  ghcr.io/kernelcoffee/steamselfgifter:latest
```

Then open http://localhost:8080. `podman` takes the same arguments.

The [first-run tutorial](docs/tutorials/first-run.md) goes from this command
to your first scan of SteamGifts, step by step.

## Security

**The web interface and the API have no authentication.** Anyone who can reach
the port controls the bot and can read your SteamGifts session, so run it on a
trusted home network only and do not expose the port to the internet. The
[security model](docs/explanation/security.md) says what is exposed and how to
reach the application from outside safely.

## Documentation

- [Tutorials](docs/tutorials/README.md): start here if you have never run
  SteamSelfGifter.
- [How-to guides](docs/how-to/README.md): run and update the container,
  connect your account, configure auto-join; run from source, run the tests,
  create a migration, publish a release.
- [Reference](docs/reference/README.md): the API, the deployment facts (image
  tags, ports, volume, environment variables) and the backend components.
- [Explanation](docs/explanation/README.md): how the backend is built and why,
  the security model and the toolchain decisions.

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

The maintainer develops this project with [Conclave](https://github.com/kernelcoffee/Conclave), an agent team for Claude Code that plans, reviews and tests each change against the project's conventions. Contributions written by hand are welcome and go through the same review.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This bot is for educational purposes only. Please ensure you comply with SteamGifts' terms of service and use this tool responsibly.
