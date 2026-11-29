---
version: 2
name: cross-cutting-pipelines-track-upload-progress-through-b104
description: "@aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Pipelines Track Upload Progress Through Event"
metadata:
  actual:
    adr_id: b1041e65-d9c1-4dae-9dfc-40f567e6421b
    status: accepted
    candidate_group_id: 28b1e9e9-2ede-4585-b32b-a2f1b07ea3c4
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/dataroom-freeze/lib/trigger/**
      - lib/i18n/**
---

# @aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Pipelines Track Upload Progress Through Event

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/i18n/**`.

These rules are ALWAYS ACTIVE for:
- Background task pipelines streaming generated archive bundles to remote object storage using multipart uploads.
- Storage workflows requiring concurrent cryptographic hashing during stream transfer.

### Rules

- **R-B1041E65-001** SHOULD: Pipelines SHOULD track upload progress through event listeners attached to the @aws-sdk/lib-storage upload instance to monitor transfer throughput and update progress state asynchronously.

### Verify

- Discover the repository script configuration to identify and run the test suite covering background storage pipelines.
- Discover and run the project static analysis and linting suites to ensure stream error handling and unhandled promise rejections are verified.

**Accept when:**

- Unit and integration tests for storage archive pipelines execute successfully with cryptographic hash outputs matching stream content.
- Stream error injection tests demonstrate that multipart upload abort procedures trigger immediately upon transform stream failure.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating storage transfer pipelines.
- Verified by: Peer code review verifying stream error handling, upload abort invocations, and memory efficiency.
- Violation handling: Pull requests lacking stream error propagation or in-flight hash verification are blocked during code review.
- Violation handling: Pipelines buffering entire archives in application memory must be refactored to streaming patterns.
- Exception process: Submit an architectural exception request detailing memory constraints, storage provider alternatives, and approval from the platform lead.
</enforcement>
