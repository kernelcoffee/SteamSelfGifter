# Reference

Facts to look up while working on SteamSelfGifter: every item of a family in
the same format, without the reasons behind it.

- [API reference](api.md): the base URL, the response envelope, the error
  shapes and the list of every operation. Each family has its own file:
  - [Settings](api-settings.md)
  - [Giveaways](api-giveaways.md)
  - [Games](api-games.md)
  - [Entries](api-entries.md)
  - [Analytics](api-analytics.md)
  - [Scheduler](api-scheduler.md)
  - [System](api-system.md)
  - [WebSocket](api-websocket.md)
- [Deployment](deployment.md): the container image and its tags, the ports,
  the volume, the environment variables and the data directory.
- [Backend components](backend-components.md): the layers, models, services,
  repositories, workers, scheduled jobs, eligibility rules, fallbacks and
  constants of `backend/src/`.
