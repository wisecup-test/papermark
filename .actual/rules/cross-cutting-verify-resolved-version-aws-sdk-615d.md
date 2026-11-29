---
version: 2
name: cross-cutting-verify-resolved-version-aws-sdk-615d
description: "@aws-sdk/lib-storage for Multipart Stream Uploads: Verify Resolved Version Aws Sdk Lib"
metadata:
  actual:
    adr_id: 615d4749-7328-45b0-9e4a-ecd582856b3d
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

# @aws-sdk/lib-storage for Multipart Stream Uploads: Verify Resolved Version Aws Sdk Lib

Scope: applies to `ee/features/dataroom-freeze/lib/trigger/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Server-side services and background workers handling stream-based file ingestion, document archiving, and dynamic file uploads to object storage.

### Rules

- **R-615D4749-001** MUST: MUST verify the resolved version of @aws-sdk/lib-storage from the project lock artifact prior to invoking its upload primitives to ensure configuration compatibility with streaming sources.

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
