# Changelog

All notable changes to the TAVP Stack project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security
- **Audit keamanan penuh 21 repo (2026-07-20)**: ditemukan Gitea PAT bocor di
  history `tavp-wiki` (commit `a543ad5 "Update wiki with real API token"`) +
  URL remote, dan private RSA key `tavp.my.id` di history `tavpbox`.
- Remediasi: rewrite history `tavp-wiki` (force-push Gitea), `tavpbox`
  (force-push Gitea + GitHub), seret `.git` lokal ke bersih, hapus token dari
  URL remote, purge `refs/original` + `git gc --prune=now`.
- Scan final: **0 token / 0 RSA key** di history semua repo; **0 token** di
  URL remote manapun.
- **Wajib (USER ACTION)**: rotate token Gitea (`git.glotama.com` → Settings →
  Applications) & reissue cert/key `tavp.my.id`. Kredensial = LOCAL ONLY,
  tidak pernah di-commit ke repo manapun.

### Added
- `tavp-core`: `QueryBuilder::orWhere()` untuk global search lintas kolom.
- `tavpbox`: TZ env support (`Asia/Jakarta` default, override via config).

### Changed
- `tavpbox`: disable HTTPS / wildcard-cert generation (HTTP-only) — menghapus
  ketergantungan pada private key `tavp.my.id` yang bocor.
- Semua repo: `.gitignore` diperkuat (`.opencode/`, `*.pem`, `*.key`,
  `internal/certs/embedded/`).

### Documentation
- Comprehensive project summary ditambahkan (`PROJECT-SUMMARY.md` + Gitea Wiki).
- `NEXT_STEPS.md` & `SESSION_LOG.md` sebagai living handoff antar session.
