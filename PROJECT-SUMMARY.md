# TAVP Stack — Comprehensive Project Summary

> Living document. Mirror dari Gitea Wiki. Tujuannya: session/computer mana pun
> bisa pickup langsung tanpa reka ulang konteks. Update tiap session penutupan.

## 1. Filosofi
TAVP = **curated stack**, BUKAN framework. Kombinasi **Tailwind + Alpine + Volt +
Phalcon** dalam arsitektur modular multi-repo. Prinsip inti: **ZERO DUPLICATION** —
setiap kepentingan (auth, admin, UI, billing, team) hidup di repo sendiri dan
di-compose oleh `tavp-cms`.

## 2. Stack & Arsitektur
- **Frontend**: Tailwind CSS (+ DaisyUI sebagai komponen), Alpine.js, Volt
  (server-rendered components ala Livewire).
- **Backend**: Phalcon (C-extension, ekstrem cepat) sebagai kernel.
- **CMS** = produk tipis yang me-wire modul: `tavpid` + `tavphub` + `tavpblocks`
  + `tavpkit` + `tavphive` + `tavp-analytics`.

## 3. Peta Repo (21 repo, org `tavp-stack`)
| Repo | Peran | Status |
|------|-------|--------|
| `tavp` | Meta/orchestrator + dokumentasi pusat (README, CHANGELOG, NEXT_STEPS, SESSION_LOG, PROJECT-SUMMARY) | aktif |
| `tavp-core` | Kernel: SqlSchema, DB, Queue, Schedule, MailService (6 driver), Auth | v1.1.4 |
| `tavp-cli` | CLI 34 perintah (cache:clear, schedule:run, cms:publish, migrate, serve, make:*) | v1.0.9 |
| `tavpid` | Auth: OtpService, TokenService, SessionAuth, AccessControl (wildcard) | v1.0.0 (31 test) |
| `tavphub` | Admin hub: HubController, Dashboard, Resource, 6 Volt view | v1.1.0 |
| `tavpblocks` | 124 komponen UI (58 DaisyUI + 10 Chart.js + original) | aktif |
| `tavp-cms` | 13 controller, CmsServiceProvider, zero duplication | aktif |
| `tavpkit` | Teams/tenant | wired |
| `tavphive` | Billing: Stripe/PayPal/Xendit gateway | wired |
| `tavp-analytics` | Analytics | wired |
| `tavp-docs` | VitePress site → docs.tavp.web.id (Vercel) | live |
| `tavpbox` | CLI/tooling deploy (Go) | v1.9.1 |
| `tavpbox-cli` / `tavpbox-desktop` | tooling pendukung | - |
| `tavp-installer` / `tavp-starter` / `tavp-marketplace` | scaffolding/distribusi | - |
| `tavp-internal` | aset internal (logo dll) | - |
| `tavp-web` / `tavp-wiki` / `tavp-docs-OLD` | satelit | - |

## 4. Fitur yang sudah dibangun
- Auth multi-metode (OTP, magic link, Google/Apple OAuth, TOTP) — `tavpid`.
- Admin panel server-rendered (Volt) — `tavphub`.
- 124 UI block + Chart.js + DaisyUI — `tavpblocks`.
- MailService 6 driver (smtp/mailgun/sendgrid/ses/postmark/gmail) — `tavp-core`.
- Multi-tenant billing — `tavphive`.
- Docs site dark-slate + golden-yellow di docs.tavp.web.id.

## 5. Coding Standards ("Human Style")
snake_case (PHP var), PascalCase (class), template `.php` untuk Volt, TIDAK ada
referensi "AI" di output publik, komentar hanya kalau diminta.

## 6. Workflow (WAJIB)
- **Gitea** (`git.glotama.com/tavp-stack`) = PRIMARY. **GitHub**
  (`github.com/tavp-stack`) = MIRROR (README + Release saja, harus CLEAN — tidak
  ada `.opencode/` atau dev file).
- Alur: Issue Gitea → commit + push Gitea (origin) → mirror GitHub → update Wiki
  → comment di Issue.
- **SELALU push ke kedua repo.**
- ⚠️ Inkonsistensi: `tavp-core`, `tavp-docs`, `tavpbox-cli`, `tavpbox-desktop`
  masih punya GitHub sebagai `origin` — perlu dikonsolidasi ke Gitea.

## 7. Postur Keamanan (pasca-audit 2026-07-20) ✅
- Audit penuh 21 repo: Gitea PAT bocor di history `tavp-wiki` (commit `a543ad5`)
  + URL remote; private RSA key `tavp.my.id` di history `tavpbox`.
- Remediasi: rewrite history `tavp-wiki` (force-push Gitea), `tavpbox`
  (force-push Gitea+GitHub), seret `.git` lokal ke bersih, hapus token dari URL
  remote, purge `refs/original` + `gc --prune`.
- Scan final: **0 token / 0 RSA key** di history semua repo; **0 token** di URL remote.
- **ATURAN**: tidak ada kredensial di repo manapun (Gitea/GitHub). Kredensial =
  LOCAL ONLY. Audit keamanan wajib SEBELUM push apa pun.
- 🔴 **Token Gitea PERLU DI-ROTATE** (nilainya pernah ter-expose).

## 8. Cara Pickup (komputer lain / session baru)
1. Clone modul dari Gitea: `git clone https://git.glotama.com/tavp-stack/<repo>.git`
2. Baca `PROJECT-SUMMARY.md` + `NEXT_STEPS.md` + `SESSION_LOG.md` (di repo `tavp`).
3. Environment: PHP 8.3+, Phalcon 5.16+ (C-ext), Composer, Node 18+.
   Untuk `tavp-web-id`: Lando (`lamp`, PHP 8.3, MariaDB, Mailpit :8026).
4. Install Phalcon di Lando: `lando ssh -u root -c "bash /app/vendor/tavp/cli/scripts/install-phalcon.sh"`
5. Lihat Issues terbuka di Gitea untuk pekerjaan yang berhenti.

## 9. Status & Blocker
- ✅ Security audit selesai; semua repo bersih.
- 🔴 Token Gitea perlu rotate; cert `tavp.my.id` perlu reissue.
- 🟡 Wiring `tavp-cms` ↔ semua modul belum 100%.
- 🟡 Beberapa repo masih GitHub-origin (inkonsisten).

## 10. Next Steps (prioritas)
1. Rotate token Gitea + reissue cert `tavp.my.id`.
2. Konsolidasi origin repo → Gitea.
3. Selesaikan wiring `tavp-cms` ↔ semua modul.
4. Rilis resmi v1.0 modul inti (tavp-core, tavp-cli, tavpid, tavphub).
5. Audit keamanan rutin SEBELUM setiap push.
