# CI/CD components: `app` and `vps`

Shared GitLab CI/CD components for the MCI deploy platform ([mci-deploy](https://github.com/Faralha/mci-deploy)). One file in your repo, everything else is maintained in this repo.

## Use it

`.gitlab-ci.yml`:

```yaml
include:
  - component: $CI_SERVER_FQDN/<group>/gitlab-devsecops-templates/app@1
    inputs:
      stack: node          # node | python | go | other
```

`mci.yml` in the repo root describes how the app runs (port, health path, public routes, env, extra containers). See [mci.yml reference](#mciyml-reference).

`@1` follows the newest `1.x` release. Breaking changes ship as `@2`.

## What runs

| Branch | Jobs |
|---|---|
| any branch | secret scan, lint (if `lint_command`), test, build image (not pushed) |
| `staging` | the above + push image + deploy to staging (automatic, or manual with `staging_deploy: manual`) |
| `main` | the above + push image + deploy to prod (**manual**; only users allowed to merge into the protected branch `main` can run it) |

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `stack` | `other` | Picks the default test image and command |
| `test` | `command` | `command`: run `test_command` (or the stack default); `dockerfile`: build the `test` stage of the Dockerfile, works for any language; `none`: no tests |
| `test_command` | stack default | node: pnpm/yarn/npm install + test; python: uv/poetry/pip + pytest; go: `go test ./...` |
| `test_image` | stack default | node `node:24-alpine`, python `python:3.12-slim`, go `golang:1.25` |
| `test_services` | `[]` | Containers the test job needs, e.g. `[{name: "postgres:16", alias: postgres}]` |
| `lint_command` | none | Runs in the test image |
| `dockerfile`, `context` | `Dockerfile`, `.` | |
| `secret_scan` | `true` | TruffleHog, verified secrets only |
| `staging_deploy` | `auto` | `auto` or `manual` |

Test reports are picked up when present: `reports/junit.xml` (shown in merge requests) and `reports/coverage.xml` (Cobertura).

To add variables to a component job, redefine just that part in your `.gitlab-ci.yml`; GitLab merges it:

```yaml
mci:test:
  variables:
    DATABASE_URL: postgresql://postgres:test@postgres:5432/app_test
```

## Day-to-day buttons (pipeline → manual jobs)

| Job | Does |
|---|---|
| `mci:ops:<env>:status` | Version, containers, health, URLs, releases you can roll back to |
| `mci:ops:<env>:logs` | Last 300 log lines of the app |
| `mci:ops:<env>:restart` | Restart the app and wait until it passes its health check |
| `mci:ops:<env>:start`, `mci:ops:<env>:stop` | Start or stop the app |
| `mci:ops:<env>` | Anything else; set variables when you click Run: `MCI_OP=logs MCI_SERVICE=neo4j MCI_SINCE=30m`, `MCI_OP=stop MCI_SERVICE=neo4j`, `MCI_OP=run MCI_JOB=seed`, `MCI_OP=rollback MCI_SHA=ab9474d1` |

Staging buttons appear in pipelines of the `staging` branch, prod buttons in pipelines of `main`.

[DataDock](https://github.com/Faralha/datadock) shows the same buttons for the app: it runs these jobs with the user's own GitLab account, in the latest pipeline of the branch that has them, and follows the job to say whether it is queued, waiting for another action on the repo, or running. Keep the job names when changing this template.

Images go to the repo's own GitLab Container Registry (`$CI_REGISTRY_IMAGE:<sha8>`), pushed and pulled with GitLab's per-job credentials. There are no registry tokens to create or rotate. The registry must stay enabled for the repo.

The repo's group must be registered once by DevOps in `/etc/mci/projects.yml` on the server.

## CI/CD variables you set

| Where | Variable | Notes |
|---|---|---|
| Repo | `APP_ENV_FILE` | Type **File**, Protected, environment scope `staging` or `prod`. Your app's `.env` |
| Repo | anything referenced as `${NAME}` in `mci.yml` | Protected + scoped like `APP_ENV_FILE` |
| Repo | files listed in `secret_files` | Type **File**, Protected, scoped |

A variable that is Protected is only given to protected branches (`staging`, `main`). A variable scoped to `prod` is only given to the prod deploy job.

## mci.yml reference

```yaml
port: 8000                 # port the app listens on inside the container (default: EXPOSE in the Dockerfile)
health: /readyz            # required for prod; a new version only gets traffic after this answers 2xx/3xx

routes:                    # public URLs, through Cloudflare Tunnel and the gateway
  - host: portal           # prod: portal.example.com, staging: stage-portal.example.com
    path: /api             # default /
    match: prefix          # prefix (default) or exact
    strip_prefix: false    # true: the app receives /x instead of /api/x
    security_headers: true # HSTS, nosniff, referrer-policy

internal:                  # other MCI projects may call http://mci-gateway:8080/<project>/<repo>/...
  allow: [other-project]

env:                       # added to APP_ENV_FILE; ${CI_VAR} is resolved in the deploy job
  DATABASE_URL: postgresql://${APP_DB_USER}:${APP_DB_PASSWORD}@${APP_DB_HOST}:5432/${APP_DB_NAME}
  FORWARDED_ALLOW_IPS: ${MCI_GATEWAY_IP}   # filled in by the platform

secret_files:              # File-type CI variable -> read-only file in the container
  JWT_PRIVATE_KEY: /run/secrets/jwt.pem

resources: {memory: 512m, cpus: 1}
volumes: [/data]           # persistent named volumes for the app

jobs:                      # one-off commands, run with MCI_OP=run MCI_JOB=<name>
  seed: python -m scripts.seed

services:                  # extra containers, only reachable inside your project
  neo4j:
    image: neo4j:5.26      # allowed registries are set by DevOps in /etc/mci/policy.yml ; tag required, no latest
    memory: 1g             # required
    volumes: [/data]
    env:
      NEO4J_AUTH: neo4j/${NEO4J_PASSWORD}
```

Inside the project network, other repos reach your app at `http://<repo-name>:<port>` (repo name lowercase, `_` becomes `-`), and extra services at `http://<repo-name>-<service>:<port>`.

Values the platform provides: `${MCI_GATEWAY_IP}`, `${MCI_PUBLIC_URL}`, `${MCI_ENV}`, `${MCI_PROJECT}`, `${MCI_REPO}`, `${MCI_SHA}`.

Not allowed in `services`: privileged mode, Docker socket, host network, host ports, bind mounts. Ask DevOps if you need an exception.

## Component `vps`: deploy to a standalone Docker host

For apps that run on a separate Docker host with its own protected GitLab runner (runner tag `vps`) instead of the MCI platform engine.

```yaml
include:
  - component: $CI_SERVER_FQDN/<group>/gitlab-devsecops-templates/vps@1
    inputs:
      container: my-app               # container_name of the app in the compose file
      # test_command: go test ./...    # optional, runs in test_image
      # test_image: golang:1.25
```

| Branch | Jobs |
|---|---|
| any branch | secret scan, test (if `test_command`), build image (not pushed) |
| `main` (default branch) | the above + push `$CI_REGISTRY_IMAGE:<sha8>` + `vps:deploy` (**manual**, or `deploy: auto`) + buttons `vps:rollback`, `vps:status`, `vps:logs`, `vps:restart` |

How it works:

- `vps:build` runs on the `build` runner, which pushes to the registry over the internal network. Uploads through Cloudflare are capped at ~100 MB per request; downloads are not, so the host pulls through the public registry address.
- Build cache: BuildKit keeps its state in the runner's `/cache` volume, which GitLab Runner keeps per project, runner slot and protected/unprotected ref (capped at 3 GB, unused volumes removed after 14 days). Every branch also reads `$CI_REGISTRY_IMAGE:buildcache`; the default branch writes it, so a fresh runner slot is not cold. `RUN --mount=type=cache` in a Dockerfile works. To compare, run a pipeline with `VPS_BUILD_CACHE=registry` (registry cache only) or `none`.
- Secret scan runs on the general runner (tag `docker`), so it never waits for a build slot.
- `vps:deploy` runs on the host: logs in with the job token in a throw-away `DOCKER_CONFIG`, pulls `<sha8>`, copies `compose_file` to `app_dir/docker-compose.yml`, runs `docker compose up -d` and waits for `container` to be healthy. If it is not healthy within `health_timeout`, the previous image and compose file are put back.
- Roll back by hand: run `vps:rollback` with `VPS_VERSION=<sha8>`. `vps:status` lists the tags present on the host.
- `vps:logs` accepts `VPS_TAIL` and `VPS_SINCE`.

Repo requirements: a `Dockerfile`, and a compose file (default `docker-compose.vps.yml`) whose app service uses `image: ${REGISTRY_IMAGE}:${APP_VERSION}` and sets `container_name`. On the host: `app_dir` with the app's `.env`, and the external network (default `apps-network`).

| Input | Default | Meaning |
|---|---|---|
| `container` | required | Container whose health decides success |
| `runner_tag` | `vps` | Tag of the protected runner on the host |
| `compose_file` | `docker-compose.vps.yml` | |
| `app_dir` | `/srv/apps/$CI_PROJECT_NAME` | |
| `network` | `apps-network` | External network checked before deploy; empty = no check |
| `health_timeout` | `300` | Seconds |
| `deploy` | `manual` | `manual` or `auto` |
| `environment`, `environment_url` | `production`, empty | GitLab environment of the deploy job |
| `test_command`, `test_image` | empty, `alpine:3.22` | |
| `dockerfile`, `context`, `secret_scan` | `Dockerfile`, `.`, `true` | As in `app` |

## Releasing this component (DevOps)

1. Merge to `main`.
2. Tag `1.x.y`. The release job publishes it to the CI/CD Catalog, and every repo on `@1` uses it from its next pipeline.
