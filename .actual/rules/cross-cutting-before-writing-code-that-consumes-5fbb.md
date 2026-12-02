---
version: 2
name: cross-cutting-before-writing-code-that-consumes-5fbb
description: "Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Before Writing Code That Consumes Modifies"
metadata:
  actual:
    adr_id: 5fbb620a-aa17-45d1-9e60-9155e83d8b4d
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

# Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Before Writing Code That Consumes Modifies

Scope: applies to `app/**`, `lib/api/teams/**`, `lib/utils/**`.

These rules are ALWAYS ACTIVE for:
- All server-side modules, enterprise authentication handlers, and utility services that parse, validate, or query email domains.

### Rules

- **R-5FBB620A-001** MUST: Before writing code that consumes or modifies versioned libraries supporting identity and domain workflows, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version.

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
