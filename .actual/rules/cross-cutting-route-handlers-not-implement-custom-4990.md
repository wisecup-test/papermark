---
version: 2
name: cross-cutting-route-handlers-not-implement-custom-4990
description: "Adoption of @/lib/files/bulk-download-presign Module: Route Handlers Not Implement Custom Url"
metadata:
  actual:
    adr_id: 49908566-dbb5-427b-b52d-5e2f51304d74
    status: accepted
    candidate_group_id: 94935c30-a8bc-4254-a3de-c6fbcdac9722
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/files/bulk-download-presign Module: Route Handlers Not Implement Custom Url

Scope: applies to `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- API route handlers responsible for single-file downloads, multi-part archive generation, or dataroom export retrieval.
- Shared utilities and background job handlers orchestrating bulk file download preparation.

### Rules

- **R-49908566-001** MUST_NOT: API route handlers MUST NOT implement custom URL presigning or bypass the centralized signing policies established in the shared bulk download module.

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
