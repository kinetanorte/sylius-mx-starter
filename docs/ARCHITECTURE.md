# Architecture

This document explains how the starter is structured and why. It is the onboarding reference for any developer or agent picking up the project.

## What this is

A Symfony/Sylius project skeleton. It is an application template, not a bundle or a framework. The stock Sylius-Standard layout is retained; the starter adds Mexican defaults, a configurable daisyUI theme, and a curated dependency set.

## One starter for every profile

There is no B2C/B2B branch and no separate B2B skeleton. A single codebase serves every deployment:

- **Profiles** (`b2c`, `b2b`, `full`) select which packs and configuration are active.
- A small store runs the B2C profile; an institutional client runs the B2B profile.
- All code lives on one version line, so fixes ship once.

Profiles are configuration, not branches. Branches would cause divergence, cherry-pick churn, and doubled CI.

## App vs extensions

The starter is the composition root. It does not contain reusable business logic.

| Concern | Lives in |
|---|---|
| Sylius model overrides | `src/Entity/` (the starter) |
| Channel, fixtures, theme selection | `config/` (the starter) |
| Thin glue: form types, Twig hooks, listeners | `src/` (the starter) |
| Theme and admin theme editor | `mx-theme`, `mx-theme-config` extensions |
| Shipping provider integrations | `mx-shipping-*` extensions |
| B2B institutional features | `mx-b2b` extension |
| CFDI invoicing | `mx-cfdi` extension (later) |
| Third-party FOSS features | Their own Composer packages |

Rule: if another deployment could use a piece of code unchanged, it belongs in an extension, not in the starter.

## Extension model

Each extension is a Sylius plugin in its own repository:

- Own models, services, routes, templates, migrations, and tests.
- Own `composer.json`, PHPStan, ECS, PHPUnit, Behat configuration.
- Communicates through explicit contracts or Sylius events, never by reaching into another extension's internals.
- Built from our plugin template, aligned to Sylius 2.2 LTS.

Extensions are distributed via Composer and wired into the starter through Symfony Flex recipes hosted in a Kineta Norte recipe repository.

## Skeleton rules

- `composer.json` is the dependency manifest; no business logic.
- `src/` holds app glue and Sylius overrides only.
- `config/packages/` holds app-level configuration, not duplicated extension defaults.
- `bin/console` and `public/index.php` stay standard.
- `tests/` and `features/` cover the integrated profiles.
- No `AppBundle`, no bundles for app features, no DDD directory experiments in the skeleton.

## Theme architecture

- Own daisyUI theme on `SyliusThemeBundle`, shop-first.
- The theme is a separate extension, not app code.
- Admin theme editor configures daisyUI tokens at runtime via CSS variables - no Tailwind rebuild on save.
- Theme configuration is per channel.
- Theme discovery: ThemeBundle scans `%kernel.project_dir%/themes` at depth 1. A theme shipped as a Composer package needs an install/symlink step or a custom configuration source.
- Admin theming is not in the barebone.

## Profiles

| Profile | Includes |
|---|---|
| `b2c` | Catalog, cart, checkout, Stripe + offline payment, shipping, orders, accounts, refunds, PDF, theme |
| `b2b` | Everything in `b2c` plus organization accounts, quotes, approvals, purchase orders, bulk ordering, catalogs |
| `full` | All capabilities |

A deployment selects a profile through configuration. Unused capabilities are absent from the container, not just hidden in the UI.

## Third-party extension governance

For every own or third-party extension, track:

- Repository, version constraint, license.
- Sylius 2.2 LTS compatibility status, plus 2.3 when evaluation starts.
- Maintenance risk: active, stale, abandoned.
- Exit plan: configure, fork, replace, or drop.
- Admin routes and permissions it adds.
- Its migrations and whether they load per profile.
- Its public contract: services, interfaces, events other code may use.

Prefer Sylius extension points (resource overrides, service decoration, state-machine callbacks, Twig hooks, event subscribers, API resources) over forking. Fork only when blocked, and keep the fork as a thin, documented patch set.

## DDD boundaries

- Each extension is a bounded context with its own model, services, and language.
- The app has a small `Shared` kernel and no domain of its own beyond composition.
- Sylius is the foundation, not an external system. Do not wrap all of it; reserve anti-corruption layers for real externals (PAC, payment gateways, carriers).
- Enforce boundaries with `phparkitect` or Deptrac in CI.
- Do not re-implement Sylius's Order, Customer, Pricing, or Payment domains.

## Related documents

- `ROADMAP.md` - feature inventory and milestones.
- `docs/DECISIONS.md` - architectural decision log.
- `docs/EXTENSIONS.md` - extension inventory.
- `docs/TESTING.md` - test levels and CI gates.
- `docs/UPGRADING.md` - upstream sync and extension releases.
