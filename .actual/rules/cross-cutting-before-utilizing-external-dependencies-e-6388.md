---
version: 2
name: cross-cutting-before-utilizing-external-dependencies-e-6388
description: "docx-sanitizer Public Contract Interface: Before Utilizing External Dependencies Environment Capabilities"
metadata:
  actual:
    adr_id: 63889784-5180-4263-987c-d76f956a9df9
    status: accepted
    candidate_group_id: 49170193-a3bd-41d5-9f77-8c5073294300
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversions/python/**
---

# docx-sanitizer Public Contract Interface: Before Utilizing External Dependencies Environment Capabilities

Scope: applies to `ee/features/conversions/python/**`.

These rules are ALWAYS ACTIVE for:
- Execution of document sanitization, compatibility downgrade, and structural element unwrapping workflows within conversion modules.
- Direct consumer interactions with the docx-sanitizer contract interface.

### Rules

- **R-63889784-001** MUST: Before utilizing external dependencies or environment capabilities supporting the docx-sanitizer module, developers MUST discover the authoritative repository lock artifact and verify the exact resolved versions.

### Verify

- Discover and run the project test execution harness targeting conversion contract test suites.
- Discover and execute the repository static analysis and linting checks on conversion components.

**Accept when:**

- All unit and integration test suites validating docx-sanitizer transformation functions pass without errors.
- Static analysis checks confirm contract signatures and logging patterns comply with repository conventions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing unit tests and static analysis.
- Verified by: Peer code review verifying adherence to contract signatures and logging requirements.
- Violation handling: Pull requests bypassing contract functions or directly mutating archive internals will be rejected during review.
- Violation handling: Build failures triggered by failing contract test suites prevent merge.
- Exception process: Submit an architectural review request with justification to the conversion lead engineer for formal review.
</enforcement>
