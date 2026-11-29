---
version: 2
name: 0a853653-880b-4a55-b691-f6647464e227-prisma-client-selective-field-projection-pattern-engineers-inspect-repository-dependency-manifest-resolution
description: "Prisma Client Selective Field Projection Pattern: Engineers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 0a853653-880b-4a55-b691-f6647464e227
    status: accepted
    candidate_group_id: 2b672eee-5880-4ff3-b566-c36598f654f7
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/**
      - context/**
      - ee/features/**
      - ee/limits/**
      - ee/stripe/**
      - lib/**
---

# Prisma Client Selective Field Projection Pattern: Engineers Inspect Repository Dependency Manifest Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `components/**`
- `context/**`
- `ee/features/**`
- `ee/limits/**`
- `ee/stripe/**`
- `lib/**`

## Context

- The backend architecture requires a consistent and type-safe mechanism to query, mutate, and delete relational data across API endpoints, background triggers, and authorization guards.
- Unrestricted object-relational queries that hydrate entire entity models introduce risks of over-fetching, sensitive credential leakage, excessive memory overhead, and unoptimized database reads.
- Cross-cutting features such as role-based access control, subscription billing, and dataroom management rely on compound keys and scoped relations that require strict selection boundaries.
- The codebase establishes a centralized database client instance to govern connection lifecycles and query execution across services.

## Problem Statement

Default object-relational mapping queries retrieve complete database records with all scalar columns, which leads to over-fetching sensitive attributes, increased payload sizes, and unnecessary database I/O. Without a standardized query access pattern requiring explicit projections and composite key constraints, disparate services risk exposing unauthorized data fields, degrading query latency, and failing to enforce tenant isolation boundaries.

## Decision

- **R-0A853653-001** MUST: Engineers MUST inspect the repository dependency manifest and resolution artifact to verify the exact locked version of the data access client prior to implementing database operations.

## Policy Block

In scope:

- All server-side database read, mutation, and deletion operations executed through backend services, API route handlers, authentication guards, and background tasks.
- Data retrieval operations requiring tenant isolation, role verification, or selective payload consumption.

Out of scope:

- Client-side state management, in-memory array filtering, and user interface component local collections.
- Direct external service HTTP client integrations and non-relational object store requests.

Exceptions:

- **EXC-30-001** A complete entity record is required for wholesale serialization or migration operations where all model attributes are demonstrably consumed.
  Approval: Data architecture lead or principal backend engineer review
  Documentation: Documented within the pull request justification and tracked in the architectural exceptions register.

## Rationale

- Enforcing explicit select projection clauses limits database column retrieval to strictly necessary properties, minimizing data transfer latency and eliminating accidental exposure of sensitive attributes.
- Utilizing composite unique index filters within query criteria ensures that multi-tenant isolation and user ownership checks are enforced directly at the database layer.
- Static type derivation from selective query responses guarantees that downstream code consumes only verified fields, preventing runtime null reference anomalies.
- Consistent client transaction management guarantees atomicity across multi-record domain workflows such as provisioning, archiving, and billing adjustments.

## Consequences

Positive:

- Reduces memory consumption and serialization overhead across server endpoints by loading only requested entity attributes.
- Prevents accidental leakage of confidential fields such as hashes, internal tokens, and operational metadata.
- Improves query optimization and cache efficiency by maintaining deterministic, minimal projection signatures.
- Enforces compile-time type safety where returned data shapes strictly reflect the declared projection schema.

Negative:

- Increases boilerplate code when authoring queries, requiring explicit selection blocks for each consumed attribute.
- Requires query updates across multiple consumer locations when additional entity properties are needed.

## Alternatives

- Full entity model hydration on all relational database reads (rejected)
  Rejected because: Hydrating complete entity models increases database payload volume, over-fetches sensitive credentials, and circumvents selective data encapsulation.
  When valid: Small isolated prototypes or scripts where performance, memory overhead, and data security constraints are non-critical.
- Raw database query execution across all service layers (rejected)
  Rejected because: Raw query execution forfeits schema-driven type checking, increases query syntax maintenance burden, and introduces higher vulnerability risks if parameters are mishandled.
  When valid: Highly specialized analytical aggregations or platform-specific query optimizations unsupported by standard client interfaces.

## Risks

- Developers might omit essential fields in the select clause, leading to runtime failures when nested components attempt to access undefined properties.
  Mitigation: Leverage static type checking to validate that downstream consumers only access attributes explicitly declared in query projections.
  Owner: Backend Engineering Team
- Deeply nested relational select queries can result in inefficient database joins and subqueries if relations are not carefully structured.
  Mitigation: Conduct query performance reviews and employ transaction batching or index optimization for relational traversals.
  Owner: Database Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Always specify explicit select blocks containing the minimal set of scalar attributes required by the immediate caller, avoiding wildcards or default full-model retrieval.
- Structure multi-condition entity access using compound unique constraint definitions in where parameters to guarantee tenant and resource ownership at the query level.
- Encapsulate multi-step database mutations within transaction closures to maintain relational integrity and roll back changes upon operational failure.

## Continuation Context

Verify commands:

- Discover and execute the project static type checker to verify that all data access queries and their consumed response shapes adhere to projection contracts.
- Discover and execute the project automated test suite to validate that repository query filters, transactional operations, and access control boundaries pass functional assertions.
- Discover and run the project code linter and pattern analyzer to verify that data access operations do not bypass selective projection constraints.

Accept when:

- The static type checker completes with zero errors across all data access modules and consuming endpoints.
- Automated database integration and unit tests pass with all transactional and projection assertions satisfied.
- Code reviews confirm that all database read and mutation queries explicitly restrict returned fields and enforce authorization constraints.

## Enforcement

- Verified by: Continuous integration static analysis and type validation checks.
- Verified by: Automated unit and integration test suites covering data access paths.
- Verified by: Peer code review verification for all queries interacting with relational database entities.
- Violation handling: Pull requests containing unprojected entity reads or unconstrained queries are blocked at code review.
- Violation handling: Static analysis or type check failures in continuous integration halt the deployment pipeline.
- Exception process: Submit an architectural exception request documented with benchmark justification and security review to the backend engineering leads.
- Exception process: Record the approved exception with an assigned expiration review date in the project architectural documentation.
