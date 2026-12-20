# Run the tests

Run the backend and frontend test suites, and the checks CI runs. This guide is for contributors who changed the code.

## Before you start

- A terminal at the root of the repository.
- The backend installed as in [Run SteamSelfGifter from source](run-from-source.md), with its virtual environment active.
- Frontend dependencies installed with `npm install` in `frontend/`.
- End-to-end tests only: the Playwright browser, installed once with `npx playwright install chromium` in `frontend/`.
- Integration tests only: a valid SteamGifts session, written `<PHPSESSID>` below.

## Steps

### Backend

1. Run the tests. The HTML coverage report is written to `backend/htmlcov/`.

   ```bash
   cd backend
   pytest
   ```

2. Optional: run the integration tests, which call the real SteamGifts site.

   ```bash
   STEAMGIFTS_PHPSESSID=<PHPSESSID> pytest tests/integration --run-integration
   ```

   Instead of the environment variable, you can pass `--phpsessid <PHPSESSID>` to `pytest`.

### Frontend

1. In a terminal at the repository root, lint.

   ```bash
   cd frontend
   npm run lint
   ```

2. Run the unit tests once.

   ```bash
   npm run test:run
   ```

3. Run them with coverage.

   ```bash
   npm run test:coverage
   ```

4. Build for production.

   ```bash
   npm run build
   ```

5. Run the end-to-end tests.

   ```bash
   npm run test:e2e
   ```

   `npm run test:e2e:ui` opens the Playwright interface instead.

## Check that it worked

- Each command ends with exit code 0.
- `pytest` and `npm run test:run` print the number of tests passed.
- The integration tests print their tests as skipped when `--run-integration` is missing.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| `pytest` reports `unrecognized arguments: --cov` | The development extra is not installed | `pip install -e ".[dev]"` in `backend/` |
| Integration tests are all skipped | `--run-integration` is missing | Add it |
| An integration test is skipped with "No PHPSESSID provided" | Neither `--phpsessid` nor `STEAMGIFTS_PHPSESSID` is set | Pass the session value as shown in the integration step |
| `npm test` never returns | It runs `vitest` in watch mode | Use `npm run test:run` |
| `npm run lint` fails on a warning | The script uses `--max-warnings 0` | Fix the warning |
| The end-to-end tests hit a real backend or fail on unexpected data | A dev server already runs on port 5173 and Playwright reuses it | Stop it (for example `docker compose -f docker-compose.dev.yml down`) and run again |
