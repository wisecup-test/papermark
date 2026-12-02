---
version: 2
name: cross-cutting-when-team-pause-enforcement-blocks-c2ad
description: "Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: When Team Pause Enforcement Blocks Operation"
metadata:
  actual:
    adr_id: c2ad48b7-6db3-4dee-a3d9-a2677c552e2a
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

# Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: When Team Pause Enforcement Blocks Operation

Scope: applies to `ee/features/templates/api/datarooms/**`, `lib/api/**`, `lib/webhook/triggers/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All API endpoints accepting write operations, updates, duplications, or deletions scoped to a team.
- All file upload and streaming ingestion handlers receiving team documents.
- All background triggers and asynchronous processors generating team-scoped resources.

### Rules

- **R-C2AD48B7-001** MUST: When team pause enforcement blocks an operation, the response MUST provide an explicit access-denied payload indicating that the team is paused without exposing internal stack traces.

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
