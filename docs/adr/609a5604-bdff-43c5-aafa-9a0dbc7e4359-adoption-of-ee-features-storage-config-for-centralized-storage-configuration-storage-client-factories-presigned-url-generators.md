---
version: 2
name: 609a5604-bdff-43c5-aafa-9a0dbc7e4359-adoption-of-ee-features-storage-config-for-centralized-storage-configuration-storage-client-factories-presigned-url-generators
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `ee/features/**`
- `lib/files/**`
- `lib/trigger/**`
- `pages/api/**`

## Context

- Multiple application sub-systems perform object storage operations, including bulk download packaging, dataroom freeze archiving, client factory initialization, and presigned URL generation.
- Storage consumers operate across diverse runtime execution environments, encompassing synchronous HTTP route handlers and asynchronous background workers.
- Consistently managing storage buckets, regional options, and upload transport settings requires a standardized configuration authority across domain boundaries.

## Problem Statement

Storage client initializations and bucket interactions across synchronous API endpoints and asynchronous archival jobs risk divergent configurations, duplicated fallback logic, and credential leakage if each consumer independently parses environment variables and configures storage parameters.

## Decision

- **R-609A5604-001** MUST: All storage client factories, presigned URL generators, and background archive handlers MUST consume storage parameters, bucket definitions, and transport configurations exclusively through @/ee/features/storage/config.

## Policy Block

In scope:

- All server-side route handlers that construct storage clients, request presigned URLs, or stream binary storage assets.
- All asynchronous background jobs, task runners, and workers performing batch file packaging or archive generation.
- Shared storage client wrappers and factory utilities initializing underlying cloud storage SDK clients.

Out of scope:

- Client-side browser components that interact exclusively with presigned URLs without resolving storage settings.
- In-memory caching utilities and transient local buffers that do not interface with object storage infrastructure.

Exceptions:

- **EXC-20-001** An isolated proof-of-concept storage driver requires direct parameters not yet supported by the centralized configuration schema.
  Approval: Storage Architecture Owner and Security Lead
  Documentation: Architecture exception record filed in the project issue tracker with target alignment milestone.

## Rationale

- Static analysis reveals consistent adoption of @/ee/features/storage/config across ten files covering API handlers, background task workers, and client initialization factories, establishing a cohesive architectural pattern.
- Centralizing storage configuration prevents configuration drift across divergent runtime contexts such as synchronous API endpoints and long-running background tasks.
- Decoupling storage consumers from raw environmental variables and low-level bucket parameters isolates infrastructure adjustments to a single maintainable boundary.

## Consequences

Positive:

- Guarantees unified bucket, regional endpoint, and credential resolution across synchronous HTTP endpoints and asynchronous background workers.
- Eliminates duplicated storage configuration logic and prevents accidental leakage of raw infrastructure environment variables into domain handlers.
- Simplifies storage infrastructure migrations and multi-region failovers by confining parameter modifications to a single module boundary.

Negative:

- Couples diverse storage consumers across API routes and asynchronous task processors to a single centralized feature configuration module.
- Introduces additional architectural indirection when introducing specialized storage parameters for specific runtime execution contexts.

## Alternatives

- Direct Environment Variable Access in Storage Consumer Modules (rejected)
  Rejected because: Reading storage credentials, endpoints, and bucket names directly in each endpoint or worker causes configuration drift, duplicate fallback logic, and heightened risk of misconfiguration during bucket updates.
  When valid: Valid only in isolated single-script prototypes or standalone command-line utilities operating outside production application workflows.
- Per-Feature Distributed Storage Configuration Definitions (rejected)
  Rejected because: Declaring storage configurations independently within separate feature directories leads to inconsistent bucket targeting and divergent storage policies between bulk downloads, freeze archives, and standard uploads.
  When valid: Valid in fully decoupled multi-service architectures where each domain service provisions and manages entirely independent cloud storage accounts.

## Risks

- Modifications to centralized storage configuration parameters may unintentionally impact multiple dependent storage consumers across distinct domains.
  Mitigation: Maintain contract and integration tests covering all registered storage consumers to validate configuration output integrity prior to deployment.
  Owner: Storage Platform Engineering
- Potential circular dependencies if the centralized configuration module references types or utilities from consumer modules.
  Mitigation: Enforce unidirectional architectural boundaries to prevent the configuration module from importing consumer domain logic.
  Owner: Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Inject resolved configuration options from the centralized storage configuration module directly into storage client constructors and helper factories during initialization.
- Maintain all environment variable parsing, default fallbacks, and storage mode resolution strictly within the storage configuration module rather than inside route or job handlers.

## Continuation Context

Verify commands:

- Discover the workspace static analysis and type check script from the project manifest and execute it across all storage consumer paths.
- Execute the automated test suite targeting storage client factories and configuration resolution helpers using the script defined in the project manifest.
- Run repository code search directives to confirm that no object storage bucket names or client configurations are directly declared outside the centralized storage configuration module.

Accept when:

- All storage client initializations, presigned URL generators, and background archive tasks import and consume configuration options exclusively from the centralized storage configuration module.
- Automated static analysis and type verification pass with zero errors across all storage consumer modules.
- Repository code search confirms zero direct references to underlying storage environment variables or ad-hoc bucket declarations outside the designated configuration module.

## Enforcement

- Verified by: Automated static analysis and linting checks executed within continuous integration workflows.
- Verified by: Mandatory peer review on pull requests modifying storage client factories or configuration consumers.
- Verified by: Automated dependency boundary audits verifying unidirectional imports toward the centralized configuration module.
- Violation handling: Pull requests introducing direct storage environment variable consumption or bypassing the centralized configuration module will be blocked.
- Violation handling: Non-compliant code must be refactored to consume storage options via the centralized configuration module prior to merge.
- Exception process: Submit an architectural exception request detailing the specific technical constraints requiring direct storage parameter configuration.
- Exception process: Obtain formal review and explicit sign-off from the Storage Architecture Owner and Security Lead.
- Exception process: Record approved exceptions in the repository architecture tracking registry alongside a scheduled remediation plan.
