---
version: 2
name: cross-cutting-route-handlers-validate-presence-active-3dfb
description: "Adoption of NextAuth for Server-Side Route Authentication: Route Handlers Validate Presence Active Authenticated"
metadata:
  actual:
    adr_id: 3dfb2e35-ad67-440c-96b3-6a6353a506e7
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

# Adoption of NextAuth for Server-Side Route Authentication: Route Handlers Validate Presence Active Authenticated

Scope: applies to `app/**`, `ee/features/**`, `ee/limits/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side HTTP API route handlers requiring caller identity verification or tenant scoping.
- Enterprise feature API endpoints performing database queries conditioned on user or team credentials.

### Rules

- **R-3DFB2E35-001** MUST: Route handlers MUST validate the presence of an active authenticated user identifier from the resolved session before initiating tenant-scoped persistence queries.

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
