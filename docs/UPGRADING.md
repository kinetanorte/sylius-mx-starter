# Upgrading

How to keep the starter and its extensions aligned with upstream Sylius and with each other.

## Upstream Sylius sync

The starter tracks Sylius 2.3. When a new Sylius patch or minor release ships:

1. Read the upstream `UPGRADE-2.3.md` and changelogs.
2. Update `composer.json` constraints and run `composer update`.
3. Run the full test suite and static checks.
4. Check Behat templates for upstream changes (especially ShopBundle templates).
5. Update migrations if entity mappings changed.
6. Update `CHANGELOG.md` with the sync and any breaking changes.
7. Tag a new starter release.

The `sylius_api` bundle is enabled only in `dev` in `config/packages/sylius_api.yaml`. Enable it per environment when an integration needs it.

## Extension releases

Each extension is versioned independently. When an extension releases:

1. Update the version constraint in the starter's `composer.json`.
2. Run `composer update` and the full test suite.
3. Verify the extension's migrations apply cleanly on a fresh database.
4. Update `docs/EXTENSIONS.md` with the new version and compatibility status.
5. Update `CHANGELOG.md`.

## Profile testing

CI should run at least two profiles:

- `b2c` (minimal) - verifies the barebone ships without institutional machinery.
- `full` (B2B) - verifies all extensions compose correctly.

Unused code that only exists behind a profile must still be tested.

## Theme sync

The daisyUI theme is shop-first and tracked against Sylius ShopBundle templates. When Sylius releases a new version:

1. Diff the ShopBundle templates against the theme overrides.
2. Migrate each changed template, preserving Tailwind classes.
3. Update the `@source` globs in the theme CSS if new template paths were added.
4. Run Behat UI scenarios.

## Migration policy

- The starter generates a single baseline migration after the final bundle set is settled.
- Extensions carry their own migrations.
- A fresh install must produce a working schema from migrations alone.
- Never hand-edit a migration after it has shipped.
