# Decisions

Architectural decision log. Each entry records the decision, its context, and its consequences so future agents do not reopen settled questions.

## ADR-001: Single starter for all profiles

**Decision:** One starter repository with profile-based configuration instead of separate B2C and B2B skeletons or long-lived branches.

**Context:** B2C and B2B share catalog, brand, and commerce core. Branches would diverge, require cherry-picking, and double CI.

**Consequences:** Profiles (`b2c`, `b2b`, `full`) select packs and configuration. All code lives on one version line. A small store deploys without institutional machinery.

## ADR-002: Extensions in separate repositories

**Decision:** Reusable features ship as independent Composer packages, not as app code.

**Context:** The starter must stay a clean Symfony skeleton. Features like the daisyUI theme, theme editor, shipping providers, B2B, and CFDI are reusable across deployments.

**Consequences:** Each extension has its own repo, bundle, tests, migrations, and Flex recipe. The starter is the composition root. DDD boundaries live inside extensions.

## ADR-003: Symfony skeleton, not a bundle

**Decision:** Keep `type: project` with the stock Sylius-Standard layout. No DDD folders in the app, no bundles for app features.

**Context:** Symfony best practices say bundles are for reusable software; application logic belongs in `src/` organized by namespace. The starter is a template, not a framework.

**Consequences:** The app stays thin and familiar to any Symfony developer. Reusable code goes in extensions.

## ADR-004: Stripe as the only built-in card gateway

**Decision:** Keep Stripe (already integrated, common in Mexico). Remove Adyen, Mollie, and PayPal.

**Context:** Fewer payment integrations means less maintenance and smaller surface. Stripe covers the launch tier. Additional gateways (Conekta, Mercado Pago, Openpay) are added later as extensions.

**Consequences:** The starter ships with card (Stripe) plus offline payment (bank transfer). Payment state changes only on verified provider confirmation.

## ADR-005: Refund and PDF generation kept

**Decision:** Keep Refund and PDF generation.

**Context:** Refunds are needed from day one. PDF covers invoices and packing slips until CFDI arrives.

## ADR-006: CFDI deferred to `phpcfdi`

**Decision:** Tax/CFDI/factura is out of scope for the barebone. When implemented, use `phpcfdi` libraries to avoid vendor lock-in with platforms like Facturama.

**Context:** CFDI requires SAT certification, tax data, and legal input. Rushing it risks rejected invoices.

**Consequences:** The store does not claim to issue invoices it cannot issue. Customer tax data capture and invoice status land in the B2B profile or a dedicated extension.

## ADR-007: Non-agentic backend

**Decision:** The commerce backend stays deterministic. AI agents are external API clients at most.

**Context:** Sylius ships an API, but embedding agent logic in commerce would couple the core to LLM behavior. The site and services may use AI; the store does not.

**Consequences:** No agent-specific features in the starter. The API remains a capability for integrations, not a driver of business logic.

## ADR-008: Host-neutral, DevOps out of scope

**Decision:** No cloud or hosting lock-in. Docker for development. No deployment build-out in the starter.

**Context:** Clients host on their own infrastructure. The starter must run anywhere Symfony runs.

**Consequences:** No Platform.sh/Upsun configs are required. Deployment documentation is generic.

## ADR-009: Admin-configurable daisyUI theme

**Decision:** Build our own theme on `SyliusThemeBundle` with an admin panel that configures daisyUI tokens at runtime via CSS variables.

**Context:** A reusable starter must be brandable without code changes. Our own theme, built on SyliusThemeBundle with a daisyUI admin editor.

**Consequences:** Runtime CSS-variable overrides, no Tailwind rebuild on save. Theme configuration is per channel. Admin theming is deferred.

## ADR-010: No branches for B2B

**Decision:** No long-lived B2B branch. B2B is a profile and a set of extensions.

**Context:** Branches diverge and require cherry-picking. A single version line with profile selection is easier to maintain.

**Consequences:** All code is tested against both profiles in CI.

## ADR-011: Commit lockfiles

**Decision:** To be confirmed. Upstream Sylius-Standard intentionally ignores `composer.lock` and `yarn.lock`. For a starter that teams copy, committing them gives reproducible installs.

**Context:** Reproducibility vs. flexibility.

**Consequences:** If committed, updates require `composer update` and a review of the diff.

## ADR-012: Sylius 2.3 baseline

**Decision:** Pin to Sylius 2.3. Support window is still under review.

**Context:** The starter tracks Sylius 2.3. Pinning gives a stable target.

**Consequences:** Extensions must declare their supported Sylius versions and be tested against them.

## ADR-013: Mexican defaults

**Decision:** es-MX, MXN, America/Mexico_City, MX country, 32 states, Mexican address validation, IVA configuration, offline payment instructions, Spanish copy review.

**Context:** The starter is for Mexican businesses. Defaults should be right before any customization.

**Consequences:** Fixtures must seed the 32 states. Spanish translations ship as overrides, not as `es_MX` files.

## ADR-014: Honest commerce

**Decision:** Never fabricate prices, stock, reviews, ratings, delivery dates, or trust signals.

**Context:** Trust is the product. Invented data destroys it.

**Consequences:** Fixtures are clearly marked as sample data. Empty states are preferred over fake content.

## ADR-015: Quality gates

**Decision:** WCAG 2.2 AA, SEO/AEO, security, and performance are release gates, not nice-to-haves.

**Context:** The starter is meant to ship for real businesses. Accessibility and performance are legal and business requirements.

**Consequences:** Every public template must pass axe and Core Web Vitals budgets. Private pages are noindex and no-store.
