---
version: 2
name: cross-cutting-server-side-route-handlers-not-58db
description: "Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Server Side Route Handlers Not Bypass"
metadata:
  actual:
    adr_id: 58db6a13-4006-4035-b4a1-e0587d6b54f6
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

# Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Server Side Route Handlers Not Bypass

Scope: applies to `app/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side API routes, route handlers, and data endpoints handling dataroom document access, downloads, uploads, verification, or viewer annotations.
- All operations requiring validation of viewer link sessions, permission groups, or dataroom-scoped access controls.

### Rules

- **R-58DB6A13-001** MUST_NOT: Server-side route handlers MUST NOT bypass the @/lib/auth/dataroom-auth module to perform direct, unvalidated database queries or manual session token evaluations for dataroom permissions.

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
