# Create a database migration

Generate, review and apply an Alembic migration after you changed a SQLAlchemy model. This guide is for contributors who work on the backend.

## Before you start

- A terminal at the root of the repository.
- The backend installed as in [Run SteamSelfGifter from source](run-from-source.md), with its virtual environment active.
- Your model change saved in `backend/src/models/`.

## Steps

1. Check that the model is imported in `backend/src/alembic/env.py`. A new model needs an import line there, or autogenerate does not see it.

2. Bring the development database to the latest revision.

   ```bash
   cd backend/src
   mkdir -p data
   alembic upgrade head
   ```

3. Generate the revision.

   ```bash
   alembic revision --autogenerate -m "describe_the_change"
   ```

4. Open the new file in `backend/src/alembic/versions/` and review it. Autogenerate output is a draft: check that it holds only your change.

5. Apply it. The backend also applies every pending migration when it starts.

   ```bash
   alembic upgrade head
   ```

6. Look at the history.

   ```bash
   alembic history
   ```

7. Run the backend tests, see [Run the tests](run-the-tests.md).

## Check that it worked

- `alembic history` lists the new revision first.
- `alembic upgrade head` ends without an error.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| The generated revision is empty | The model is not imported in `alembic/env.py`, or the database already has the change | Add the import, delete the empty file and generate again |
| `alembic: command not found` | The virtual environment is not active | Activate the virtual environment of `backend/.venv` |
| `FAILED: No 'script_location' key found in configuration.` | Alembic ran from outside `backend/src` | `cd backend/src` first |
| `unable to open database file` | The data directory `backend/src/data` does not exist | Run the step "Bring the development database to the latest revision" |
| `Target database is not up to date` | The database is behind the latest revision | `alembic upgrade head` |
| An existing database has tables but no `alembic_version` entry | It predates Alembic | The backend stamps it at the initial revision on startup. To do it by hand: `alembic stamp 93fe35470006` from `backend/src`, then `alembic upgrade head` |
