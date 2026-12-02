---
version: 2
name: f37f0fe3-bb1f-4dfe-b8ef-05980e25671f-zod-schema-definition-and-runtime-validation-library-adoption-validate-identifier-strings-representing-entity-references
description: "Zod Schema Definition and Runtime Validation Library Adoption: Validate Identifier Strings Representing Entity References"
metadata:
  actual:
    adr_id: f37f0fe3-bb1f-4dfe-b8ef-05980e25671f
    status: accepted
    candidate_group_id: 32ee2ec8-1cd7-46ee-82ea-a8ef2132673a
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/datarooms/groups/**
      - components/documents/annotations/**
      - components/folders/**
      - components/links/link-sheet/watermark-panel/**
      - ee/features/**
      - ee/limits/**
      - lib/auth/**
      - lib/documents/**
---

# Zod Schema Definition and Runtime Validation Library Adoption: Validate Identifier Strings Representing Entity References

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `components/datarooms/groups/**`
- `components/documents/annotations/**`
- `components/folders/**`
- `components/links/link-sheet/watermark-panel/**`
- `ee/features/**`
- `ee/limits/**`
- `lib/auth/**`
- `lib/documents/**`

## Context

- External input crossing application boundaries arrives without static type guarantees from client requests, webhook notifications, and route parameters.
- Passing unvalidated external data directly to data access services and database queries introduces risks of runtime exceptions and malformed data persistence.
- Direct inspection of codebase modules reveals widespread reliance on Zod to declare schemas and validate boundary inputs across client and server tiers.

## Problem Statement

Untrusted external input received via API endpoints, webhook receivers, and user interface forms risks corrupting system state, causing runtime crashes, and propagating malformed identifiers to database queries when processed without strict runtime schema validation.

## Decision

- **R-F37F0FE3-001** MUST: MUST validate identifier strings representing entity references using specific format validators such as cuid validators on string schemas before passing identifiers to data access layers.

## Policy Block

In scope:

- All API route handlers consuming request bodies, search parameters, or path variables.
- All webhook handlers processing incoming payloads from external third-party services.
- All client-side form submissions and user input dialogs before dispatching network requests.
- All shared domain entity schemas and limit configurations parsed from stored configurations.

Out of scope:

- Internal component state transitions that do not ingest external data or route parameters.
- Performance-critical low-level utility operations processing strictly internal primitive values.

Exceptions:

- **EXC-20-001** Static internal function calls where all parameters originate from previously validated domain entities within the same runtime process.
  Approval: Lead Software Engineer
  Documentation: Document parameter origins in internal function docstrings noting upstream boundary validation.

## Rationale

- Adoption of Zod provides a unified schema definition language capable of simultaneously driving runtime validation and static type inference.
- Cross-tier adoption across thirty observed files confirms the architectural decision to standardize data integrity checks at every network and persistence boundary.
- Using standardized parsing methods prevents unhandled exceptions by capturing input malformations into structured validation errors.

## Consequences

Positive:

- Ensures consistent runtime type safety across API boundaries, background tasks, webhooks, and client forms.
- Enables bidirectional TypeScript type inference directly from runtime schemas, eliminating duplicate interface declarations.
- Guarantees safe failure handling with structured validation errors prior to triggering database operations.
- Prevents injection and path manipulation attacks through targeted schema constraints and custom refinements.

Negative:

- Introduces runtime parsing computational overhead during the evaluation of deeply nested or high-frequency input payloads.
- Requires disciplined schema maintenance to keep runtime validation synchronized with domain model mutations.
- Expands client-side bundle size when schemas are imported into user-facing interface components.

## Alternatives

- Manual type guards and conditional input validation logic (rejected)
  Rejected because: Manual conditional checks are error-prone, difficult to maintain consistently across client and server boundaries, and lack automated static type inference.
  When valid: Valid only in isolated low-level utility functions where external dependencies cannot be introduced.
- Adoption of multiple divergent validation libraries across different sub-modules (rejected)
  Rejected because: Introducing multiple validation libraries fragments codebase conventions, duplicates bundle size, and prevents sharing validation schemas across full-stack boundaries.
  When valid: Valid when integrating third-party dependencies that mandate specific external schema serialization formats.

## Risks

- Runtime validation parsing overhead on high-throughput API endpoints or large batch payloads.
  Mitigation: Benchmark high-throughput endpoints and apply selective schema parsing or partial validation when complete payload parsing incurs measurable latency.
  Owner: engineering team
- Schema drift between client-side validation logic and server-side acceptance criteria if definitions are duplicated.
  Mitigation: Colocate shared domain schemas in dedicated feature modules imported symmetrically by client forms and server route handlers.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define shared schema definitions in dedicated domain modules to enable reuse across frontend forms and backend API handlers.
- Use safeParse instead of parse in user-facing endpoints to format client-friendly validation error messages without throwing exceptions.
- Leverage schema composition and refinement functions to apply domain-specific validation rules on scalar values and string identifiers.

## Continuation Context

Verify commands:

- Discover and execute the repository type-checking script to ensure all Zod schema definitions and inferred types align across module boundaries.
- Discover and run the project test suite covering API route validation and form schema parsers to verify rejection of invalid inputs.
- Search the codebase using the repository static analysis tools to verify that all boundary handlers invoke schema parsing before downstream operations.

Accept when:

- All boundary handlers and API routes validate incoming data structures against declared Zod schemas using safeParse or parse.
- Static type checking passes with zero type errors between inferred Zod schema outputs and downstream function contracts.
- Automated test suites asserting schema validation success and input error reporting pass cleanly.

## Enforcement

- Verified by: Automated static analysis checks in the continuous integration pipeline that detect unvalidated boundary inputs.
- Verified by: Peer architectural review on pull requests introducing or modifying API routes, webhook receivers, or data entry forms.
- Violation handling: Pull requests lacking required boundary schema validation are blocked from merging until compliant schemas are introduced.
- Violation handling: Boundary requests failing schema validation in runtime environments are rejected with structured error responses before reaching downstream layers.
- Exception process: Requests to bypass boundary validation must be submitted through architecture review with explicit rationale documented in the module header.
- Exception process: Temporary exceptions must define an issue tracking remediation and migration to standard schema validation.
