# Implementation Code

Kumpulan template konfigurasi CI/CD Pipeline untuk setiap framework yang digunakan dalam tim. Copy file yang sesuai ke root project masing-masing.

## Struktur Direktori

```
examples/
├── README.md (file ini)
├── nextjs/
│   ├── .gitlab-ci.yml
│   ├── sonar-project.properties
│   ├── deploy.sh
│   └── cleanup.sh
├── flask/
│   ├── .gitlab-ci.yml
│   ├── sonar-project.properties
│   ├── deploy.sh
│   └── cleanup.sh
├── go-gin/
│   ├── .gitlab-ci.yml
│   ├── sonar-project.properties
│   ├── deploy.sh
│   └── cleanup.sh
├── express/
│   ├── .gitlab-ci.yml
│   ├── sonar-project.properties
│   ├── deploy.sh
│   └── cleanup.sh
└── flutter/
    ├── .gitlab-ci.yml
    └── sonar-project.properties
```

> **Note Flutter:** `deploy.sh` dan `cleanup.sh` tidak disertakan karena pipeline Flutter hanya mencakup test dan sonar check. Build mobile (APK/IPA) dan distribusi aplikasi tidak terintegrasi dengan sistem deployment Docker + Cloudflare tunnel yang digunakan pipeline ini — jika dibutuhkan di masa depan, eskalasi ke DevOps team atau engineer yang familiar dengan Flutter mobile CI/CD.

---

## Framework yang Didukung

| Framework | Language | Test Tool | Pipeline Stages |
|-----------|----------|-----------|-----------------|
| **NextJS** | TypeScript/JS | Jest | Test →  Lint → Secret Scan → SAST → Sonar → Build → Deploy → Cleanup |
| **Flask** | Python | Pytest | Test →  Lint → Secret Scan → SAST → Sonar → Build → Deploy → Cleanup |
| **Go Gin** | Go | go test | Test →  Lint → Secret Scan → SAST → Sonar → Build → Deploy → Cleanup |
| **Express.js** | TypeScript/JS | Jest | Test →  Lint → Secret Scan → SAST → Sonar → Build → Deploy → Cleanup |
| **Flutter** | Dart | flutter test | Test →  Lint → Secret Scan → SAST → Sonar |

---

## Cara Menggunakan

Copy semua file dari folder stack yang sesuai ke **root directory project**:

```
your-project/
├── .gitlab-ci.yml          ← copy dari folder stack
├── sonar-project.properties ← copy dari folder stack
├── deploy.sh               ← copy dari folder stack (kecuali Flutter)
└── cleanup.sh              ← copy dari folder stack (kecuali Flutter)
```

Setelah semua file dicopy dan dikonfigurasi, commit dan push ke branch `dev_*` untuk memulai pipeline pertama kali — bisa via terminal (`git add`, `git commit`, `git push`) atau langsung dari VSCode Source Control.

> **Note:** Pastikan CI/CD Variables sudah dikonfigurasi di GitLab sebelum pipeline dijalankan. Lihat bagian [Prerequisites](../docs/pipeline-guide.md#prerequisites) di main guide.

---

## Konfigurasi Wajib Setelah Copy

### 1. `.gitlab-ci.yml`

| Variable | Keterangan |
|----------|------------|
| `PROD_SUBDOMAIN_OVERRIDE` | **Wajib diisi DI REPO FRONTEND, untuk repo backend dikosongkan saja** — nama subdomain final aplikasi di production. Contoh: `"bpmn"` → `https://bpmn.example.com` |
| `INTERNAL_PORT` | Port internal aplikasi. Default: **Express `3000`**, **Flask `5000`**, **Go Gin `8080`**, **NextJS `3140`** — sesuaikan jika berbeda |
| `SECURITY_SCAN_ENABLED` | **Hanya pada template Express.js.** Flag opsional untuk mengaktifkan SAST (Semgrep, Trivy FS) dan DAST (OWASP ZAP). Default `"false"` (nonaktif). Set `"true"` di GitLab CI/CD Variables untuk mengaktifkan. SonarQube dan Secret Scan tetap aktif terlepas dari flag ini |

### 2. `sonar-project.properties`

File ini sudah dikonfigurasi sesuai struktur folder standar masing-masing template. **Tidak perlu diubah** kecuali struktur project berbeda dari template standar tim.

---

## Scripts

### `deploy.sh`

Menangani build Docker image dan deployment ke server via docker-compose dan Cloudflare tunnel. Dijalankan otomatis oleh pipeline — **tidak perlu dijalankan manual**.

### `cleanup.sh`

Menghapus container, DNS record, dan konfigurasi tunnel untuk development environment. Di-trigger **manual via GitLab UI** pada pipeline branch `dev_*`.

---

**Version:** 1.0.0  
**Last Updated:** February 2026  
**Maintained by:** DevOps Team