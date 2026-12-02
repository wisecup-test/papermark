---
version: 2
name: cross-cutting-before-implementing-updating-authenticat-434d
description: "Adoption of NextAuth for Server-Side Route Authentication: Before Implementing Updating Authentication Integrations Engineers"
metadata:
  actual:
    adr_id: 434db23c-8dfb-490a-989f-1e02317e3807
    status: accepted
    candidate_group_id: df57ee80-98c7-4990-a663-13084792a082
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - pages/api/**
---

# Adoption of NextAuth for Server-Side Route Authentication: Before Implementing Updating Authentication Integrations Engineers

Scope: applies to `app/**`, `ee/features/**`, `ee/limits/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side HTTP API route handlers requiring caller identity verification or tenant scoping.
- Enterprise feature API endpoints performing database queries conditioned on user or team credentials.

### Rules

- **R-434DB23C-001** MUST: Before implementing or updating authentication integrations, engineers MUST discover the repository lock artifact and verify the exact resolved version of the authentication dependency against version-specific documentation.

### Verify

- Discover the project verification script from the repository manifest and execute type checking across all route handlers.
- Discover and run the automated test suite targeting API route authentication handlers to ensure unauthenticated requests are rejected.
- Execute the repository static analysis checks to verify no direct cookie parsing bypasses session resolution.

**Accept when:**

- All authenticated route handlers resolve caller identity via getServerSession without manual token extraction.
- Automated test suites targeting protected routes verify that unauthenticated requests receive unauthorized responses.
- Static analysis and type checks across all route handlers complete with zero violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing automated test suites and static type validation on route handlers.
- Verified by: Peer code review verifying that protected endpoints resolve user identity through the standardized authentication interface.
- Violation handling: Pull requests implementing custom token parsing or missing session checks on protected routes are blocked from merging.
- Violation handling: Static analysis and type check failures halt the build pipeline until compliant session resolution is restored.
- Exception process: Exceptions for service-to-service or webhook endpoints must be submitted to the security architecture lead for review and approval.
- Exception process: Approved exceptions must document the specific request signature verification mechanism in the endpoint implementation.
</enforcement>
