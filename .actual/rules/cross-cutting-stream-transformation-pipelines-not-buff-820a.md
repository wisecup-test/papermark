---
version: 2
name: cross-cutting-stream-transformation-pipelines-not-buff-820a
description: "@aws-sdk/client-s3 Event-Driven Stream Integration: Stream Transformation Pipelines Not Buffer Entire"
metadata:
  actual:
    adr_id: 820abf28-ca1c-4fcd-a2dd-aaf402387b0c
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

# @aws-sdk/client-s3 Event-Driven Stream Integration: Stream Transformation Pipelines Not Buffer Entire

Scope: applies to `components/ui/**`, `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Storage integration boundaries executing binary object downloads and uploads with cloud object storage.
- Background workers and file processing services managing streamed file transformations and archives.

### Rules

- **R-820ABF28-001** MUST_NOT: Stream transformation pipelines MUST NOT buffer entire object payloads into memory and MUST process data chunks sequentially through streaming transforms.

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
