# Sylius Mx Starter

A reusable, MIT-licensed Sylius starter for Mexican B2C/B2B commerce. Still early in development - do not assume a feature from [ROADMAP.md](ROADMAP.md) already exists.

## Read first

- `README.md` - public positioning, setup, and installation.
- `ROADMAP.md` - feature list, milestones, and definition of done.
- `CONTRIBUTING.md` - human-facing contribution rules.
- `SECURITY.md` - how to report vulnerabilities.
- `AGENTS.md` - operational entry point for agents and developers.
- `docs/ARCHITECTURE.md` - skeleton vs extensions, profiles, theme runtime, admin configuration.
- `docs/DECISIONS.md` - architectural decision log.
- `docs/EXTENSIONS.md` - extension inventory and governance.
- `docs/BRANDING.md` - Kineta Norte identity, colors, typography, and daisyUI token mapping.
- `docs/TESTING.md` - test levels, environments, and CI gates.
- `docs/UPGRADING.md` - upstream Sylius sync and extension release process.
- `docs/BRANCHING.md` - branch topology, mirror sync, and upstream contribution workflow.

## Project constraints

- **Generic and reusable:** no client brand or content in code, fixtures, or docs.
- **Public repository:** keep internal operations, strategy, and client details out of docs and commits.
- **Payments:** keep Stripe, Refund, and PDF generation. Adyen, Mollie, and PayPal are to be removed. On 2.2, Refund and PDF are installed transitively through Adyen; when Adyen is removed, require `sylius/refund-plugin` explicitly.
- **Invoicing:** CFDI/factura is out of scope for now; planned around `phpcfdi` to stay independent of any PAC/ERP vendor.
- **Non-agentic backend:** AI agents are external API clients at most. Keep commerce logic deterministic.
- **One monolith:** storefront, admin, and API in one deployable.
- **Host-neutral:** no hosting or cloud lock-in. DevOps is out of scope.
- **Baseline:** Sylius 2.2 LTS (end of support Dec 2028) with Symfony 7.4 LTS.
- **Skeleton:** this is a Symfony/Sylius project skeleton. Keep the stock layout; do not add DDD layers here.

## Architecture

- One starter for every profile: no B2C/B2B branches and no separate B2B skeleton. Profiles select packs and configuration.
- Extensions are separate Composer packages in their own repositories: theme, theme configuration, shipping providers, B2B, invoicing.
- The app is the composition root: config, fixtures, channel setup, thin glue, and Sylius overrides only.
- DDD applies inside extensions: each extension is a bounded context with its own layers as needed.
- Prefer Symfony Flex recipes for extension wiring over duplicating config in the skeleton.
- Third-party FOSS extensions are dependencies: pin versions and track license, compatibility, and maintenance status.

## Theme direction

- Build our own daisyUI theme on top of `SyliusThemeBundle`.
- The theme is shop-first and ships as its own extension, not as app code.
- The differentiator is an admin panel that configures the daisyUI theme completely - colors, content colors, radius, sizes, border, depth, noise, light/dark, default theme - similar to the daisyUI theme generator.
- Plan for runtime CSS-variable overrides instead of rebuilding Tailwind on every save.
- Theme configuration is per channel.
- Admin theming is not in the barebone; the shop theme comes first.

## Contact

**Kineta Norte** · Monterrey, Nuevo León, México

