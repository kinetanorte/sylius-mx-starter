# Branding

Kineta Norte identity as used by this starter. Public brand facts only.

## Product

- **Product name:** Sylius Mx Starter (repository slug `sylius-mx-starter`).
- **Relationship to Kineta Norte:** maintained and sponsored by Kineta Norte; the product name identifies the starter, while Kineta Norte remains the brand, maintainer, logo owner, and copyright holder.
- **Positioning:** a reusable, MIT-licensed Sylius starter for Mexican B2C/B2B commerce, based on Sylius 2.2 LTS and Symfony 7.4 LTS.
- **What it is not:** not a hosted service, not a Sylius product, not a client project. Kineta Norte may use it as marketing and as the base for client deployments.

## Identity

- **Name:** Kineta Norte
- **Location:** Monterrey, Nuevo León, México
- **What we do:** custom software and web systems - commerce, B2B portals, integrations, SEO/AEO, and AI agents.
- **Voice:** premium but warm, calm, precise, confident. No hype, no exclamation marks, no fabricated claims.
- **Language:** Spanish (es-MX) for customer-facing copy; English for engineering documentation.
- **Contact:** hola@kinetanorte.com · WhatsApp +52 811 725 4704 · https://kinetanorte.com
- **Copyright:** © 2026 Kineta Norte

## Logo

Assets live in `docs/assets/`:

| File | Use |
|---|---|
| `kineta-logotype.png` | README header, documentation covers |
| `kineta-isotype.png` | Favicon, admin avatar, compact marks |

The mark is a geometric "K" with an upward north-east arrow. Keep the original proportions and colors; do not recolor or distort it. The Sylius trademark and logo policy remains separate - see `LICENSE_OF_TRADEMARK_AND_LOGO`.

## Colors

| Token | Light | Dark | Use |
|---|---|---|---|
| Page background | `#F8FAFC` | `#0F172A` | Page surface |
| Heading text | `#0F172A` | `#F8FAFC` | Headings, wordmark |
| Body text | `#475569` | `#CBD5E1` | Body copy |
| Muted text | `#475569` at 72% | `#94A3B8` | Captions, secondary labels |
| Primary | `#2563EB` | `#3B82F6` | Primary actions, focus, accent |
| Secondary | `#1D4ED8` | `#2563EB` | Hover states |
| Accent | `#2563EB` | `#60A5FA` | Highlights |

Electric Cobalt (`#2563EB`) is reserved for primary actions and key emphasis, not decoration.

## Typography

| Role | Family |
|---|---|
| Headings | Plus Jakarta Sans |
| Body | Inter |
| Technical / metrics | JetBrains Mono |

Fonts are self-hosted. The theme should expose them as configurable options with these defaults.

## daisyUI default theme

Suggested factory theme for the theme editor. Admins can change every token per deployment.

```css
@plugin "daisyui/theme" {
    name: "kineta";
    default: true;
    color-scheme: light;

    --color-base-100: #F8FAFC;
    --color-base-200: #E2E8F0;
    --color-base-300: #CBD5E1;
    --color-base-content: #0F172A;

    --color-primary: #2563EB;
    --color-primary-content: #FFFFFF;
    --color-secondary: #1D4ED8;
    --color-secondary-content: #FFFFFF;
    --color-accent: #2563EB;
    --color-accent-content: #FFFFFF;
    --color-neutral: #0F172A;
    --color-neutral-content: #F8FAFC;

    --color-info: #2563EB;
    --color-info-content: #FFFFFF;
    --color-success: #16A34A;
    --color-success-content: #FFFFFF;
    --color-warning: #D97706;
    --color-warning-content: #FFFFFF;
    --color-error: #DC2626;
    --color-error-content: #FFFFFF;

    --radius-selector: 0.25rem;
    --radius-field: 0.5rem;
    --radius-box: 0.75rem;
    --size-selector: 0.25rem;
    --size-field: 0.25rem;
    --border: 1px;
    --depth: 1;
    --noise: 0;
}
```

A dark variant mirrors the palette with `--color-base-100: #0F172A` and `--color-base-content: #F8FAFC`.

## Rules

- Do not invent prices, clients, certifications, or testimonials in branded material.
- Do not imply Sylius endorsement. The project is an independent starter.
- Keep internal operations and client details out of public branding.
