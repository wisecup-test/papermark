---
version: 2
name: c685591f-eb58-4278-8564-1f12edf417f4-aws-sdk-lib-storage-for-multipart-stream-uploads-register-event-listener-httpuploadprogress-when-asynchronous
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

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/dataroom-freeze/lib/trigger/**`
- `lib/files/**`

## Context

- Server-side data processing involves streaming files of varying and potentially unbounded sizes, including dynamic archive creation and file persistence.
- Buffering entire binary payloads in server runtime memory introduces severe memory pressure and risks out-of-memory crashes under concurrent loads.
- Direct single-request object storage commands fail or degrade when handling streaming inputs without pre-calculated payload sizes or when payloads exceed single-request thresholds.
- Failed multipart uploads to cloud object storage leave orphaned chunks that incur continuous storage costs unless explicitly aborted upon pipeline error.

## Problem Statement

Streaming file uploads and large dynamic archive generation require resilient transport to cloud object storage without excessive runtime memory consumption. Without a standardized multipart streaming abstraction, individual server endpoints risk buffering large buffers in memory, mismanaging chunk boundaries, failing to report upload progression, and abandoning incomplete multipart upload parts upon network or transform failures.

## Decision

- **R-C685591F-001** SHOULD: SHOULD register an event listener on httpUploadProgress when asynchronous operations or user interfaces require real-time byte transfer monitoring.

## Policy Block

In scope:

- Server-side services and background workers handling stream-based file ingestion, document archiving, and dynamic file uploads to object storage.

Out of scope:

- Client-side direct browser uploads utilizing pre-signed URLs or single-part metadata-only storage operations.

Exceptions:

- **EXC-20-001** Direct single-part client-side uploads are coordinated through pre-signed storage URLs without passing payloads through server runtime memory.
  Approval: Storage Architecture Review
  Documentation: Must document pre-signed URL workflow and payload size limit enforcement in architectural specification.

## Rationale

- The @aws-sdk/lib-storage module encapsulates multi-part chunking, concurrent part uploading, and stream backpressure handling into a unified upload interface.
- Automatic chunk segmentation eliminates the risk of exceeding single-request storage limits while maintaining minimal server heap allocation.
- Built-in abort handles enable deterministic resource cleanup on upstream stream or transformation errors, preventing stranded storage parts.
- Standardized progress event emission via httpUploadProgress allows consistent metadata tracking and observability across background archive tasks.

## Consequences

Positive:

- Eliminates unbounded server memory consumption by streaming payloads directly through multipart chunk pipelines.
- Prevents orphaned object storage chunks through explicit invocation of abort handling on stream pipeline errors.
- Standardizes progress tracking across batch jobs and server file endpoints using consistent progress event hooks.
- Simplifies client-side storage coordination by abstracting multipart concurrency and chunk size thresholds.

Negative:

- Introduces an additional module dependency within the cloud storage SDK surface.
- Requires strict error handling wiring across stream transforms to ensure abort signals are triggered reliably.
- Creates operational complexity in monitoring multipart upload thresholds and part lifetime policies in target buckets.

## Alternatives

- Standard S3 PutObject Command with In-Memory Buffers (rejected)
  Rejected because: Requires pre-allocating the entire file payload in memory, leading to out-of-memory failures on large or concurrent file transfers.
  When valid: Valid only for trivial metadata files or small payloads with strictly bounded sizes below standard buffer limits.
- Custom Manual Multipart Upload Orchestration (rejected)
  Rejected because: Requires extensive boilerplate for chunk slicing, part completion tracking, retry logic, and abort lifecycle management.
  When valid: Valid only when non-standard cloud storage APIs without SDK support are targeted.

## Risks

- Failure to call upload abort during unhandled stream errors leaving unfinished multipart parts accumulating storage costs.
  Mitigation: Enforce automated error wrapping on stream transforms and configure bucket lifecycle policies to automatically abort incomplete multipart uploads after a defined retention period.
  Owner: Platform Engineering
- Mismatched stream backpressure causing slow consumer pauses or transform stream backlogging.
  Mitigation: Verify stream pipe chaining and configure appropriate queue sizing and concurrency options in the upload parameters.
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
- Construct the upload manager using the target object storage client and input stream, configuring part size and queue size based on environmental memory constraints.
- Always wrap stream pipeline stages and archiver instances with error listeners that invoke upload abort with catch handlers to suppress secondary rejection warnings.
- Utilize the progress event handler to extract loaded byte counters for progression updates and telemetry.

## Continuation Context

Verify commands:

- Discover the project verification script from the repository manifest and execute static analysis checks on storage pipeline modules.
- Execute the test suite discovered from repository configuration to validate multipart upload abort and stream handling workflows.

Accept when:

- All server-side streaming uploads use the dedicated storage upload manager without in-memory payload buffering.
- Stream error events reliably trigger the upload abort sequence without unhandled promise rejections.
- Static analysis and test assertions pass across all modules handling file persistence and archive generation.

## Enforcement

- Verified by: Automated static analysis and lint rules forbidding direct unbuffered payload ingestion for large files in storage paths.
- Verified by: Pull request review verifying proper stream error listener binding and upload abort invocation.
- Verified by: Integration tests verifying multipart upload progression and cancellation flows.
- Violation handling: Pull requests omitting abort handling or buffering dynamic stream payloads in memory are blocked pending remediation.
- Violation handling: Code reviews require migration of manual multipart handling or unbuffered put calls to the approved upload manager.
- Exception process: Exceptions for unique low-level protocol drivers must be submitted with performance justification and approved by the Architecture Review Board.
