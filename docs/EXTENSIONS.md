# Extensions

Inventory and governance for the extensions this starter depends on. Extensions live in their own repositories and are installed through Composer.

## Own extensions

| Extension | Purpose | Status |
|---|---|---|
| `mx-theme` | daisyUI theme (shop-first) | Planned |
| `mx-theme-config` | Admin theme editor (daisyUI tokens, live preview, per-channel) | Planned |
| `mx-b2b` | Organization accounts, quotes, approvals, purchase orders, bulk ordering, catalogs | Later |
| `mx-cfdi` | CFDI invoicing via `phpcfdi` | Later |
| `mx-shipping-*` | Shipping provider integrations | Later |

## Third-party FOSS extensions

| Extension | Purpose | License | Sylius 2.2 LTS | Status |
|---|---|---|---|---|
| *None yet* | - | - | - | - |

## Extension governance

For every extension (own or third-party), track:

- **Repository** and **version constraint**.
- **License** - the starter is MIT; a plugin may not be. Track compatibility before shipping.
- **Sylius version support** - declared and tested, not assumed.
- **Maintenance status** - active, stale, or abandoned.
- **Exit plan** - configure, fork, replace, or drop.
- **Admin routes and permissions** it adds.
- **Migrations** and whether they load per profile.
- **Public contract** - services, interfaces, events other code may use.

## Extension development

Extensions are built from our plugin template and aligned to Sylius 2.2 LTS. Each one must include:

- Own models, services, routes, templates, migrations, and tests.
- PHPUnit, Behat, PHPStan, ECS, and Rector configuration.
- A README with installation, configuration, architecture, and compatibility.
- A changelog and license file.
- Public contracts (interfaces) for extension points.

## Extension points (prefer over forking)

- Resource class overrides (`config/packages/_sylius.yaml`).
- Service decoration and compiler passes.
- State-machine callbacks.
- Twig hooks and template overrides.
- Event subscribers.
- API Platform resources in `src/ApiResource` and `config/api_platform`.

Fork a plugin only when blocked, and keep the fork as a thin, documented patch set that can be dropped when upstream catches up.

## Third-party extension inventory

Populate this table when an extension is adopted. Review quarterly.

| Extension | Version | License | Compatibility | Risk | Exit plan |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

## Related documents

- `docs/ARCHITECTURE.md` - app vs extensions, profiles, boundaries.
- `docs/DECISIONS.md` - ADR-002, ADR-005, ADR-006.
- `AGENTS.md` - commands and gotchas.
