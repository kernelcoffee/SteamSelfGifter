# SteamSelfGifter Backend

The FastAPI backend of SteamSelfGifter: a REST API and a WebSocket endpoint
over an SQLite database, with a scheduler that scans SteamGifts and enters
giveaways. It needs Python 3.14.

The documentation lives under `docs/`:

- [Run SteamSelfGifter from source](../docs/how-to/run-from-source.md): set up
  the virtual environment and start the backend.
- [Run the tests](../docs/how-to/run-the-tests.md)
- [Create a database migration](../docs/how-to/create-a-database-migration.md)
- [Backend components](../docs/reference/backend-components.md): the layers,
  models, services, repositories, workers and scheduled jobs of `src/`.
- [API reference](../docs/reference/api.md): every operation the backend
  serves.
- [Backend architecture](../docs/explanation/backend-architecture.md): how the
  parts fit and why.
