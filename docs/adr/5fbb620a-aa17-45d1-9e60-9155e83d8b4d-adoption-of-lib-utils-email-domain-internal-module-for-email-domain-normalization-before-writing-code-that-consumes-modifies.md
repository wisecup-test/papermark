---
version: 2
name: 5fbb620a-aa17-45d1-9e60-9155e83d8b4d-adoption-of-lib-utils-email-domain-internal-module-for-email-domain-normalization-before-writing-code-that-consumes-modifies
description: "Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Before Writing Code That Consumes Modifies"
metadata:
  actual:
    adr_id: 5fbb620a-aa17-45d1-9e60-9155e83d8b4d
    status: accepted
    candidate_group_id: c00a578a-49eb-402f-b765-528fbc8e8fdd
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/api/teams/**
      - lib/utils/**
---

# Adoption of `@/lib/utils/email-domain` Internal Module for Email Domain Normalization: Before Writing Code That Consumes Modifies

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `lib/api/teams/**`
- `lib/utils/**`

## Context

- Enterprise single sign-on flows and domain-based access restrictions require exact and reliable domain extraction from user email addresses.
- Inconsistent domain parsing across authentication controllers and security filters risks introducing authentication bypasses or routing failures.
- Static analysis identifies repeated adoption of the internal email domain utility module across enterprise SAML route handlers and global security blocklists.

## Problem Statement

Dispersed and divergent email parsing across enterprise authentication routes and security filter lists introduces severe risks of authentication bypass, domain spoofing, and inconsistent access enforcement.

## Decision

- **R-5FBB620A-001** MUST: Before writing code that consumes or modifies versioned libraries supporting identity and domain workflows, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version.

## Policy Block

In scope:

- All server-side modules, enterprise authentication handlers, and utility services that parse, validate, or query email domains.

Out of scope:

- Client-side input presentation components that perform generic typographical validation without evaluating security or routing policies.

## Rationale

- Centralizing domain extraction into a dedicated internal module ensures identical normalization and parsing semantics across all enterprise features.
- The observed implementation unifies SAML enforcement queries and blocklist checks under a common domain resolution interface, preventing security-sensitive edge cases.

## Consequences

Positive:

- Eliminates divergent email domain extraction behaviors across enterprise SAML authentication and security filtering boundaries.
- Guarantees uniform normalization and security validation prior to persistence and database policy lookups.
- Simplifies auditing of domain-based access controls by establishing a single point of enforcement for domain parsing.

Negative:

- All enterprise identity and security modules incur a direct dependency on the internal email domain utility module.
- Any internal defect or contract alteration within the domain extraction utility can impact both authentication routing and domain filtering services.

## Alternatives

- Inline domain extraction via standard string splitting at request endpoints (rejected)
  Rejected because: Prone to inconsistent boundary handling, sub-addressing oversights, and bypass vulnerabilities across authentication routes.
  When valid: Only valid in throwaway scripts or single-file prototypes where enterprise single sign-on is not supported.
- Direct database regex evaluation during query execution (rejected)
  Rejected because: Shifts parsing overhead and domain normalization logic into database queries, impeding consistent caching and cross-provider security validation.
  When valid: Valid in systems where email storage is indexed exclusively at the database layer without application-level policy checks.

## Risks

- A defect in central domain parsing could cause authentication failures or security misrouting across all enterprise tenants.
  Mitigation: Maintain comprehensive regression tests covering complex email formats and domain edge cases within the shared utility test suite.
  Owner: engineering team
- Developers implementing new endpoints might bypass the shared module and introduce ad-hoc email parsing.
  Mitigation: Enforce static analysis rules disallowing custom string splitting for domain extraction in backend routes.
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
- Extract and normalize email domains at the earliest boundary before passing normalized values to database queries or single sign-on connection verifiers.
- Ensure domain matching logic relies strictly on normalized, case-folded domain identifiers emitted by the canonical extraction utility.

## Continuation Context

Verify commands:

- Discover and run the repository test suite targeting identity, authentication, and utility modules to verify domain extraction behavior.
- Discover and execute the repository static analysis and linting checks to ensure compliance with centralized domain parsing rules across API routes.

Accept when:

- All domain extraction operations across authentication, SAML enforcement, and domain blocklisting successfully execute through the canonical email domain module.
- Automated verification suites confirm zero instances of ad-hoc string parsing or custom domain splitting logic across all repository handlers.

## Enforcement

- Verified by: Continuous integration static analysis checks verifying module imports across API and utility layers.
- Verified by: Automated unit and integration test suites validating enterprise single sign-on routing and domain validation.
- Verified by: Mandatory peer code review for changes impacting authentication and authorization pathways.
- Violation handling: Pull requests introducing direct string manipulation or custom domain parsing for email addresses will be rejected.
- Violation handling: Violations discovered in codebase scans must be refactored to consume the centralized domain utility module prior to deployment.
- Exception process: Exceptions require review and approval from the application security and enterprise architecture leads.
- Exception process: The request must present an explicit threat model and demonstrate why the centralized domain module cannot satisfy the operational requirement.
