---
version: 2
name: cross-cutting-ee-limits-server-resource-entitlement-b2a1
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

Scope: applies to `ee/features/templates/api/datarooms/**`, `ee/limits/**`, `lib/api/links/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side request handlers and controllers that create, update, duplicate, or upload tenant-scoped entities.
- API endpoints that process data subject to plan limits, tiered feature flags, or workspace resource quotas.

### Rules

- **R-B2A1144D-001** MUST: Developers MUST inspect the authoritative package resolution lock artifact in the repository to ground all external dependency versions before introducing or modifying integration points with shared modules.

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
