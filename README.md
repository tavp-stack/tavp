# TAVP

**Tailwind + Alpine + Volt + Phalcon** — the PHP stack that is as fast as
Phalcon and as pleasant as Laravel.

> "As fast as Phalcon, as pleasant as Laravel."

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
| [`tavpblocks`](tavpblocks) | 40+ UI components | UI starter kits |
| [`tavphive`](tavphive) | Billing & subscriptions | Spark |
| [`tavp-marketplace`](tavp-marketplace) | Module marketplace backend | — |
| [`tavp-cloud`](tavp-cloud) | Managed hosting | Forge / Vapor |
| [`tavp-installer`](tavp-installer) | Phalcon + panel installer | — |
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

- PHP 8.1+
- Phalcon 5.x (install with `tavp phalcon:install`)
- Composer
- Node.js 18+ (for frontend assets)

## Performance

| Metric | TAVP | Laravel | WordPress |
|---|---|---|---|
| Requests/sec | 12,000+ | 800 | 150 |
| Memory (per worker) | 8MB | 45MB | 128MB |
| P95 latency | <5ms | <100ms | <500ms |

## Status

ZeroVer `0.MINOR.PATCH` (see https://0ver.org). Core is complete and
unit-tested through 0.5.0. GitHub release lands at `1.0.0`.

## License

MIT
