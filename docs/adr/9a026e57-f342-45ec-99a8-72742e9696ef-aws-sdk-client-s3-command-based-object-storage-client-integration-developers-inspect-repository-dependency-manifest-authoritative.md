---
version: 2
name: 9a026e57-f342-45ec-99a8-72742e9696ef-aws-sdk-client-s3-command-based-object-storage-client-integration-developers-inspect-repository-dependency-manifest-authoritative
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `components/ui/**`
- `ee/features/**`
- `ee/stripe/webhooks/**`
- `lib/files/**`
- `lib/signing/**`

## Context

- Server-side workflows require reliable, consistent integration with object storage systems to perform upload, retrieval, mirroring, and deletion operations.
- Heterogeneous file management routines across document processing and archiving pipelines require a standardized command dispatch mechanism to avoid ad-hoc request configurations.
- Decoupling request parameter construction from client dispatch execution simplifies error handling and stream pipeline management across integration boundaries.

## Problem Statement

Direct, uncoordinated integration with object storage systems across varied backend modules can lead to inconsistent error handling, fragmented connection management, and tightly coupled transfer operations. A standardized pattern is required to govern how storage requests are structured, dispatched, and monitored across all server integration boundaries.

## Decision

- **R-9A026E57-001** MUST: Developers MUST inspect the repository dependency manifest and authoritative lock artifact to confirm the exact resolved version of the object storage client library and verify that all invoked command classes and client methods exist in the official documentation for that exact resolved version before implementation.

## Policy Block

In scope:

- Server-side integration modules performing object storage operations including asset upload, download streaming, copying, listing, and deletion.
- Asynchronous background jobs and document archive generation pipelines interacting with remote object storage repositories.

Out of scope:

- Client-side browser applications communicating directly with public HTTP application endpoints.
- Relational database access and transactional data persistence managed by the primary data access layer.

Exceptions:

- **EX-27-001** A storage integration target requires an external direct-upload signed URL flow that bypasses intermediate server-side command execution.
  Approval: Architecture review board and integration lead
  Documentation: Document the signed URL generation pattern, timeout settings, and client-side error handling in the integration specification.

## Rationale

- Adopting a command-based client architecture standardizes integration boundaries by isolating each storage operation into a typed, immutable request model executed through a unified dispatch method.
- Encapsulating object operations into distinct command structures provides predictable error boundaries and allows integration modules to compose progress tracking, middleware, and stream piping consistently.
- Centralizing storage dispatch through client command execution decouples high-level service routines from vendor-specific transport mechanics.

## Consequences

Positive:

- Establishes a uniform integration boundary across disparate file processing, document mirroring, and background archiving workflows.
- Improves testability and maintainability by isolating storage operations into typed, immutable command models.
- Enables consistent request interception, progress tracking, and stream error handling across storage operations.

Negative:

- Requires explicit command object instantiation and parameter encapsulation for even trivial storage queries.
- Mandates disciplined stream error listening and abort cleanup across multi-part and streaming transfer operations.

## Alternatives

- Monolithic Multi-Method Object Storage Client (rejected)
  Rejected because: Monolithic client structures tightly couple all storage operations into a single interface, preventing modular boundary decoupling and complicating unified dispatch middleware.
  When valid: Small prototype applications or single-script utilities where architectural consistency and boundary decoupling are not required.
- Direct HTTP REST Storage Gateway Calls (rejected)
  Rejected because: Manually signing HTTP requests and managing raw multipart chunking introduces excessive maintenance overhead and increases protocol security failure risks.
  When valid: Constrained runtime environments where native object storage client libraries cannot be executed.

## Risks

- Uncaught stream errors or unhandled abort events during large transfer operations can lead to memory leaks or orphaned storage parts.
  Mitigation: Attach explicit stream failure listeners and ensure abort signals propagate to multipart transfer handlers to cleanly terminate orphaned resources.
  Owner: Backend Integration Team
- Discrepancies between declared dependency version ranges and resolved lockfile releases can cause runtime failures due to evolving command signatures.
  Mitigation: Enforce strict dependency lockfile auditing and automated type checking in continuous integration workflows.
  Owner: Platform Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Instantiate storage clients as shared, centrally configured service singletons to allow connection pooling across multiple command dispatches.
- Encapsulate command dispatch calls in contextual error handlers that differentiate transient network transport faults from missing object responses.

## Continuation Context

Verify commands:

- Discover and run the project static type checker across integration boundary modules to confirm command signatures conform to the resolved library interfaces.
- Discover and run the project automated integration test suite covering file upload, copy, and deletion workflows against mock or configured storage endpoints.

Accept when:

- All object storage operations instantiate dedicated command objects and execute via the client send interface with zero type check errors.
- Automated integration test suites covering file lifecycle events pass completely without unhandled promise rejections or stream leaks.

## Enforcement

- Verified by: Automated static type checking and lint verification in the continuous integration pipeline.
- Verified by: Peer code review verification for any new or modified storage integration modules.
- Violation handling: Pull requests introducing direct procedural storage calls or bypassing command dispatch must be blocked until aligned with architectural standards.
- Exception process: Submit an architectural variance request detailing the technical constraint and proposed alternative storage protocol to the architecture review board.
