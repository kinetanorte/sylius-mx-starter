# ROADMAP

**Status:** Living document · **Owner:** Kineta Norte
**Purpose:** Feature roadmap for a reusable, MIT-licensed Sylius starter for Mexican B2C/B2B commerce.

## What this is

A generic Mexican-market commerce starter built on Sylius. It ships with Mexican defaults, a configurable daisyUI theme, and a business configuration surface in the admin panel. It is meant to be deployed per business, under that business's own domain.

It is not: a marketplace, a multi-tenant SaaS, a mobile app, a second-country/second-language product, or an autonomous-agent platform.

## Principles

- **Mexican market first.** Defaults should be right for a Mexican business before any customization.
- **Honest commerce.** Never fabricate prices, stock, reviews, ratings, delivery dates, or trust signals.
- **Configuration over implementation.** Every business setting that can live in the admin panel should live there.
- **Accessible by default.** WCAG 2.2 AA is a release gate, not an afterthought.
- **Simple over clever.** Standard, proven behavior first.
- **Open and reusable.** MIT licensed, documented, and meant to be deployed for many businesses under their own domains.

## Configuration surface

- Store identity: name, logo, favicon, contact, WhatsApp, address, social links.
- Channels: domain, locale, currency, theme.
- Payments: method settings and encrypted credentials.
- Shipping: zones, methods, rates.
- Tax: IVA rate and display policy.
- Content: pages, taxonomies, legal drafts.
- Theme: daisyUI colors, content colors, radius, sizes, border, depth, noise, light/dark, default theme, presets, import/export JSON, live preview, per-channel configuration, cache invalidation on save.
- Feature toggles per business: reviews, wishlist, B2B, and similar.

## How to read the checklist

Tags:

- **MVP** - belongs to the barebone starter.
- **B2B** - institutional capability, enabled by the B2B profile in the same starter.
- **Later** - needed eventually, not now.
- **Optional** - evaluate before committing.
- **Gate** - a quality requirement applying to every feature.

Implementation is deliberately unspecified. Each item may be covered by Sylius natively, by an existing plugin, or by our own code; that is decided when the item is started.

Rules:

- Tick an item only when it is tested and working with real data.
- Fixtures must be clearly marked as sample data.
- Missing business inputs are tracked separately, not invented here.
- Order does not imply priority.

## Delivery model

- One Symfony/Sylius skeleton for every deployment; no branches and no separate B2B starter.
- Profiles (`b2c`, `b2b`, `full`) select packs and configuration.
- Extensions are separate Composer packages in their own repositories.
- DDD boundaries live inside extensions; the starter stays a standard Sylius application.

## Milestones

| Milestone | Outcome |
|---|---|
| **M0 Foundation** | Prune the starter, Mexican defaults, theme foundation, CI green. |
| **M1 Barebone storefront** | Catalog, cart, checkout, payments, shipping, orders, accounts. |
| **M2 Configurable experience** | Admin theme editor, store settings, content pages, SEO baseline. |
| **M3 Operations and trust** | Refunds, PDF, audit, roles, security, accessibility gates. |
| **M4 B2B profile** | Organizations, quotes, approvals, purchase orders, bulk ordering, catalogs. |
| **M5 Invoicing and integrations** | CFDI via `phpcfdi`, accounting export, carrier integrations. |
| **M6 Release and reuse** | Documentation, starter packaging, second business deployment. |

## 1. Platform and operations

- [ ] **MVP** Single deployable monolith: storefront, admin, API
- [ ] **MVP** Docker development environment
- [ ] **MVP** Host-neutral configuration (no cloud lock-in)
- [ ] **MVP** Environment-based configuration and secrets
- [ ] **MVP** Database migrations
- [ ] **MVP** Multi-channel support (one business, several channels/domains)
- [ ] **MVP** Profile-based package selection (`b2c`, `b2b`, `full`)
- [ ] **MVP** Flex recipe repository for our extensions
- [ ] **MVP** Extension inventory with license and maintenance status
- [ ] **Later** Staging environment and production deploy procedure
- [ ] **Later** Backup schedule and tested restore
- [ ] **Later** Rollback procedure
- [ ] **Later** Health checks, log aggregation, monitoring
- [ ] **Later** Uptime target and incident runbook
- [ ] **Optional** Several independent stores sharing one server (deployment pattern, not a starter feature)

## 2. Mexican market foundation

