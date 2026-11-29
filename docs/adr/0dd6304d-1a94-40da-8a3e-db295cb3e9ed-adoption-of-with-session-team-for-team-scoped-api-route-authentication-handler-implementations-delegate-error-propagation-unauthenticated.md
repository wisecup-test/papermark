---
version: 2
name: 0dd6304d-1a94-40da-8a3e-db295cb3e9ed-adoption-of-with-session-team-for-team-scoped-api-route-authentication-handler-implementations-delegate-error-propagation-unauthenticated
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pages/api/teams/**`

## Context

- Team-scoped HTTP endpoints require authenticated user sessions and validated membership within the specified tenant organization before processing requests.
- Implementing manual session verification and team permission checks individually within each endpoint introduces authorization drift, boilerplate duplication, and security risks.
- The codebase establishes an internal higher-order module with-session-team to intercept incoming HTTP requests, enforce session validity, and inject validated team context into route handlers.
- Multiple team-level resource endpoints consistently import and apply with-session-team as their perimeter security boundary.

## Problem Statement

HTTP API routes handling team resources require consistent authentication and tenant scoping. Without a centralized route wrapper, individual endpoint handlers must independently extract session tokens, verify tenant membership, and handle authorization errors, creating risks of authorization bypass and inconsistent tenant isolation.

## Decision

- **R-0DD6304D-001** SHOULD: Handler implementations SHOULD delegate error propagation and unauthenticated response formatting to standard error handling utilities integrated with the with-session-team execution pipeline.

## Policy Block

In scope:

- All HTTP API route handlers executing operations scoped to a specific team tenant.
- Endpoints requiring authenticated session validation and team identity extraction.

Out of scope:

- Public or unauthenticated HTTP API route endpoints.
- Global or system-level administrative endpoints that do not operate within tenant boundaries.

Exceptions:

- **EXC-20-001** An endpoint performs public token verification or external webhook ingestion where user session cookies are unavailable.
  Approval: Security Lead
  Documentation: Document tenant resolution mechanism and signature verification in the endpoint design review.

## Rationale

- Evidence across multiple team resource endpoints demonstrates uniform adoption of with-session-team as the standard route protection boundary.
- Wrapping route execution centralizes authentication logic and guarantees that unauthenticated or unauthorized requests are rejected before executing business logic.
- Injecting validated team context into route handlers prevents accidental multi-tenant cross-contamination in subsequent data queries.

## Consequences

Positive:

- Standardizes session authentication and tenant resolution across team-scoped HTTP endpoints.
- Eliminates boilerplate code by centralizing session verification and tenant extraction.
- Enforces tenant boundary isolation early in the HTTP request lifecycle prior to data store access.

Negative:

- Couples route handlers tightly to the interface contract and signature of the internal wrapper module.
- Debugging route handler execution requires traversing through higher-order wrapper dispatch layers.

## Alternatives

- Inline session authentication and tenant checks within each endpoint handler (rejected)
  Rejected because: Causes duplicate authorization logic, increases maintenance burden, and introduces risks of missing authorization checks.
  When valid: When building prototype endpoints outside production tenant infrastructure.
- Global middleware interception based on path patterns (rejected)
  Rejected because: Lacks direct type-safe context injection into individual route handler function parameters.
  When valid: When coarse-grained path gating without context injection is sufficient.

## Risks

- Developers could bypass the wrapper by exporting unwrapped handlers, exposing endpoints to unauthenticated requests.
  Mitigation: Enforce automated static analysis checks in continuous integration to require wrapper usage on team-scoped routes.
  Owner: Engineering Team
- Changes to wrapper interface signature could break multiple route handlers across the application.
  Mitigation: Maintain strict interface contracts and comprehensive test coverage for the wrapper module.
  Owner: Core Platform Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When creating new endpoints under team-scoped resource trees, import with-session-team from the shared internal library and wrap the handler function signature as the export.
- Ensure downstream data access operations consume the resolved team identifier from the wrapper context to prevent tenant boundary leakage.

## Continuation Context

Verify commands:

- Discover and run the project's test runner script from the root package manifest to execute API route integration tests.
- Discover and run the project's linter and static analysis script declared in the project configuration to enforce module import constraints.
- Discover and execute the type-checking script defined in the project manifest to validate wrapper parameter types.

Accept when:

- All API route test suites execute without errors, confirming team authorization and session isolation are enforced by the wrapper.
- Static analysis and type checking pass without violations across all team-scoped route handlers.
- Unauthenticated or cross-tenant requests to team endpoints receive rejection status responses.

## Enforcement

- Verified by: Automated static analysis and code review checks during pull request evaluation.
- Verified by: Integration test suites verifying authentication and authorization failure behaviors.
- Violation handling: Pull requests containing unwrapped team-scoped routes are blocked by continuous integration.
- Violation handling: Code owners require remediation to wrap the handler before merging.
- Exception process: Submit an architectural review request detailing alternative tenant authentication mechanisms with explicit security sign-off.
