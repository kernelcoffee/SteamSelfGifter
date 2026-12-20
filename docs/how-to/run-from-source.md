# Run SteamSelfGifter from source

Start the backend and the frontend from a checkout of the repository, with auto-reload. This guide is for contributors who change the code.

## Before you start

- A checkout of the repository.
- A terminal at the root of the repository.
- Path A: Python 3.14 and Node 26 (`.nvmrc`).
- Path B: Docker with Compose. `podman` and `podman compose` take the same arguments.

## Steps

Choose one path.

**Path A: on the host**

1. Create a virtual environment and install the backend with its development extra.

   ```bash
   cd backend
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -e ".[dev]"
   ```

2. Start the backend from `backend/src`.

   ```bash
   cd src
   uvicorn api.main:app --reload --port 8000
   ```

3. In a second terminal at the repository root, install the frontend.

   ```bash
   cd frontend
   npm install
   ```

4. Start the Vite dev server.

   ```bash
   npm run dev
   ```

**Path B: in containers**

1. Start both services from the repository root.

   ```bash
   docker compose -f docker-compose.dev.yml up
   ```

Path A keeps its database and log in `backend/src/data`, Path B in `./config-dev`; see [Deployment](../reference/deployment.md#data-directory).

## Check that it worked

- <http://localhost:5173> serves the web interface.
- <http://localhost:8000> serves the backend directly.
- <http://localhost:8000/docs> serves the Swagger UI of the backend.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| `Address already in use` on port 8000 or 5173 | Another process, or the other path, already holds the port | Stop it, or stop the containers with `docker compose -f docker-compose.dev.yml down` |
| The page loads but every API call fails | The backend is not running, or `VITE_PROXY_TARGET` points elsewhere | Start the backend on port 8000, or unset `VITE_PROXY_TARGET` |
| `ModuleNotFoundError` when starting uvicorn | uvicorn started from outside `backend/src`, or the virtual environment is not active | `cd backend/src` and activate `backend/.venv` |
| The database you inspect is empty | Host and container runs use different data directories | Look in the data directory of the path you ran, see [Deployment](../reference/deployment.md#data-directory) |
