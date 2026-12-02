---
version: 2
name: cross-cutting-storage-integration-callers-not-construc-da22
description: "@aws-sdk/client-s3 Command-Based Object Storage Client Integration: Storage Integration Callers Not Construct Multiple"
metadata:
  actual:
    adr_id: da224fac-4e3b-4b37-848a-089d80dffc63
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

# @aws-sdk/client-s3 Command-Based Object Storage Client Integration: Storage Integration Callers Not Construct Multiple

Scope: applies to `components/ui/**`, `ee/features/**`, `ee/stripe/webhooks/**`, `lib/files/**`, `lib/signing/**`.

These rules are ALWAYS ACTIVE for:
- Server-side integration modules performing object storage operations including asset upload, download streaming, copying, listing, and deletion.
- Asynchronous background jobs and document archive generation pipelines interacting with remote object storage repositories.

### Rules

- **R-DA224FAC-001** MUST_NOT: Storage integration callers MUST NOT construct multiple unshared storage client instances with distinct configurations across individual request handlers when a shared, centrally configured client instance is available.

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
