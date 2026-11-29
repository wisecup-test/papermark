---
version: 2
name: cross-cutting-use-aws-sdk-lib-storage-6b70
description: "@aws-sdk/lib-storage for Multipart Stream Uploads: Use Aws Sdk Lib Storage Server"
metadata:
  actual:
    adr_id: 6b70b7d7-f70a-40f1-b465-cd837f358043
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

# @aws-sdk/lib-storage for Multipart Stream Uploads: Use Aws Sdk Lib Storage Server

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Server-side services and background workers handling stream-based file ingestion, document archiving, and dynamic file uploads to object storage.

### Rules

- **R-6B70B7D7-001** MUST: MUST use @aws-sdk/lib-storage for all server-side transfers of streams, buffers, and dynamic multi-part payloads to object storage rather than invoking single-part put operations.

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
