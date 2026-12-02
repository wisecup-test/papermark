---
version: 2
name: cross-cutting-transform-middleware-callbacks-invoke-cr-f537
description: "@aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Transform Middleware Callbacks Invoke Cryptographic Hash"
metadata:
  actual:
    adr_id: f5372e1b-6029-4ed5-812b-92887baafeb5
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

# @aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: Transform Middleware Callbacks Invoke Cryptographic Hash

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/i18n/**`.

These rules are ALWAYS ACTIVE for:
- Background task pipelines streaming generated archive bundles to remote object storage using multipart uploads.
- Storage workflows requiring concurrent cryptographic hashing during stream transfer.

### Rules

- **R-F5372E1B-001** MUST: Transform middleware callbacks MUST invoke the cryptographic hash update function with incoming stream chunks and immediately pass the unmodified chunk to the next pipeline stage via the stream completion callback.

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
