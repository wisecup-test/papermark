---
version: 2
name: cross-cutting-server-side-route-handlers-handling-8257
description: "Adoption of @/lib/api/rbac/entitlements for API Route Authorization and Entitlement Control: Server Side Route Handlers Handling Document"
metadata:
  actual:
    adr_id: 82572f60-63d0-4287-8d73-32718d27c5ff
    status: accepted
    candidate_group_id: 1e2e6a59-46a9-4f50-af8e-a589b72145ed
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/teams/**
---

# Adoption of @/lib/api/rbac/entitlements for API Route Authorization and Entitlement Control: Server Side Route Handlers Handling Document

Scope: applies to `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Server-side API route handlers that process document operations within team boundaries.
- Internal authorization and entitlement enforcement logic across API endpoints.

### Rules

- **R-82572F60-001** MUST: Server-side route handlers handling document and team resources MUST import and execute access verification through the @/lib/api/rbac/entitlements internal module prior to querying or mutating persistent data.

### Verify

- Discover and run the project static analysis and linting suite to confirm module imports adhere to architectural boundaries.
- Discover and execute automated test suites covering API authorization and entitlement enforcement.

**Accept when:**

- Static analysis verifies all document route handlers import and invoke the entitlement module.
- All automated integration and authorization test suites pass without violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code review checks during pull request evaluation.
- Verified by: Continuous integration test execution verifying authorization behavior across API endpoints.
- Violation handling: Pull requests lacking required entitlement checks are blocked from merging.
- Violation handling: Static analysis warnings must be resolved prior to integration into protected branches.
- Exception process: Exceptions require documented approval from security and architecture teams detailing justification.
</enforcement>
