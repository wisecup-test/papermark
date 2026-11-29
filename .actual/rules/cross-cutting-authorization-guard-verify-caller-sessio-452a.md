---
version: 2
name: cross-cutting-authorization-guard-verify-caller-sessio-452a
description: "Adoption of @/lib/api/rbac/guard for API Route Authorization: Authorization Guard Verify Caller Session Identity"
metadata:
  actual:
    adr_id: 452a3031-07a9-41f6-97e7-5541a4624a86
    status: accepted
    candidate_group_id: eabd0f4c-be8b-489a-971b-f67fdfa8dabc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/api/rbac/guard for API Route Authorization: Authorization Guard Verify Caller Session Identity

Scope: applies to `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side API route handlers that process tenant-scoped or protected resources.
- Internal endpoints requiring role-based access validation and team membership checks.

### Rules

- **R-452A3031-001** MUST: The authorization guard MUST verify caller session identity and tenant association prior to delegating execution to the business logic handler.

### Verify

- Discover the project test script from the dependency manifest and execute the test suite to verify authorization guard compliance across all route handlers.
- Discover and run the project static analysis and linting verification scripts to ensure no route handlers bypass the required authorization guard import.

**Accept when:**

- All protected API route tests pass, confirming that unauthorized requests receive standard denial responses.
- Static verification confirms that all tenant-scoped route handlers import and invoke the centralized authorization guard.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated integration test suites in continuous integration pipelines.
- Verified by: Peer code reviews on all pull requests adding or modifying API endpoints.
- Verified by: Static analysis rules asserting authorization guard presence on protected route entry points.
- Violation handling: Continuous integration pipeline failure when route handlers lack required authorization guard assertions.
- Violation handling: Rejection of pull requests introducing unprotected tenant-scoped endpoints during peer review.
- Exception process: Formal security review and documented architectural exception approved by the security lead and engineering lead prior to deploying un-guarded routes.
</enforcement>
