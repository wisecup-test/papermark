---
version: 2
name: cross-cutting-systems-provisioning-applying-synthesizi-e7c8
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

Scope: applies to `ee/features/templates/api/datarooms/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All backend API endpoints and domain services responsible for creating, initializing, or applying templates to datarooms.
- All features provisioning nested folder hierarchies within datarooms.

### Rules

- **R-E7C8AB30-001** MUST: Systems provisioning, applying, or synthesizing datarooms MUST utilize the centralized @/ee/features/templates/constants/dataroom-templates module as the single authoritative source of truth for template structures and folder hierarchy configurations.

### Verify

- Discover the repository test runner script in the project manifest and execute the test suite covering template API routes.
- Discover and run the repository type-check and linter scripts to verify import consistency and schema validation across all template consumers.

**Accept when:**

- All dataroom creation and template application tests pass successfully, confirming atomic folder hierarchy creation without orphaned records.
- Type-checking and static analysis verify that all dataroom generation endpoints consume folder structures exclusively from the centralized template module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suite executing dataroom generation integration tests.
- Verified by: Pull request code reviews ensuring no inline folder topologies are defined in API route handlers.
- Verified by: Static analysis checks verifying schema validation before transactional database calls.
- Violation handling: Pull requests introducing ad-hoc folder definitions or unvalidated payloads will be blocked from merging.
- Violation handling: Existing violations must be refactored to import definitions from the centralized template module.
- Exception process: Engineers proposing one-off non-standard dataroom structures must submit a design review request to the architecture leads explaining why the centralized template module cannot accommodate the use case.
</enforcement>
