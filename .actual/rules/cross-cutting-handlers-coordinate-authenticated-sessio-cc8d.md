---
version: 2
name: cross-cutting-handlers-coordinate-authenticated-sessio-cc8d
description: "Adoption of @/lib/api/rbac/entitlements for API Route Authorization and Entitlement Control: Handlers Coordinate Authenticated Session Context Lib"
metadata:
  actual:
    adr_id: cc8d5435-6b02-43cb-88ba-7d86737e68a2
    status: accepted
    candidate_group_id: 1e2e6a59-46a9-4f50-af8e-a589b72145ed
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/teams/**
---

# Adoption of @/lib/api/rbac/entitlements for API Route Authorization and Entitlement Control: Handlers Coordinate Authenticated Session Context Lib

Scope: applies to `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Server-side API route handlers that process document operations within team boundaries.
- Internal authorization and entitlement enforcement logic across API endpoints.

### Rules

- **R-CC8D5435-001** SHOULD: Handlers SHOULD coordinate authenticated session context with the @/lib/api/rbac/entitlements module to guarantee verified team-level access constraints.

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
