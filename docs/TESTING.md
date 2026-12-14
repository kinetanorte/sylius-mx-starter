# Testing

Testing strategy and commands for the starter and its extensions.

## Test levels

| Level | What it proves |
|---|---|
| Unit | Money, variants, stock rules, totals, URLs, schema builders |
| Integration | Cart, checkout, orders, refunds, accounts, B2B flows |
| Browser (Behat) | Real purchase paths, accessibility, responsive behavior |
| Manual | Screen reader, keyboard, visual review, Spanish copy |

## Environments

- `test` - normal uncached test environment (`.env.test`).
- `test_cached` - production-like warmed cache (`.env.test_cached`, `config/services_test_cached.yaml`). CI defaults to this.

## Commands

### PHPUnit

```bash
vendor/bin/phpunit
vendor/bin/phpunit --filter TestClassName
```

Config: `phpunit.xml.dist`, bootstrap `tests/bootstrap.php`, `APP_ENV=test`. `tests/` is nearly empty; most coverage is Behat.

### Behat

Config is PHP, not YAML: `behat.dist.php`. Copy it to `behat.php` (gitignored) or pass `--config`.

```bash
vendor/bin/behat
vendor/bin/behat path/to/file.feature
vendor/bin/behat --tags=@tag
vendor/bin/behat --suite-tags=@api,@domain
```

Suites/features come from `vendor/sylius/sylius/features` plus local `features/`. The default run excludes `@todo` and `@cli`.

Tags used in CI: `@cli`, `@api`, `@domain`, `@ui`, `@hybrid`, `@javascript`, `@mink:chromedriver`.

### JavaScript and UI Behat

Requires Chrome: chromedriver at `127.0.0.1:9222` or Panther. Behat's `base_url` is `http://127.0.0.1:8080`, not the Docker nginx port 80.

### Static checks

```bash
vendor/bin/phpstan analyse          # level 9, bin/ config/ public/ src/ tests/
vendor/bin/ecs check src            # ecs.php, not run in CI
bin/console lint:twig src
bin/console lint:container
bin/console lint:yaml src
composer rector-dry-run            # rector.php, src/
```

## CI gates

- Static checks run first, then tests.
- CI uses `APP_ENV=test_cached` by default.
- A feature is done when: tests pass, axe reports no critical/serious issues, keyboard and 320 px checks pass, metadata and structured data are correct when public, private pages are noindex and no-store, no secret/PII/card data is logged, Spanish copy is reviewed, performance did not regress.

## Fixtures

Fixtures are clearly marked as sample data. Never fabricate prices, stock, reviews, ratings, delivery dates, or trust signals. `GeographicalFixture` only creates provinces explicitly listed; add the 32 Mexican states in fixtures.

## Related documents

- `AGENTS.md` - commands and gotchas.
- `ROADMAP.md` - definition of done and quality gates.
- `docs/ARCHITECTURE.md` - profiles and CI matrix.
