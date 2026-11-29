---
version: 2
name: cross-cutting-handlers-invoking-lib-auth-dataroom-a237
description: "Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Handlers Invoking Lib Auth Dataroom Log"
metadata:
  actual:
    adr_id: a237031e-446f-446e-a3e2-2bd1008e4b7b
    status: accepted
    candidate_group_id: 0cce0f32-af7a-407c-a152-105517ac73b9
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - pages/api/**
---

# Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Handlers Invoking Lib Auth Dataroom Log

Scope: applies to `app/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side API routes, route handlers, and data endpoints handling dataroom document access, downloads, uploads, verification, or viewer annotations.
- All operations requiring validation of viewer link sessions, permission groups, or dataroom-scoped access controls.

### Rules

- **R-A237031E-001** SHOULD: Handlers invoking @/lib/auth/dataroom-auth SHOULD log unauthorized access attempts and propagate structured authentication failures without leaking internal system metadata.

### Verify

- Discover and run the project test suite covering dataroom authentication and access control integration.
- Execute the project type-checking and linting routines to verify that all dataroom route handlers import and implement the centralized authorization module.
- Run the project test validation command to confirm that unauthorized access attempts across dataroom endpoints are rejected.

**Accept when:**

- All dataroom and link-related API route handlers import and enforce authorization through the centralized dataroom authentication module.
- Automated integration test suites pass, verifying that unauthenticated or unauthorized requests to dataroom endpoints are rejected with appropriate error statuses.
- Static analysis confirms that no individual endpoint handlers implement bespoke viewer session parsing or unvalidated direct database lookups for permissions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis checks.
- Verified by: Mandatory peer code review for any new or modified dataroom route handlers.
- Violation handling: Pull requests introducing direct, unverified access to dataroom assets or bypassing the central module are blocked.
- Violation handling: Security audit alerts flag any endpoint referencing dataroom documents without the required authorization import.
- Exception process: Submit an architectural review request to the Security Architecture Lead documenting the specific constraints and compensatory controls.
- Exception process: Exceptions must define boundary mitigations and include dedicated automated regression tests.
</enforcement>
