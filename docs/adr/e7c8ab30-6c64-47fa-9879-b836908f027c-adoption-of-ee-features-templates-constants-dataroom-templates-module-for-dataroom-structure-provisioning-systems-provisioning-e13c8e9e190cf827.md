---
version: 2
name: e7c8ab30-6c64-47fa-9879-b836908f027c-adoption-of-ee-features-templates-constants-dataroom-templates-module-for-dataroom-structure-provisioning-systems-provisioning-e13c8e9e190cf827
description: "Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Systems Provisioning Applying Synthesizing Datarooms Utilize"
metadata:
  actual:
    adr_id: e7c8ab30-6c64-47fa-9879-b836908f027c
    status: accepted
    candidate_group_id: 6321fb40-acdc-4250-832f-5c00ad7f5175
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/templates/api/datarooms/**
      - pages/api/teams/**
---

# Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Systems Provisioning Applying Synthesizing Datarooms Utilize

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/templates/api/datarooms/**`
- `pages/api/teams/**`

## Context

- Multiple API endpoints across standard template generation, existing dataroom template application, and automated creation workflows require deterministic folder structures and initial workspace configurations.
- Dispersing folder hierarchy declarations across disparate API endpoints introduces structural drift, inconsistent folder path representations, and maintenance overhead.
- Centralizing dataroom template definitions in the @/ee/features/templates/constants/dataroom-templates module unifies template schemas, names, and folder hierarchies across all provisioning pathways.
- Transaction boundaries during dataroom provisioning ensure that the root dataroom entity and all associated hierarchical folders are committed atomically.

## Problem Statement

When provisioning or applying templates to datarooms across multiple workflow entry points, decentralized or ad-hoc folder hierarchy definitions lead to schema divergence, inconsistent parent-child folder relationship modeling, and broken navigational paths. An architectural standard is required to centralize all template definitions into a single authoritative module, ensuring consistent transactional initialization of dataroom structures across manual, template-applied, and automated provisioning flows.

## Decision

- **R-E7C8AB30-001** MUST: Systems provisioning, applying, or synthesizing datarooms MUST utilize the centralized @/ee/features/templates/constants/dataroom-templates module as the single authoritative source of truth for template structures and folder hierarchy configurations.

## Policy Block

In scope:

- All backend API endpoints and domain services responsible for creating, initializing, or applying templates to datarooms.
- All features provisioning nested folder hierarchies within datarooms.

Out of scope:

- User-driven manual folder creation within existing datarooms after initial template provisioning.
- Unstructured file upload operations that do not establish initial folder topologies.

## Rationale

- Evidence across dataroom generation endpoints demonstrates recurring consumption of @/ee/features/templates/constants/dataroom-templates to drive transactional creation of root datarooms and nested folders.
- A centralized module eliminates duplication of folder topology logic, reducing defect potential when updating standard industry templates or adding new structural definitions.
- Enforcing transactional creation alongside centralized schemas guarantees atomic folder creation, preventing orphaned folder nodes or partially initialized datarooms during API failures.

## Consequences

Positive:

- Guarantees deterministic folder hierarchy structures across all dataroom creation, template application, and AI generation pathways.
- Enforces atomic creation of dataroom entities and folder trees through unified transactional execution.
- Centralizes template maintenance, allowing structural changes to propagate consistently across all entry points without endpoint-level modifications.

Negative:

- Requires all custom or automated dataroom generation pathways to conform to centralized template definitions and schemas.
- Introduces transactional overhead when provisioning extensive, deeply nested folder hierarchies with multiple database operations.

## Alternatives

- Ad-hoc inline folder structure generation within individual API route handlers (rejected)
  Rejected because: Leads to structural divergence across endpoints, duplicate maintenance effort, and inconsistent folder path representations.
  When valid: Only in single-purpose prototypes where template reuse and structural consistency across features are unnecessary.
- Dynamic database-stored template definitions fetched at runtime (rejected)
  Rejected because: Adds database query overhead, requires additional migrations and administrative UI, and increases latency for core dataroom creation flows when static constants suffice.
  When valid: When end users require arbitrary self-service creation of custom organizational templates at runtime.

## Risks

- Deeply nested template folder hierarchies may encounter database transaction timeouts during high-latency periods.
  Mitigation: Flatten folder creation batches where possible and establish strict transaction timeout budgets.
  Owner: engineering team
- Schema changes in the centralized template constant module may break consuming endpoints if validation schemas are not synchronized.
  Mitigation: Couple template constant definitions directly with shared validation schemas and run automated integration suites on template modifications.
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
- When defining new templates in the centralized template module, construct folder trees with explicit relative path representations and deterministic parent-child hierarchy linkages to allow automated traversal during provisioning.
- Execute all dataroom and folder record creation within an interactive database transaction client, ensuring rollback if any folder insertion fails.

## Continuation Context

Verify commands:

- Discover the repository test runner script in the project manifest and execute the test suite covering template API routes.
- Discover and run the repository type-check and linter scripts to verify import consistency and schema validation across all template consumers.

Accept when:

- All dataroom creation and template application tests pass successfully, confirming atomic folder hierarchy creation without orphaned records.
- Type-checking and static analysis verify that all dataroom generation endpoints consume folder structures exclusively from the centralized template module.

## Enforcement

- Verified by: Continuous integration automated test suite executing dataroom generation integration tests.
- Verified by: Pull request code reviews ensuring no inline folder topologies are defined in API route handlers.
- Verified by: Static analysis checks verifying schema validation before transactional database calls.
- Violation handling: Pull requests introducing ad-hoc folder definitions or unvalidated payloads will be blocked from merging.
- Violation handling: Existing violations must be refactored to import definitions from the centralized template module.
- Exception process: Engineers proposing one-off non-standard dataroom structures must submit a design review request to the architecture leads explaining why the centralized template module cannot accommodate the use case.
