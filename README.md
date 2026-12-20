<p align="center">
    <a href="https://kinetanorte.com">
        <img src="docs/assets/kineta-logotype.png" alt="Kineta Norte" width="200">
    </a>
</p>

<h1 align="center">Sylius Mx Starter</h1>

<p align="center">
    A reusable, MIT-licensed Sylius 2.2 LTS starter for Mexican B2C/B2B commerce, built and maintained by
    <a href="https://kinetanorte.com">Kineta Norte</a> in Monterrey, Nuevo León.
</p>

## About

**Sylius Mx Starter** is a starting point for Mexican B2C/B2B ecommerce projects, based on Sylius 2.2 LTS and Symfony 7.4 LTS. It ships with Mexican defaults (es-MX, MXN, Mexico City timezone, Mexican addresses, IVA) and is designed to be configured from the Sylius admin panel: store identity, channels, payments, shipping, tax, content, and a daisyUI theme.

It is a Symfony/Sylius project skeleton. Reusable capabilities live in extensions, each in its own Composer package, so one starter serves every deployment profile.

The backend is a single monolith with a deterministic, non-agentic commerce core. AI agents, when used, are external API clients.

## Documentation

- [ROADMAP.md](ROADMAP.md) - features, milestones, and definition of done.
- [AGENTS.md](AGENTS.md) - architecture, commands, and gotchas for developers and AI agents.
- [docs/BRANCHING.md](docs/BRANCHING.md) - `main`, the pristine `2.2`/`2.3` mirrors, and the sync workflow.
- [CONTRIBUTING.md](CONTRIBUTING.md) - how to contribute.
- [CHANGELOG.md](CHANGELOG.md) - notable changes.
- [Sylius documentation](https://docs.sylius.com) - the underlying platform.
- [Symfony documentation](https://symfony.com/doc) - the underlying framework.

## Requirements

- Docker and Docker Compose (recommended), or
- PHP 8.3+, Composer, Node.js 20+ (Docker uses Node 22), Yarn, and MySQL 8.4.

## Installation

### Docker

```bash
make init
```

The storefront is then available at `http://127.0.0.1`, Mailhog at `http://127.0.0.1:8025`, and MySQL at `127.0.0.1:3306`.

Useful targets: `make up`, `make down`, `make php-shell`, `make node-watch`, `make clean`.

`make init` loads the `mexican` fixture suite: es-MX, MXN, Mexico with all 32 states, a Mexico zone, and IVA. The upstream demo data is still available with `bin/console sylius:fixtures:load default`.

Taxes are regular Sylius admin resources: manage rates and categories under Configuration → Taxes, the channel tax zone in the channel settings, and assign tax categories to products and shipping methods. The `mexican` suite seeds IVA at 16%. To sell without tax, set the rate amount to 0 or delete the rates - a 0% rate creates no tax lines. Zero-rated and exempt goods (tasa cero, exento) are modeled with their own tax categories and rates.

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

Behat configuration is YAML: copy `behat.yml.dist` to `behat.yml` before running it. UI and JavaScript scenarios need Chrome/Chromedriver or Panther. See [AGENTS.md](AGENTS.md) for focused runs and the `test_cached` environment.

## Troubleshooting

Errors and exceptions are logged by the application:

```bash
tail -f var/log/prod.log
tail -f var/log/dev.log
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. For anything larger than a bug fix, open an issue first. All pull requests target `main`, never the `2.2` or `2.3` mirrors.

## Maintained by Kineta Norte

Sylius Mx Starter is maintained by [Kineta Norte](https://kinetanorte.com), a software studio in Monterrey, Nuevo León, México. We build custom software and web systems - commerce, B2B portals, integrations, SEO/AEO, and AI agents - for businesses in Mexico.

For custom deployments, contact [hola@kinetanorte.com](mailto:hola@kinetanorte.com). AI agents are a Kineta Norte service, not a feature of this starter; the commerce backend stays deterministic.

## Support

See [SUPPORT.md](SUPPORT.md) for help channels. Security issues go through [SECURITY.md](SECURITY.md), never the public issue tracker.

## License

Released under the [MIT License](LICENSE).

Sylius is a trademark of Sylius Sp. z o.o. This project is not affiliated with or endorsed by Sylius. See [LICENSE_OF_TRADEMARK_AND_LOGO](LICENSE_OF_TRADEMARK_AND_LOGO).

## Contact

Kineta Norte · Monterrey, Nuevo León, México · [hola@kinetanorte.com](mailto:hola@kinetanorte.com) · [WhatsApp +52 811 725 4704](https://wa.me/528117254704)
