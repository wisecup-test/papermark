---
version: 2
name: b2a1144d-5a97-4570-af99-9879e85d5a95-internal-module-adoption-ee-limits-server-for-resource-entitlement-and-quota-enforcement-developers-inspect-authoritative-package-resolution-lock
description: "Internal Module Adoption: @/ee/limits/server for Resource Entitlement and Quota Enforcement: Developers Inspect Authoritative Package Resolution Lock"
metadata:
  actual:
    adr_id: b2a1144d-5a97-4570-af99-9879e85d5a95
    status: accepted
    candidate_group_id: 83334af4-99a4-4773-817a-5aa56c3c6c59
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/templates/api/datarooms/**
      - ee/limits/**
      - lib/api/links/**
      - pages/api/**
---

# Internal Module Adoption: @/ee/limits/server for Resource Entitlement and Quota Enforcement: Developers Inspect Authoritative Package Resolution Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/templates/api/datarooms/**`
- `ee/limits/**`
- `lib/api/links/**`
- `pages/api/**`

## Context

- Multiple server-side endpoints throughout the application manage tenant-scoped resources that must adhere to plan limitations and usage quotas.
- Decentralizing quota checks across individual route handlers risks inconsistent enforcement and security vulnerabilities when pricing models evolve.
- Adopting the shared internal module @/ee/limits/server provides a standardized interface for quota validation and entitlement governance across server workflows.

## Problem Statement

As features and subscription tiers expand across the platform, server routes must consistently verify tenant limits and entitlement status without duplicating complex quota calculation logic across individual endpoint handlers.

## Decision

- **R-B2A1144D-001** MUST: Developers MUST inspect the authoritative package resolution lock artifact in the repository to ground all external dependency versions before introducing or modifying integration points with shared modules.

## Policy Block

In scope:

- Server-side request handlers and controllers that create, update, duplicate, or upload tenant-scoped entities.
- API endpoints that process data subject to plan limits, tiered feature flags, or workspace resource quotas.

Out of scope:

- Public endpoints that serve unauthenticated static content or marketing pages.
- Client-side rendering components that do not execute server-level database operations or mutate tenant quotas.

## Rationale

- Evidence across eleven core server endpoints demonstrates consistent reliance on @/ee/limits/server to resolve team limits and gate operations.
- Centralizing quota calculations within a dedicated internal server module ensures that changes to pricing tiers or usage rules update in a single location.
- Decoupling endpoint handlers from raw plan evaluation simplifies route testing and prevents unauthorized resource creation.

## Consequences

Positive:

- Establishes a single authoritative source of truth for tenant quotas, plan tier boundaries, and feature access.
- Eliminates duplicated entitlement logic across disparate server routes and handlers.
- Minimizes the probability of unauthorized resource creation by enforcing uniform limit checks across endpoints.

Negative:

- Introduces an asynchronous dependency and operational read overhead for limit evaluation on request execution paths.
- Requires all new server endpoints managing quota-controlled entities to integrate with the limits module interface prior to persisting records.

## Alternatives

- Inline plan checks implemented individually within each endpoint handler (rejected)
  Rejected because: Duplicating plan and quota evaluation across individual endpoints causes fragmented business logic and inconsistent limit enforcement.
  When valid: Applicable only in single-tenant applications or prototypes lacking tiered subscription features.
- Global edge middleware quota filtering (rejected)
  Rejected because: Edge middleware lacks direct access to database aggregates required to calculate dynamic usage thresholds such as document counts and storage usage.
  When valid: Applicable for coarse network rate-limiting based solely on IP addresses or request tokens.

## Risks

- Latency overhead from resolving limits and checking usage counts on every mutating request.
  Mitigation: Utilize database aggregation counts and execute limit resolution concurrently with tenant status checks.
  Owner: engineering team
- Developers inadvertently skipping limit checks on newly created endpoints.
  Mitigation: Implement automated static analysis rules and peer review checklists to flag mutating routes lacking limit checks.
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
- When adding new resource mutation endpoints, invoke the limits module interface early in the request execution cycle alongside identity and workspace validation.
- Emit structured error responses with appropriate client status codes immediately upon detecting that a tenant has reached resource quotas or is in a paused state.

## Continuation Context

Verify commands:

- Discover the primary build and type-checking scripts from the project configuration manifest and execute them to verify internal module import resolution.
- Identify and run the automated test suite configured in the repository to validate that limit evaluation and entitlement enforcement behave as expected across server handlers.
- Run the project linting and static analysis tool discovered from repository configuration to confirm that no unauthorized direct plan checks bypass the shared limits module.

Accept when:

- All server-side handlers invoking @/ee/limits/server pass static type checking and compile without unresolved module references.
- Automated test suites run to completion with zero failures across all entitlement and quota test scenarios.
- Static analysis checks confirm that mutating endpoints evaluate resource limits prior to executing database persistence operations.

## Enforcement

- Verified by: Automated test suites covering quota boundary conditions and plan tier constraints
- Verified by: Static type analysis and module dependency verification within continuous integration
- Verified by: Peer code review for all new and modified server-side route handlers
- Violation handling: Pull requests introducing mutating endpoints that lack required limit checks are rejected during code review.
- Violation handling: Continuous integration checks fail when unverified direct plan checks bypass the shared module.
- Exception process: Architectural exceptions require written approval from backend engineering leadership accompanied by test coverage validating equivalent enforcement.
