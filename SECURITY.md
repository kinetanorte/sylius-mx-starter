# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| Unreleased (current development) | Yes |

## Reporting a vulnerability

If you discover a security vulnerability in this project, please report it responsibly.

**Do not open a public issue.** Instead, send an email to:

- **Email:** [hola@kinetanorte.com](mailto:hola@kinetanorte.com)
- **Subject:** `[SECURITY] Kineta Norte Commerce Starter - vulnerability report`

Include:

- A description of the vulnerability.
- Steps to reproduce or proof of concept.
- The potential impact.
- Your contact information for follow-up.

## Response

We aim to acknowledge reports within 48 hours and provide a fix or mitigation plan within 7 days for critical issues.

## Scope

This policy covers the starter repository itself. Vulnerabilities in upstream dependencies (Sylius, Symfony, etc.) should be reported to those projects directly.

## Security practices

- Secrets are stored in environment configuration only, never in the repository.
- Payment credentials are never logged or exposed to the customer.
- Admin access should be restricted by network location in production.
- Webhooks are verified by signature before changing payment state.
- CSRF protection is enabled on all state-changing forms.
- Rate limiting is applied to login, password reset, tracking, and checkout.

## Responsible disclosure

We ask that you give us reasonable time to address the issue before public disclosure. We will credit you in the release notes unless you prefer to remain anonymous.
