# Standard CI/CD Pipeline Guide

> Panduan implementasi CI/CD pipeline untuk multi-environment deployment

⚠️ **Note:** Terdapat beberapa aspek pipeline yang masih permisif karena masih dalam tahap pengenalan terhadap implementasi multi-environment dan Standard CI/CD Pipeline. Setiap stage akan dijelaskan dengan **implementasi saat ini** dan **best practices** untuk referensi improvement di masa depan.

## Daftar Isi

- [Overview](#overview)
- [Pipeline Stages](#pipeline-stages)
  - [1. Test Stage](#1-test-stage)
  - [2. Lint Stage](#2-lint-stage)
  - [3. Secret Scan Stage](#3-secret-scan-stage)
  - [4. SAST Stage](#4-sast-stage)
  - [5. Sonar Check Stage](#5-sonar-check-stage)
  - [6. Build Stage](#6-build-stage)
  - [7. Deploy Stage](#7-deploy-stage)
  - [8. DAST Stage](#8-dast-stage)
  - [9. Cleanup Stage](#9-cleanup-stage)
- [Pipeline Flow Diagram](#pipeline-flow-diagram)
- [Multi-Environment Strategy](#multi-environment-strategy)
- [Prerequisites](#prerequisites)
- [Best Practices Recommendations](#best-practices-recommendations)
- [Implementasi](#implementasi)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Overview

> **⚠️ Prerequisite:** Pastikan repository sudah mengimplementasikan **Multi-Environment Strategy** sebelum melanjutkan. (branch `dev_*`, `staging`, `main`; lihat [Multi-Environment Strategy](#multi-environment-strategy)).

CI/CD (Continuous Integration/Continuous Deployment) pipeline adalah sistem otomasi yang memungkinkan tim development untuk melakukan integrasi code secara kontinu dan deployment aplikasi secara otomatis ke berbagai environment. Pipeline ini dirancang untuk:

- **Meningkatkan kualitas code** melalui automated testing dan code analysis
- **Mempercepat delivery** dengan otomasi build dan deployment
- **Mengurangi human error** dalam proses deployment
- **Memastikan konsistensi** deployment di berbagai environment
- **Meningkatkan visibility** terhadap status aplikasi melalui automated feedback

Pipeline ini mendukung 3 environment utama:
- **Development:** Environment untuk testing fitur baru dari branch `dev_*`
- **Staging:** Environment untuk UAT dan final testing dari branch `staging`
- **Production:** Environment live yang diakses user dari branch `main`

## Pipeline Stages

Pipeline ini terdiri dari 9 stages utama yang berjalan secara sequential:

### 1. Test Stage

**Purpose:** Menjalankan unit tests dan mengukur code coverage

**Runs on:** Setiap commit ke branch `dev_*`, `staging`, `main`

**What it does:**

- Menjalankan automated tests sesuai framework (Jest / Pytest / go test / flutter test)
- Mengukur percentage code coverage
- Memvalidasi bahwa code baru tidak merusak functionality existing

**Output:** Test results dan coverage report yang dapat dilihat di GitLab pipeline logs

**Coverage threshold per environment** (dikonfigurasi di SonarQube Quality Gate):

| Environment | Coverage Fails When  |
| ----------- | -------------------- |
| Development | is less than **60%** |
| Staging     | is less than **70%** |
| Production  | is less than **80%** |

**Pipeline behavior per environment:**

| Environment | Test Failure           | Pipeline           |
| ----------- | ---------------------- | ------------------ |
| Development | `allow_failure: true`  | ⚠️ Warning, lanjut |
| Staging     | `allow_failure: true`  | ⚠️ Warning, lanjut |
| Production  | `allow_failure: false` | ❌ Pipeline stop   |

---

### 2. Lint Stage

**Purpose:** Memeriksa kualitas code dari sisi style dan logic sebelum masuk ke tahap analisis lebih lanjut

**Runs on:** Setiap commit ke branch `dev_*`, `staging`, `main`

**What it does:**

- Menjalankan linter sesuai framework untuk mendeteksi style violations dan potential logic errors
- Memvalidasi formatting dan code conventions
- Memastikan code memenuhi standar yang ditetapkan sebelum dianalisis lebih dalam

**Tool per framework:**

| Framework | Linter                            | Keterangan                                                                 |
| --------- | --------------------------------- | -------------------------------------------------------------------------- |
| Next.js   | `eslint` via `npx next lint`      | Style & logic check, `--max-warnings=0`                                    |
| Express   | `eslint`                          | Style & logic check, `--max-warnings=0`                                    |
| Flask     | `flake8` + `pylint`               | Flake8 untuk style (max line 120), Pylint untuk logic (`--fail-under=7.0`) |
| Go Gin    | `golangci-lint`                   | Multi-linter aggregator, timeout 5 menit                                   |
| Flutter   | `flutter analyze` + `dart format` | `--fatal-infos --fatal-warnings`, format check                             |

**Output:** Lint report di pipeline logs. Job gagal jika ada violation yang melebihi threshold.

**Pipeline behavior per environment:**

| Environment | `allow_failure` | Pipeline         |
| ----------- | --------------- | ---------------- |
| Development | `false`         | ❌ Pipeline stop |
| Staging     | `false`         | ❌ Pipeline stop |
| Production  | `false`         | ❌ Pipeline stop |

---

### 3. Secret Scan Stage

**Purpose:** Mendeteksi secrets (API keys, tokens, credentials, private keys) yang tidak sengaja ter-commit ke repository

**Runs on:** Setiap commit ke branch `dev_*`, `staging`, `main`

**What it does:**

- Scan commit terbaru (`HEAD~1`) menggunakan **TruffleHog**
- Mendeteksi secrets yang terverifikasi secara aktif (`--only-verified`) — hanya melaporkan secrets yang benar-benar valid, bukan false positives
- Gagalkan pipeline jika ditemukan secret yang terverifikasi (`--fail`)

**Output:** Laporan secrets terdeteksi di pipeline logs.

> **Note:** Flag `--only-verified` berarti TruffleHog akan mencoba memvalidasi secret (misal: test API key ke endpoint terkait). Hanya secret yang aktif yang akan memblocking pipeline.

**Pipeline behavior per environment:**

| Environment | `allow_failure` | Pipeline           |
| ----------- | --------------- | ------------------ |
| Development | `true`          | ⚠️ Warning, lanjut |
| Staging     | `false`         | ❌ Pipeline stop   |
| Production  | `false`         | ❌ Pipeline stop   |

---

### 4. SAST Stage

**Purpose:** Static Application Security Testing — mendeteksi security vulnerabilities pada source code dan dependencies menggunakan dua tools: **Semgrep** (pattern matching) dan **Trivy FS** (filesystem vulnerability scan)

**Runs on:** Setiap commit ke branch `dev_*`, `staging`, `main`

#### Semgrep

**What it does:**

- Scan source code menggunakan **Semgrep** untuk mendeteksi security vulnerabilities
- Menggunakan ruleset yang sesuai per framework
- Menghasilkan report JSON (`semgrep-report.json`) sebagai pipeline artifact

**Ruleset per framework:**

| Framework | Semgrep Config                                          | Keterangan                                 |
| --------- | ------------------------------------------------------- | ------------------------------------------ |
| Next.js   | `--config=auto`                                         | Auto-detect language, includes JS/TS rules |
| Express   | `--config=p/javascript --config=p/nodejs --config=p/secrets` | JavaScript/Node.js + Express security rules |
| Flask     | `--config=p/python --config=p/flask --config=p/secrets` | Python + Flask-specific security rules     |
| Go Gin    | `--config=p/golang --config=p/secrets`                  | Go-specific security patterns              |
| Flutter   | `--config=auto`                                         | Auto-detect (Dart support via auto)        |

**Output:** `semgrep-report.json` tersimpan sebagai artifact selama 1 minggu, dapat didownload dari GitLab pipeline UI.

**Pipeline behavior per environment:**

| Environment | `allow_failure` | Pipeline           |
| ----------- | --------------- | ------------------ |
| Development | `true`          | ⚠️ Warning, lanjut |
| Staging     | `false`         | ❌ Pipeline stop   |
| Production  | `false`         | ❌ Pipeline stop   |

#### Trivy FS

**What it does:**

- Scan filesystem project menggunakan **Trivy** untuk mendeteksi vulnerabilities pada dependencies dan misconfiguration
- Scanner yang digunakan: `vuln` (dependency vulnerabilities) dan `misconfig` (infrastructure misconfigurations)
- Hanya melaporkan severity `HIGH` dan `CRITICAL` — Medium/Low/Unknown diabaikan untuk mengurangi alert fatigue
- Pipeline langsung fail (`--exit-code 1`) jika ditemukan temuan dengan severity tersebut
- Menghasilkan report JSON (`trivy-fs-report.json`) sebagai pipeline artifact

> **Note:** Trivy FS scan berbeda dengan Trivy image scan di Build stage. Trivy FS memeriksa source code dan dependencies di filesystem **sebelum** Docker image dibangun, sedangkan Trivy di Build stage memeriksa image yang sudah jadi.

**Output:** `trivy-fs-report.json` tersimpan sebagai artifact selama 1 minggu, dapat didownload dari GitLab pipeline UI.

**Pipeline behavior per environment:**

| Environment | `allow_failure` | Pipeline           |
| ----------- | --------------- | ------------------ |
| Development | `true`          | ⚠️ Warning, lanjut |
| Staging     | `false`         | ❌ Pipeline stop   |
| Production  | `false`         | ❌ Pipeline stop   |

---

### 5. Sonar Check Stage

**Purpose:** Analisis kualitas code untuk mendeteksi bugs, vulnerabilities, dan code smells

**Runs on:** Setelah sast stage selesai

**What it does:**

- Melakukan static code analysis
- Mendeteksi potential bugs dan security vulnerabilities
- Mengukur code quality metrics (complexity, duplication, maintainability)
- Menjalankan quality gate check berdasarkan threshold yang ditetapkan

**Output:** Quality gate results (passed/failed) dan detail analysis di SonarQube dashboard

**Quality Gate conditions per environment** (Conditions on New Code, dikonfigurasi di SonarQube Dashboard):

| Metric                     | Development Fails When | Staging Fails When    | Production Fails When |
| -------------------------- | ---------------------- | --------------------- | --------------------- |
| Issues                     | is greater than **0**  | is greater than **0** | is greater than **0** |
| Security Hotspots Reviewed | is less than **100%**  | is less than **100%** | is less than **100%** |
| Reliability Rating         | is worse than **C**    | is worse than **B**   | is worse than **A**   |
| Security Rating            | is worse than **C**    | is worse than **B**   | is worse than **A**   |
| Maintainability Rating     | is worse than **C**    | is worse than **B**   | is worse than **A**   |

**Pipeline behavior per environment:**

| Environment | `qualitygate.wait` | `allow_failure` | Pipeline                                   |
| ----------- | ------------------ | --------------- | ------------------------------------------ |
| Development | `false`            | `true`          | Tidak nunggu hasil, lanjut                 |
| Staging     | `true`             | `true`          | ⚠️ Nunggu hasil, warning jika fail, lanjut |
| Production  | `true`             | `false`         | ❌ Pipeline stop jika fail                 |

---

### 6. Build Stage

**Purpose:** Build Docker image dan melakukan security scanning terhadap image yang dihasilkan

**Runs on:** Setelah sonar check selesai, untuk semua environment (`dev_*`, `staging`, `main`)

**What it does:**

- Build Docker image dari `Dockerfile` yang ada di root project
- Tag image menggunakan format `<project-name>:<commit-sha>` untuk traceability
- Scan Docker image menggunakan **Trivy** untuk mendeteksi vulnerabilities pada OS packages dan application dependencies
- Severity yang di-scan: `HIGH` dan `CRITICAL` — Medium/Low/Unknown diabaikan karena exploitability rendah, sering tidak ada fix tersedia, dan berpotensi menyebabkan alert fatigue

**Output:** Docker image tersimpan di Docker daemon server dan security scan report tampil di pipeline logs

**Runner:** Job ini berjalan di runner dengan tag `build` (runner yang memiliki akses Docker daemon)

---

### 7. Deploy Stage

**Purpose:** Deploy aplikasi ke environment target menggunakan docker-compose dan Cloudflare tunnel

**Runs on:** Setelah build stage success

**What it does:**

- Membaca `deploy.env` untuk menentukan environment target
- Menjalankan `deploy.sh` yang secara otomatis:
  - Mengalokasikan port yang tersedia di deployment server
  - Generate `docker-compose.yml` secara dynamic sesuai environment
  - Menjalankan container dengan `docker-compose up -d`
  - Mendaftarkan subdomain baru ke Cloudflare tunnel (`cloudflared tunnel route dns`)
  - Menambahkan ingress rule ke konfigurasi tunnel agar traffic diarahkan ke container

**Environments:**

| Environment | Trigger              | URL                                           | Approval             |
| ----------- | -------------------- | --------------------------------------------- | -------------------- |
| Development | Auto setelah build   | `https://<branch>_<project-name>.example.com`   | Tidak perlu          |
| Staging     | Auto setelah build   | `https://stage_<project-name>.example.com`      | Tidak perlu          |
| Production  | Manual via GitLab UI | `https://<PROD_SUBDOMAIN_OVERRIDE>.example.com` | Wajib manual trigger |

**Runner:** Job ini berjalan di runner dengan tag `deploy` (runner yang memiliki akses ke deployment server)

---

### 8. DAST Stage

**Purpose:** Dynamic Application Security Testing (DAST) untuk menguji aplikasi yang sudah ter-deploy dari sisi security pada runtime

**Runs on:** Setelah deploy stage selesai, untuk branch `dev_*` dan `staging`

**What it does:**

- Menjalankan baseline security scan menggunakan **OWASP ZAP** (`zaproxy/zap-stable`)
- Melakukan scan ke URL deployment yang dihasilkan otomatis (`$DYNAMIC_URL`)
- Menyimpan hasil scan ke file `zap_report.log` sebagai artifact
- Menjalankan scan dengan timeout 60 detik per target via `zap-baseline.py -T 60`

**Output:** `zap_report.log` tersimpan sebagai artifact selama 1 minggu, dapat didownload dari GitLab pipeline UI.

**Pipeline behavior per environment:**

| Environment | Job Available | `allow_failure` | Pipeline           |
| ----------- | ------------- | --------------- | ------------------ |
| Development | ✅ Ya         | `true`          | ⚠️ Warning, lanjut |
| Staging     | ✅ Ya         | `true`          | ⚠️ Warning, lanjut |
| Production  | ❌ Tidak      | -               | Tidak dijalankan   |

**Note:** Saat ini DAST belum diaktifkan untuk production pada implementasi `.gitlab-ci.yml`.

---

### 9. Cleanup Stage

**Purpose:** Cleanup resources development environment yang sudah tidak digunakan

**Runs on:** Manual trigger via GitLab UI, hanya untuk branch `dev_*`

**What it does:**

- Stop dan remove Docker container yang berjalan
- Menghapus log files dan port allocation files
- Menghapus DNS CNAME record dari Cloudflare
- Menghapus ingress rule dari konfigurasi Cloudflare tunnel
- Merestart tunnel agar perubahan konfigurasi diterapkan
- Prune Docker images yang sudah tidak digunakan (opsional)

**Safety Mechanism:**

- Script `cleanup.sh` hanya bisa dieksekusi untuk branch `dev_*` — ada pengecekan di awal script yang akan exit jika bukan dev environment
- Protected dari accidental cleanup di staging/production
- Harus di-trigger secara manual via GitLab pipeline UI (tidak auto-run)

## Pipeline Flow Diagram

```mermaid
flowchart TD
    A([Code commit<br/>dev_*, staging, main]) --> T[Test stage]
    T -- passed --> S[Sonar check<br/>code quality]
    T -- failed --> TP[Pipeline continues<br/>permissive mode] -.-> S
    S -- passed --> B[Build stage<br/>docker build + Trivy image scan]
    S -- failed --> SP[Pipeline continues<br/>permissive mode] -.-> B
    B -- image built --> D[Deploy stage<br/>docker compose]
    D --> Q{Branch?}
    Q -- dev_* --> DEV[Development<br/>auto deploy<br/>https://branch_project.example.com]
    Q -- staging --> STG[Staging<br/>auto deploy<br/>https://stage_project.example.com]
    Q -- main --> PRD[Production<br/>manual approval<br/>https://custom-subdomain.example.com]
    DEV --> OK1([Deployed])
    DEV -. optional .-> C[Cleanup stage<br/>manual trigger only] --> CL([Cleaned])
    STG --> OK2([Deployed])
    PRD --> OK3([Deployed])
```

## Multi-Environment Strategy

Pipeline otomatis menentukan environment berdasarkan branch:

| Branch Pattern | Environment | Deployment | URL Pattern                                   |
| -------------- | ----------- | ---------- | --------------------------------------------- |
| `dev_*`        | Development | Auto       | `https://<branch>_<project-name>.example.com`   |
| `staging`      | Staging     | Auto       | `https://stage_<project-name>.example.com`      |
| `main`         | Production  | Manual     | `https://<PROD_SUBDOMAIN_OVERRIDE>.example.com` |

**Contoh URL konkret** untuk project `orders-api`:

- `dev_feature-login` → `https://dev_feature-login_orders-api.example.com`
- `staging` → `https://stage_orders-api.example.com`
- `main` dengan `PROD_SUBDOMAIN_OVERRIDE=orders` → `https://orders.example.com`

## Prerequisites

### CI/CD Variables

Konfigurasi di **GitLab Project Settings → CI/CD → Variables**:

| Variable Name     | Description                            | Required For   |
| ----------------- | -------------------------------------- | -------------- |
| `SONAR_HOST_URL`  | SonarQube server URL                   | Sonar Check    |
| `SONAR_TOKEN`     | SonarQube authentication token         | Sonar Check    |
| `DEV_TUNNEL_ID`   | Cloudflare Tunnel ID untuk development | Deploy Dev     |
| `STAGE_TUNNEL_ID` | Cloudflare Tunnel ID untuk staging     | Deploy Staging |
| `PROD_TUNNEL_ID`  | Cloudflare Tunnel ID untuk production  | Deploy Prod    |

> **⚠️ Important:** Untuk mendapatkan kredensial variables di atas, silakan **kontak DevOps team** sebelum implementasi pipeline ini.

> **Note:** Tunnel ID yang digunakan di pipeline ini (`DEV_TUNNEL_ID`, `STAGE_TUNNEL_ID`, `PROD_TUNNEL_ID`) adalah tunnel yang di-deploy di **Docker environment** dan **berbeda** dengan Tunnel ID yang digunakan di K8s CI/CD Pipeline. Pastikan menggunakan kredensial yang tepat sesuai pipeline yang diimplementasikan.

> **Note:** GitLab Runner, SonarQube server, dan deployment infrastructure sudah disediakan oleh DevOps team.

## Best Practices Recommendations

Pipeline ini masih dalam fase permisif untuk onboarding. Berikut rekomendasi untuk enforce quality lebih ketat:

### Security Scan Toggle (Express.js)

Template `examples/express/` menambahkan flag **`SECURITY_SCAN_ENABLED`** untuk mengaktifkan/menonaktifkan security measures secara opsional. Flag ini dicatat langsung sebagai CI/CD variable di `.gitlab-ci.yml`:

```yaml
variables:
  SECURITY_SCAN_ENABLED: 'false'
```

| Nilai            | SAST (Semgrep, Trivy FS) | DAST (OWASP ZAP) | Sonar Check | Secret Scan |
| ---------------- | ------------------------ | ---------------- | ----------- | ----------- |
| `'false'` (default) | ❌ Tidak dijalankan    | ❌ Tidak dijalankan | ✅ Jalan  | ✅ Jalan    |
| `'true'`         | ✅ Jalan                 | ✅ Jalan         | ✅ Jalan    | ✅ Jalan    |

- **Default `'false'`** — pipeline Express.js hanya menjalankan Test → Lint → Secret Scan → Sonar → Build → Deploy → Cleanup. Stage `sast` dan `dast` dilewati.
- **Override tanpa mengubah file** — set `SECURITY_SCAN_ENABLED = "true"` di GitLab Project Settings → CI/CD → Variables.
- **SonarQube tetap aktif** — `sonar_check` dan `trufflehog` tidak terpengaruh flag ini, sesuai default yang diminta.

> **Note:** Flag ini saat ini hanya tersedia pada template Express.js. Framework lain (Next.js, Flask, Go Gin, Flutter) tetap menjalankan SAST/DAST tanpa toggle.

### Trivy Security Scan

**Kondisi saat ini (`--exit-code 0`):**
Trivy tetap menjalankan scan dan menampilkan hasil di pipeline logs, namun **tidak memblocking** pipeline meskipun ditemukan vulnerabilities CRITICAL atau HIGH. Build dianggap sukses, Docker image tetap di-push, dan deployment tetap berjalan.

**Behaviour jika strict (`--exit-code 1`):**
Apabila Trivy menemukan vulnerability dengan severity HIGH atau CRITICAL, build stage **langsung fail** — Docker image tidak di-push ke registry dan pipeline berhenti. Deployment tidak akan berjalan sampai vulnerability diperbaiki (update dependency atau ganti base image).

**Untuk enforce strict di production**, ganti `--exit-code 0` menjadi `--exit-code 1` di `build_image` job pada `.gitlab-ci.yml`:

```yaml
build_image:
  stage: build
  <<: *determine_environment
  script:
    - source deploy.env
    - chmod +x deploy.sh
    - ./deploy.sh build

    - echo "🛡️ Scanning local Docker image directly..."
    - docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --scanners vuln,secret --severity HIGH,CRITICAL --exit-code 1 ${CI_PROJECT_NAME}:${CI_COMMIT_SHORT_SHA}
    # ubah dari 0 ke 1
  tags:
    - build
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^dev_.*/'
    - if: '$CI_COMMIT_BRANCH == "staging"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  artifacts:
    paths:
      - deploy.env
    expire_in: 1 hour
```

| Environment | Saat Ini                         | Strict          |
| ----------- | -------------------------------- | --------------- |
| Development | `--exit-code 0` (tidak blocking) | `--exit-code 0` |
| Staging     | `--exit-code 0` (tidak blocking) | `--exit-code 1` |
| Production  | `--exit-code 0` (tidak blocking) | `--exit-code 1` |

## Implementasi

Untuk mulai menggunakan pipeline ini, lihat [Implementation Code](../examples/README.md).

## Troubleshooting

### Pipeline Stuck di Sonar Check

**Penyebab:** SonarQube server unreachable atau token invalid

**Solusi:** Verify `SONAR_HOST_URL` dan `SONAR_TOKEN` di CI/CD variables, kontak DevOps team jika perlu

### Docker Build Failed

**Penyebab:** Dockerfile error atau dependency issues

**Solusi:** Check Dockerfile syntax, verify base image, review build logs

### Deployment Failed

**Penyebab:** Cloudflare tunnel ID tidak valid atau deployment server unreachable

**Solusi:** Verify tunnel IDs di CI/CD variables, kontak DevOps team

### Trivy High Vulnerabilities

**Penyebab:** Outdated dependencies atau vulnerable base image

**Solusi:** Update dependencies, gunakan updated base image di Dockerfile

### Lint Failed

**Penyebab:** Code tidak memenuhi style conventions atau ada logic warnings yang di-flag linter

**Solusi:** Jalankan linter secara lokal (`eslint`, `flake8`/`pylint`, `golangci-lint`, atau `flutter analyze`) untuk melihat detail error, perbaiki sebelum push

### TruffleHog Secret Detected

**Penyebab:** Ada secret (API key, token, password) yang ter-commit ke repository

**Solusi:** Segera revoke secret yang terdeteksi, hapus dari git history menggunakan `git filter-branch` atau BFG Repo Cleaner, lalu generate secret baru. Jangan hanya hapus dari file terbaru — secret yang pernah ada di history tetap bisa diakses

### Semgrep Scan Failed

**Penyebab:** Ditemukan security vulnerability pattern di source code, atau ruleset config tidak valid

**Solusi:** Download `semgrep-report.json` dari pipeline artifacts untuk melihat detail findings, perbaiki vulnerability yang dilaporkan. Jika ruleset tidak valid (HTTP 404), ganti ke `--config=auto`

### DAST (OWASP ZAP) Failed

**Penyebab:** Service belum reachable di URL deployment, response time terlalu lambat, atau endpoint memblokir scanner

**Solusi:** Verifikasi aplikasi dapat diakses via `$DYNAMIC_URL`, cek health endpoint sebelum scan, lalu review `zap_report.log` di artifacts untuk detail alert

## Support

Gunakan GitHub Issues di repository ini untuk pertanyaan, laporan bug, atau usulan perbaikan.
