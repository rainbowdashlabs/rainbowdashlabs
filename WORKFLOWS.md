# Shared workflows

Reusable GitHub Actions workflows for the projects of RainbowDashLabs. A project calls them by tag:

```yaml
jobs:
  backend:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/java-verify.yml@v1
```

`v1` moves with every compatible change, so callers pick it up without editing anything. A change that breaks a
caller (a removed or renamed input, a changed default) gets the next major tag instead. Renovate keeps the actions
these workflows use up to date, with the shared preset in `default.json`.

Every input is described in the workflow file itself; the sections below show what each one is for and a typical
call. Workflows that pull from Docker Hub take the optional secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`
(`secrets: inherit` passes them on); without them they pull anonymously.

## java-verify.yml

Checks a Gradle project in separate jobs, each with the Gradle cache of `setup-gradle`: build, formatting, null use,
javadoc and tests. A check whose command is empty is skipped. The container images the tests start are pulled once a
month and loaded from the Actions cache. The `Complete` job fails when any other job failed, so it can be the one
required check.

```yaml
  backend:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/java-verify.yml@v1
    secrets: inherit
    with:
      build-command: ./gradlew build -x test --build-cache
      format-command: ./gradlew spotlessCheck
      nulls-command: ./gradlew spotbugsMain
      javadoc-command: ./gradlew javadoc
      test-command: ./gradlew test --build-cache
      test-images: postgres:17
```

## node-verify.yml

Checks a Node project: install with the npm cache, lint, type check and production build in one job, unit tests in
another. With `build-output` and `e2e-command`, the browser tests run in a third job against the build the first one
produced, and their report is kept. The build is kept as the artifact `node-build`, a `build-output.tar.gz` that
unpacks inside `directory`, so a job of the caller can use it too. A caller that calls a workflow more than once
sets `artifact-prefix` on each call, so the kept artifacts get names of their own.

```yaml
  frontend:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/node-verify.yml@v1
    with:
      directory: frontend
      lint-command: npm --prefix frontend run lint
      build-command: npm --prefix frontend run build
      build-output: .output
      test-command: npm --prefix frontend test
      e2e-install-command: npx --prefix frontend playwright install --with-deps chromium
      e2e-command: npm --prefix frontend run e2e
      e2e-report: frontend/playwright-report/
```

## docker-verify.yml

Builds each image without pushing, reading the layer cache that `docker-images.yml` writes, so a branch rebuilds only
what it changed.

```yaml
  image:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/docker-verify.yml@v1
    secrets: inherit
    with:
      images: '[{"name": "backend", "file": "Dockerfile", "image": "ghcr.io/owner/app"}]'
```

## docker-images.yml

Builds and publishes images after a green verify run of a push to the default branch or of a version tag, and on
request for a branch. Each image and architecture builds on a native runner and pushes by digest, with a registry
layer cache per image and architecture. One manifest list per image then carries the commit, `dev` on the default
branch, the branch name on request, and `latest` with `vX.Y.Z`, `vX.Y` and `vX` on a release; a pre-release such as
`v1.2.0-rc.1` gets only its own version tag. Every image carries the OCI labels of its repository and commit, which
also links a new package on ghcr.io to the repository. Architectures are `amd64` and `arm64`.

```yaml
on:
  workflow_run:
    workflows: [Verify]
    types: [completed]
    branches: [main, 'v*']
  workflow_dispatch:

jobs:
  images:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/docker-images.yml@v1
    secrets: inherit
    permissions:
      contents: read
      packages: write
    with:
      images: '[{"name": "backend", "file": "Dockerfile", "image": "ghcr.io/owner/app"}]'
```

## migration-rules.yml

On a pull request or in a merge queue, fails when a migration that already exists on the target branch was changed,
renamed or removed, since a database that ran it never runs it again, and when more than one migration is added. The
files given as `protected`, such as the setup script, are held to the first rule as well. A commit message with
`[modify patch]` sets that rule aside on purpose.

```yaml
  migrations:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/migration-rules.yml@v1
    with:
      patches: src/main/resources/database/postgresql/**/patch_*.sql
      protected: src/main/resources/database/postgresql/**/setup.sql
      version-file: src/main/resources/database/version
```

## pr-labels.yml

Labels a pull request by its branch and the files it changes, as the caller's `.github/labeler.yml` defines, and
removes labels it set that no longer apply. Labels that do not exist yet are created, which needs `issues: write`.
Called from a `pull_request_target` workflow, which reads only metadata and never runs the pull request's code.

```yaml
on:
  pull_request_target:
    types: [opened, synchronize, reopened, edited]

jobs:
  labels:
    uses: rainbowdashlabs/rainbowdashlabs/.github/workflows/pr-labels.yml@v1
    permissions:
      contents: read
      issues: write
      pull-requests: write
```
