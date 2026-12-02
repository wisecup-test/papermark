---
version: 2
name: a6b009fb-685a-49c1-9572-933328f1df1e-notion-utils-library-adoption-backend-validation-accessibility-checking-routines-isolate
description: "notion-utils Library Adoption: Backend Validation Accessibility Checking Routines Isolate"
metadata:
  actual:
    adr_id: a6b009fb-685a-49c1-9572-933328f1df1e
    status: accepted
    candidate_group_id: fa53650f-0c07-4cc2-86e6-c85b8d667cfa
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/api/documents/**
      - pages/api/**
---

# notion-utils Library Adoption: Backend Validation Accessibility Checking Routines Isolate

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `lib/api/documents/**`
- `pages/api/**`

## Context

- The codebase processes Notion external resources, document URLs, and accessibility checks across API endpoints and validation layers.
- Notion documents and block structures require parsing, identifier manipulation, and metadata extraction when validating external URLs and checking document accessibility.
- Static analysis indicates recurring adoption of the notion-utils dependency alongside internal Notion integration modules across multiple document processing endpoints.

## Problem Statement

Handling Notion document payloads and block trees through ad-hoc string parsing or proprietary data traversal leads to duplicate logic, inconsistent error handling, and high maintenance overhead when upstream data structures evolve. The system requires a standardized library adoption decision to ensure uniform block parsing, identifier resolution, and accessibility verification across all document-handling services.

## Decision

- **R-A6B009FB-001** SHOULD: Backend validation and accessibility checking routines SHOULD isolate direct calls to external utility methods behind dedicated internal adapter modules to shield domain logic from upstream interface changes.

## Policy Block

In scope:

- Backend services, API routes, and validation pipelines that inspect, parse, or verify Notion document resources and external links.

Out of scope:

- Data access layers and service modules interacting exclusively with non-Notion entities or internal database schemas.

## Rationale

- Centralizing Notion document operations on notion-utils provides battle-tested block traversal and identifier manipulation, eliminating duplicated parsing logic.
- Adopting a dedicated utility library decouples business logic in API routes from the low-level representation format of Notion blocks.
- Static analysis across API routes and document validation modules demonstrates consistent reliance on notion-utils and internal Notion modules for accessibility and link verification.

## Consequences

Positive:

- Eliminates duplicate custom block parsing algorithms across document endpoints.
- Standardizes identifier and URL parsing logic across accessibility checks and link validation.
- Reduces maintenance overhead when dealing with complex nested Notion block trees.

Negative:

- Introduces an external dependency that must be tracked, audited, and maintained across dependency resolution artifacts.
- Upstream breaking changes in block structures or library interfaces can require coordinated updates across adapter modules.

## Alternatives

- Custom in-house parser implementation for Notion block trees (rejected)
  Rejected because: Reinventing block traversal logic incurs substantial maintenance costs and increases the risk of parsing failures when edge-case block schemas are encountered.
  When valid: Valid only when strict zero-third-party-dependency policies are mandated.
- Raw HTTP client requests without helper utilities (rejected)
  Rejected because: Requires callers to manually unpack raw JSON payloads and manage identifier normalization across multiple endpoints.
  When valid: Valid for minimal microservices that only check HTTP status codes without reading document structures.

## Risks

- Unpinned or out-of-sync dependency updates introducing breaking changes in block parsing logic.
  Mitigation: Strict adherence to lock-version grounding procedures and repository lock artifact verification prior to deployment.
  Owner: engineering team
- Malformed or unexpected external document schemas causing unhandled runtime exceptions.
  Mitigation: Wrap library calls in domain validation boundaries that catch parsing errors and return standardized error responses.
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
- Encapsulate third-party utility functions within internal helper modules to ensure single-point maintenance when upstream signatures change.
- Ensure all external document identifiers are normalized through utility functions before querying downstream document stores or caches.

## Continuation Context

Verify commands:

- Discover the project test runner from repository configuration and execute the automated test suite targeting document validation modules.
- Discover the repository static analysis script and execute type checking and linting to confirm compliance with library usage contracts.

Accept when:

- All automated tests covering document accessibility checking and external URL validation pass without errors.
- Type checking and static analysis verification suites complete with zero errors.

## Enforcement

- Verified by: Automated continuous integration pipelines executing test suites and static analysis checks.
- Verified by: Peer code reviews verifying adherence to architectural boundaries and adapter wrapping.
- Violation handling: Pull requests containing direct uncurated block parsing or unverified library calls must be blocked until compliant adapter patterns are used.
- Exception process: Formal architectural review request documenting specific performance or integration constraints requiring an exemption.
