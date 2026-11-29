---
version: 2
name: 07f44988-d2ca-4042-9d6d-75a30b8b0624-tus-js-client-resumable-upload-integration-client-implementations-capture-upload-failure-events
description: "tus-js-client Resumable Upload Integration: Client Implementations Capture Upload Failure Events"
metadata:
  actual:
    adr_id: 07f44988-d2ca-4042-9d6d-75a30b8b0624
    status: accepted
    candidate_group_id: 8dd60a20-82ed-4a35-a07e-380cd783bc70
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/ai-elements/**
      - lib/files/**
---

# tus-js-client Resumable Upload Integration: Client Implementations Capture Upload Failure Events

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `components/ai-elements/**`
- `lib/files/**`

## Context

- Client-side file transfer workflows require reliable delivery of large binary payloads across variable network conditions.
- Static analysis reveals repeated adoption of tus-js-client with explicit lifecycle start invocations and retry logging across file transfer modules.
- Resumable chunked upload protocols prevent data loss and avoid restarting entire transfer operations following transient disconnections.

## Problem Statement

Unreliable network connections during client-side file uploads can cause incomplete transfers, data corruption, and poor user experience when systems rely on unchunked or non-resumable upload mechanisms. A standardized resumable upload client integration is required to coordinate chunked transfers, handle retries, and support transfer resumption.

## Decision

- **R-07F44988-001** MUST: Client implementations MUST capture upload failure events, log retry attempt counts, and manage retry operations through client event hooks rather than silent suppression.

## Policy Block

In scope:

- Client-side modules initiating file transfers to remote ingestion endpoints.
- Components and utilities requiring resumable upload session management and network interruption recovery.

Out of scope:

- Standard non-resumable form submissions handled by native browser form actions.
- Server-to-server bulk file transfer mechanisms operating outside client runtime boundaries.

Exceptions:

- **EXC-39-001** Direct single-part upload transfers are required for ephemeral lightweight payloads under designated size thresholds where resume capabilities provide negligible benefit.
  Approval: Architecture Review Board
  Documentation: Document exception in the module header detailing payload constraints and non-resumable justification.

## Rationale

- The codebase demonstrates consistent adoption of tus-js-client across file transfer modules to coordinate resumable uploads with explicit lifecycle starts.
- Standardizing on tus-js-client ensures reliable protocol-level recovery from network dropouts through structured retry attempts and session lookup.
- Explicit invocation of upload.start() alongside structured error logging provides predictable transfer state observability across application and viewer flows.

## Consequences

Positive:

- Standardized resumable upload protocol handling prevents data corruption and eliminates full re-upload penalties on dropped connections.
- Structured retry tracking and error logging improve client-side observability during transfer failures.
- Metadata lookup enables resumption of interrupted upload sessions across distinct viewer interactions.

Negative:

- Introduces client-side bundle dependency overhead associated with the protocol client library.
- Requires backend ingestion endpoints to adhere strictly to resumable upload protocol specifications.
- Increases asynchronous state coordination complexity compared to single-request form uploads.

## Alternatives

- Native single-request fetch upload using multipart form data (rejected)
  Rejected because: Standard single-request transfers lack protocol-level chunking, pause, and resume capabilities, causing large uploads to fail completely upon transient network drops.
  When valid: Valid only for small payload transfers where network interruption risk is negligible and protocol overhead is unwarranted.
- Custom chunking protocol built on native browser fetch streams (rejected)
  Rejected because: Bespoke chunking algorithms introduce maintenance overhead, edge-case failure modes, and proprietary server contract requirements.
  When valid: Valid when connecting to legacy storage APIs that do not support standard resumable upload protocols.

## Risks

- Mismatched protocol versions between client and server endpoints can cause unexpected upload termination.
  Mitigation: Verify locked dependency specifications against backend API protocol compatibility guidelines before deployment.
  Owner: engineering team
- Unbounded retry loops on fatal transfer errors can degrade client performance and exhaust network resources.
  Mitigation: Enforce strict backoff limits and terminate retry cycles upon receiving non-retriable error status codes.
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
- Configure client upload instances with endpoint configurations derived from project environment variables rather than hardcoded URLs.
- Attach error and progress callback listeners to the client instance prior to invoking upload.start() to ensure full event lifecycle capture.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting verification scripts to validate client upload call patterns.
- Discover and execute the project automated test suite covering upload integration and file transfer flows.

Accept when:

- Static analysis confirms that file upload routines instantiate tus-js-client and initiate transfers through its standard lifecycle execution methods.
- Automated tests verify that upload retry handlers and session metadata queries execute without unhandled rejections during simulated interruptions.

## Enforcement

- Verified by: Automated static analysis checks in continuous integration pipelines
- Verified by: Peer code review verification of file upload interfaces and client lifecycle hooks
- Violation handling: Pull requests introducing non-standard upload clients or omitting retry handling are blocked from merging.
- Violation handling: Flagged non-compliant upload routines require refactoring to comply with the standard client interface.
- Exception process: Submit an architectural review request outlining technical constraints that preclude resumable client protocol adoption.
- Exception process: Obtain formal approval from the technical lead and record the exception justification within the module documentation.