- [ ] **MVP** es-MX as the default locale
- [ ] **MVP** MXN as the default currency
- [ ] **MVP** America/Mexico_City timezone
- [ ] **MVP** Mexico as the default country
- [ ] **MVP** All 32 Mexican states as provinces
- [ ] **MVP** Mexican postal-code and state validation
- [ ] **MVP** Mexican address form: street, exterior/interior number, neighborhood, city, state, postal code, references
- [ ] **MVP** MXN price formatting convention
- [ ] **MVP** IVA configuration and display policy
- [ ] **MVP** Tax zones and categories for Mexico
- [ ] **MVP** Offline payment instructions (bank, CLABE, reference, receipt, deadline)
- [ ] **MVP** Spanish admin labels and order statuses
- [ ] **MVP** Spanish storefront copy reviewed for es-MX, not Spain Spanish
- [ ] **MVP** WhatsApp/contact link
- [ ] **MVP** Legal page scaffolding: privacy notice, terms, cookies, shipping, returns, warranty
- [ ] **MVP** ARCO rights contact and account-deletion path
- [ ] **Later** CFDI: RFC, legal name, tax regime, postal code, invoice status
- [ ] **Later** Credit notes and invoice cancellation

## 3. Storefront and content

- [ ] **MVP** Home page with brand story, categories, service steps, FAQ, contact
- [ ] **MVP** Global header: categories, search, account, cart
- [ ] **MVP** Footer: help, about, legal, social, contact
- [ ] **MVP** Mobile menu with focus trap and restore
- [ ] **MVP** Category page
- [ ] **MVP** All-products page
- [ ] **MVP** Product page
- [ ] **MVP** Search results page
- [ ] **MVP** Contact page
- [ ] **MVP** FAQ page with visible answers
- [ ] **MVP** Institutional service page
- [ ] **MVP** Size guide page
- [ ] **MVP** Shipping and returns page
- [ ] **MVP** Privacy notice, terms, cookie policy
- [ ] **MVP** 404, 500, access-denied, and maintenance pages
- [ ] **MVP** Breadcrumbs
- [ ] **MVP** Loading, empty, error, and success states for every page
- [ ] **MVP** Permanent redirects from legacy URLs
- [ ] **MVP** Light and dark theme with persisted choice and no flash
- [ ] **Later** Clients/trust page (only with permission)
- [ ] **Later** Content hub (fabrics, care, fit)
- [ ] **Later** Newsroom/blog
- [ ] **Optional** Wishlist page
- [ ] **Optional** Product comparison

## 4. Catalog and discovery

- [ ] **MVP** Product families and categories
- [ ] **MVP** Category name, description, image
- [ ] **MVP** Product detail page
- [ ] **MVP** Variants by size and color
- [ ] **MVP** Variant-level SKU, price, stock
- [ ] **MVP** Sensible size ordering and disabled unavailable options
- [ ] **MVP** Product gallery with thumbnails and accessible lightbox
- [ ] **MVP** Attributes: fabric, care, fit, gender, type
- [ ] **MVP** Related products
- [ ] **MVP** Empty/loading/error catalog states
- [ ] **MVP** Catalog import/export for administration
- [ ] **MVP** Global search
- [ ] **MVP** Accent-insensitive Spanish search
- [ ] **MVP** Search across product name, category, SKU
- [ ] **MVP** Sorting: relevance, price, name
- [ ] **MVP** Pagination with accessible links
- [ ] **MVP** Taxon filtering
- [ ] **MVP** No duplicate, filtered, or sorted URLs indexed
- [ ] **MVP** Helpful empty-search state
- [ ] **MVP** Compare-at price only when a real previous price exists
- [ ] **MVP** Badges only when true
- [ ] **Later** Size chart per product family
- [ ] **Later** Made-to-order or institutional products
- [ ] **Later** Option, availability, and price-range filters
- [ ] **Later** Product bundles and kits
- [ ] **Optional** Cross-sell and up-sell rules
- [ ] **Optional** Search suggestions
- [ ] **Optional** Wishlist after extension audit

## 5. Cart and checkout

