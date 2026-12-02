---
version: 2
name: cross-cutting-engineers-discover-repository-package-ma-8d01
description: "@aws-sdk/client-s3 Event-Driven Stream Integration: Engineers Discover Repository Package Manifest Inspect"
metadata:
  actual:
    adr_id: 8d0100fd-b8a3-473c-9c90-7432b9e31492
    status: accepted
    candidate_group_id: e8ffef42-5f70-4cb9-ac79-fb396fef96ae
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/ui/**
      - ee/features/dataroom-freeze/lib/trigger/**
      - lib/files/**
---

# @aws-sdk/client-s3 Event-Driven Stream Integration: Engineers Discover Repository Package Manifest Inspect

Scope: applies to `components/ui/**`, `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Storage integration boundaries executing binary object downloads and uploads with cloud object storage.
- Background workers and file processing services managing streamed file transformations and archives.

### Rules

- **R-8D0100FD-001** MUST: Engineers MUST discover the repository package manifest and inspect the authoritative lock artifact to verify the exact resolved version of @aws-sdk/client-s3 before implementing or modifying streaming integration boundaries.

### Verify

- Discover the project test runner configuration from the repository manifest and execute integration tests targeting storage stream handlers.
- Discover the static analysis validation scripts declared in project configuration and run type checking across all storage integration modules.

**Accept when:**

- All streaming integration tests pass under simulated failure conditions confirming prompt error propagation and upload cancellation.
- Static type analysis confirms zero errors across storage stream event registrations and SDK client invocations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing unit and integration test suites on pull requests.
- Verified by: Peer code review verifying stream error handling and resource cleanup across storage integration boundaries.
- Violation handling: Pull requests lacking stream error propagation or abort handling will be blocked from merging.
- Violation handling: Static analysis or test suite failures in storage modules will reject the automated build.
- Exception process: Deviations require an architectural review exception approved by the platform engineering lead and recorded in the repository issue tracker.
</enforcement>
