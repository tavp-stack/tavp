# TAVP

**Tailwind + Alpine + Volt + Phalcon** — the PHP stack that is as fast as
Phalcon and as pleasant as Laravel.

> "As fast as Phalcon, as pleasant as Laravel."

## Status Terkini

_Update: 2026-07-20 — session penutupan._

- **Keamanan**: Audit penuh 21 repo selesai. Gitea PAT & private key `tavp.my.id`
  yang bocor sudah dihapus dari seluruh history & remote (Gitea + GitHub).
  **Token Gitea wajib di-rotate** — nilainya pernah ter-expose.
- **tavp-core v1.1.4** sudah rilis (MailService 6-driver). **tavp-cli v1.0.9**
  sudah rilis (`cache:clear` fix).
- **tavpblocks**: 124 komponen (58 DaisyUI + 10 Chart.js + original).
- **tavp-cms**: 13 controller, wiring modul inti (tavpid/tavphub/tavpblocks/
  tavpkit/tavphive) dengan zero duplication.
- **Docs**: docs.tavp.web.id live (tema dark-slate + golden-yellow).
- **Workflow**: Gitea = primary, GitHub = mirror (clean). Beberapa repo masih
  punya GitHub sebagai origin — perlu dikonsolidasi.
- **Blocker**: token Gitea perlu rotate; wiring tavp-cms ↔ semua modul belum 100%.
- Dokumentasi living: lihat [`PROJECT-SUMMARY.md`](PROJECT-SUMMARY.md),
  [`NEXT_STEPS.md`](NEXT_STEPS.md), [`SESSION_LOG.md`](SESSION_LOG.md).

## Why TAVP

Phalcon is a C-extension for PHP, so it is **fast and memory-light** — sub-10ms
page loads on cheap VPS. TAVP adds a Laravel-style ergonomic layer on top
(Eloquent-like ORM, Laravel-style migrations, expressive CLI) so you get
Phalcon's speed with Laravel's developer happiness.

## The ecosystem

| Package | What it is | Laravel equivalent |
|---|---|---|
| [`tavp-core`](tavp-core) | Framework foundation (router, ORM, Volt, migrations) | Laravel framework |
| [`tavp-cli`](tavp-cli) | The `tavp` command line tool | Artisan |
| [`tavpid`](tavpid) | OTP-first authentication | Sanctum / Jetstream |
| [`tavpkit`](tavpkit) | Starter kits & bundles | Breeze / Jetstream |
| [`tavphub`](tavphub) | Admin panel | Filament / Nova |
| [`tavpblocks`](tavpblocks) | 40+ UI components (Tailwind + Alpine) | UI starter kits |
| [`tavphive`](tavphive) | Billing & subscriptions | Spark |
| [`tavp-marketplace`](tavp-marketplace) | Module marketplace backend | — |
| [`tavp-installer`](tavp-installer) | Phalcon + hosting panel installer | — |
| [`tavp-cms`](tavp-cms) | CMS — headless + traditional, BREAD, taxonomy, revisions | WordPress / Strapi / Statamic |
| [`tavp-analytics`](tavp-analytics) | Analytics, fraud detection, A/B testing | — |
| [`tavp/starter`](tavp-starter) | Project template for `tavp new` | — |
| [`tavp-web`](tavp-web) | This website (tavp.dev) | — |
| [`tavp-docs`](tavp-docs) | Documentation | — |

## Quick start

```bash
# Install TAVP CLI globally
composer global require tavp/cli

# Create a new project
tavp new my-app

# Start development server
cd my-app
tavp serve
```

## Requirements

- PHP 8.3+
- Phalcon 5.16+ (install with `tavp phalcon:install`)
- Composer 2.x
- Node.js 18+ (for frontend assets)

## Performance

Benchmarked on a 2-core VPS with 2GB RAM:

| Metric | TAVP (PHP-FPM) | TAVP (Coil/Swoole) | Laravel | WordPress |
|---|---|---|---|---|
| Requests/sec | 5,000+ | 12,000+ | 800 | 150 |
| Memory (per worker) | <15MB | <8MB | 45MB | 128MB |
| P95 latency | <5ms | <2ms | <100ms | <500ms |

## Runtimes

TAVP supports 4 runtimes — all share the same application code:

1. **PHP-FPM** — Default, works everywhere, shared hosting compatible
2. **TAVP Coil (Swoole)** — Highest performance, coroutine-based
3. **TAVP Relay (RoadRunner)** — Enterprise-grade, Go-based
4. **TAVP Weave (PHP Fibers)** — Zero dependencies, shared hosting compatible

## Status

**TAVP Stack 1.0.0 (Stable)** — Public API locked. SemVer applies.

## License

MIT
