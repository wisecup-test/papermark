---
version: 2
name: cross-cutting-lib-errorhandler-centralized-server-side-c4a3
description: "Internal Module Adoption: @/lib/errorHandler for Centralized Server-Side Error Handling: Persistence Transactions Asynchronous Boundaries Encapsulate Thrown"
metadata:
  actual:
    adr_id: c4a36744-882c-490e-8126-1deba90130d0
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

# Internal Module Adoption: @/lib/errorHandler for Centralized Server-Side Error Handling: Persistence Transactions Asynchronous Boundaries Encapsulate Thrown

Scope: applies to `lib/signing/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side route handlers and API endpoints
- Cryptographic signing and token verification utilities
- Data mutation services and transactional persistence procedures

### Rules

- **R-C4A36744-001** SHOULD: Persistence transactions and asynchronous boundaries SHOULD encapsulate thrown failures to allow the centralized error handling utility to map domain errors into standardized response formats.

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
