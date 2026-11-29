---
version: 2
name: 5af20d7c-d31d-452c-97b4-e5ad93446ba3-adoption-of-lib-files-bulk-download-presign-module-handlers-that-generate-presigned-download-urls
description: "Adoption of @/lib/files/bulk-download-presign Module: Handlers That Generate Presigned Download Urls"
metadata:
  actual:
    adr_id: 5af20d7c-d31d-452c-97b4-e5ad93446ba3
    status: accepted
    candidate_group_id: 94935c30-a8bc-4254-a3de-c6fbcdac9722
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - pages/api/**
---

# Adoption of @/lib/files/bulk-download-presign Module: Handlers That Generate Presigned Download Urls

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pages/api/**`

## Context

- File download and dataroom export endpoints require generating secure, short-lived presigned URLs for single files and multi-part archive streams.
- Directly implementing cloud storage URL signing within individual endpoint handlers introduces duplication, divergent expiration lifetimes, and inconsistent credential scopes.
- Multiple API endpoints across team dataroom downloads and public link downloads delegate presigned URL creation to the internal shared module @/lib/files/bulk-download-presign.

## Problem Statement

Decentralized generation of presigned URLs across disparate download endpoints risks inconsistent authorization checks, drifting URL expiration windows, and duplicated storage client interactions. The system requires a unified internal module to standardize presigned URL generation for multi-part archives and file downloads across all download endpoints.

## Decision

- **R-5AF20D7C-001** MUST: All API handlers that generate presigned download URLs for files or dataroom export archives MUST route generation requests through the internal @/lib/files/bulk-download-presign module rather than invoking storage SDKs directly.

## Policy Block

In scope:

- API route handlers responsible for single-file downloads, multi-part archive generation, or dataroom export retrieval.
- Shared utilities and background job handlers orchestrating bulk file download preparation.

Out of scope:

- Direct file upload and ingestion endpoints that use separate storage submission workflows.
- Static asset delivery managed entirely by upstream content delivery networks.

## Rationale

- The codebase establishes repeated use of @/lib/files/bulk-download-presign across both team dataroom downloads and link download routes, showing consistent centralization of presigning logic.
- Centralizing presigned URL generation into a single internal module ensures uniform expiration durations and access boundaries across all download workflows.
- Decoupling API route handlers from underlying storage provider mechanics prevents storage SDK leakage and simplifies test mocking across endpoint test suites.

## Consequences

Positive:

- Single point of control for storage access credentials, signature algorithms, and link time-to-live policies.
- Elimination of duplicated signing implementations across authenticated team routes and unauthenticated link routes.
- Clear architectural separation between request authentication, permission validation, and storage presigning mechanisms.

Negative:

- Any defect, signature mismatch, or latency regression in @/lib/files/bulk-download-presign impacts all download routes simultaneously.
- Requires API routes to conform to the shared parameter schemas of the bulk download presign module even for specialized edge cases.

## Alternatives

- Inlining storage presigning logic directly within each endpoint handler (rejected)
  Rejected because: Duplicating storage client calls across handlers leads to inconsistent expiration policies and scattered maintenance overhead.
  When valid: Valid only in standalone single-purpose prototypes with no recurring download requirements.
- Proxying all file streams directly through the API server instead of using presigned URLs (rejected)
  Rejected because: Streaming large multi-part archives through server processes consumes excessive server memory and saturates network bandwidth.
  When valid: Valid when files are small, strictly dynamic, and cannot be exposed via external storage URLs.

## Risks

- Failure to refresh expired presigned URLs during long-running multi-part downloads causes broken user downloads.
  Mitigation: Design the shared presigning module and endpoint callers to generate fresh presigned URLs on demand per chunk or part index.
  Owner: engineering team
- Inconsistent permission validation prior to invoking the presign module could leak unauthorized download URLs.
  Mitigation: Enforce session and ownership authorization at the API route layer before delegating to the presign module.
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
- Import @/lib/files/bulk-download-presign across all download handlers to generate presigned URLs rather than instantiating raw storage clients.
- Ensure error handling wraps presign generation calls and reports descriptive failures to telemetry and endpoint responses.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite covering file download routes and presigning modules.
- Discover the project static analysis and linting scripts to verify import compliance and rule adherence across API routes.

Accept when:

- All API routes handling file and dataroom downloads successfully resolve presigned URLs via @/lib/files/bulk-download-presign without direct storage provider calls.
- All route and unit tests validating presigned URL generation and multi-part download retrieval pass without errors.

## Enforcement

- Verified by: Continuous integration test suites and static analysis checks.
- Verified by: Peer code review on all pull requests modifying download endpoints or storage interactions.
- Violation handling: Pull requests containing inline presigned URL generation or bypassing the shared module will be blocked.
- Violation handling: Non-compliant code must be refactored to consume the centralized module before merging.
- Exception process: Exceptions require documented architectural justification and written approval from the engineering team.
