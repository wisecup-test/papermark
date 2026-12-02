---
version: 2
name: 90770a5f-1415-4454-b6b5-532b7cb469b0-adoption-of-lib-api-rbac-guard-for-api-route-authorization-consumer-inspect-repository-lock-artifact-determine
description: "Adoption of @/lib/api/rbac/guard for API Route Authorization: Consumer Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 90770a5f-1415-4454-b6b5-532b7cb469b0
    status: accepted
    candidate_group_id: eabd0f4c-be8b-489a-971b-f67fdfa8dabc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/api/rbac/guard for API Route Authorization: Consumer Inspect Repository Lock Artifact Determine

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pages/api/**`

## Context

- Multiple API endpoints across documents, datarooms, and analytics domains require consistent role-based access control and tenant membership validation.
- Dispersed and manual authorization checks across individual handlers create vulnerability to privilege escalation and inconsistent permission enforcement.
- The codebase centralizes authorization checks through an internal guard module to enforce access policies uniformly prior to executing data queries.

## Problem Statement

Decentralized authorization checks across server endpoints introduce security vulnerabilities, code duplication, and inconsistent role validation across resource boundaries. An architectural mechanism is required to ensure that every protected endpoint uniformly validates caller authentication and tenant role privileges through a standardized module before data access occurs.

## Decision

- **R-90770A5F-001** MUST: The consumer MUST inspect the repository lock artifact to determine the exact resolved version of all external authentication and authorization dependencies before implementing or modifying guard integrations.

## Policy Block

In scope:

- Server-side API route handlers that process tenant-scoped or protected resources.
- Internal endpoints requiring role-based access validation and team membership checks.

Out of scope:

- Publicly accessible unauthenticated endpoints that do not process tenant data.
- Static client-side rendering components and presentation templates.

## Rationale

- Centralizing authorization within @/lib/api/rbac/guard establishes a single point of enforcement for access policies across API route boundaries.
- Decoupling role validation from business logic prevents disparate and error-prone permission evaluations across independent service handlers.
- Standardizing on the internal guard module aligns access control patterns across twenty-five distinct endpoint modules observed in the codebase.

## Consequences

Positive:

- Uniform security posture across all protected endpoints, reducing the risk of unauthorized access or role bypass.
- Elimination of duplicated tenant membership and role evaluation logic across service handlers.
- Simplified auditing and maintainability of authorization rules through a centralized guard abstraction.

Negative:

- Tight coupling of endpoint entry points to the internal authorization guard interface.
- Additional indirection and processing overhead during endpoint request evaluation prior to data retrieval.

## Alternatives

- Inline role and tenant verification within each endpoint handler (rejected)
  Rejected because: Duplicating query logic and role checks across handlers introduces high maintenance overhead and elevated risk of inconsistent security enforcement.
  When valid: Isolated single-endpoint prototypes or standalone scripts without shared domain models.
- Database engine row-level security policies (rejected)
  Rejected because: Couples access enforcement to database-specific features and bypasses application session context and dynamic role evaluation.
  When valid: Systems with direct client-to-database connections lacking an application API tier.

## Risks

- Misconfiguration or omission of guard invocations on new endpoint handlers.
  Mitigation: Implement static analysis checks and automated integration tests that assert guard presence on all protected route handlers.
  Owner: engineering team
- Performance degradation from repeated user and team lookup queries in guard routines.
  Mitigation: Ensure guard queries utilize indexed compound lookups and leverage session caching where appropriate.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Integrate @/lib/api/rbac/guard at the top of the handler execution pipeline, passing the request context, session information, and necessary role assertions.
- Ensure that database queries downstream of the guard continue to scope operations to the validated tenant identifier to maintain defense in depth.

## Continuation Context

Verify commands:

- Discover the project test script from the dependency manifest and execute the test suite to verify authorization guard compliance across all route handlers.
- Discover and run the project static analysis and linting verification scripts to ensure no route handlers bypass the required authorization guard import.

Accept when:

- All protected API route tests pass, confirming that unauthorized requests receive standard denial responses.
- Static verification confirms that all tenant-scoped route handlers import and invoke the centralized authorization guard.

## Enforcement

- Verified by: Automated integration test suites in continuous integration pipelines.
- Verified by: Peer code reviews on all pull requests adding or modifying API endpoints.
- Verified by: Static analysis rules asserting authorization guard presence on protected route entry points.
- Violation handling: Continuous integration pipeline failure when route handlers lack required authorization guard assertions.
- Violation handling: Rejection of pull requests introducing unprotected tenant-scoped endpoints during peer review.
- Exception process: Formal security review and documented architectural exception approved by the security lead and engineering lead prior to deploying un-guarded routes.
