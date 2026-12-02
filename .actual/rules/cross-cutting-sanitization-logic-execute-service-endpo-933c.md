---
version: 2
name: cross-cutting-sanitization-logic-execute-service-endpo-933c
description: "Adoption of @/lib/utils/sanitize-html for Input Sanitization: Sanitization Logic Execute Service Endpoint Boundary"
metadata:
  actual:
    adr_id: 933c8273-ea4d-4ca2-97fb-eff971f81f2e
    status: accepted
    candidate_group_id: 6821be5a-9de3-4661-9a79-2a8f33a61944
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversations/lib/api/**
      - pages/api/teams/**
---

# Adoption of @/lib/utils/sanitize-html for Input Sanitization: Sanitization Logic Execute Service Endpoint Boundary

Scope: applies to `ee/features/conversations/lib/api/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All API route handlers and service layer functions receiving user-submitted text or markup intended for database persistence.
- Feature modules creating or updating entity fields containing human-readable strings, titles, messages, or descriptions.

### Rules

- **R-933C8273-001** MUST: Sanitization logic MUST execute at the service or endpoint boundary immediately before constructing persistence payloads.

### Verify

- Discover and run the repository test runner targeting sanitization utility suites and API endpoint mutation specs.
- Discover and execute the project linter and static analysis checks to verify import and usage compliance across API handlers.
- Discover and run the security vulnerability audit script for project dependencies.

**Accept when:**

- All unit and integration tests for API mutation endpoints pass with sanitized payload inputs.
- Static analysis confirms no raw user string inputs are passed directly to database mutation calls without prior processing by the sanitization utility.
- Dependency audit checks pass without unresolved security advisories for the underlying sanitization library.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running test suites and static analysis linters.
- Verified by: Mandatory peer code reviews on all pull requests introducing or modifying API mutation endpoints.
- Violation handling: Pull requests passing raw user input strings directly to database operations are blocked until sanitization is applied.
- Violation handling: Static analysis warnings for direct unsanitized input assignment are treated as blocking errors in the continuous integration environment.
- Exception process: Submit an architectural exception request detailing why raw input storage is necessary, accompanied by a verified isolated rendering strategy approved by the security team.
</enforcement>
