---
version: 2
name: cross-cutting-services-not-implement-proprietary-custo-220e
description: "notion-utils Library Adoption: Services Not Implement Proprietary Custom Block"
metadata:
  actual:
    adr_id: 220ef65e-4857-4b5d-8f29-be6a04814bb6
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

# notion-utils Library Adoption: Services Not Implement Proprietary Custom Block

Scope: applies to `lib/api/documents/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Backend services, API routes, and validation pipelines that inspect, parse, or verify Notion document resources and external links.

### Rules

- **R-220EF65E-001** MUST_NOT: Services MUST NOT implement proprietary or custom block-tree traversal routines for operations already supported by the adopted utility library.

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
