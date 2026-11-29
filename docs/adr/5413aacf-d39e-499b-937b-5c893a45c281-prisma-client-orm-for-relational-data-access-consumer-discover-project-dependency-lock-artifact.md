---
version: 2
name: 5413aacf-d39e-499b-937b-5c893a45c281-prisma-client-orm-for-relational-data-access-consumer-discover-project-dependency-lock-artifact
description: "Prisma Client ORM for Relational Data Access: Consumer Discover Project Dependency Lock Artifact"
metadata:
  actual:
    adr_id: 5413aacf-d39e-499b-937b-5c893a45c281
    status: accepted
    candidate_group_id: 5b9006dc-6df9-450d-8f07-d0b200746e5e
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - lib/api/**
      - lib/dataroom/**
      - lib/documents/**
      - lib/emails/**
      - lib/integrations/**
      - lib/notifications/**
      - lib/signing/**
---

# Prisma Client ORM for Relational Data Access: Consumer Discover Project Dependency Lock Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `ee/features/**`
- `ee/limits/**`
- `lib/api/**`
- `lib/dataroom/**`
- `lib/documents/**`
- `lib/emails/**`
- `lib/integrations/**`
- `lib/notifications/**`
- `lib/signing/**`

## Context

- Backend route handlers, cron jobs, and domain services require consistent, type-safe access to persistent data storage.
- Serverless and multi-process execution environments risk exhausting database connections when client instances proliferate.
- Static analysis shows ubiquitous adoption of Prisma Client query patterns across core modules and feature extensions.

## Problem Statement

Direct database interactions without a unified client layer cause type drift, duplicate connection pools, and connection exhaustion across serverless runtimes. A standardized persistence client is necessary to provide compile-time safety and centralized connection management.

## Decision

- **R-5413AACF-001** MUST: The consumer MUST discover the project dependency lock artifact and verify the exact resolved version of Prisma Client before implementing or modifying data access routines.

## Policy Block

In scope:

- All backend route handlers, server functions, background cron jobs, and domain service utilities interacting with relational database persistence.

Out of scope:

- Client-side browser code, static assets, and external third-party API client integrations that do not interact with relational storage.

Exceptions:

- **EXC-001** High-throughput raw analytical read workloads requiring specialized database engine primitives that are unsupported by the client ORM.
  Approval: Architecture Lead approval
  Documentation: Inline documentation citing the performance benchmark and analytical justification.

## Rationale

- The codebase consistently routes all entity access through a single shared Prisma Client instance across 55 observed files.
- Explicit selection clauses prevent over-fetching and ensure strong contract typing between database models and service layers.
- Centralized client instantiation mitigates connection saturation in distributed and serverless execution environments.

## Consequences

Positive:

- Guarantees compile-time type safety across all database queries and schema entities.
- Centralizes database connection lifecycle management to prevent connection pool exhaustion.
- Enforces predictable network payload sizes through explicit model selection queries.

Negative:

- Tight architectural coupling to Prisma schema generation and client lifecycle semantics.
- Client binary generation and engine synchronization overhead during continuous integration builds.
- Complex relational queries require adherence to Prisma query composition constraints rather than arbitrary SQL dialect features.

## Alternatives

- Direct SQL queries via raw database driver connections (rejected)
  Rejected because: Eliminates compile-time type safety across schema models and leads to connection proliferation across serverless runtimes.
  When valid: Appropriate only for specialized analytical operations or unsupported database engine features.
- Ad-hoc instantiation of Prisma Client instances within individual route files (rejected)
  Rejected because: Exhausts database connection limits under concurrent serverless execution environments.
  When valid: Never valid in serverless or containerized multi-route environments.

## Risks

- Schema changes out of sync with generated client types cause runtime errors.
  Mitigation: Manage schema migrations through standardized migration workflows and automate schema validation in CI.
  Owner: engineering team
- Connection pooling misconfiguration under heavy serverless load leading to database connection limits.
  Mitigation: Enforce the use of the shared client singleton across all route handlers and background tasks.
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
- Ensure that model query invocations supply explicit selection objects to limit retrieved columns to only necessary properties.
- Utilize transaction helpers provided by the client when mutating multiple dependent database entities.

## Continuation Context

Verify commands:

- Discover the build and typecheck scripts from the repository dependency manifest and execute them to verify Prisma Client query typings.
- Discover and run the project test runner to execute persistence test suites against database models.
- Inspect dependency manifests and resolution artifacts to confirm that the installed Prisma dependencies match the authoritative lock definitions.

Accept when:

- The project build and static typechecker pass without errors on all data access call sites.
- All test suites verifying persistence layer operations and queries execute cleanly.
- All database access code consumes the shared client instance with explicit property selections.

## Enforcement

- Verified by: Automated build and static type checking pipelines.
- Verified by: Architecture lint rules verifying import paths for database clients.
- Verified by: Peer code review during pull request evaluation.
- Violation handling: Block pull requests containing direct client instantiations or unapproved database drivers.
- Violation handling: Refactor non-compliant call sites to utilize the centralized client instance.
- Exception process: Submit an architectural exception request detailing why the shared client is insufficient.
- Exception process: Require written sign-off from data architecture leads prior to introducing alternative database drivers.
