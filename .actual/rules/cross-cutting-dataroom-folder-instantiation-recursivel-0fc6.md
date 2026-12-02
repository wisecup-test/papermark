---
version: 2
name: cross-cutting-dataroom-folder-instantiation-recursivel-0fc6
description: "Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Dataroom Folder Instantiation Recursively Preserve Parent"
metadata:
  actual:
    adr_id: 0fc6fa0f-a46c-4d98-a1a6-43a3d2ebcc7e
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

# Adoption of @/ee/features/templates/constants/dataroom-templates Module for Dataroom Structure Provisioning: Dataroom Folder Instantiation Recursively Preserve Parent

Scope: applies to `ee/features/templates/api/datarooms/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All backend API endpoints and domain services responsible for creating, initializing, or applying templates to datarooms.
- All features provisioning nested folder hierarchies within datarooms.

### Rules

- **R-0FC6FA0F-001** SHOULD: Dataroom folder instantiation SHOULD recursively preserve parent-child path associations, folder naming conventions, and depth limits established in the template definitions.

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
