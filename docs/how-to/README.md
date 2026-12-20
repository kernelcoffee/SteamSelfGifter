# How-to guides

Step-by-step guides for reaching a goal with SteamSelfGifter, each with the exact commands and what to do when a step fails.

## Running it

- [Run SteamSelfGifter in a container](run-in-a-container.md): start the published image with `docker run` or the compose file, or build it from source
- [Update the SteamSelfGifter container](update-the-container.md): pull or rebuild, replace the running container, pick a tag
- [Run SteamSelfGifter as a non-root user](run-as-a-non-root-user.md): set `PUID` and `PGID` so the data files belong to your user
- [Connect your SteamGifts account](connect-your-steamgifts-account.md): read the `PHPSESSID` cookie, save it and test the session
- [Configure auto-join](configure-auto-join.md): choose what is entered and in which order, and turn automation on

## Working on it

- [Run SteamSelfGifter from source](run-from-source.md): start the backend and the frontend from a checkout
- [Run the tests](run-the-tests.md): backend and frontend tests, coverage, lint, build and end-to-end tests
- [Create a database migration](create-a-database-migration.md): generate, review and apply an Alembic revision
- [Publish a release](publish-a-release.md): push a version tag to publish the container images
