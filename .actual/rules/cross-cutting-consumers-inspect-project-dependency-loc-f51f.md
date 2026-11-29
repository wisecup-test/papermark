---
version: 2
name: cross-cutting-consumers-inspect-project-dependency-loc-f51f
description: "Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Consumers Inspect Project Dependency Lock Artifact"
metadata:
  actual:
    adr_id: f51f234f-b621-4893-801c-eb2674788e3e
    status: accepted
    candidate_group_id: 2a062ade-7cf5-403d-9d64-d917922ade3a
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/templates/api/datarooms/**
      - lib/api/**
      - lib/webhook/triggers/**
      - pages/api/**
---

# Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Consumers Inspect Project Dependency Lock Artifact

Scope: applies to `ee/features/templates/api/datarooms/**`, `lib/api/**`, `lib/webhook/triggers/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All API endpoints accepting write operations, updates, duplications, or deletions scoped to a team.
- All file upload and streaming ingestion handlers receiving team documents.
- All background triggers and asynchronous processors generating team-scoped resources.

### Rules

- **R-F51F234F-001** MUST: Consumers MUST inspect the project dependency lock artifact and verify the exact resolved versions of runtime dependencies before modifying integration points with shared internal modules.

### Verify

- grep -r "isTeamPaused" .
- echo "Discover and execute test suite covering team pause verification across endpoints"

**Accept when:**

- All test suites verifying team mutation handlers confirm that paused teams receive access-denied responses.
- Static code analysis verifies that all team-scoped creation, update, and upload handlers invoke isTeamPausedById.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying access rejection for paused teams across mutation endpoints.
- Verified by: Automated code inspection and pull request review verifying invocation of pause checks in new write routes.
- Violation handling: Pull requests introducing team mutations without pause verification are blocked from merging.
- Violation handling: Discovered unvalidated mutation paths are treated as high-priority defects and remediated immediately.
- Exception process: Exceptions require documented technical justification demonstrating read-only operations and approval from the technical lead.
</enforcement>