- [ ] **MVP** Add, update quantity, remove
- [ ] **MVP** Quantity bounds per line
- [ ] **MVP** Server-side totals only
- [ ] **MVP** Stock validation before payment
- [ ] **MVP** Cart persistence and expiry
- [ ] **MVP** Header cart badge, announced on change
- [ ] **MVP** Private cart page (noindex, no-store)
- [ ] **MVP** Guest checkout
- [ ] **MVP** Sign-in during checkout without losing the cart
- [ ] **MVP** Address form with autocomplete and Mexican validation
- [ ] **MVP** Shipping method selection
- [ ] **MVP** Payment method selection
- [ ] **MVP** Order summary and terms acceptance
- [ ] **MVP** Idempotent submit (no duplicate orders)
- [ ] **MVP** Confirmation page with honest payment status
- [ ] **MVP** Recovery from expired session, price change, unavailable item
- [ ] **MVP** Email, full name, and phone capture
- [ ] **Later** One-click checkout
- [ ] **Later** Saved payment methods
- [ ] **Later** Multi-address split shipping
- [ ] **Optional** Coupons and promotions
- [ ] **Optional** Gift messages and gift cards

## 6. Payments, shipping, tax, invoicing

- [ ] **MVP** Card payments through a PCI-compliant provider (Stripe)
- [ ] **MVP** Payment webhook with signature verification
- [ ] **MVP** Payment retry after failure
- [ ] **MVP** Offline payment method with real instructions
- [ ] **MVP** Payment status visible in administration
- [ ] **MVP** Full and partial refunds
- [ ] **MVP** Refund emails
- [ ] **MVP** Failed payment never marks an order paid
- [ ] **MVP** No card data on our servers
- [ ] **MVP** Shipping zones, methods, and rates
- [ ] **MVP** Real delivery estimates
- [ ] **MVP** Tracking numbers
- [ ] **MVP** Shipping confirmation email
- [ ] **MVP** Packing slips
- [ ] **MVP** Address validation
- [ ] **MVP** IVA shown consistently across product, cart, checkout, confirmation
- [ ] **MVP** Tax breakdown on the order
- [ ] **MVP** Payment reconciliation report
- [ ] **Later** Payment providers beyond Stripe
- [ ] **Later** Carrier integration
- [ ] **Later** Free-shipping threshold
- [ ] **Later** Pickup option
- [ ] **Later** Consolidated and individual delivery for institutions
- [ ] **Later** CFDI invoicing (manual first, integrated later)
- [ ] **Later** Customer tax-data capture
- [ ] **Later** Invoice status in administration
- [ ] **Later** Accounting export

## 7. Orders and after-sales

- [ ] **MVP** Order lifecycle states with readable Spanish labels
- [ ] **MVP** Admin order list, filters, detail
- [ ] **MVP** Status transitions with full audit trail
- [ ] **MVP** Order notes
- [ ] **MVP** Cancellations
- [ ] **MVP** Refunds
- [ ] **MVP** Resend emails
- [ ] **MVP** Order history in account
- [ ] **MVP** Guest order tracking by order number + email, rate-limited
- [ ] **MVP** Order confirmation email
- [ ] **MVP** Payment received email
- [ ] **MVP** Offline instructions email
- [ ] **MVP** Shipping notice email
- [ ] **MVP** Refund notice email
- [ ] **MVP** Returns and exchanges workflow
- [ ] **Optional** Abandoned-cart email with consent

## 8. Customers and accounts

- [ ] **MVP** Registration
- [ ] **MVP** Email verification
- [ ] **MVP** Login and logout
- [ ] **MVP** Password reset
- [ ] **MVP** Profile
- [ ] **MVP** Multiple addresses and default
- [ ] **MVP** Order history
- [ ] **MVP** Rate limiting on auth and reset
- [ ] **MVP** Session security and expiry
- [ ] **Later** Account deletion / ARCO request
- [ ] **Later** Wishlist
- [ ] **Optional** Two-factor authentication for customers

## 9. B2B and institutional

- [ ] **B2B** Organization accounts
- [ ] **B2B** Members and roles (admin, buyer, approver)
- [ ] **B2B** Organization addresses and billing data
- [ ] **B2B** Institutional price lists
- [ ] **B2B** Customer-specific pricing
- [ ] **B2B** Quotes / RFQ
- [ ] **B2B** Quote-to-order conversion
- [ ] **B2B** Approval workflow
- [ ] **B2B** Purchase orders
- [ ] **B2B** Bulk order entry (CSV and SKU quick order)
- [ ] **B2B** Saved carts and order lists
- [ ] **B2B** Repeat orders
- [ ] **B2B** Minimum quantities and volume tiers
- [ ] **B2B** Student or institution verification
- [ ] **B2B** Gated institution catalogs
- [ ] **B2B** Embroidery and logo upload
- [ ] **B2B** Name personalization per garment
- [ ] **B2B** On-site measurement coordination
- [ ] **B2B** Organization audit log
- [ ] **B2B** Consolidated delivery
- [ ] **Later** Credit terms
- [ ] **Later** Budgets and cost centers
- [ ] **Optional** Department or cost-center structure

