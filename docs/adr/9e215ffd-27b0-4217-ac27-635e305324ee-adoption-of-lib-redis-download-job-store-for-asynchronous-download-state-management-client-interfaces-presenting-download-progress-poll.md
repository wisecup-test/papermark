---
version: 2
name: 9e215ffd-27b0-4217-ac27-635e305324ee-adoption-of-lib-redis-download-job-store-for-asynchronous-download-state-management-client-interfaces-presenting-download-progress-poll
description: "Adoption of @/lib/redis-download-job-store for Asynchronous Download State Management: Client Interfaces Presenting Download Progress Poll"
metadata:
  actual:
    adr_id: 9e215ffd-27b0-4217-ac27-635e305324ee
    status: accepted
    candidate_group_id: e7930c4c-ecc2-41a3-8358-337794c05356
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/datarooms/**
      - pages/api/links/download/**
---

# Adoption of @/lib/redis-download-job-store for Asynchronous Download State Management: Client Interfaces Presenting Download Progress Poll

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `components/datarooms/**`
- `pages/api/links/download/**`

## Context

- Bulk and folder file export operations are asynchronous processes that exceed standard single-request execution lifecycles.
- Asynchronous file packaging requires durable intermediate state tracking across job submission, progress reporting, and final artifact retrieval.
- Client download dialogs require decoupled status polling to reflect live progress without maintaining persistent synchronous socket connections.
- Multiple download endpoints and presentation components share job status, artifact metadata, and lifecycle coordination.

## Problem Statement

Long-running bulk and folder download operations cannot be managed reliably within stateless HTTP request handlers without a centralized state persistence store, causing dropped state on handler termination, inability to track multi-part archive preparation, and lack of coordinated status polling between backend dispatchers and user interface progress indicators.

## Decision

- **R-9E215FFD-001** SHOULD: Client interfaces presenting download progress SHOULD poll job status endpoints utilizing identifier references returned by the initial job creation flow rather than issuing direct datastore queries.

## Policy Block

In scope:

- Asynchronous file export, bulk download generation, and folder packaging workflows.
- Client progress monitoring components interacting with background download jobs.

Out of scope:

- Synchronous single-file direct download streams that complete within a single request-response cycle.
- Static asset distribution served directly from content delivery networks.

Exceptions:

- **EXC-20-001** Download payloads fall below single-request streaming thresholds and require no asynchronous archive staging.
  Approval: Architectural review sign-off
  Documentation: Record exception justification in download route documentation.

## Rationale

- The pattern centralizes job lifecycle management within @/lib/redis-download-job-store across both backend generation endpoints and client-side progress components, ensuring consistent state transitions.
- Centralizing download job persistence isolates transient job state from relational database tables while allowing rapid, non-blocking polling and multi-part batch indexing.
- Decoupling job orchestration from HTTP handler lifecycles prevents job state loss during handler restarts or serverless execution timeouts.

## Consequences

Positive:

- Guarantees reliable status synchronization across distributed server endpoints and interactive client progress presentation components.
- Reduces operational load on primary relational database storage by delegating ephemeral job state and polling queries to a dedicated store.
- Enables multi-part archive generation and resumption tracking through centralized job partition indexing.

Negative:

- Introduces an operational dependency on external store availability for all bulk download workflows.
- Requires active expiration and garbage collection mechanisms to avoid unbounded memory consumption from abandoned download jobs.

## Alternatives

- Relational database polling table for download job tracking (rejected)
  Rejected because: High-frequency polling against relational database tables introduces write amplification and contention on persistent transactional storage for transient status data.
  When valid: When download volumes are exceptionally low and an external memory-backed store is unavailable.
- In-memory process state storage within individual server instances (rejected)
  Rejected because: Stateless server instances and serverless execution environments do not guarantee process persistence, causing lost job states and broken polling upon instance cycling.
  When valid: Only in single-instance monolithic server deployments with no horizontal scaling.

## Risks

- Store unavailability disrupts job initialization and status reporting for bulk downloads.
  Mitigation: Configure health checks, automatic connection retries, and explicit user-facing error indicators when the job store connection fails.
  Owner: engineering team
- Store memory growth from uncollected or orphaned download records.
  Mitigation: Enforce strict key expiration TTLs on all job records created within the store.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure job records persisted by @/lib/redis-download-job-store include standardized lifecycle attributes covering pending, processing, completed, and failed states.
- Apply consistent expiration TTL policies upon job initialization so that finished or orphaned download artifacts are pruned automatically from the store.

## Continuation Context

Verify commands:

- Discover the project verification runner from the repository configuration and execute the static analysis suite against modules importing @/lib/redis-download-job-store.
- Discover the repository test runner from the workspace manifest and execute the test suite covering download job state persistence and retrieval.

Accept when:

- Static analysis validates that all asynchronous download endpoints and progress presentation components interface with download state through @/lib/redis-download-job-store.
- Automated test suites for bulk and folder download flows pass cleanly with verified state transitions and error handling.

## Enforcement

- Verified by: Continuous integration automated linting and static analysis checks.
- Verified by: Pull request peer code review for download endpoints and UI components.
- Violation handling: Reject code contributions that implement custom or unshared job tracking mechanisms outside @/lib/redis-download-job-store.
- Violation handling: Flag unmanaged polling implementations during review for remediation.
- Exception process: Submit an architectural review request outlining why synchronous streaming or alternative persistence is required.
- Exception process: Obtain explicit sign-off from the technical lead prior to merging alternative download coordination patterns.
