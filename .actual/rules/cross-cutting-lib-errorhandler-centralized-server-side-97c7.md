---
version: 2
name: cross-cutting-lib-errorhandler-centralized-server-side-97c7
description: "Internal Module Adoption: @/lib/errorHandler for Centralized Server-Side Error Handling: Handlers Supply Route Specific Context Status"
metadata:
  actual:
    adr_id: 97c781c6-d083-4829-9da8-aa5f115e5d30
    status: accepted
    candidate_group_id: 51fce3bd-00bd-43b3-9e36-9e2fd029f561
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/signing/**
      - pages/api/**
---

# Internal Module Adoption: @/lib/errorHandler for Centralized Server-Side Error Handling: Handlers Supply Route Specific Context Status

Scope: applies to `lib/signing/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side route handlers and API endpoints
- Cryptographic signing and token verification utilities
- Data mutation services and transactional persistence procedures

### Rules

- **R-97C781C6-001** MAY: Handlers MAY supply route-specific context or status indicators when forwarding caught exceptions to the centralized error handler.

### Verify

- Discover and run the repository static analysis workflow to verify import compliance of the error handler across route files.
- Discover and execute the project test runner to validate error serialization and status mapping test suites.
- Inspect the project lock artifact to confirm runtime dependency versions match environment requirements.

**Accept when:**

- All server-side route handlers import and route unhandled exceptions through the centralized error handling module.
- Repository static analysis and test validation suites pass without errors.
- Client-facing error responses conform to the uniform error structure without exposing raw internal error details.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in the continuous integration pipeline scanning handler imports.
- Verified by: Mandatory pull request code reviews verifying appropriate delegation of caught exceptions.
- Violation handling: Automated build failure if server-side route handlers construct bespoke error payloads or omit standard error delegation.
- Violation handling: Rejection of pull requests introducing unhandled rejection vectors or missing error handling imports.
- Exception process: Submit an architectural exception request detailing consumer-imposed schema constraints that preclude standard error envelope usage.
- Exception process: Obtain sign-off from the technical lead before merging non-standard error serialization logic.
</enforcement>
