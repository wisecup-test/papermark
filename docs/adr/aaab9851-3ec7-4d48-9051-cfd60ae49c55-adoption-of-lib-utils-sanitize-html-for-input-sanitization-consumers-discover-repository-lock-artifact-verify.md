---
version: 2
name: aaab9851-3ec7-4d48-9051-cfd60ae49c55-adoption-of-lib-utils-sanitize-html-for-input-sanitization-consumers-discover-repository-lock-artifact-verify
description: "Adoption of @/lib/utils/sanitize-html for Input Sanitization: Consumers Discover Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: aaab9851-3ec7-4d48-9051-cfd60ae49c55
    status: accepted
    candidate_group_id: 6821be5a-9de3-4661-9a79-2a8f33a61944
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversations/lib/api/**
      - pages/api/teams/**
---

# Adoption of @/lib/utils/sanitize-html for Input Sanitization: Consumers Discover Repository Lock Artifact Verify

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/conversations/lib/api/**`
- `pages/api/teams/**`

## Context

- User-submitted string inputs across messaging, team management, and conversation features are ingested through API endpoints and persisted to the underlying database.
- Directly persisting unsanitized user content exposes downstream consumers to cross-site scripting vulnerabilities and markup injection attacks.
- Codebase evidence across API mutation boundaries demonstrates consistent adoption of the centralized @/lib/utils/sanitize-html utility module alongside database persistence operations.

## Problem Statement

Allowing user-submitted string inputs to reach persistent storage without standardized sanitization creates persistent security vulnerabilities, inconsistent data sanitization rules across modules, and fragmented maintenance overhead across disparate feature boundaries.

## Decision

- **R-AAAB9851-001** MUST: Consumers MUST discover the repository lock artifact and verify the exact resolved version of underlying sanitization dependencies before introducing or updating sanitization routines.

## Policy Block

In scope:

- All API route handlers and service layer functions receiving user-submitted text or markup intended for database persistence.
- Feature modules creating or updating entity fields containing human-readable strings, titles, messages, or descriptions.

Out of scope:

- System-generated identifiers, timestamps, numerical quantities, and boolean status flags.
- Internal machine-to-machine tokens and cryptographically signed payloads that do not contain HTML markup.

Exceptions:

- **EXC-20-001** A persistence field strictly requires raw unescaped markup and implements validated rendering isolation at display time.
  Approval: Security Team and Lead Architect approval required.
  Documentation: Document the security isolation architecture and threat model in the feature specification.

## Rationale

- Adopting the centralized @/lib/utils/sanitize-html module guarantees uniform sanitization rules across both core and enterprise feature handlers.
- Sanitizing input before database persistence adheres to defense-in-depth principles by ensuring stored data is safe regardless of downstream rendering contexts.
- Evidence across multiple distinct domain handlers confirms that sanitization before data access calls is the established architectural convention in the codebase.

## Consequences

Positive:

- Eliminates stored cross-site scripting vectors before data enters the persistent storage layer.
- Centralizes sanitization configuration and security policies within a single shared utility module.
- Guarantees uniform input sanitization behavior across distinct domain features.

Negative:

- Introduces string parsing latency to mutation write paths.
- Poses a risk of stripping legitimate user markup or special characters if sanitization configurations are overly restrictive.

## Alternatives

- Client-side only sanitization prior to API submission (rejected)
  Rejected because: Client-side sanitization can be bypassed by malicious actors transmitting raw payloads directly to API endpoints.
  When valid: Valid as a secondary defense layer for immediate user feedback, but never as the sole security boundary.
- Sanitization deferred to output rendering rather than at ingestion (rejected)
  Rejected because: Increases risk of double-escaping or omitted sanitization across heterogeneous downstream consumers including notifications and background workers.
  When valid: Valid in raw document storage architectures that enforce sandboxed rendering containers at display time.
- Per-endpoint custom regular expressions or string replacement routines (rejected)
  Rejected because: Produces fragmented security controls, incomplete filtering of edge cases, and high maintenance overhead.
  When valid: Never valid when a centralized sanitization module is established.

## Risks

- Over-sanitization or corruption of legitimate user markup and plain text.
  Mitigation: Maintain comprehensive automated test suites covering edge-case characters, markdown, and allowed formatting tags.
  Owner: Feature Engineering Team
- Underlying sanitization library vulnerabilities or performance bottlenecks on large input payloads.
  Mitigation: Enforce lock-file version auditing and audit dependency update advisories regularly.
  Owner: Security Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Import the sanitization function from the shared utility module at the top of mutation service handlers and invoke it on all user-supplied string parameters prior to building persistence objects.
- Ensure database schema mutation inputs assign the sanitized output variables rather than raw request body values.

## Continuation Context

Verify commands:

- Discover and run the repository test runner targeting sanitization utility suites and API endpoint mutation specs.
- Discover and execute the project linter and static analysis checks to verify import and usage compliance across API handlers.
- Discover and run the security vulnerability audit script for project dependencies.

Accept when:

- All unit and integration tests for API mutation endpoints pass with sanitized payload inputs.
- Static analysis confirms no raw user string inputs are passed directly to database mutation calls without prior processing by the sanitization utility.
- Dependency audit checks pass without unresolved security advisories for the underlying sanitization library.

## Enforcement

- Verified by: Automated continuous integration pipeline running test suites and static analysis linters.
- Verified by: Mandatory peer code reviews on all pull requests introducing or modifying API mutation endpoints.
- Violation handling: Pull requests passing raw user input strings directly to database operations are blocked until sanitization is applied.
- Violation handling: Static analysis warnings for direct unsanitized input assignment are treated as blocking errors in the continuous integration environment.
- Exception process: Submit an architectural exception request detailing why raw input storage is necessary, accompanied by a verified isolated rendering strategy approved by the security team.
