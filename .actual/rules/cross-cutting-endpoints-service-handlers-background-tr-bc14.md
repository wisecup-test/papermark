---
version: 2
name: cross-cutting-endpoints-service-handlers-background-tr-bc14
description: "Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Endpoints Service Handlers Background Triggers Performing"
metadata:
  actual:
    adr_id: bc14e96e-d179-43ed-86d7-88c46a7c2325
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

# Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Endpoints Service Handlers Background Triggers Performing

Scope: applies to `ee/features/templates/api/datarooms/**`, `lib/api/**`, `lib/webhook/triggers/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All API endpoints accepting write operations, updates, duplications, or deletions scoped to a team.
- All file upload and streaming ingestion handlers receiving team documents.
- All background triggers and asynchronous processors generating team-scoped resources.

### Rules

- **R-BC14E96E-001** MUST: All endpoints, service handlers, and background triggers performing state mutations or resource ingestion for a team MUST evaluate team suspension status using the is-team-paused module prior to executing domain logic.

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
