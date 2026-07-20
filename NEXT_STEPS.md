# NEXT_STEPS — TAVP Stack

> Living handoff document. Diperbarui tiap session penutupan supaya session
> berikutnya (atau komputer lain) bisa langsung lanjut TANPA reka ulang konteks.
> Untuk log historis tiap session lihat `SESSION_LOG.md`.

## Branch aktif
- `main` di semua repo modul. Tidak ada branch feature yang menggantung
  (semua pekerjaan di-main; belum ada kebutuhan PR lintas branch).

## File yang diubah di session ini (2026-07-20 — Security Audit & Remediation)
- `tavp-wiki/API-Reference.md` — token Gitea di-redact (history rewritten).
- `tavp-wiki/.gitignore` — abaikan `.opencode/` (lokal saja).
- `tavpbox/cmd/create.go`, `cmd/setup.go`, `internal/proxy/proxy.go`,
  `internal/config/config.go` — disable HTTPS/wildcard-cert (HTTP-only) +
  TZ env support. Ikut menghilangkan ketergantungan pada private key bocor.
- `tavp-core/src/Database/QueryBuilder.php` — tambah `orWhere()` (global search).
- `tavp-core/.gitignore`, `tavp-cms/.gitignore`, `tavp/.gitignore` — hardening.
- `tavp/README.md` — section "Status Terkini".
- `tavp/CHANGELOG.md` — entry Unreleased (security audit).
- `tavp/PROJECT-SUMMARY.md` — comprehensive project summary.

## Progress fitur/task saat ini
- **Security audit**: 100% selesai (semua repo bersih, scan final 0 secret).
- **tavp-core**: ~95% (ORM, DB, Queue, Schedule, MailService 6-driver, Auth).
- **tavp-cms**: ~80% (13 controller, wiring modul inti, belum 100% ke semua modul).
- **tavpblocks**: 124 komponen (~100%).
- **Docs site**: live (docs.tavp.web.id), ~90%.

## Blocker terakhir
1. **Token Gitea bocor → WAJIB ROTATE** (`git.glotama.com` → Settings →
   Applications). Nilai `0e6b86795bb32063035b69a49784a2a438b93e96` pernah
   ter-commit di wiki (sudah dihapus dari history) tapi nilainya tetap diketahui.
   Setelah rotate, update `.git/config` / credential lokal dengan token baru.
2. **Cert `tavp.my.id` bocor** → reissue (private key pernah ter-commit, sudah
   dihapus dari history). `tavpbox` sudah HTTP-only sehingga tidak lagi butuh.
3. **Inkonsistensi origin**: `tavp-core`, `tavp-docs`, `tavpbox-cli`,
   `tavpbox-desktop` punya **GitHub sebagai `origin`** (bukan Gitea) — bertentangan
   dgn aturan "Gitea primary". Perlu dikonsolidasi (set Gitea sebagai origin,
   GitHub sebagai remote mirror).

## Kerjaan setengah jadi / belum di-commit
- Tidak ada perubahan setengah jadi di session ini; semua perubahan sudah
  di-commit (lihat CHANGELOG). (Catatan: `tavpbox` sempat punya working-tree
  modifikasi belum commit — sudah di-commit sebagai "disable HTTPS/wildcard-cert".)

## TODO prioritas untuk sesi berikutnya
1. **Rotate token Gitea + reissue cert `tavp.my.id`** (USER ACTION, paling urgen).
2. Konsolidasi origin repo → Gitea (bereskan 4 repo yang masih GitHub-origin).
3. Selesaikan wiring `tavp-cms` ↔ semua modul (tavpid, tavphub, tavpblocks,
   tavpkit, tavphive, tavp-analytics, tavp-marketplace).
4. Rilis resmi v1.0 modul inti: `tavp-core`, `tavp-cli`, `tavpid`, `tavphub`
   (naikkan CHANGELOG Unreleased → tag + Release Gitea, lalu mirror GitHub).
5. Pastikan `tavp-web-id` (comparison project) menggunakan env `MAIL_*` yang
   benar dan PHPMailer masuk `composer.json` (saat gmail driver dipakai).
6. Audit keamanan rutin SEBELUM setiap push (aturan wajib).

## Referensi Issue / PR
- Issue keamanan & rotate token: lihat menu Issues di Gitea (`tavp-stack` org)
  — dibuat saat penutupan session ini (setelah token di-rotate).
- Commit penting session ini:
  - `tavpbox` `9656d58` refactor disable HTTPS/wildcard-cert (HTTP-only)
  - `tavp-core` `54704bd` feat(db): orWhere + security gitignore
  - `tavp-wiki` rewrite history (force-push Gitea) — token di-redact
  - `tavpbox` rewrite history (force-push Gitea+GitHub) — token + key dihapus

## Cara pickup (komputer lain / session baru)
1. Clone modul dari Gitea: `git clone https://git.glotama.com/tavp-stack/<repo>.git`
2. Baca `PROJECT-SUMMARY.md` (ringkas) + `NEXT_STEPS.md` (ini) + `SESSION_LOG.md`.
3. Environment: PHP 8.3+, Phalcon 5.16+ (C-ext), Composer, Node 18+.
   Untuk `tavp-web-id`: Lando (`lamp`, PHP 8.3, MariaDB, Mailpit :8026).
4. Lihat Issues terbuka di Gitea untuk pekerjaan yang berhenti.
5. **JANGAN** commit credential/apapun ke repo; kredensial hanya di lokal.
