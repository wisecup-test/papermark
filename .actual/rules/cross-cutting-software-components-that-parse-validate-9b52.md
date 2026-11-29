---
version: 2
name: cross-cutting-software-components-that-parse-validate-9b52
description: "notion-utils Library Adoption: Software Components That Parse Validate Inspect"
metadata:
  actual:
    adr_id: 9b5291a2-c45b-4430-a68a-41826848c321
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

# notion-utils Library Adoption: Software Components That Parse Validate Inspect

Scope: applies to `lib/api/documents/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Backend services, API routes, and validation pipelines that inspect, parse, or verify Notion document resources and external links.

### Rules

- **R-9B5291A2-001** MUST: Software components that parse, validate, or inspect external Notion document structures MUST use the notion-utils library for block manipulation and document utility operations.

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
