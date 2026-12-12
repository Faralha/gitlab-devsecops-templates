# gitlab-devsecops-templates

GitLab CI/CD templates with security scanning built in, from the DevOps work at Lab MCI. The repo has two parts:

| Path | What |
|---|---|
| [`templates/`](templates/) | GitLab **CI/CD components** (`app`, `vps`): one `include:` gives a repo secret scan, test, build, deploy and ops buttons. `app` deploys to the [mci-deploy](https://github.com/Faralha/mci-deploy) platform; `vps` deploys to a standalone Docker host through its own runner. Reference: [docs/components.md](docs/components.md). |
| [`examples/<stack>/`](examples/) | Full **DevSecOps pipelines** per stack (Express, Flask, Go Gin, Next.js, Flutter): `.gitlab-ci.yml`, `deploy.sh`, `cleanup.sh` and `sonar-project.properties`, for repos that deploy with Docker Compose and a Cloudflare tunnel. Guide: [docs/pipeline-guide.md](docs/pipeline-guide.md) (Indonesian). |

All hostnames are examples (`example.com`). Runner tags are `docker` (general jobs), `build` (image builds) and `deploy` (shell runner on the deploy host); rename them to match your runners.

## Pipeline stages

The example pipelines run these stages (Flutter stops after `sonar_check`: no Docker build or deploy). Several checks are still permissive while teams adopt the pipeline; [docs/pipeline-guide.md](docs/pipeline-guide.md) lists, per stage, the current setting and the recommended strict one. The Express example adds a `SECURITY_SCAN_ENABLED` toggle.

| Stage | Tool | What it checks |
|---|---|---|
| `test` | stack test runner (pytest, Jest, `go test`, `flutter test`) | unit tests and coverage report for SonarQube |
| `lint` | flake8 + pylint, ESLint, golangci-lint, `flutter analyze` | style and simple logic errors |
| `secret_scan` | [TruffleHog](https://github.com/trufflesecurity/trufflehog) | verified secrets in the latest commit (`--only-verified --fail`) |
| `sast` | [Semgrep](https://semgrep.dev) | insecure code patterns: rule packs per framework plus `p/secrets`, or `--config=auto` |
| `sast` | [Trivy](https://trivy.dev) (filesystem) | vulnerable dependencies and misconfigurations, HIGH and CRITICAL |
| `sonar_check` | [SonarQube](https://www.sonarsource.com/products/sonarqube/) | bugs, code smells, coverage; quality gate is waited for on `staging` and `main` |
| `build` | Docker + Trivy (image) | builds the image, then scans it for vulnerabilities and secrets |
| `deploy` | `deploy.sh` | Docker Compose service + Cloudflare tunnel route per environment (`main` is manual) |
| `dast` | [OWASP ZAP](https://www.zaproxy.org) baseline | passive scan of the deployed URL (dev and staging) |
| `cleanup` | `cleanup.sh` | removes a `dev_*` environment (container, DNS record, tunnel route); manual |

The `app` component is lighter: TruffleHog secret scan, optional lint, test, BuildKit build pushed to the GitLab registry, and a blue/green deploy through mci-deploy.

## Use it

**Component** (copy this repo into your GitLab instance, mark it as a CI/CD Catalog project, and tag a release `1.0.0`):

```yaml
# .gitlab-ci.yml of your app
include:
  - component: $CI_SERVER_FQDN/<group>/gitlab-devsecops-templates/app@1
    inputs:
      stack: python        # node | python | go | other
```

**Example pipeline**: copy `examples/<stack>/` into the root of your repo, then set the CI/CD variables listed in [docs/pipeline-guide.md](docs/pipeline-guide.md#prerequisites) (`SONAR_HOST_URL`, `SONAR_TOKEN`, tunnel IDs) and, on the deploy host, `ROOT_DOMAIN` and `ENV_BASE_DIR` if the defaults do not fit. Details: [examples/README.md](examples/README.md).

## Credits

- Pipeline guide co-authored with Nuril Qolbi Zam Zami.
- Components and repository by Muhammad Zufar Al Hafidz.

## License

[MIT](LICENSE)
