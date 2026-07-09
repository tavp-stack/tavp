# TAVP

**Tailwind + Alpine + Volt + Phalcon** — the PHP stack that is as fast as
Phalcon and as pleasant as Laravel.

TAVP is a full ecosystem, not just a framework:

| Package | What it is | Laravel equivalent |
|---|---|---|
| `tavp-core` | Framework foundation (router, ORM, Volt, migrations) | Laravel framework |
| `tavp-cli` | The `tavp` command line tool | Artisan |
| `tavpid` | OTP-first authentication | Sanctum / Jetstream |
| `tavpkit` | Starter kits & bundles | Breeze / Jetstream |
| `tavphub` | Admin panel | Filament / Nova |
| `tavpblocks` | 40+ UI components | UI starter kits |
| `tavphive` | Billing & subscriptions | Spark |
| `tavp-marketplace` | Module marketplace backend | — |
| `tavp-cloud` | Managed hosting | Forge / Vapor |
| `tavp-installer` | Phalcon + panel installer | — |
| `tavp-web` | This website (tavp.dev) | — |
| `tavp-docs` | Documentation | — |

## Why TAVP

Phalcon is a C-extension for PHP, so it is **fast and memory-light** — sub-10ms
page loads on cheap VPS. TAVP adds a Laravel-style ergonomic layer on top
(Eloquent-like ORM, Laravel-style migrations, expressive CLI) so you get
Phalcon's speed with Laravel's developer happiness.

## Get started

```bash
composer create-project tavp/core my-app
cd my-app
tavp key:generate
lando start
```

## Status

ZeroVer `0.MINOR.PATCH` (see https://0ver.org). Core is complete and
unit-tested through 0.5.0. GitHub release lands at `1.0.0`.

## License

MIT
