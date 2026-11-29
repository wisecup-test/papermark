---
version: 2
name: cross-cutting-subsystem-domains-requiring-background-t-45d2
description: "Next Core Framework Module Adoption: Subsystem Domains Requiring Background Task Triggers"
metadata:
  actual:
    adr_id: 45d29a91-29f4-439d-8b5d-5521935b278b
    status: accepted
    candidate_group_id: b02eba2b-a266-4d59-8a69-22667ef626eb
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - ee/stripe/webhooks/**
      - lib/**
---

# Next Core Framework Module Adoption: Subsystem Domains Requiring Background Task Triggers

Scope: applies to `app/**`, `ee/features/**`, `ee/limits/**`, `ee/stripe/webhooks/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All web application routes, HTTP API endpoints, authentication flows, and webhook ingestion handlers within core and enterprise modules.
- Server-side request guards, middleware layers, and presentation components interacting directly with framework runtime interfaces.

### Rules

- **R-45D29A91-001** SHOULD: Subsystem domains requiring background task triggers, webhook integrations, or data persistence transactions SHOULD structure their entry points within the standard route handler conventions of the framework.

### Verify

- Discover the project dependency manifest and lock artifact, and inspect the registered framework module version.
- Identify and execute the repository type-check and linting scripts to verify compliance with framework import boundaries.
- Run the automated test suite specified in the repository configuration to validate all route handlers and server runtime endpoints.

**Accept when:**

- All application route handlers and server modules import and execute within the approved core framework runtime without type or import errors.
- Repository linting, static analysis, and automated test commands pass cleanly without configuration violations.
- No unauthorized secondary HTTP server runtimes or incompatible routing frameworks are declared in the dependency manifest.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting checks executing in the continuous integration pipeline.
- Verified by: Mandatory peer code review for all new route additions, server module imports, and manifest modifications.
- Violation handling: Continuous integration build failure upon detection of unapproved web server frameworks or direct low-level socket listeners.
- Violation handling: Rejection of pull requests that bypass standard framework route handler conventions or lock-version grounding rules.
- Exception process: Submit an architectural exception request detailing technical justification, workload constraints, and isolation plans to the architecture review board.
- Exception process: Obtain formal sign-off from the platform lead and document approved exceptions with an expiration and review date.
</enforcement>
