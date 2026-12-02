---
version: 2
name: cross-cutting-ee-limits-server-resource-entitlement-8250
description: "Internal Module Adoption: @/ee/limits/server for Resource Entitlement and Quota Enforcement: Endpoint Handlers Invoke Getlimits Function Before"
metadata:
  actual:
    adr_id: 825068eb-af7f-48d5-8c9a-297c2b84f2a0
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

# Internal Module Adoption: @/ee/limits/server for Resource Entitlement and Quota Enforcement: Endpoint Handlers Invoke Getlimits Function Before

Scope: applies to `ee/features/templates/api/datarooms/**`, `ee/limits/**`, `lib/api/links/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side request handlers and controllers that create, update, duplicate, or upload tenant-scoped entities.
- API endpoints that process data subject to plan limits, tiered feature flags, or workspace resource quotas.

### Rules

- **R-825068EB-001** MUST: Endpoint handlers MUST invoke the getLimits function before executing state-changing database operations to ensure current resource usage does not exceed defined plan allocations.

### Verify

- Discover the primary build and type-checking scripts from the project configuration manifest and execute them to verify internal module import resolution.
- Identify and run the automated test suite configured in the repository to validate that limit evaluation and entitlement enforcement behave as expected across server handlers.
- Run the project linting and static analysis tool discovered from repository configuration to confirm that no unauthorized direct plan checks bypass the shared limits module.

**Accept when:**

- All server-side handlers invoking @/ee/limits/server pass static type checking and compile without unresolved module references.
- Automated test suites run to completion with zero failures across all entitlement and quota test scenarios.
- Static analysis checks confirm that mutating endpoints evaluate resource limits prior to executing database persistence operations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites covering quota boundary conditions and plan tier constraints
- Verified by: Static type analysis and module dependency verification within continuous integration
- Verified by: Peer code review for all new and modified server-side route handlers
- Violation handling: Pull requests introducing mutating endpoints that lack required limit checks are rejected during code review.
- Violation handling: Continuous integration checks fail when unverified direct plan checks bypass the shared module.
- Exception process: Architectural exceptions require written approval from backend engineering leadership accompanied by test coverage validating equivalent enforcement.
</enforcement>
