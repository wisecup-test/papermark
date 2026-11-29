---
version: 2
name: cross-cutting-server-side-endpoint-handlers-serving-cb29
description: "Adoption of @/lib/api/rbac/guard for API Route Authorization: Server Side Endpoint Handlers Serving Tenant"
metadata:
  actual:
    adr_id: cb29407c-f396-402e-be6f-bbb68eb7ccec
    status: accepted
    candidate_group_id: eabd0f4c-be8b-489a-971b-f67fdfa8dabc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/api/rbac/guard for API Route Authorization: Server Side Endpoint Handlers Serving Tenant

Scope: applies to `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side API route handlers that process tenant-scoped or protected resources.
- Internal endpoints requiring role-based access validation and team membership checks.

### Rules

- **R-CB29407C-001** MUST: All server-side endpoint handlers serving tenant-scoped or protected resources MUST enforce authorization through the internal @/lib/api/rbac/guard module before initiating data access operations.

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
