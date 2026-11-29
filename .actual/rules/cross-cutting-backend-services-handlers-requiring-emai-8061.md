---
version: 2
name: cross-cutting-backend-services-handlers-requiring-emai-8061
description: "Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Backend Services Handlers Requiring Email Domain"
metadata:
  actual:
    adr_id: 80614d21-879f-47bd-b1d3-d8522b5f69c0
    status: accepted
    candidate_group_id: c00a578a-49eb-402f-b765-528fbc8e8fdd
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/api/teams/**
      - lib/utils/**
---

# Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Backend Services Handlers Requiring Email Domain

Scope: applies to `app/**`, `lib/api/teams/**`, `lib/utils/**`.

These rules are ALWAYS ACTIVE for:
- All server-side modules, enterprise authentication handlers, and utility services that parse, validate, or query email domains.

### Rules

- **R-80614D21-001** MUST: All backend services and API handlers requiring email domain extraction or normalization MUST consume the shared `@/lib/utils/email-domain` utility module.

### Verify

- Discover and run the repository test suite targeting identity, authentication, and utility modules to verify domain extraction behavior.
- Discover and execute the repository static analysis and linting checks to ensure compliance with centralized domain parsing rules across API routes.

**Accept when:**

- All domain extraction operations across authentication, SAML enforcement, and domain blocklisting successfully execute through the canonical email domain module.
- Automated verification suites confirm zero instances of ad-hoc string parsing or custom domain splitting logic across all repository handlers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis checks verifying module imports across API and utility layers.
- Verified by: Automated unit and integration test suites validating enterprise single sign-on routing and domain validation.
- Verified by: Mandatory peer code review for changes impacting authentication and authorization pathways.
- Violation handling: Pull requests introducing direct string manipulation or custom domain parsing for email addresses will be rejected.
- Violation handling: Violations discovered in codebase scans must be refactored to consume the centralized domain utility module prior to deployment.
- Exception process: Exceptions require review and approval from the application security and enterprise architecture leads.
- Exception process: The request must present an explicit threat model and demonstrate why the centralized domain module cannot satisfy the operational requirement.
</enforcement>
