---
version: 2
name: 7410c882-2fce-4dc6-83d2-84385a0ae766-adoption-of-vercel-blob-for-application-object-storage-consumer-discover-project-dependency-manifest-lock
description: "Adoption of @vercel/blob for Application Object Storage: Consumer Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7410c882-2fce-4dc6-83d2-84385a0ae766
    status: accepted
    candidate_group_id: 69c721a4-dc44-4789-abab-eb304fcdfed1
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/files/**
      - lib/trigger/**
      - pages/api/**
---

# Adoption of @vercel/blob for Application Object Storage: Consumer Discover Project Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `lib/files/**`
- `lib/trigger/**`
- `pages/api/**`

## Context

- Application endpoints and background workflows generate and ingest binary assets, including export spreadsheets, webhook payloads, and visual branding assets.
- Serverless and distributed task runners operate with ephemeral filesystems incapable of providing persistent shared storage across instances.
- Multiple service boundaries require a standardized client library to handle binary uploads, public download URLs, and lifecycle cleanup.

## Problem Statement

Distributed serverless execution environments and background processing workers require a reliable, centralized mechanism to persist binary artifacts such as generated CSV exports, branding assets, and webhook uploads without relying on local ephemeral disk storage.

## Decision

- **R-7410C882-001** MUST: The consumer MUST discover the project dependency manifest and lock artifact to resolve the exact locked version of @vercel/blob before implementing storage operations.

## Policy Block

In scope:

- All server routes, background workers, and service handlers persisting or serving binary assets, exports, or media files.

Out of scope:

- Client-side browser code that does not interact directly with blob storage persistence operations.
- Ephemeral in-memory stream transformations that do not persist data across execution contexts.

## Rationale

- Evidence confirms consistent utilization of @vercel/blob across background export tasks, webhook ingestion endpoints, and file management utilities for object persistence.
- Adopting a managed blob storage client eliminates the need to manage persistent disk storage across serverless runtime instances.
- Built-in support for access tiers, automatic collision protection, and direct retrieval URLs standardizes binary asset lifecycle handling across modules.

## Consequences

Positive:

- Decouples binary payload persistence from ephemeral serverless and background worker execution environments.
- Standardizes blob write configurations, including access controls and collision-avoidance naming parameters.
- Provides direct download URLs for generated reports and media assets without intermediate file proxying.

Negative:

- Introduces dependency on managed blob infrastructure and its operational availability.
- Requires explicit cleanup workflows for generated transient export blobs to avoid storage accumulation.
- Egress bandwidth and storage consumption incur service costs proportional to export volume and asset retention.

## Alternatives

- Direct local server filesystem storage (rejected)
  Rejected because: Ephemeral server execution environments do not guarantee cross-instance persistence or high-availability durability for uploaded files and exports.
  When valid: Valid only in single-instance development sandboxes with non-distributed local filesystems.
- Self-managed raw cloud bucket integration across all endpoints (rejected)
  Rejected because: Increases configuration overhead, credential management surface, and boilerplate signing code across heterogeneous background tasks and API routes.
  When valid: Valid when custom cloud infrastructure policies or multi-cloud storage tiering mandates direct provider-specific SDK usage.

## Risks

- Accumulation of orphaned transient export blobs leading to unnecessary storage growth.
  Mitigation: Implement scheduled background cleanup workers to detect and remove expired blobs based on job metadata.
  Owner: Engineering Team
- Unintended public exposure of sensitive files through misconfigured access parameters during upload calls.
  Mitigation: Enforce configuration validation ensuring access tier parameters align strictly with data sensitivity policies.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure background cleanup jobs monitor and delete expired export blobs according to defined data retention policies.
- Validate that content type headers are appropriately set during upload calls to guarantee correct browser download behavior.

## Continuation Context

Verify commands:

- Discover and execute the project test runner script from the workspace configuration to validate blob storage integration and cleanup tasks.
- Discover and run the project type-checking and linting scripts to verify compliance with storage API signatures and parameter constraints.

Accept when:

- All persistent object storage calls for background exports, incoming webhooks, and brand assets resolve exclusively through the managed blob storage client.
- Repository static analysis and verification suites pass without detecting unmanaged local disk persistence or raw unconfigured storage calls.
- Blob upload calls specify access visibility and filename suffix collision protection configurations.

## Enforcement

- Verified by: Automated continuous integration checks inspecting storage module imports and API calls.
- Verified by: Peer architectural reviews during code review workflows.
- Violation handling: Pull requests introducing unmanaged disk writes or unapproved storage clients will fail automated validation checks.
- Violation handling: Detected violations must be refactored to use the approved blob storage client before merging.
- Exception process: Exceptions require submission of an architectural justification detailing alternative storage requirements and validation from the platform architecture group.
- Exception process: Approved exceptions must be logged in the repository architecture decisions register.
