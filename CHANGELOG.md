# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Project documentation set: `AGENTS.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, and `AUTHORS.md`.
- Architecture documentation in `docs/`: `ARCHITECTURE.md`, `DECISIONS.md`, `EXTENSIONS.md`, `TESTING.md`, `UPGRADING.md`, and `BRANCHING.md`.
- `docs/BRANDING.md` with the product identity, Kineta Norte identity, colors, typography, and daisyUI token mapping.
- Kineta Norte logotype and isotype assets in `docs/assets/`.
- GitHub issue templates, pull request template, and Copilot instructions.
- `CLAUDE.md` pointing to `AGENTS.md`.
- Dependabot configuration for Composer and GitHub Actions, targeting `main`.

### Changed

- Product name is **Sylius Mx Starter**; Kineta Norte remains the maintainer and brand.
- Baseline is Sylius 2.2 LTS with Symfony 7.4 LTS.
- History starts from `upstream/2.2`; `main` is the product branch and `2.2`/`2.3` are pristine upstream mirrors. See `docs/BRANCHING.md` and ADR-016/ADR-017.
- `README.md` shortened to the standard Sylius starter shape, with 2.2 tooling details.
- Repository automation now targets `main` and no longer inherits Sylius team ownership or auto-merge.

### Removed

- `CONFLICTS.md` (stale upstream conflict history).
- Inherited `.github/workflows/auto-merge.yml` (requires an unset `DEPENDABOT_TOKEN`).
- Unused Sylius autolabeler configuration.

## Notes

- CFDI/factura invoicing is out of scope for now; planned around `phpcfdi`.
- B2B capabilities ship in the same starter, enabled per deployment profile.
- AI agents are external API clients; the backend stays non-agentic.
