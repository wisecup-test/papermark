---
version: 2
name: 38cb1056-fc5f-496a-b235-0383481e0e85-aws-sdk-lib-storage-stream-transform-middleware-for-multipart-uploads-system-route-streaming-archive-payloads-through
description: "@aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: System Route Streaming Archive Payloads Through"
metadata:
  actual:
    adr_id: 38cb1056-fc5f-496a-b235-0383481e0e85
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

# @aws-sdk/lib-storage Stream Transform Middleware for Multipart Uploads: System Route Streaming Archive Payloads Through

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/dataroom-freeze/lib/trigger/**`
- `lib/i18n/**`

## Context

- Background export operations generate large archive payloads that require streaming to object storage alongside concurrent cryptographic integrity verification.
- In-memory buffering of large archive payloads creates excessive memory pressure and risks runtime exhaustion during concurrent jobs.
- Analysis of middleware patterns across the codebase identifies isolated stream transform taps in background storage pipelines alongside unrelated internationalization middleware registrations in viewer services.
- The absence of a shared cross-cutting middleware framework indicates that stream transformation is currently an isolated pipeline pattern rather than a unified architectural standard.

## Problem Statement

Generating and uploading multi-part data room archives requires generating verification digests without buffering entire archives in application memory. Without an in-stream transform middleware pattern, computing checksums requires either holding large byte buffers in memory or performing expensive secondary reads against object storage after upload completion, degrading task throughput and increasing operational costs.

## Decision

- **R-38CB1056-001** MUST: The system MUST route streaming archive payloads through pass-through transform stream middleware to compute cryptographic checksums concurrently during @aws-sdk/lib-storage multipart transfer pipelines without materializing uncompressed archives in memory.

## Policy Block

In scope:

- Background task pipelines streaming generated archive bundles to remote object storage using multipart uploads.
- Storage workflows requiring concurrent cryptographic hashing during stream transfer.

Out of scope:

- Simple direct-to-storage file uploads where object sizes are small and hashes can be derived beforehand.
- UI rendering or internationalization middleware layers that operate outside binary stream pipelines.

Exceptions:

- **EXC-24-001** Storage providers provide native server-side checksum calculation matching the required verification algorithm.
  Approval: Architecture review board and storage infrastructure lead.
  Documentation: Document provider checksum capabilities and verification audit requirements in the pipeline design specification.

## Rationale

- Passing chunks through inline transform stream middleware computes archive verification hashes in a single pass during remote transfer, eliminating duplicate storage read operations.
- Direct stream piping avoids allocating heap memory proportional to archive size, preventing out-of-memory crashes during large data room exports.
- Coordinating error handling across the archiver, transform tap, and upload instance ensures orphaned multipart upload parts on object storage are aborted upon failure.

## Consequences

Positive:

- Constant memory footprint during multi-gigabyte archive generation and upload.
- Reduced total processing duration by computing cryptographic integrity digests concurrently during stream transfer.
- Immediate abort and cleanup of partial remote multipart uploads when stream errors occur.

Negative:

- Coupled failure domains where an error in hashing logic or stream piping halts the entire upload pipeline.
- Increased debugging complexity when diagnosing stream backpressure stalls or aborted transfers across asynchronous boundaries.
- Elevated CPU consumption during concurrent archiving tasks due to simultaneous compression, hashing, and transfer.

## Alternatives

- Post-upload remote object streaming for digest verification (rejected)
  Rejected because: Requires re-reading the entire uploaded archive from remote object storage over the network, doubling bandwidth consumption and significantly increasing total task latency.
  When valid: Valid when verification digests are optional or computed asynchronously by secondary audit worker services.
- Local disk spooling of archives prior to upload (rejected)
  Rejected because: Exhausts container ephemeral storage in serverless and containerized background task environments when processing multiple large concurrent archives.
  When valid: Valid in dedicated worker instances with persistent local high-throughput SSD volumes.

## Risks

- Failure to catch and propagate stream errors may leave uncompleted multipart uploads accumulating storage costs.
  Mitigation: Attach error listeners to all stream components and explicitly invoke abort on the upload instance within error handlers, supplemented by object storage lifecycle abort rules.
  Owner: Platform Engineering
- Slow hashing or stream backpressure might throttle upload throughput or cause remote upload connection timeouts.
  Mitigation: Profile stream buffer chunk sizes and ensure hash computation algorithms execute non-blocking chunk updates.
  Owner: Backend Engineering

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct transform streams as pass-through taps by defining the transform callback to update the hash state before passing the unmodified chunk to the callback.
- Ensure abort signals are wired bidirectionally between the background task cancellation context and the upload controller instance.

## Continuation Context

Verify commands:

- Discover the repository script configuration to identify and run the test suite covering background storage pipelines.
- Discover and run the project static analysis and linting suites to ensure stream error handling and unhandled promise rejections are verified.

Accept when:

- Unit and integration tests for storage archive pipelines execute successfully with cryptographic hash outputs matching stream content.
- Stream error injection tests demonstrate that multipart upload abort procedures trigger immediately upon transform stream failure.

## Enforcement

- Verified by: Automated continuous integration test suites validating storage transfer pipelines.
- Verified by: Peer code review verifying stream error handling, upload abort invocations, and memory efficiency.
- Violation handling: Pull requests lacking stream error propagation or in-flight hash verification are blocked during code review.
- Violation handling: Pipelines buffering entire archives in application memory must be refactored to streaming patterns.
- Exception process: Submit an architectural exception request detailing memory constraints, storage provider alternatives, and approval from the platform lead.
