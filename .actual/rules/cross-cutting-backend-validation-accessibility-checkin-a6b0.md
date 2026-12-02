---
version: 2
name: cross-cutting-backend-validation-accessibility-checkin-a6b0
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

Scope: applies to `lib/api/documents/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Backend services, API routes, and validation pipelines that inspect, parse, or verify Notion document resources and external links.

### Rules

- **R-A6B009FB-001** SHOULD: Backend validation and accessibility checking routines SHOULD isolate direct calls to external utility methods behind dedicated internal adapter modules to shield domain logic from upstream interface changes.

### Verify

- Discover the project test runner from repository configuration and execute the automated test suite targeting document validation modules.
- Discover the repository static analysis script and execute type checking and linting to confirm compliance with library usage contracts.

**Accept when:**

- All automated tests covering document accessibility checking and external URL validation pass without errors.
- Type checking and static analysis verification suites complete with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines executing test suites and static analysis checks.
- Verified by: Peer code reviews verifying adherence to architectural boundaries and adapter wrapping.
- Violation handling: Pull requests containing direct uncurated block parsing or unverified library calls must be blocked until compliant adapter patterns are used.
- Exception process: Formal architectural review request documenting specific performance or integration constraints requiring an exemption.
</enforcement>
