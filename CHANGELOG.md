# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Project documentation set: `AGENTS.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, and `AUTHORS.md`.
- Architecture documentation in `docs/`: `ARCHITECTURE.md`, `DECISIONS.md`, `EXTENSIONS.md`, `TESTING.md`, and `UPGRADING.md`.
- `docs/BRANDING.md` with Kineta Norte identity, colors, typography, and daisyUI token mapping.
- Kineta Norte logotype and isotype assets in `docs/assets/`.
- GitHub issue templates, pull request template, and Copilot instructions.
- `CLAUDE.md` pointing to `AGENTS.md`.

### Changed

- `README.md` shortened to the standard Sylius starter shape.

### Removed

- `CONFLICTS.md` (stale upstream conflict history).

## Notes

- CFDI/factura invoicing is out of scope for now; planned around `phpcfdi`.
- B2B capabilities ship in the same starter, enabled per deployment profile.
- AI agents are external API clients; the backend stays non-agentic.
