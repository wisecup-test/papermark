---
version: 2
name: cross-cutting-storage-client-factories-presigned-url-609a
description: "Adoption of @/ee/features/storage/config for Centralized Storage Configuration: Storage Client Factories Presigned Url Generators"
metadata:
  actual:
    adr_id: 609a5604-bdff-43c5-aafa-9a0dbc7e4359
    status: accepted
    candidate_group_id: 55730fbb-1a6e-43bd-adc1-c76e95e90e39
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - lib/files/**
      - lib/trigger/**
      - pages/api/**
---

# Adoption of @/ee/features/storage/config for Centralized Storage Configuration: Storage Client Factories Presigned Url Generators

Scope: applies to `app/**`, `ee/features/**`, `lib/files/**`, `lib/trigger/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side route handlers that construct storage clients, request presigned URLs, or stream binary storage assets.
- All asynchronous background jobs, task runners, and workers performing batch file packaging or archive generation.
- Shared storage client wrappers and factory utilities initializing underlying cloud storage SDK clients.

### Rules

- **R-609A5604-001** MUST: All storage client factories, presigned URL generators, and background archive handlers MUST consume storage parameters, bucket definitions, and transport configurations exclusively through @/ee/features/storage/config.

### Verify

- Discover the workspace static analysis and type check script from the project manifest and execute it across all storage consumer paths.
- Execute the automated test suite targeting storage client factories and configuration resolution helpers using the script defined in the project manifest.
- Run repository code search directives to confirm that no object storage bucket names or client configurations are directly declared outside the centralized storage configuration module.

**Accept when:**

- All storage client initializations, presigned URL generators, and background archive tasks import and consume configuration options exclusively from the centralized storage configuration module.
- Automated static analysis and type verification pass with zero errors across all storage consumer modules.
- Repository code search confirms zero direct references to underlying storage environment variables or ad-hoc bucket declarations outside the designated configuration module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting checks executed within continuous integration workflows.
- Verified by: Mandatory peer review on pull requests modifying storage client factories or configuration consumers.
- Verified by: Automated dependency boundary audits verifying unidirectional imports toward the centralized configuration module.
- Violation handling: Pull requests introducing direct storage environment variable consumption or bypassing the centralized configuration module will be blocked.
- Violation handling: Non-compliant code must be refactored to consume storage options via the centralized configuration module prior to merge.
- Exception process: Submit an architectural exception request detailing the specific technical constraints requiring direct storage parameter configuration.
- Exception process: Obtain formal review and explicit sign-off from the Storage Architecture Owner and Security Lead.
- Exception process: Record approved exceptions in the repository architecture tracking registry alongside a scheduled remediation plan.
</enforcement>
