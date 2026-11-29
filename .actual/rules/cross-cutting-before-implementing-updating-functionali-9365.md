---
version: 2
name: cross-cutting-before-implementing-updating-functionali-9365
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

Scope: applies to `app/**`, `lib/files/**`, `pages/api/file/s3/**`.

These rules are ALWAYS ACTIVE for:
- Server-side routes and modules that issue download URLs, initiate file uploads, or handle multipart transfers to object storage.
- Data access operations requiring client access to stored documents, exports, or archives.

### Rules

- **R-9365CDF5-001** MUST: Before implementing or updating functionality that depends on @aws-sdk/s3-request-presigner, developers MUST locate the dependency declaration artifact and determine the resolved library version from the project lock artifact.

### Verify

- Discover and run the project test suite using the project configuration runner to verify that presigned URL generation and storage delegation tests pass.
- Discover and execute the repository static analysis and type checking verification scripts to confirm type compatibility with the resolved library interfaces.
- Discover and execute the security validation linter to verify that expiration parameters and authorization checks are enforced across storage routes.

**Accept when:**

- Presigned URL generation endpoints verify caller tenancy permissions and return signed URLs without errors.
- Multipart upload initialization, part presigning, and completion contracts satisfy automated integration assertions.
- Storage endpoints reject unauthorized requests prior to generating presigned transfer targets.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipeline running automated tests against storage route contracts.
- Verified by: Peer code review verifying that direct binary streaming is avoided in favor of presigned storage operations.
- Violation handling: Pull requests introducing direct file streaming through application endpoints or omitting authorization checks will be blocked during code review.
- Exception process: Exceptions requiring server-mediated streaming for synchronous in-memory transformations must be documented with an architectural exception ticket approved by the engineering team.
</enforcement>
