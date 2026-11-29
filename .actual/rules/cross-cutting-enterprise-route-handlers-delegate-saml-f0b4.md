---
version: 2
name: cross-cutting-enterprise-route-handlers-delegate-saml-f0b4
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

Scope: applies to `app/**`.

These rules are ALWAYS ACTIVE for:
- All enterprise authentication endpoints handling identity provider federation.
- All tenant directory synchronization endpoints handling enterprise user provisioning.

### Rules

- **R-F0B4F308-001** MUST: Enterprise route handlers MUST delegate SAML authentication lifecycle actions including authorization requests, assertion callbacks, token issuance, user information retrieval, and connection verification exclusively through the internal Jackson service boundary.

### Verify

- Discover and execute test suites targeting enterprise authentication flows, verifying SAML assertion and token exchanges.
- Discover and execute test suites validating directory synchronization endpoints and tenant eligibility gates.
- Discover and execute the repository type-checking and linting suites across all enterprise endpoint modules.

**Accept when:**

- All enterprise authentication and directory synchronization unit and integration test suites pass without regressions.
- Type-checking and static analysis suites pass across all enterprise routing modules without unresolved import or configuration diagnostics.
- Tenant identity provider verification and directory provisioning workflows return expected response payloads for authorized requests.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing type checks, lint checks, and automated test suites on enterprise routing modules.
- Verified by: Mandatory peer code review by identity and platform security engineers on any modifications to authentication and directory synchronization boundaries.
- Violation handling: Pull requests introducing unapproved identity parsing or bypassing the central library wrapper are blocked.
- Violation handling: Direct assertion parsing outside the approved service interface is flagged as a blocking security defect.
- Exception process: Formal submission of an architectural amendment detailing the security threat model and operational rationale to the Architecture Review Board.
- Exception process: Mandatory security sign-off before introducing alternative identity protocols or bypassing the shared library wrapper.
</enforcement>
