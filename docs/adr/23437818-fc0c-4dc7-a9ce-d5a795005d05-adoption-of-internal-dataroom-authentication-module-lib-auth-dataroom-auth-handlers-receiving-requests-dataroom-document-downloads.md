---
version: 2
name: 23437818-fc0c-4dc7-a9ce-d5a795005d05-adoption-of-internal-dataroom-authentication-module-lib-auth-dataroom-auth-handlers-receiving-requests-dataroom-document-downloads
description: "Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Handlers Receiving Requests Dataroom Document Downloads"
metadata:
  actual:
    adr_id: 23437818-fc0c-4dc7-a9ce-d5a795005d05
    status: accepted
    candidate_group_id: 0cce0f32-af7a-407c-a152-105517ac73b9
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - pages/api/**
---

# Adoption of Internal Dataroom Authentication Module @/lib/auth/dataroom-auth: Handlers Receiving Requests Dataroom Document Downloads

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `pages/api/**`

## Context

- Thirteen separate server-side API endpoints coordinate dataroom document retrieval, single and bulk downloads, file uploads, visitor FAQs, and viewer annotations.
- Dataroom access control requires multi-faceted verification including link expiration, viewer identity, permission group controls, and view session tracking.
- Scattering ad-hoc authentication logic across diverse endpoints creates significant risks of authorization bypass, inconsistent permission enforcement, and maintenance overhead.
- The codebase establishes a unified internal module for dataroom authorization to enforce consistent security boundaries across both legacy and modern routing patterns.

## Problem Statement

Dataroom document sharing involves complex security controls including viewer authentication, link expiration, password and one-time passcode verification, permission group checks, and watermark policies. Implementing access checks independently within each API endpoint leads to duplicated code, potential authorization drift, and high vulnerability risks. A single canonical authorization module is required to enforce uniform access control policies across all dataroom and link-related operations.

## Decision

- **R-23437818-001** MUST: Handlers receiving requests for dataroom document downloads, uploads, or annotations MUST extract verified view identifiers and permission contexts directly from the authentication result provided by @/lib/auth/dataroom-auth.

## Policy Block

In scope:

- All server-side API routes, route handlers, and data endpoints handling dataroom document access, downloads, uploads, verification, or viewer annotations.
- All operations requiring validation of viewer link sessions, permission groups, or dataroom-scoped access controls.

Out of scope:

- Public endpoints that do not access or expose dataroom assets, links, or viewer session data.
- Administrative management APIs governed by separate team-level role-based authorization modules.

Exceptions:

- **EXC-20-001** An internal background worker or asynchronous queue handler processes asynchronous jobs using cryptographically verified pre-signed tokens without an interactive viewer session.
  Approval: Security Architecture Lead
  Documentation: Document exception scope and authorization verification flow in the task specification.

## Rationale

- Centralizing dataroom authorization in @/lib/auth/dataroom-auth ensures that access control rules, session evaluations, and permission checks remain consistent across all 13 observed endpoints.
- Eliminates duplicate authorization logic across varied routing architectures, reducing the attack surface and potential for privilege escalation.
- Allows security and compliance updates to be applied across all dataroom endpoints simultaneously from a single module.

## Consequences

Positive:

- Guarantees uniform security boundaries and session validation across all dataroom API endpoints.
- Eliminates code duplication and simplifies ongoing maintenance for access verification workflows.
- Provides centralized audit logging and telemetry for viewer authorization decisions.

Negative:

- Creates a central point of failure where regressions in the authentication module affect all dataroom endpoints.
- Requires all new dataroom features to conform to the module interface and session data structures.

## Alternatives

- Decentralized endpoint-level authorization checks (rejected)
  Rejected because: Duplicating authorization queries and permission checks across individual handlers creates high risk of security drift and audit gaps.
  When valid: Never valid for multi-tenant, permission-sensitive document access.
- Global HTTP edge middleware for all dataroom routes (deferred)
  Rejected because: Edge middleware lacks direct access to database session state and complex granular permission group models without introducing additional network hops.
  When valid: When initial coarse-grained routing checks can be evaluated without deep database session state.

## Risks

- Performance bottlenecks if the shared authentication module executes redundant database queries on repeated operations.
  Mitigation: Ensure efficient query projection and consider caching session verification results where appropriate.
  Owner: Security and Platform Engineering
- Breaking changes in the shared authorization contract impacting multiple downstream API endpoints simultaneously.
  Mitigation: Maintain comprehensive integration tests covering all dependent endpoints prior to modifying the authorization module.
  Owner: Backend Engineering

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Handlers must invoke the internal authorization functions early in the request lifecycle and ensure session contexts are fully resolved before data retrieval or file streaming begins.
- Ensure all access control evaluations pass the resolved viewer identifier, link parameters, and permission group context to downstream data queries.

## Continuation Context

Verify commands:

- Discover and run the project test suite covering dataroom authentication and access control integration.
- Execute the project type-checking and linting routines to verify that all dataroom route handlers import and implement the centralized authorization module.
- Run the project test validation command to confirm that unauthorized access attempts across dataroom endpoints are rejected.

Accept when:

- All dataroom and link-related API route handlers import and enforce authorization through the centralized dataroom authentication module.
- Automated integration test suites pass, verifying that unauthenticated or unauthorized requests to dataroom endpoints are rejected with appropriate error statuses.
- Static analysis confirms that no individual endpoint handlers implement bespoke viewer session parsing or unvalidated direct database lookups for permissions.

## Enforcement

- Verified by: Automated continuous integration test suites and static analysis checks.
- Verified by: Mandatory peer code review for any new or modified dataroom route handlers.
- Violation handling: Pull requests introducing direct, unverified access to dataroom assets or bypassing the central module are blocked.
- Violation handling: Security audit alerts flag any endpoint referencing dataroom documents without the required authorization import.
- Exception process: Submit an architectural review request to the Security Architecture Lead documenting the specific constraints and compensatory controls.
- Exception process: Exceptions must define boundary mitigations and include dedicated automated regression tests.
