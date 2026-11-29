---
version: 2
name: c4a36744-882c-490e-8126-1deba90130d0-internal-module-adoption-lib-errorhandler-for-centralized-server-side-error-handling-persistence-transactions-asynchronous-boundaries-2616905c1ff2a1bf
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

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `lib/signing/**`
- `pages/api/**`

## Context

- The backend service layer includes numerous server-side API endpoints and helper utilities handling multi-tenant resources, documents, permissions, and security tokens.
- Without a coordinated error management standard, individual endpoints implement divergent error reporting, risking data leakage and inconsistent consumer experiences.
- The internal module @/lib/errorHandler is consistently imported across 77 server-side files to establish a uniform exception containment and serialization standard.

## Problem Statement

Inconsistent error handling across distributed server-side handlers risks leaking sensitive infrastructure details, generates divergent HTTP status codes, and creates friction for API consumers. The system requires a single authoritative module to process, log, and serialize runtime exceptions consistently across all server-side boundaries.

## Decision

- **R-C4A36744-001** SHOULD: Persistence transactions and asynchronous boundaries SHOULD encapsulate thrown failures to allow the centralized error handling utility to map domain errors into standardized response formats.

## Policy Block

In scope:

- Server-side route handlers and API endpoints
- Cryptographic signing and token verification utilities
- Data mutation services and transactional persistence procedures

Out of scope:

- Client-side user interface components and browser state hooks
- Static build-time asset generators and client bundles

Exceptions:

- **EXC-001** An external webhook consumer or third-party client protocol strictly requires an alternate error response envelope.
  Approval: Technical Lead or Architecture Review Board
  Documentation: Document the protocol requirements and exception structure directly in the endpoint module documentation.

## Rationale

- Consistent adoption of @/lib/errorHandler across 77 modules establishes an architectural boundary for uniform fault isolation and error reporting.
- Centralized serialization prevents internal database schemas, transaction details, and stack traces from escaping into public responses.
- Consolidating error transformation into a dedicated internal library eliminates boilerplate catch logic across endpoints while providing a single integration point for telemetry.

## Consequences

Positive:

- Enforces uniform error structures and predictable HTTP status codes across all API consumers.
- Eliminates redundant catch-block error transformation logic across dozens of server-side endpoints.
- Centralizes runtime error sanitization, shielding internal persistence details and stack traces from external callers.

Negative:

- Couples server-side error paths tightly to the interface and evolution of a single internal module.
- Requires continuous discipline across development teams to prevent manual error suppression or bespoke response generation.

## Alternatives

- Ad-hoc try-catch blocks with local response serialization in each handler (rejected)
  Rejected because: Produces fragmented error payloads, inconsistent HTTP status code mappings, and risks leaking internal database or runtime exceptions to consumers.
  When valid: Valid only in standalone throwaway utility scripts or isolated prototypes without network-facing consumers.
- Framework-level global middleware error interception pipeline (deferred)
  Rejected because: Requires a comprehensive migration of handler signatures and lacks contextual metadata attachment available at route handler call sites.
  When valid: Valid when migrating entirely to a unified middleware-first framework architecture that supports centralized asynchronous error filters.

## Risks

- The centralized error handling module serves as a single failure domain for API response generation.
  Mitigation: Maintain comprehensive automated unit and regression test suites covering the error handling utility under simulated failure modes.
  Owner: Engineering Team
- New endpoints or services may inadvertently omit the centralized error handler and leak unformatted errors.
  Mitigation: Deploy static analysis linters to enforce import and utilization of the error handler across all server-side entry points.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Import the centralized error handling utility into server-side route entry points and backend utility modules.
- Encapsulate asynchronous execution blocks in standard handling structures that forward trapped exceptions to the centralized module.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis workflow to verify import compliance of the error handler across route files.
- Discover and execute the project test runner to validate error serialization and status mapping test suites.
- Inspect the project lock artifact to confirm runtime dependency versions match environment requirements.

Accept when:

- All server-side route handlers import and route unhandled exceptions through the centralized error handling module.
- Repository static analysis and test validation suites pass without errors.
- Client-facing error responses conform to the uniform error structure without exposing raw internal error details.

## Enforcement

- Verified by: Automated static analysis checks in the continuous integration pipeline scanning handler imports.
- Verified by: Mandatory pull request code reviews verifying appropriate delegation of caught exceptions.
- Violation handling: Automated build failure if server-side route handlers construct bespoke error payloads or omit standard error delegation.
- Violation handling: Rejection of pull requests introducing unhandled rejection vectors or missing error handling imports.
- Exception process: Submit an architectural exception request detailing consumer-imposed schema constraints that preclude standard error envelope usage.
- Exception process: Obtain sign-off from the technical lead before merging non-standard error serialization logic.
