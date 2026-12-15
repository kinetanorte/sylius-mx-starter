# Contributing to Sylius Mx Starter

Thank you for your interest in contributing. This starter is a public, MIT-licensed project and we welcome focused contributions.

## How to contribute

1. **Open an issue first** for anything larger than a bug fix, so the approach can be discussed.
2. **Fork the repository** and create a branch from `main`.
3. **Make your changes** following the conventions below.
4. **Run the static checks** before opening a pull request.
5. **Open a pull request against `main`** referencing the related issue.

## Reporting issues

Use [GitHub issues](https://github.com/kinetanorte/sylius-mx-starter/issues) to report bugs or suggest ideas. Include:

- A clear description of the problem or feature.
- Steps to reproduce (for bugs).
- Expected vs actual behavior.
- Environment details when relevant (PHP version, Docker setup).

## Code conventions

- PHP 8.3+ with `declare(strict_types=1)`.
- Symfony 7.4 LTS and Sylius 2.2 LTS compatibility.
- 4 spaces indentation for PHP, YAML, XML, Twig, and other files (2 spaces for JSON and JS).
- All customer-facing copy in Mexican Spanish (es-MX), never Spain Spanish.
- No fabricated data: prices, stock, reviews, ratings, delivery dates, or trust signals must be real or clearly marked as sample.
- Accessibility: WCAG 2.2 AA on every public and account template.

## Development workflow

### Setup

```bash
make init
```

See [AGENTS.md](AGENTS.md) for full setup and running instructions.

### Tests

```bash
vendor/bin/phpunit
vendor/bin/behat
```

Behat configuration is YAML: copy `behat.yml.dist` to `behat.yml` (gitignored) before running it. UI and JavaScript scenarios need Chrome/Chromedriver or Panther.

### Static checks

```bash
vendor/bin/phpstan analyse
vendor/bin/ecs check src
bin/console lint:twig src
bin/console lint:container
bin/console lint:yaml src
```

All of these must pass before a pull request is merged.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): description
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

- Imperative mood, lowercase, no trailing period.
- Keep the subject under 72 characters.
- Add a body when the change needs explanation.

## Pull requests

- Keep PRs focused on a single concern.
- Target `main`. Never open a PR against the `2.2` or `2.3` mirrors.
- Include tests for new behavior.
- Update documentation when the change affects business rules.
- Ensure static checks pass.
- Be responsive to review feedback.

For upstream Sylius fixes, branch from the matching mirror and follow [docs/BRANCHING.md](docs/BRANCHING.md).

## Spanish copy review

All customer-facing strings must be reviewed for Mexican Spanish. Spain-Spanish terms are replaced ("pedido" vs "orden" decision per platform, "carrito", "envío"). Product names stay as the business defines them.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
