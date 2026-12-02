---
version: 2
name: cross-cutting-server-endpoints-generating-presigned-up-271d
description: "Adoption of @aws-sdk/s3-request-presigner for Delegated Storage Operations: Server Endpoints Generating Presigned Upload Parameters"
metadata:
  actual:
    adr_id: 271d1af7-0d84-43bb-9ee9-cd0aad34ddab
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

# Adoption of @aws-sdk/s3-request-presigner for Delegated Storage Operations: Server Endpoints Generating Presigned Upload Parameters

Scope: applies to `app/**`, `lib/files/**`, `pages/api/file/s3/**`.

These rules are ALWAYS ACTIVE for:
- Server-side routes and modules that issue download URLs, initiate file uploads, or handle multipart transfers to object storage.
- Data access operations requiring client access to stored documents, exports, or archives.

### Rules

- **R-271D1AF7-001** MUST: Server endpoints generating presigned upload parameters MUST validate file metadata and incoming parameters prior to issuing signed storage requests.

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
