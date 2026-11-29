---
version: 2
name: cross-cutting-register-event-listener-httpuploadprogre-c685
description: "@aws-sdk/lib-storage for Multipart Stream Uploads: Register Event Listener Httpuploadprogress When Asynchronous"
metadata:
  actual:
    adr_id: c685591f-eb58-4278-8564-1f12edf417f4
    status: accepted
    candidate_group_id: b2755369-6d58-4618-a158-38b67b99d377
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/dataroom-freeze/lib/trigger/**
      - lib/files/**
---

# @aws-sdk/lib-storage for Multipart Stream Uploads: Register Event Listener Httpuploadprogress When Asynchronous

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Server-side services and background workers handling stream-based file ingestion, document archiving, and dynamic file uploads to object storage.

### Rules

- **R-C685591F-001** SHOULD: SHOULD register an event listener on httpUploadProgress when asynchronous operations or user interfaces require real-time byte transfer monitoring.

### Verify

- Discover the project verification script from the repository manifest and execute static analysis checks on storage pipeline modules.
- Execute the test suite discovered from repository configuration to validate multipart upload abort and stream handling workflows.

**Accept when:**

- All server-side streaming uploads use the dedicated storage upload manager without in-memory payload buffering.
- Stream error events reliably trigger the upload abort sequence without unhandled promise rejections.
- Static analysis and test assertions pass across all modules handling file persistence and archive generation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and lint rules forbidding direct unbuffered payload ingestion for large files in storage paths.
- Verified by: Pull request review verifying proper stream error listener binding and upload abort invocation.
- Verified by: Integration tests verifying multipart upload progression and cancellation flows.
- Violation handling: Pull requests omitting abort handling or buffering dynamic stream payloads in memory are blocked pending remediation.
- Violation handling: Code reviews require migration of manual multipart handling or unbuffered put calls to the approved upload manager.
- Exception process: Exceptions for unique low-level protocol drivers must be submitted with performance justification and approved by the Architecture Review Board.
</enforcement>
