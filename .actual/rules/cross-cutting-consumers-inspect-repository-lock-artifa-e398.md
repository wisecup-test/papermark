---
version: 2
name: cross-cutting-consumers-inspect-repository-lock-artifa-e398
description: "Adoption of @/lib/files/bulk-download-presign Module: Consumers Inspect Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: e3984a68-3dac-49e9-86a2-486bec91133e
    status: accepted
    candidate_group_id: 94935c30-a8bc-4254-a3de-c6fbcdac9722
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/files/bulk-download-presign Module: Consumers Inspect Repository Lock Artifact Verify

Scope: applies to `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- API route handlers responsible for single-file downloads, multi-part archive generation, or dataroom export retrieval.
- Shared utilities and background job handlers orchestrating bulk file download preparation.

### Rules

- **R-E3984A68-001** MUST: Consumers MUST inspect the repository lock artifact and verify all resolved dependency versions before modifying or consuming shared module interfaces.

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
