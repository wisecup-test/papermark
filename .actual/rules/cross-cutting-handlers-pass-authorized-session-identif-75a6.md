---
version: 2
name: cross-cutting-handlers-pass-authorized-session-identif-75a6
description: "Adoption of @/lib/files/bulk-download-presign Module: Handlers Pass Authorized Session Identifiers Job"
metadata:
  actual:
    adr_id: 75a60c9e-c75a-4e7e-8ea0-75716d253bf3
    status: accepted
    candidate_group_id: 94935c30-a8bc-4254-a3de-c6fbcdac9722
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/files/bulk-download-presign Module: Handlers Pass Authorized Session Identifiers Job

Scope: applies to `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- API route handlers responsible for single-file downloads, multi-part archive generation, or dataroom export retrieval.
- Shared utilities and background job handlers orchestrating bulk file download preparation.

### Rules

- **R-75A60C9E-001** SHOULD: Handlers SHOULD pass authorized session identifiers and job part indices to @/lib/files/bulk-download-presign to ensure signed URLs reflect validated permissions and exact multi-part offsets.

### Verify

- Discover the project test runner and execute the test suite covering file download routes and presigning modules.
- Discover the project static analysis and linting scripts to verify import compliance and rule adherence across API routes.

**Accept when:**

- All API routes handling file and dataroom downloads successfully resolve presigned URLs via @/lib/files/bulk-download-presign without direct storage provider calls.
- All route and unit tests validating presigned URL generation and multi-part download retrieval pass without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites and static analysis checks.
- Verified by: Peer code review on all pull requests modifying download endpoints or storage interactions.
- Violation handling: Pull requests containing inline presigned URL generation or bypassing the shared module will be blocked.
- Violation handling: Non-compliant code must be refactored to consume the centralized module before merging.
- Exception process: Exceptions require documented architectural justification and written approval from the engineering team.
</enforcement>
