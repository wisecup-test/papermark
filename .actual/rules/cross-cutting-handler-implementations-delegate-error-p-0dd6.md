---
version: 2
name: cross-cutting-handler-implementations-delegate-error-p-0dd6
description: "Adoption of with-session-team for Team-Scoped API Route Authentication: Handler Implementations Delegate Error Propagation Unauthenticated"
metadata:
  actual:
    adr_id: 0dd6304d-1a94-40da-8a3e-db295cb3e9ed
    status: accepted
    candidate_group_id: 8b2e5399-f865-4fe8-a18b-5c800e69f5c9
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/teams/**
---

# Adoption of with-session-team for Team-Scoped API Route Authentication: Handler Implementations Delegate Error Propagation Unauthenticated

Scope: applies to `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All HTTP API route handlers executing operations scoped to a specific team tenant.
- Endpoints requiring authenticated session validation and team identity extraction.

### Rules

- **R-0DD6304D-001** SHOULD: Handler implementations SHOULD delegate error propagation and unauthenticated response formatting to standard error handling utilities integrated with the with-session-team execution pipeline.

### Verify

- Discover and run the project's test runner script from the root package manifest to execute API route integration tests.
- Discover and run the project's linter and static analysis script declared in the project configuration to enforce module import constraints.
- Discover and execute the type-checking script defined in the project manifest to validate wrapper parameter types.

**Accept when:**

- All API route test suites execute without errors, confirming team authorization and session isolation are enforced by the wrapper.
- Static analysis and type checking pass without violations across all team-scoped route handlers.
- Unauthenticated or cross-tenant requests to team endpoints receive rejection status responses.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code review checks during pull request evaluation.
- Verified by: Integration test suites verifying authentication and authorization failure behaviors.
- Violation handling: Pull requests containing unwrapped team-scoped routes are blocked by continuous integration.
- Violation handling: Code owners require remediation to wrap the handler before merging.
- Exception process: Submit an architectural review request detailing alternative tenant authentication mechanisms with explicit security sign-off.
</enforcement>
