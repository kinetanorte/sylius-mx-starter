# Upgrading

How to keep Sylius Mx Starter and its extensions aligned with upstream Sylius and with each other. The branch topology is documented in `docs/BRANCHING.md`.

## Baseline

- Product branch: `main`
- Baseline: Sylius 2.2 LTS, Symfony 7.4 LTS
- Upstream mirrors: `2.2` and `2.3`
- Upgrade path: evaluate 2.3 (and later 2.4) on the mirror, then merge into `main` only as a deliberate upgrade

## Syncing an upstream mirror

Never commit to `2.2` or `2.3`. They are byte-for-byte mirrors.

```bash
git fetch upstream --prune
git switch 2.2
git merge --ff-only upstream/2.2
git push origin 2.2
```

Repeat for `2.3` only when you need the newer line:

```bash
git fetch upstream --prune
git switch 2.3
git merge --ff-only upstream/2.3
git push origin 2.3
```

If upstream rewrote history, stop and verify the new tip. Temporarily allow a force-push on the mirror, use `git push --force-with-lease origin 2.2`, then re-enable protection. Never force-push `upstream`.

## Merging upstream into the product branch

```bash
git switch main
git merge 2.2
```

Merge `2.3` only when intentionally moving the baseline:

```bash
git switch main
git merge 2.3
```

After a normal 2.2 sync:

1. Read the Sylius release notes and upgrade guide.
2. Run `composer update` and review the diff.
3. Run PHPUnit, Behat, and all static checks.
4. Check Behat templates for upstream changes, especially ShopBundle templates.
5. Update migrations if entity mappings changed.
6. Update `CHANGELOG.md`.
7. Tag a starter release from `main`.

The `sylius_api` bundle is enabled only in `dev` in `config/packages/sylius_api.yaml`. Enable it per environment when an integration needs it.

## Upstream contributions

Branch from the matching mirror, not from `main`:

```bash
git fetch upstream --prune
git switch -c fix/upstream-something 2.2
# make the change and commit
git push origin fix/upstream-something
```

Open the pull request against `Sylius/Sylius-Standard:2.2`. After it is merged:

```bash
git fetch upstream --prune
git switch 2.2
git merge --ff-only upstream/2.2
git push origin 2.2
git switch main
git merge 2.2
```

Use `2.3` instead of `2.2` only when the fix targets the 2.3 line.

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

## Notes for 2.2

- Behat uses YAML: `behat.yml.dist` -> `behat.yml`.
- Frontend uses `webpack.config.js`.
- Host Node default is 20 (`.node-version`); Docker uses Node 22.
- Symfony is `^7.4` only.
- Refund and PDF are currently transitive through Adyen; add `sylius/refund-plugin` explicitly when Adyen is removed.
