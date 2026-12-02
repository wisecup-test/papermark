---
version: 2
name: 9365cdf5-30dc-4c38-8075-45e16bb5d8cd-adoption-of-aws-sdk-s3-request-presigner-for-delegated-storage-operations-before-implementing-updating-functionality-that-depends
description: "Adoption of @aws-sdk/s3-request-presigner for Delegated Storage Operations: Before Implementing Updating Functionality That Depends"
metadata:
  actual:
    adr_id: 9365cdf5-30dc-4c38-8075-45e16bb5d8cd
    status: accepted
    candidate_group_id: ee8a7cc4-1ce3-41da-8d4d-802cfc908b57
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/files/**
      - pages/api/file/s3/**
---

# Adoption of @aws-sdk/s3-request-presigner for Delegated Storage Operations: Before Implementing Updating Functionality That Depends

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `lib/files/**`
- `pages/api/file/s3/**`

## Context

- File storage operations require handling single-file downloads, bulk archives, and multi-gigabyte uploads across multi-tenant environments.
- Routing high-volume binary payloads directly through server execution environments leads to connection exhaustion, thread blocking, and elevated egress latency.
- Application endpoints require granular control over authorization and tenancy validation while delegating physical transport directly to object storage infrastructure.
- The codebase demonstrates repeated imports and invocations of @aws-sdk/s3-request-presigner alongside @aws-sdk/client-s3 across download routes, multipart upload handlers, and bulk export services.

## Problem Statement

Handling large file uploads and downloads directly through application server runtimes risks CPU saturation, excessive memory consumption, and connection exhaustion. The application requires a secure, scalable mechanism to validate user permissions on the server while offloading high-bandwidth binary data transfers directly to cloud object storage.

## Decision

- **R-9365CDF5-001** MUST: Before implementing or updating functionality that depends on @aws-sdk/s3-request-presigner, developers MUST locate the dependency declaration artifact and determine the resolved library version from the project lock artifact.

## Policy Block

In scope:

- Server-side routes and modules that issue download URLs, initiate file uploads, or handle multipart transfers to object storage.
- Data access operations requiring client access to stored documents, exports, or archives.

Out of scope:

- Internal server-to-server bulk data migrations executed entirely within private network boundaries.
- In-memory file transformations requiring real-time server-side buffer manipulation.

## Rationale

- Direct client-to-storage transfer via presigned URLs removes network transfer bottlenecks and memory overhead from application servers.
- Presigned commands allow the application to enforce strict multi-tenant authorization rules prior to granting time-bounded storage access.
- Dedicated multipart presigning supports resilient upload of large files by allowing clients to transmit individual parts directly to storage.

## Consequences

Positive:

- Offloads binary transfer bandwidth and memory consumption away from application server instances directly to object storage.
- Enables scalable multipart uploads for large files without risk of request timeouts on serverless or containerized runtimes.
- Retains strict server-side authorization and tenancy isolation by gating signed URL generation behind access control checks.

Negative:

- Requires client applications to manage two-phase upload workflows comprising URL request followed by direct binary upload.
- Limits the ability to perform synchronous in-flight file inspection or transformation during upload without auxiliary processing pipelines.
- Requires defensive handling of incomplete multipart uploads to avoid accumulating storage costs.

## Alternatives

- Server-mediated streaming of binary uploads and downloads through application server memory (rejected)
  Rejected because: Streaming files through the application runtime incurs substantial memory consumption, saturates server bandwidth, increases compute costs, and degrades service responsiveness during concurrent transfers.
  When valid: When payload transformations, real-time virus inspection, or synchronous content mutations must occur in-flight prior to persistent storage.
- Client-side storage SDK instantiation with scoped temporary identity credentials (rejected)
  Rejected because: Distributing temporary cloud identity credentials directly to clients introduces expanded credential blast radiuses and complex client credential refresh logic compared to single-operation presigned URLs.
  When valid: When clients require direct, multi-operation interactive filesystem manipulation across multiple storage buckets without intermediary backend coordination.

## Risks

- Unbounded or excessive presigned URL expiration windows could permit unauthorized access if a signed URL is intercepted.
  Mitigation: Enforce strict server-side maximum expiration constraints on all presigned operations.
  Owner: engineering team
- Unfinished or aborted multipart uploads could result in orphaned storage parts accumulating storage costs.
  Mitigation: Implement explicit abort command handling on failure workflows and configure storage bucket lifecycle rules to purge uncompleted multipart uploads.
  Owner: engineering team
- Client-side uploads bypassing server inspection may attempt to store malicious content or invalid file extensions.
  Mitigation: Enforce rigorous metadata validation, content-type restrictions, and path sanitization prior to issuing presigned upload instructions.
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
- Configure presigned GET and POST commands with the minimum time-to-live necessary for client transfer initialization.
- Isolate storage client creation and presigning logic behind dedicated domain service functions rather than embedding raw commands directly in presentation handlers.
- Ensure all multipart upload handlers capture upload failures and dispatch abort commands to clear allocated storage segments.

## Continuation Context

Verify commands:

- Discover and run the project test suite using the project configuration runner to verify that presigned URL generation and storage delegation tests pass.
- Discover and execute the repository static analysis and type checking verification scripts to confirm type compatibility with the resolved library interfaces.
- Discover and execute the security validation linter to verify that expiration parameters and authorization checks are enforced across storage routes.

Accept when:

- Presigned URL generation endpoints verify caller tenancy permissions and return signed URLs without errors.
- Multipart upload initialization, part presigning, and completion contracts satisfy automated integration assertions.
- Storage endpoints reject unauthorized requests prior to generating presigned transfer targets.

## Enforcement

- Verified by: Continuous integration pipeline running automated tests against storage route contracts.
- Verified by: Peer code review verifying that direct binary streaming is avoided in favor of presigned storage operations.
- Violation handling: Pull requests introducing direct file streaming through application endpoints or omitting authorization checks will be blocked during code review.
- Exception process: Exceptions requiring server-mediated streaming for synchronous in-memory transformations must be documented with an architectural exception ticket approved by the engineering team.
