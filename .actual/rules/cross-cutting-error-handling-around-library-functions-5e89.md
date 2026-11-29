---
version: 2
name: cross-cutting-error-handling-around-library-functions-5e89
description: "notion-utils Library Adoption: Error Handling Around Library Functions Parsing"
metadata:
  actual:
    adr_id: 5e89a29d-cdb9-422b-9168-4c0415f0bf5e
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

# notion-utils Library Adoption: Error Handling Around Library Functions Parsing

Scope: applies to `lib/api/documents/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Backend services, API routes, and validation pipelines that inspect, parse, or verify Notion document resources and external links.

### Rules

- **R-5E89A29D-001** SHOULD: Error handling around library functions parsing untrusted external inputs SHOULD catch parsing exceptions and normalize them into application domain error types before propagation.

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