- Web: [kinetanorte.com](https://kinetanorte.com)
- Email: [hola@kinetanorte.com](mailto:hola@kinetanorte.com)
- WhatsApp: [+52 811 725 4704](https://wa.me/528117254704)

## Fresh checkout

`vendor/`, `node_modules/`, `composer.lock`, `yarn.lock`, `behat.yml`, `phpunit.xml`, `compose.override.yml`, and built assets are gitignored and absent. Install dependencies before running anything. Whether this project should commit lockfiles is an open decision.

## Setup and running (Docker is the primary workflow)

- `make init` - full first-time setup: copies `compose.override.dist.yml`, installs Composer/Node deps, builds assets, runs `sylius:install`, starts containers.
- `make up` / `make down` - start/stop containers; `make clean` also removes volumes.
- `make php-shell` / `make node-shell` / `make node-watch` - shells and asset watcher inside containers.
- After `make init`: app on `http://127.0.0.1` (nginx port 80), Mailhog on `:8025`, MySQL on `:3306`.
- Without Docker: `composer install`, `yarn install`, `yarn build`, `bin/console sylius:install`, then serve `public/`.

## Key commands

- Console: `bin/console ...`.
- Migrations: `bin/console doctrine:migrations:diff` then `bin/console doctrine:migrations:migrate -n` (namespace `DoctrineMigrations`, table `sylius_migrations`, path `migrations/`).
- Fixtures: `bin/console sylius:fixtures:load`.
- Frontend: `yarn build`, `yarn build:prod`, `yarn watch` (Webpack Encore, output in `public/build`). Node deps `file:`-link into `vendor/sylius`, so install Composer deps first. Node 20 is the host default via `.node-version`; the Docker `nodejs` service uses Node 22 by default.

## Testing

- PHPUnit: `vendor/bin/phpunit` (config `phpunit.xml.dist`, bootstrap `tests/bootstrap.php`, `APP_ENV=test`). `tests/` is nearly empty; most coverage is Behat.
- Behat config is YAML: `behat.yml.dist`. Copy it to `behat.yml` (gitignored) or pass `--config`.
- Behat suites/features come from `vendor/sylius/sylius/features` plus local `features/`. The default run excludes `@todo` and `@cli`.
- Focused runs: `vendor/bin/behat path/to/file.feature`, `--tags=@tag`, `--suite-tags=@api,@domain`.
- JS/UI Behat needs Chrome: chromedriver at `127.0.0.1:9222` or Panther. Behat's `base_url` is `http://127.0.0.1:8080`, not the Docker nginx port 80.
- CI defaults to `APP_ENV=test_cached` (`.env.test_cached`, `config/services_test_cached.yaml`) to exercise a warmed cache; `test` is the normal uncached env.

## Static checks

- `vendor/bin/phpstan analyse` - level 9 over `bin/ config/ public/ src/ tests/`.
- `bin/console lint:twig src`, `bin/console lint:container`, `bin/console lint:yaml src`.
- `vendor/bin/ecs check src` when the ECS binary is available (`ecs.php`).
- `composer rector-dry-run` / `composer rector-apply` (`rector.php`, `src/`).

## Where to make changes

- `src/Entity/` - copies of Sylius core models overriding vendor classes. They are wired in `config/packages/_sylius.yaml` under `resources.*.classes.model` and excluded from autowiring in `config/services.yaml`. Change the `App\Entity\*` copy, not `vendor/`.
- `config/packages/sylius_*.yaml` and `config/routes/sylius_*.yaml` - plugin configuration and routes. Removing a plugin means touching these, `config/bundles.php`, `composer.json`, `package.json`, and the entities that use its traits.
- `themes/` - ThemeBundle scans this directory only (depth 1) for themes.
- `templates/` - Twig overrides. `assets/` - frontend entrypoints. `translations/` - es-MX overrides.
- `migrations/` - generate the baseline only after the final bundle set is settled.

## Gotchas

- `src/Entity` classes are entangled with Mollie/Adyen interfaces and traits (`Product`, `ProductVariant`, `Order`, `GatewayConfig`, `AdminUser`). Removing those plugins without cleaning the entities breaks autoloading.
- Adyen currently pulls in `sylius/refund-plugin` and `sylius/pdf-generation-bundle` transitively. When removing Adyen, add `sylius/refund-plugin` to `composer.json` in the same change so refunds and PDFs survive.
- Sylius ships Spanish (`es`) translations but no `es_MX` files; plan for fallback plus MX overrides.
- Sylius does not seed Mexican provinces. `GeographicalFixture` only creates provinces explicitly listed; add the 32 states in fixtures.
- `sylius_api` is enabled only in `dev` in `config/packages/sylius_api.yaml`; enable it per environment when an integration needs it.
- Theme assets need both `assets:install` and `sylius:theme:assets:install`.
- Payment state must only change on verified provider confirmation - never from a browser redirect or an exception path.
- Do not fabricate prices, stock, reviews, ratings, delivery dates, or trust signals in fixtures or templates.

## License

Released under the [MIT License](LICENSE).

Sylius is a trademark of Sylius Sp. z o.o. This project is not affiliated with or endorsed by Sylius. See [LICENSE_OF_TRADEMARK_AND_LOGO](LICENSE_OF_TRADEMARK_AND_LOGO) for the upstream trademark and logo terms.

## Agent skills

Agent skills are local. Install them with `npx skills`, keep them out of git, and do not commit them. See `.gitignore`.

## Repository and branching

- **Remotes:** `origin` is our repository (`kinetanorte/sylius-mx-starter`); `upstream` is `Sylius/Sylius-Standard`. Never push to `upstream`.
- **`main`** is the product branch and GitHub default. It carries the starter docs, configuration, and application changes. All feature, fix, and docs PRs target `main`.
- **`2.2`** is a pristine mirror of `upstream/2.2` (Sylius 2.2 LTS, end of support Dec 2028). It contains no local commits.
- **`2.3`** is a pristine mirror of `upstream/2.3` (Sylius 2.3, standard release). It is an evaluation and upgrade path, not the baseline.
- **Sync a mirror:** `git fetch upstream --prune`, then `git switch 2.2`, `git merge --ff-only upstream/2.2`, `git push origin 2.2`. Repeat for `2.3` only when needed.
- **Merge down:** `git switch main` and `git merge 2.2` by default. Merge `2.3` only when intentionally moving the baseline.
- **Upstream contributions:** branch from `2.2` or `2.3`, open the PR against the matching Sylius branch, then fast-forward the mirror and merge it into `main`.
- **Branch naming:** `feat/`, `fix/`, `docs/`, `chore/`, or `refactor/` plus a short description (for example `feat/mx-theme-config`).
- **PRs:** target `main` and squash-merge. Never open a PR against `2.2` or `2.3`.
- **Releases:** tag from `main` (`v0.x.y`). Create release branches lazily, only when an older line needs a fix.
- **Extensions:** live in `extensions/` locally (gitignored) and in their own repositories.
- **Force pushes:** only our fork, only with `--force-with-lease`, never `upstream`. The mirrors are protected after setup.
- **Dependabot:** version updates target `main`; mirrors receive no dependency PRs.
- See `docs/BRANCHING.md` and ADR-016/ADR-017 for the rationale.

## Sylius release cycle and LTS

- **Sylius 2.2 (LTS, current base):** released Dec 17, 2025, end of maintenance Dec 2027, end of support Dec 2028. Mirrored as `2.2` from `upstream/2.2`.
- **Sylius 2.3 (sync/upgrade mirror):** released Sep 28, 2026, end of maintenance Jun 2027, end of support Dec 2027. Standard release, not the baseline. Mirrored as `2.3`.
- **Sylius 1.14 (LTS):** security fixes only, end of support Dec 2026.
- **Sylius 2.4:** development starts Q4 2026, release date TBA. Evaluate after it ships and stabilizes.
- **Symfony 7.4 (LTS):** end of bug fixes Nov 2028, security fixes Nov 2029.
- Stay on Sylius 2.2 LTS and Symfony 7.4 LTS for production. Move to 2.3 or 2.4 only through a deliberate upgrade on `main`.
- The `2.2` and `2.3` mirrors are fast-forward only. Prefer merging a mirror over cherry-picking; cherry-pick only a specific upstream fix when a merge is not appropriate, and record why.
