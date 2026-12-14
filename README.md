<p align="center">
    <a href="https://kinetanorte.com">
        <img src="docs/assets/kineta-logotype.png" alt="Kineta Norte" width="200">
    </a>
</p>

<h1 align="center">Kineta Norte Commerce Starter</h1>

<p align="center">
    A reusable Sylius starter for Mexican commerce, built by
    <a href="https://kinetanorte.com">Kineta Norte</a> in Monterrey, Nuevo León.
</p>

## About

This is a starting point for Mexican B2C/B2B ecommerce projects. It ships with Mexican defaults (es-MX, MXN, Mexico City timezone, Mexican addresses, IVA) and is designed to be configured from the Sylius admin panel: store identity, channels, payments, shipping, tax, content, and a daisyUI theme.

It is a Symfony/Sylius project skeleton. Reusable capabilities live in extensions, each in its own Composer package, so one starter serves every deployment profile.

The backend is a single monolith with a deterministic, non-agentic commerce core. AI agents, when used, are external API clients.

## Documentation

- [ROADMAP.md](ROADMAP.md) - features, milestones, and definition of done.
- [AGENTS.md](AGENTS.md) - architecture, commands, and gotchas for developers and AI agents.
- [CONTRIBUTING.md](CONTRIBUTING.md) - how to contribute.
- [CHANGELOG.md](CHANGELOG.md) - notable changes.
- [Sylius documentation](https://docs.sylius.com) - the underlying framework.
- [Symfony documentation](https://symfony.com/doc) - the underlying framework.

## Requirements

- Docker and Docker Compose (recommended), or
- PHP 8.3+, Composer, Node.js 22.13+ (or 24+), Yarn, and MySQL 8.4.

## Installation

### Docker

```bash
make init
```

The storefront is then available at `http://127.0.0.1`, Mailhog at `http://127.0.0.1:8025`, and MySQL at `127.0.0.1:3306`.

Useful targets: `make up`, `make down`, `make php-shell`, `make node-watch`, `make clean`.

### Traditional

```bash
composer install
yarn install
yarn build
bin/console sylius:install
symfony serve
```

Then open `http://localhost:8000/`.

## Testing

```bash
vendor/bin/phpunit
vendor/bin/behat
```

Behat configuration is PHP-based: copy `behat.dist.php` to `behat.php` before running it. UI and JavaScript scenarios need Chrome/Chromedriver or Panther. See [AGENTS.md](AGENTS.md) for focused runs and the `test_cached` environment.

## Troubleshooting

Errors and exceptions are logged by the application:

```bash
tail -f var/log/prod.log
tail -f var/log/dev.log
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. For anything larger than a bug fix, open an issue first.

## Support

See [SUPPORT.md](SUPPORT.md) for help channels. Security issues go through [SECURITY.md](SECURITY.md), never the public issue tracker.

## License

Released under the [MIT License](LICENSE).

Sylius is a trademark of Sylius Sp. z o.o. This project is not affiliated with or endorsed by Sylius. See [LICENSE_OF_TRADEMARK_AND_LOGO](LICENSE_OF_TRADEMARK_AND_LOGO).

## Contact

Kineta Norte · Monterrey, Nuevo León, México · [hola@kinetanorte.com](mailto:hola@kinetanorte.com) · [WhatsApp +52 811 725 4704](https://wa.me/528117254704)
