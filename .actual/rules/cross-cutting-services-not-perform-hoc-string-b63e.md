---
version: 2
name: cross-cutting-services-not-perform-hoc-string-b63e
description: "Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Services Not Perform Hoc String Parsing"
metadata:
  actual:
    adr_id: b63ebe22-d616-42b4-a28f-f5ce53ee8828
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

# Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Services Not Perform Hoc String Parsing

Scope: applies to `app/**`, `lib/api/teams/**`, `lib/utils/**`.

These rules are ALWAYS ACTIVE for:
- All server-side modules, enterprise authentication handlers, and utility services that parse, validate, or query email domains.

### Rules

- **R-B63EBE22-001** MUST_NOT: Services MUST NOT perform ad-hoc string parsing or custom delimiter splitting to derive domain names from email addresses.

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
