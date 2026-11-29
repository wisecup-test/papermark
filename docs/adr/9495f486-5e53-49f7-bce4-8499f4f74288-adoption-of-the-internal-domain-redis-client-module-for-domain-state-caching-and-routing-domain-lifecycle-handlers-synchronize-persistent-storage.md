---
version: 2
name: 9495f486-5e53-49f7-bce4-8499f4f74288-adoption-of-the-internal-domain-redis-client-module-for-domain-state-caching-and-routing-domain-lifecycle-handlers-synchronize-persistent-storage
description: "Adoption of the Internal Domain Redis Client Module for Domain State Caching and Routing: Domain Lifecycle Handlers Synchronize Persistent Storage"
metadata:
  actual:
    adr_id: 9495f486-5e53-49f7-bce4-8499f4f74288
    status: accepted
    candidate_group_id: b1390050-314e-4854-8784-f11a299c24bf
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/stripe/webhooks/**
      - lib/middleware/**
      - pages/api/teams/**
---

# Adoption of the Internal Domain Redis Client Module for Domain State Caching and Routing: Domain Lifecycle Handlers Synchronize Persistent Storage

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/stripe/webhooks/**`
- `lib/middleware/**`
- `pages/api/teams/**`

## Context

- The platform supports custom domain routing where incoming web requests must be evaluated against configured domain records at the edge middleware layer.
- Querying relational database stores during request ingress introduces significant latency and exposes persistent data infrastructure to connection pool exhaustion.
- Custom domain state changes originate across distinct boundaries, including administrative REST endpoints, user domain configuration updates, and billing webhook events modifying team subscription limits.
- A unified internal module for domain cache access provides consistent key patterns, low-latency lookup performance, and synchronized invalidation across diverse runtime contexts.

## Problem Statement

Handling custom domain routing and redirect resolution directly against relational databases introduces unacceptable latency during request processing and risks overwhelming persistent storage connection pools. A cohesive caching and state synchronization strategy is required across edge routing middleware, administrative domain modification endpoints, and subscription billing webhooks to guarantee low-latency host resolution and reliable cache consistency.

## Decision

- **R-9495F486-001** MUST: Domain lifecycle handlers MUST synchronize persistent storage modifications with the internal domain Redis client module by invoking corresponding cache update or invalidation routines upon domain creation, modification, or deletion.

## Policy Block

In scope:

- Incoming request routing middleware resolving custom domain hostnames.
- Domain lifecycle API endpoints handling domain creation, updating, and deletion.
- Billing and subscription webhook handlers managing team tier limits and domain quotas.

Out of scope:

- Standard application routes and static assets that do not require custom domain hostname resolution.
- Authentication endpoints and session validation workflows that do not modify domain routing state.

Exceptions:

- **EXC-20-001** Direct database queries during disaster recovery or administrative migrations where cache infrastructure is unavailable
  Approval: Architectural review board and domain infrastructure lead
  Documentation: Record the bypass rationale and maintenance ticket in the incident or migration log

## Rationale

- Centralizing domain caching operations in a dedicated internal module guarantees that routing middleware, API endpoints, and webhook handlers share identical caching semantics and key namespaces.
- Decoupling edge request routing from persistent database queries shields the primary data store from incoming HTTP traffic spikes while delivering sub-millisecond host lookups.
- Synchronizing cache invalidations directly within domain modification handlers and subscription webhooks minimizes the window for stale routing entries across distributed edge nodes.

## Consequences

Positive:

- Decouples edge request routing latency from relational database queries by resolving domain lookups from high-speed cache memory.
- Centralizes domain cache invalidation logic across API endpoints, routing middleware, and billing webhooks through a single internal module interface.
- Shields relational database connection pools from high-frequency edge request volume for custom domain resolution.

Negative:

- Introduces distributed cache consistency overhead requiring dual-write discipline across all domain lifecycle and billing handlers.
- Creates an additional runtime dependency that must maintain high availability to prevent edge routing disruptions.

## Alternatives

- Direct Relational Database Queries in Routing Middleware (rejected)
  Rejected because: Introduces unacceptable request latency at the edge and causes connection pool exhaustion on the primary relational database under high traffic volumes.
  When valid: Valid only in low-traffic, single-instance development environments where cache infrastructure overhead is unwarranted.
- In-Memory Process Caching Within Application Instances (rejected)
  Rejected because: Fails to synchronize state across distributed serverless functions or edge worker instances, resulting in stale routing decisions and inconsistent invalidation.
  When valid: Valid only in monolithic single-process deployments with sticky routing and no distributed instances.

## Risks

- Cache desynchronization between persistent relational records and cached domain records when invalidation calls fail.
  Mitigation: Implement structured retry logic, error logging, and time-to-live expiration policies on cached domain keys to ensure eventual consistency.
  Owner: Domain Infrastructure and Platform Engineering Team
- Increased latency or downtime during cache cluster connection disruptions or network partitions.
  Mitigation: Implement connection timeout thresholds with graceful degradation fallback routines for domain routing.
  Owner: Platform Reliability Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Encapsulate all cache key formatting, serialization, and invalidation calls within the internal domain cache client module rather than instantiating ad-hoc cache operations across handlers.
- Ensure domain deletion and redirect update handlers invoke cache clearance functions in transactional sequence with relational database mutations to prevent stale routing entries.

## Continuation Context

Verify commands:

- Discover the project test execution script from the repository dependency manifest and execute the test suite covering domain caching and middleware routing.
- Discover and run the project static analysis and linting verification commands configured in the repository manifest to confirm import boundary conformance.
- Discover the project build verification command from the repository manifest and execute it to validate that type definitions and module bindings compile without errors.

Accept when:

- All automated test suites covering custom domain routing, cache invalidation, and subscription webhook updates pass with zero errors.
- Static analysis and architectural boundary checks confirm that edge routing middleware accesses domain records via the internal domain caching module rather than querying persistent database stores directly.
- Build validation succeeds with all module imports and cache integration types resolving cleanly against the locked repository dependencies.

## Enforcement

- Verified by: Automated continuous integration pipeline running integration tests covering domain cache operations and edge routing.
- Verified by: Static code analysis rules verifying that edge routing middleware does not import persistent database clients.
- Verified by: Mandatory architectural code reviews on all modifications affecting domain lifecycle endpoints, webhooks, or routing middleware.
- Violation handling: Pull requests introducing direct database queries within routing middleware or bypassing cache invalidation in domain handlers will be blocked by automated checks and rejected during code review.
- Violation handling: Production anomalies resulting from unsynchronized cache mutations trigger immediate incident review and remediation.
- Exception process: Exceptions require a formal architectural review submission documenting the operational necessity, compensating latency controls, and approval from the domain infrastructure lead.
