# Publish a release

Publish the container images of a new version by pushing a version tag. This guide is for maintainers with push rights on the repository.

## Before you start

- A terminal at the root of the repository.
- The commit to release is on `master` and its checks pass.
- The tag has the form `vX.Y.Z`, for example `v2.3.0`; only a tag of that form publishes a release.

## Steps

1. Create the tag on the commit to release.

   ```bash
   git tag vX.Y.Z
   ```

2. Push the tag.

   ```bash
   git push origin vX.Y.Z
   ```

3. Watch the "Build and Publish Docker Image" workflow in the repository's Actions tab. It first runs the full test workflow, and builds and pushes the image only when that passes. The image is built for `linux/amd64` and `linux/arm64` and pushed to `ghcr.io/<owner>/<repository>`.

## Check that it worked

- The workflow run is green.
- The package page of the repository on GitHub lists the tags `X.Y.Z`, `X.Y`, `X` and `latest`. [Deployment](../reference/deployment.md#image) lists every tag.

## If it fails

| Symptom | Cause | Fix |
|---|---|---|
| No workflow starts | The tag does not match `v*.*.*` | Delete the tag, locally and on the remote, and push a correct one |
| The workflow stops after the tests job | A test, the lint or the build failed | Fix it, then move the tag to the fixed commit and push it again |
| The push step is denied | The workflow lacks the `packages: write` permission, or the repository settings forbid it | Check the workflow permissions in the repository settings |
