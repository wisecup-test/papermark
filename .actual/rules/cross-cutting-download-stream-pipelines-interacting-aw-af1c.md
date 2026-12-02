---
version: 2
name: cross-cutting-download-stream-pipelines-interacting-aw-af1c
description: "@aws-sdk/client-s3 Event-Driven Stream Integration: Download Stream Pipelines Interacting Aws Sdk"
metadata:
  actual:
    adr_id: af1c7c01-c7b7-4f94-8d38-a728cc9bb7d8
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

# @aws-sdk/client-s3 Event-Driven Stream Integration: Download Stream Pipelines Interacting Aws Sdk

Scope: applies to `components/ui/**`, `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Storage integration boundaries executing binary object downloads and uploads with cloud object storage.
- Background workers and file processing services managing streamed file transformations and archives.

### Rules

- **R-AF1C7C01-001** MUST: Download stream pipelines interacting with @aws-sdk/client-s3 MUST propagate stream error events from response bodies to downstream consumers using explicit error event emission.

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
