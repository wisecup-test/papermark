---
version: 2
name: cross-cutting-handlers-not-implement-inline-hoc-df85
description: "Adoption of Enterprise Security Module (@/ee/features/security) for Core Access and Policy Enforcement: Handlers Not Implement Inline Hoc Enterprise"
metadata:
  actual:
    adr_id: df85cd07-7bbf-46e1-88e6-3932a6b01da7
    status: accepted
    candidate_group_id: ca004e95-a39f-48a2-b9d2-0dbe0e0970bc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/api/links/**
      - pages/api/**
---

# Adoption of Enterprise Security Module (@/ee/features/security) for Core Access and Policy Enforcement: Handlers Not Implement Inline Hoc Enterprise

Scope: applies to `lib/api/links/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side handlers and API routes managing enterprise authentication, identity assertions, and single sign-on flows.
- Endpoints and background services modifying tenant domains, sensitive configurations, or bulk resources.

### Rules

- **R-DF85CD07-001** MUST_NOT: Handlers MUST_NOT implement inline or ad-hoc enterprise security policy evaluations outside of the centralized @/ee/features/security module.

### Verify

- Discover the workspace verification script from the repository manifest and execute the static analysis suite.
- Inspect the build configuration to identify and run the architectural dependency lint check.
- Execute the repository test runner discovered from project metadata to validate security policy enforcement.

**Accept when:**

- All endpoint handlers performing tenant-scoped security checks import and evaluate policies via @/ee/features/security.
- Static architectural dependency checks pass without unapproved direct security bypasses.
- Automated unit and integration test suites pass with zero security policy regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and dependency lint rules executed during continuous integration.
- Verified by: Peer code review by platform security module maintainers on pull requests touching server-side handlers.
- Violation handling: Pull requests with inline security evaluations or unapproved imports failing architectural lint checks are blocked by automated continuous integration.
- Violation handling: Code reviews are rejected until endpoints are refactored to consume the centralized security module.
- Exception process: Submit an architectural exception request documenting tenant isolation rationale to the security review team.
- Exception process: Obtain sign-off from platform security maintainers prior to merging unverified endpoint exceptions.
</enforcement>
