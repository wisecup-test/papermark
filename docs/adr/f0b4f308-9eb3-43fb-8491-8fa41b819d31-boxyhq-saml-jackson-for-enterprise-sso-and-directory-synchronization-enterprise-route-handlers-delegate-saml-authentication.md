---
version: 2
name: f0b4f308-9eb3-43fb-8491-8fa41b819d31-boxyhq-saml-jackson-for-enterprise-sso-and-directory-synchronization-enterprise-route-handlers-delegate-saml-authentication
description: "BoxyHQ SAML Jackson for Enterprise SSO and Directory Synchronization: Enterprise Route Handlers Delegate Saml Authentication"
metadata:
  actual:
    adr_id: f0b4f308-9eb3-43fb-8491-8fa41b819d31
    status: accepted
    candidate_group_id: 982214ee-0078-483f-9e6a-d8749bcf9185
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# BoxyHQ SAML Jackson for Enterprise SSO and Directory Synchronization: Enterprise Route Handlers Delegate Saml Authentication

Date: 2025-02-17
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`

## Context

- Enterprise tenant configurations require federated Single Sign-On via the SAML protocol and automated user provisioning via directory synchronization.
- Handling raw SAML assertion decoding, XML signature verification, and directory synchronization protocols in bespoke route handlers creates maintenance overhead and security vulnerabilities.
- The codebase delegates enterprise authentication and user directory synchronization flows to the BoxyHQ SAML Jackson library via an internal service module.

## Problem Statement

Enterprise customer requirements demand multi-tenant Single Sign-On and automated user lifecycle provisioning across diverse identity providers, but implementing and maintaining custom protocol parsers introduces significant security and maintenance risks.

## Decision

- **R-F0B4F308-001** MUST: Enterprise route handlers MUST delegate SAML authentication lifecycle actions including authorization requests, assertion callbacks, token issuance, user information retrieval, and connection verification exclusively through the internal Jackson service boundary.

## Policy Block

In scope:

- All enterprise authentication endpoints handling identity provider federation.
- All tenant directory synchronization endpoints handling enterprise user provisioning.

Out of scope:

- Standard non-enterprise authentication workflows including passwordless email links and local session management.
- Internal administrative operations that do not interface with external identity providers or directory synchronization protocols.

Exceptions:

- **EXC-20-001** An enterprise customer mandates direct OpenID Connect federation without SAML or directory synchronization translation.
  Approval: Architecture Review Board and Security Engineering Lead
  Documentation: Architecture decision amendment detailing custom protocol boundaries and security threat modeling.

## Rationale

- BoxyHQ SAML Jackson encapsulates the operational and security complexity of SAML assertion parsing, cryptographic signature validation, and multi-tenant identity provider configurations.
- Centralizing directory synchronization through standardized directory controllers ensures uniform user provisioning lifecycle management across diverse enterprise identity providers.
- Encapsulating the library behind an internal module contract enables isolated error handling, tenant eligibility gating, and consistent session generation without leaking protocol nuances into domain services.

## Consequences

Positive:

- Standardizes multi-tenant SAML Single Sign-On and directory synchronization behind a unified internal library abstraction.
- Eliminates custom security code required to parse assertions, validate signatures, and manage identity provider metadata.
- Accelerates enterprise onboarding by supporting diverse identity provider configurations through a shared integration boundary.

Negative:

- Introduces an external dependency boundary whose schema and version upgrades must be managed across enterprise endpoints.
- Couples enterprise authentication availability to the operational health and error handling of the underlying identity engine.
- Requires strict tenant gating and domain validation logic to prevent unauthorized identity provider provisioning.

## Alternatives

- Custom In-House SAML and SCIM Implementation (rejected)
  Rejected because: High security risk and engineering maintenance burden associated with custom XML signature validation, assertion decoding, and directory synchronization protocol compliance.
  When valid: Valid only when strict regulatory constraints prohibit third-party identity processing libraries and mandate proprietary cryptographic implementations.
- Fully Managed External Cloud Identity-as-a-Service Provider (rejected)
  Rejected because: Introduces vendor lock-in, increased per-seat recurring operating costs, and external network latency on every authentication exchange.
  When valid: Valid when self-hosting enterprise identity coordination is undesirable and third-party SaaS management costs are acceptable.

## Risks

- Unavailability or runtime misconfiguration of the identity coordination library leading to enterprise login failures.
  Mitigation: Implement structured error logging, tenant status verification, and clear fallback responses when the identity coordination library encounters upstream failures.
  Owner: Identity and Platform Security Team
- Misconfigured tenant authorization permitting unauthorized directory synchronization or identity domain collision.
  Mitigation: Enforce strict tenant plan validation and domain ownership verification before binding connections or directories.
  Owner: Enterprise Feature Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Encapsulate identity controller initialization and configuration behind an internal shared module to isolate downstream route handlers from library internals.
- Validate tenant subscription plans and domain ownership prior to delegating operations to identity provider controllers.

## Continuation Context

Verify commands:

- Discover and execute test suites targeting enterprise authentication flows, verifying SAML assertion and token exchanges.
- Discover and execute test suites validating directory synchronization endpoints and tenant eligibility gates.
- Discover and execute the repository type-checking and linting suites across all enterprise endpoint modules.

Accept when:

- All enterprise authentication and directory synchronization unit and integration test suites pass without regressions.
- Type-checking and static analysis suites pass across all enterprise routing modules without unresolved import or configuration diagnostics.
- Tenant identity provider verification and directory provisioning workflows return expected response payloads for authorized requests.

## Enforcement

- Verified by: Continuous integration pipelines executing type checks, lint checks, and automated test suites on enterprise routing modules.
- Verified by: Mandatory peer code review by identity and platform security engineers on any modifications to authentication and directory synchronization boundaries.
- Violation handling: Pull requests introducing unapproved identity parsing or bypassing the central library wrapper are blocked.
- Violation handling: Direct assertion parsing outside the approved service interface is flagged as a blocking security defect.
- Exception process: Formal submission of an architectural amendment detailing the security threat model and operational rationale to the Architecture Review Board.
- Exception process: Mandatory security sign-off before introducing alternative identity protocols or bypassing the shared library wrapper.
