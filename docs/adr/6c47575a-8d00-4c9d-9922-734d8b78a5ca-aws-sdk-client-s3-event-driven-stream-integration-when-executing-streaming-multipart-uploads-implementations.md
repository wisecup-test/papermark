---
version: 2
name: 6c47575a-8d00-4c9d-9922-734d8b78a5ca-aws-sdk-client-s3-event-driven-stream-integration-when-executing-streaming-multipart-uploads-implementations
description: "@aws-sdk/client-s3 Event-Driven Stream Integration: When Executing Streaming Multipart Uploads Implementations"
metadata:
  actual:
    adr_id: 6c47575a-8d00-4c9d-9922-734d8b78a5ca
    status: accepted
    candidate_group_id: e8ffef42-5f70-4cb9-ac79-fb396fef96ae
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/ui/**
      - ee/features/dataroom-freeze/lib/trigger/**
      - lib/files/**
---

# @aws-sdk/client-s3 Event-Driven Stream Integration: When Executing Streaming Multipart Uploads Implementations

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `components/ui/**`
- `ee/features/dataroom-freeze/lib/trigger/**`
- `lib/files/**`

## Context

- Storage integration operations frequently transfer large multi-file archives and documents to and from cloud object storage.
- Buffering bulk files entirely in server process memory risks memory exhaustion and performance degradation under concurrent user workloads.
- Integration boundaries with external cloud storage services require observable progress tracking and deterministic abort mechanisms when network or transformation failures occur.

## Problem Statement

Handling high-volume file transfers and archive generations requires processing binary data without exhausting server memory or leaking orphaned cloud resources. Without explicit event-driven stream management and coordinated error handling, failures during transfer can leave unhandled stream errors, dangling multipart uploads, and incomplete client responses.

## Decision

- **R-6C47575A-001** MUST: When executing streaming multipart uploads, implementations MUST attach error handlers to both source streams and upload controllers, and MUST trigger upload abort operations upon stream failure to avoid orphaned storage parts.

## Policy Block

In scope:

- Storage integration boundaries executing binary object downloads and uploads with cloud object storage.
- Background workers and file processing services managing streamed file transformations and archives.

Out of scope:

- Client-side user interface event bindings and browser animation interactions.
- Small metadata persistence operations that do not involve data streaming.

## Rationale

- Event-driven stream pipelines enable bounded memory consumption by processing data in chunks rather than buffering entire payloads.
- Binding error and progress listeners to upload and download streams ensures prompt resource cleanup and accurate operational visibility during network interruptions.
- Decoupling stream initialization from pipeline construction allows lazy resource allocation until downstream consumers are ready.

## Consequences

Positive:

- Guarantees bounded memory consumption during large file archiving and transfer operations.
- Ensures prompt abort and cleanup of orphaned cloud storage multipart uploads upon pipeline failures.
- Provides non-blocking, observable progress tracking during long-running data transfers.

Negative:

- Increases code complexity by requiring manual lifecycle coordination across asynchronous event handlers.
- Requires careful guardrails to ensure every stream node registers an error handler to prevent runtime process termination.

## Alternatives

- In-Memory Buffer Aggregation (rejected)
  Rejected because: Buffering entire file payloads in memory triggers heap exhaustion and limits concurrent transfer scalability.
  When valid: Acceptable only for small fixed-size metadata documents under a few kilobytes.
- Polling-Based Status Coordination (rejected)
  Rejected because: Lacks granular stream backpressure coordination and cannot synchronously trigger multipart abort actions upon upstream pipeline failures.
  When valid: Acceptable for simple synchronous RPC operations with minimal payload overhead.

## Risks

- Dangling multipart upload allocations in cloud storage if abort signals fail to trigger during process termination.
  Mitigation: Enforce cloud storage lifecycle rules to automatically abort uncompleted multipart uploads after a defined retention window.
  Owner: Platform Engineering
- Unhandled stream error events causing runtime process crashes if error listeners are omitted on intermediate transforms.
  Mitigation: Mandate error listener attachment on every stream node in pipelines via shared stream utility wrappers.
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
- Implement multipart upload managers with explicit progress event callbacks to provide observable upload metrics without interrupting the byte stream.
- Ensure all transform streams and pipeline stages cleanly close downstream sinks and abort pending cloud storage operations when an error event fires.

## Continuation Context

Verify commands:

- Discover the project test runner configuration from the repository manifest and execute integration tests targeting storage stream handlers.
- Discover the static analysis validation scripts declared in project configuration and run type checking across all storage integration modules.

Accept when:

- All streaming integration tests pass under simulated failure conditions confirming prompt error propagation and upload cancellation.
- Static type analysis confirms zero errors across storage stream event registrations and SDK client invocations.

## Enforcement

- Verified by: Automated continuous integration pipeline executing unit and integration test suites on pull requests.
- Verified by: Peer code review verifying stream error handling and resource cleanup across storage integration boundaries.
- Violation handling: Pull requests lacking stream error propagation or abort handling will be blocked from merging.
- Violation handling: Static analysis or test suite failures in storage modules will reject the automated build.
- Exception process: Deviations require an architectural review exception approved by the platform engineering lead and recorded in the repository issue tracker.
