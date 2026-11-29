---
version: 2
name: cross-cutting-developers-inspect-repository-dependency-9a02
description: "@aws-sdk/client-s3 Command-Based Object Storage Client Integration: Developers Inspect Repository Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: 9a026e57-f342-45ec-99a8-72742e9696ef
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

# @aws-sdk/client-s3 Command-Based Object Storage Client Integration: Developers Inspect Repository Dependency Manifest Authoritative

Scope: applies to `components/ui/**`, `ee/features/**`, `ee/stripe/webhooks/**`, `lib/files/**`, `lib/signing/**`.

These rules are ALWAYS ACTIVE for:
- Server-side integration modules performing object storage operations including asset upload, download streaming, copying, listing, and deletion.
- Asynchronous background jobs and document archive generation pipelines interacting with remote object storage repositories.

### Rules

- **R-9A026E57-001** MUST: Developers MUST inspect the repository dependency manifest and authoritative lock artifact to confirm the exact resolved version of the object storage client library and verify that all invoked command classes and client methods exist in the official documentation for that exact resolved version before implementation.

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