## 10. Administration and business configuration

- [ ] **MVP** Admin authentication with roles
- [ ] **MVP** Dashboard: orders, revenue, pending actions
- [ ] **MVP** Catalog management
- [ ] **MVP** Inventory management
- [ ] **MVP** Customer management
- [ ] **MVP** Order management
- [ ] **MVP** Payment and refund management
- [ ] **MVP** Shipping management
- [ ] **MVP** Content pages
- [ ] **MVP** Taxonomies
- [ ] **MVP** Review moderation
- [ ] **MVP** Reports and exports
- [ ] **MVP** Least-privilege roles
- [ ] **MVP** Store identity settings: name, logo, favicon, contact, WhatsApp, address, social
- [ ] **MVP** Channel settings: domain, locale, currency, theme
- [ ] **MVP** Payment method settings and encrypted credentials
- [ ] **MVP** Shipping method settings
- [ ] **MVP** Tax settings and display policy
- [ ] **MVP** Email templates and sender settings
- [ ] **MVP** Feature toggles per business (reviews, wishlist, B2B, etc.)
- [ ] **MVP** Admin action log
- [ ] **Later** Two-factor authentication for admin
- [ ] **Later** Network-level admin access restriction
- [ ] **Optional** Promotion management
- [ ] **Optional** Admin theme

## 11. Theme and design system

- [ ] **MVP** Own daisyUI theme on top of ThemeBundle
- [ ] **MVP** Tailwind + daisyUI build pipeline
- [ ] **MVP** Light and dark themes
- [ ] **MVP** Accessible base components
- [ ] **MVP** Admin theme editor:
  - [ ] **MVP** Base colors: base-100/200/300/content
  - [ ] **MVP** Brand colors: primary, secondary, accent, neutral
  - [ ] **MVP** State colors: info, success, warning, error
  - [ ] **MVP** Content colors for every color
  - [ ] **MVP** Radius: box, field, selector
  - [ ] **MVP** Sizes: field, selector
  - [ ] **MVP** Border width
  - [ ] **MVP** Depth and noise effects
  - [ ] **MVP** Color scheme (light/dark)
  - [ ] **MVP** Default theme and default dark theme
  - [ ] **MVP** Live preview
  - [ ] **MVP** Presets based on daisyUI themes
  - [ ] **MVP** Import/export theme JSON
  - [ ] **MVP** Per-channel theme configuration
  - [ ] **MVP** Reset to defaults
  - [ ] **MVP** Contrast validation and auto-suggested content colors
  - [ ] **MVP** Cache invalidation on save
- [ ] **MVP** Logo, favicon, and OG image configuration
- [ ] **MVP** Self-hosted typography configuration
- [ ] **Later** Admin theme editor for the admin UI
- [ ] **Optional** Multiple named themes per channel

## 12. SEO and AEO

- [ ] **Gate** Unique title and description per page
- [ ] **Gate** Canonical URLs
- [ ] **Gate** One H1 and semantic headings
- [ ] **Gate** Alt text on every meaningful image
- [ ] **Gate** XML sitemap
- [ ] **Gate** robots.txt
- [ ] **Gate** noindex for private, search, and filter URLs
- [ ] **Gate** Redirect map from current URLs
- [ ] **Gate** Organization and WebSite structured data
- [ ] **Gate** Product, Offer, and Breadcrumb structured data
- [ ] **Gate** FAQPage structured data matching visible answers
- [ ] **Gate** CollectionPage and ItemList structured data
- [ ] **Gate** Service structured data
- [ ] **Gate** Open Graph and Twitter cards
- [ ] **Later** Search Console and Bing Webmaster Tools integration
- [ ] **Later** `llms.txt`
- [ ] **Later** hreflang only when a second locale exists

## 13. Accessibility and UX

