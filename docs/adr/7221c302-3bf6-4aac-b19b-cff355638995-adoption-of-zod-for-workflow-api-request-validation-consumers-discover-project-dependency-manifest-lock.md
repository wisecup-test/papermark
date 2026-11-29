---
version: 2
name: 7221c302-3bf6-4aac-b19b-cff355638995-adoption-of-zod-for-workflow-api-request-validation-consumers-discover-project-dependency-manifest-lock
description: "Adoption of Zod for Workflow API Request Validation: Consumers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7221c302-3bf6-4aac-b19b-cff355638995
    status: accepted
    candidate_group_id: e38168fc-727e-4d23-81af-a8fd91277f30
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# Adoption of Zod for Workflow API Request Validation: Consumers Discover Project Dependency Manifest Lock

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`

## Context

- API route handlers receive untrusted external input through query parameters, route parameters, and request bodies.
- Directly consuming unvalidated request payloads in database operations risks runtime failures, data corruption, and unauthorized data manipulation.
- Multiple workflow endpoints require consistent validation of identifiers and structured JSON payloads prior to executing service logic.

## Problem Statement

Handling unvalidated HTTP request payloads and route parameters in route handlers introduces security vulnerabilities and runtime exceptions during downstream database interactions. An architectural constraint is required to guarantee strict runtime schema validation across all endpoint boundaries before data persistence.

## Decision

- **R-7221C302-001** MUST: Consumers MUST discover the project dependency manifest and lock artifact to resolve the exact locked version of Zod before implementing or modifying schemas.

## Policy Block

In scope:

- API route handlers accepting request bodies, route parameters, or query parameters for workflow operations.

Out of scope:

- Internal utility modules and static handlers that do not ingest external network inputs.

## Rationale

- Evidence across all workflow route handlers demonstrates uniform adoption of Zod safeParse validation before database interaction.
- Centralizing request schemas into dedicated validation modules prevents duplicate validation logic across endpoints.
- Using non-throwing safeParse calls allows route handlers to return clear, structured error responses when validation fails.

## Consequences

Positive:

- Guarantees runtime boundary type safety and payload sanitization before database access.
- Decouples schema validation definitions from HTTP route handling logic.
- Provides predictable and structured validation error handling via non-throwing parsing.

Negative:

- Requires maintaining schema definitions alongside persistence layer models.
- Introduces parsing computational overhead during incoming network request processing.

## Alternatives

- Manual conditional branching and inline property validation (rejected)
  Rejected because: Manual property verification is error-prone, verbose, and difficult to keep synchronized across evolving API boundaries.
  When valid: When endpoints receive unconstrained binary streams or arbitrary unstructured data payloads.
- Compile-time type assertions without runtime schema parsing (rejected)
  Rejected because: Compile-time types are erased at runtime and provide zero boundary protection against malformed or malicious network payloads.
  When valid: When exchanging data exclusively between trusted internal in-memory components.

## Risks

- Schema drift between persistence models and API request schemas.
  Mitigation: Establish schema alignment checks and shared type definitions between domain models and API validation schemas.
  Owner: Backend Engineering Team
- Parsing latency on high-throughput route handlers.
  Mitigation: Keep validation schemas strictly scoped to boundary fields without redundant nested transformations.
  Owner: Platform Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define reusable request schemas in dedicated feature validation modules to maintain clean separation between transport contracts and business operations.
- Handle parsing failures explicitly by inspecting the safeParse result object and returning standardized error responses before domain logic executes.

## Continuation Context

Verify commands:

- Discover and execute the project test suite to confirm that valid payloads are accepted and invalid inputs are rejected with appropriate error responses.
- Discover and execute the repository static analysis and type verification scripts to verify that schema contracts match route handler types.

Accept when:

- All route handlers validate parameters and payloads with schema parsers prior to executing domain logic.
- Validation failures produce deterministic error responses and pass all automated test suites without type errors.

## Enforcement

- Verified by: Automated test suites executed during continuous integration validating schema adherence and error responses.
- Verified by: Peer code review verifying that all route handlers parse input before executing database queries.
- Violation handling: Pull requests that extract request parameters or bodies without schema parsing will be blocked from merging.
- Exception process: Exceptions require an architectural waiver documented in the change request and approved by the lead architect.
