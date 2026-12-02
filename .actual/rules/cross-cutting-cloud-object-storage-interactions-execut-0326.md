---
version: 2
name: cross-cutting-cloud-object-storage-interactions-execut-0326
description: "@aws-sdk/client-s3 Command-Based Object Storage Client Integration: Cloud Object Storage Interactions Execute Through"
metadata:
  actual:
    adr_id: 03261e95-55d3-4735-9863-0f1c0576a34d
    status: accepted
    candidate_group_id: 6e6a2bd4-0aca-47b3-b32b-c0c5bc9f8b0d
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/ui/**
      - ee/features/**
      - ee/stripe/webhooks/**
      - lib/files/**
      - lib/signing/**
---

# @aws-sdk/client-s3 Command-Based Object Storage Client Integration: Cloud Object Storage Interactions Execute Through

Scope: applies to `components/ui/**`, `ee/features/**`, `ee/stripe/webhooks/**`, `lib/files/**`, `lib/signing/**`.

These rules are ALWAYS ACTIVE for:
- Server-side integration modules performing object storage operations including asset upload, download streaming, copying, listing, and deletion.
- Asynchronous background jobs and document archive generation pipelines interacting with remote object storage repositories.

### Rules

- **R-03261E95-001** MUST: All cloud object storage interactions MUST execute through discrete command objects dispatched to an isolated storage client via send operations rather than invoking procedural monolithic client methods.

### Verify

- Discover and run the project static type checker across integration boundary modules to confirm command signatures conform to the resolved library interfaces.
- Discover and run the project automated integration test suite covering file upload, copy, and deletion workflows against mock or configured storage endpoints.

**Accept when:**

- All object storage operations instantiate dedicated command objects and execute via the client send interface with zero type check errors.
- Automated integration test suites covering file lifecycle events pass completely without unhandled promise rejections or stream leaks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type checking and lint verification in the continuous integration pipeline.
- Verified by: Peer code review verification for any new or modified storage integration modules.
- Violation handling: Pull requests introducing direct procedural storage calls or bypassing command dispatch must be blocked until aligned with architectural standards.
- Exception process: Submit an architectural variance request detailing the technical constraint and proposed alternative storage protocol to the architecture review board.
</enforcement>
