---
version: 2
name: cross-cutting-dataroom-creation-hierarchical-folder-pr-71a9
description: "Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Dataroom Creation Hierarchical Folder Provisioning Execute"
metadata:
  actual:
    adr_id: 71a9aff3-a326-4cd5-a4fe-405dcf8efa74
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

# Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Dataroom Creation Hierarchical Folder Provisioning Execute

Scope: applies to `ee/features/templates/api/datarooms/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All backend API endpoints and domain services responsible for creating, initializing, or applying templates to datarooms.
- All features provisioning nested folder hierarchies within datarooms.

### Rules

- **R-71A9AFF3-001** MUST: Dataroom creation and hierarchical folder provisioning MUST execute within a unified database transaction to maintain referential integrity between dataroom entities and nested folder paths.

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
