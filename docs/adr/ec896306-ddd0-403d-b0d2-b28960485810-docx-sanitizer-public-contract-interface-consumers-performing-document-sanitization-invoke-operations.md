---
version: 2
name: ec896306-ddd0-403d-b0d2-b28960485810-docx-sanitizer-public-contract-interface-consumers-performing-document-sanitization-invoke-operations
description: "docx-sanitizer Public Contract Interface: Consumers Performing Document Sanitization Invoke Operations"
metadata:
  actual:
    adr_id: ec896306-ddd0-403d-b0d2-b28960485810
    status: accepted
    candidate_group_id: 49170193-a3bd-41d5-9f77-8c5073294300
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversions/python/**
---

# docx-sanitizer Public Contract Interface: Consumers Performing Document Sanitization Invoke Operations

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/conversions/python/**`

## Context

- Document conversion pipelines require predictable sanitization of complex archive payloads before downstream ingestion.
- The docx-sanitizer component encapsulates archive manipulation routines to normalize markup, strip specific glossary entries, and downgrade compatibility modes.
- Standardizing these transformations through explicit contract functions prevents ad-hoc archive manipulation across the conversion pipeline.

## Problem Statement

Without a standardized contract boundary for document sanitization, conversion features risk applying disparate, uncoordinated modifications to archive payloads, leading to corrupted document packages and inconsistent compatibility handling across downstream services.

## Decision

- **R-EC896306-001** MUST: Consumers performing document sanitization MUST invoke operations exclusively through the defined docx-sanitizer contract interface functions: has_rtl_content, downgrade_compat_mode, remove_glossary, strip_numpages_fields_in_hf, and unwrap_sdt.

## Policy Block

In scope:

- Execution of document sanitization, compatibility downgrade, and structural element unwrapping workflows within conversion modules.
- Direct consumer interactions with the docx-sanitizer contract interface.

Out of scope:

- General document generation or rendering workflows that do not modify archive internals.
- Third-party document processing libraries operating outside the conversion subsystem.

## Rationale

- Encapsulating archive transformations behind explicit contract functions ensures that compatibility downgrades and element stripping occur deterministically.
- Directing document mutations through a single module boundary centralizes error handling and structured event logging.
- Evidence indicates single-component locality, meaning the contract provides targeted modularity for conversion workflows without incurring cross-package framework overhead.

## Consequences

Positive:

- Centralized mutation points reduce regression risks during archive manipulation.
- Consistent contract signatures simplify testing of individual document sanitization steps.
- Module-level logging improves traceability of transformation actions.

Negative:

- Single-file locality limits knowledge sharing and functional reuse across other document processing modules.
- Tight coupling of standard library manipulation routines within individual contract functions can complicate extensibility.

## Alternatives

- Adopt an external document sanitization library framework (rejected)
  Rejected because: External dependencies introduce package maintenance overhead and potential format-specific behavioral differences when standard library archive manipulation satisfies existing conversion needs.
  When valid: When complex schema validation or formats beyond current conversion scope must be supported.
- Inline archive modifications directly within consumer conversion workflows (rejected)
  Rejected because: Inlining archive manipulations duplicates structural parsing logic and scatters file inspection rules across conversion handlers.
  When valid: When a one-off transformation is exclusively needed by a single isolated test fixture.

## Risks

- Silent corruption of archive payloads if contract functions handle malformed structures inconsistently.
  Mitigation: Ensure comprehensive integration tests validate archive integrity after each transformation.
  Owner: conversion engineering team
- Performance degradation during large archive decompression and directory removal operations.
  Mitigation: Profile transformation execution time and verify archive streams are handled without unbounded disk buffering.
  Owner: conversion engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Contract functions must ensure archive paths and temporary extraction directories are properly cleaned up upon operation completion or failure.
- Telemetry logging should consistently use the component-scoped logger to preserve audit trails across conversion stages.

## Continuation Context

Verify commands:

- Discover and run the project test execution harness targeting conversion contract test suites.
- Discover and execute the repository static analysis and linting checks on conversion components.

Accept when:

- All unit and integration test suites validating docx-sanitizer transformation functions pass without errors.
- Static analysis checks confirm contract signatures and logging patterns comply with repository conventions.

## Enforcement

- Verified by: Automated continuous integration pipeline executing unit tests and static analysis.
- Verified by: Peer code review verifying adherence to contract signatures and logging requirements.
- Violation handling: Pull requests bypassing contract functions or directly mutating archive internals will be rejected during review.
- Violation handling: Build failures triggered by failing contract test suites prevent merge.
- Exception process: Submit an architectural review request with justification to the conversion lead engineer for formal review.