- [ ] **Gate** WCAG 2.2 AA on every public and account template
- [ ] **Gate** Keyboard navigation for every flow
- [ ] **Gate** Focus management for menus and dialogs
- [ ] **Gate** 44 px touch targets
- [ ] **Gate** Contrast in both themes
- [ ] **Gate** Reduced-motion support
- [ ] **Gate** Announced errors and status messages
- [ ] **Gate** 200% zoom without loss
- [ ] **Gate** 320 px viewport without horizontal scroll
- [ ] **Gate** Screen-reader testing
- [ ] **Gate** Accessible forms with visible labels
- [ ] **Gate** Native semantics before ARIA
- [ ] **Gate** No autoplay carousels or pop-ups

## 14. Security and privacy

- [ ] **Gate** HTTPS and HSTS
- [ ] **Gate** Security headers and content security policy
- [ ] **Gate** CSRF protection
- [ ] **Gate** Input validation
- [ ] **Gate** Authorization checks on every private resource
- [ ] **Gate** Rate limiting
- [ ] **Gate** Password hashing
- [ ] **Gate** Secrets only in environment configuration
- [ ] **Gate** No PII in logs or URLs
- [ ] **Gate** Webhook signature checks
- [ ] **Gate** Dependency scanning
- [ ] **Gate** Secret scanning
- [ ] **Gate** Encrypted backups
- [ ] **Gate** Cookie consent and privacy notice
- [ ] **Gate** ARCO process
- [ ] **Gate** Data retention policy
- [ ] **Later** Admin network restriction

## 15. Performance and reliability

- [ ] **Gate** Server-rendered public pages
- [ ] **Gate** Image optimization and responsive sizes
- [ ] **Gate** Font optimization
- [ ] **Gate** Cache public pages, never private pages
- [ ] **Gate** Core Web Vitals budgets
- [ ] **Later** Monitoring and alerting
- [ ] **Later** Error tracking
- [ ] **Later** Backups and tested restore
- [ ] **Later** Rollback plan
- [ ] **Later** Uptime target

## 16. Integrations and data

- [ ] **MVP** Business event recording (orders, payments, stock, customers)
- [ ] **MVP** Idempotent consumers
- [ ] **MVP** Retry and dead-letter handling
- [ ] **Later** Outbox readiness for durable delivery
- [ ] **Later** CRM integration when a real consumer exists
- [ ] **Later** ERP integration when a real consumer exists
- [ ] **Later** Accounting export
- [ ] **Later** Shipping carrier integration
- [ ] **Later** Payment provider integrations
- [ ] **Later** Email provider integration
- [ ] **Later** Analytics
- [ ] **Later** Search Console
- [ ] **Later** Audit trail for external sync

## 17. Testing and quality

- [ ] **Gate** Unit tests for custom logic
- [ ] **Gate** Integration tests for business flows
- [ ] **Gate** Browser tests for purchase paths
- [ ] **Gate** Accessibility tests (axe) on every template
- [ ] **Gate** SEO assertions
- [ ] **Gate** Payment sandbox tests
- [ ] **Gate** Performance checks
- [ ] **Gate** Security scans
- [ ] **Gate** Fixtures clearly marked as sample data
- [ ] **Gate** No fabricated price, stock, review, rating, delivery date, or certification

## 18. Analytics and growth

- [ ] **Later** Privacy-respecting analytics
- [ ] **Later** Order conversion tracking
- [ ] **Later** Marketing email consent
- [ ] **Later** Newsletter signup
- [ ] **Optional** Abandoned cart
- [ ] **Optional** Product feeds for marketplaces
- [ ] **Optional** Reviews program
- [ ] **Optional** Content plan

## Out of scope

- Marketplace of other brands.
- Multi-tenant SaaS.
- Mobile app.
- Second language or second country in the near term.
- Autonomous agents or chatbots in the commerce backend.
- DevOps and hosting build-out.
- Payment processor, tax engine, or ERP of our own.
- A separate B2B skeleton or long-lived B2B branch.

## Definition of done

A feature is done when:

- Business behavior is documented.
- Acceptance criteria exist and pass.
- Unit and integration tests pass.
- Browser tests cover the critical path when there is a UI.
- axe reports no critical or serious issues.
- Keyboard and 320 px checks pass.
- Metadata, canonical, and structured data are correct when public.
- Private pages are noindex and no-store.
- No secret, PII, or card data is logged or exposed.
- Spanish copy is reviewed.
- Performance did not regress.
- The open business input it depended on is closed or explicitly still open.
