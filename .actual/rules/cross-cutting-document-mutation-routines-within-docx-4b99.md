---
version: 2
name: cross-cutting-document-mutation-routines-within-docx-4b99
description: "docx-sanitizer Public Contract Interface: Document Mutation Routines Within Docx Sanitizer"
metadata:
  actual:
    adr_id: 4b99a8fe-970e-46df-bb6f-c3b920461f7f
    status: accepted
    candidate_group_id: 49170193-a3bd-41d5-9f77-8c5073294300
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversions/python/**
---

# docx-sanitizer Public Contract Interface: Document Mutation Routines Within Docx Sanitizer

Scope: applies to `ee/features/conversions/python/**`.

These rules are ALWAYS ACTIVE for:
- Execution of document sanitization, compatibility downgrade, and structural element unwrapping workflows within conversion modules.
- Direct consumer interactions with the docx-sanitizer contract interface.

### Rules

- **R-4B99A8FE-001** MUST: Document mutation routines within the docx-sanitizer module MUST emit operational telemetry through a dedicated module logger obtained via logging.getLogger.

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
