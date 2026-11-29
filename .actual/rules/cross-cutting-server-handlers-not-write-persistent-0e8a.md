---
version: 2
name: cross-cutting-server-handlers-not-write-persistent-0e8a
description: "Adoption of @vercel/blob for Application Object Storage: Server Handlers Not Write Persistent Files"
metadata:
  actual:
    adr_id: 0e8abd1e-83da-4304-948a-0251c09d403e
    status: accepted
    candidate_group_id: 69c721a4-dc44-4789-abab-eb304fcdfed1
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/files/**
      - lib/trigger/**
      - pages/api/**
---

# Adoption of @vercel/blob for Application Object Storage: Server Handlers Not Write Persistent Files

Scope: applies to `lib/files/**`, `lib/trigger/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server routes, background workers, and service handlers persisting or serving binary assets, exports, or media files.

### Rules

- **R-0E8ABD1E-001** MUST_NOT: Server handlers MUST NOT write persistent files to local instance storage when data must remain accessible across distributed execution instances.

### Verify

- Discover and execute the project test runner script from the workspace configuration to validate blob storage integration and cleanup tasks.
- Discover and run the project type-checking and linting scripts to verify compliance with storage API signatures and parameter constraints.

**Accept when:**

- All persistent object storage calls for background exports, incoming webhooks, and brand assets resolve exclusively through the managed blob storage client.
- Repository static analysis and verification suites pass without detecting unmanaged local disk persistence or raw unconfigured storage calls.
- Blob upload calls specify access visibility and filename suffix collision protection configurations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks inspecting storage module imports and API calls.
- Verified by: Peer architectural reviews during code review workflows.
- Violation handling: Pull requests introducing unmanaged disk writes or unapproved storage clients will fail automated validation checks.
- Violation handling: Detected violations must be refactored to use the approved blob storage client before merging.
- Exception process: Exceptions require submission of an architectural justification detailing alternative storage requirements and validation from the platform architecture group.
- Exception process: Approved exceptions must be logged in the repository architecture decisions register.
</enforcement>
