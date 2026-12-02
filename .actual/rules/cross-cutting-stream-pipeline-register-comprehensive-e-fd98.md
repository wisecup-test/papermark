---
version: 2
name: cross-cutting-stream-pipeline-register-comprehensive-e-fd98
description: "@aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Stream Pipeline Register Comprehensive Error Handlers"
metadata:
  actual:
    adr_id: fd988a99-54cd-4f85-a6f9-9467102721a2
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

# @aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Stream Pipeline Register Comprehensive Error Handlers

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/i18n/**`.

These rules are ALWAYS ACTIVE for:
- Background task pipelines streaming generated archive bundles to remote object storage using multipart uploads.
- Storage workflows requiring concurrent cryptographic hashing during stream transfer.

### Rules

- **R-FD988A99-001** MUST: The stream pipeline MUST register comprehensive error handlers across the archive source, the transform middleware tap, and the @aws-sdk/lib-storage upload instance such that any stream error destroys the transform tap and invokes abort on the multipart upload.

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
