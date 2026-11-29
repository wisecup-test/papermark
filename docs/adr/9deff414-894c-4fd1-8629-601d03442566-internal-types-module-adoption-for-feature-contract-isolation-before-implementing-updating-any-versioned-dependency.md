---
version: 2
name: 9deff414-894c-4fd1-8629-601d03442566-internal-types-module-adoption-for-feature-contract-isolation-before-implementing-updating-any-versioned-dependency
description: "Internal ./types Module Adoption for Feature Contract Isolation: Before Implementing Updating Any Versioned Dependency"
metadata:
  actual:
    adr_id: 9deff414-894c-4fd1-8629-601d03442566
    status: accepted
    candidate_group_id: 07a707e9-535d-42ca-9c42-d8d955dc9b76
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/**
      - lib/integrations/slack/**
      - lib/webhook/**
---

# Internal ./types Module Adoption for Feature Contract Isolation: Before Implementing Updating Any Versioned Dependency

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/**`
- `lib/integrations/slack/**`
- `lib/webhook/**`

## Context

- Multiple domain and feature directories require structured type definitions for payloads, step configurations, and integration contracts.
- Centralizing all domain types into a monolithic global contract file leads to tight coupling, namespace collisions, and cross-boundary dependency tangles across modules.
- Co-locating contracts within a dedicated internal module specifier ./types allows feature implementations to separate data contracts from runtime execution logic.
- Feature components such as webhook dispatchers, workflow engines, integration clients, and task processors consistently isolate their structural types within local module boundaries.

## Problem Statement

Uncoordinated placement of interface definitions, payload schemas, and configuration models leads to circular dependencies, leaky domain abstractions, and tight coupling between independent domain services. A standardized architectural convention is required to isolate local data contracts within discrete feature boundaries while preserving type safety across feature implementations.

## Decision

- **R-9DEFF414-001** MUST: Before implementing or updating any versioned dependency that provides underlying typing or runtime infrastructure, consumers MUST discover the project resolution lock artifact and verify the exact resolved dependency version against official documentation.

## Policy Block

In scope:

- Domain modules, workflow execution handlers, external integration clients, and background task processors that declare or consume structured contracts.
- Feature directories containing multiple implementation files that share local contract representations.

Out of scope:

- Trivial utility modules with no multi-file domain contract requirements.
- Shared cross-cutting core primitives distributed through repository-wide top-level library paths.

Exceptions:

- **EXC-20-001** A single-file script or self-contained utility has no downstream consumers and requires no multi-file type sharing
  Approval: Domain Module Lead
  Documentation: Inline architecture comments in the source implementation file

## Rationale

- Evidence across integration handlers, background queue triggers, workflow engines, and webhook pipelines shows consistent adoption of the ./types internal module across eight observed files.
- Encapsulating contracts within a co-located ./types module prevents circular references between execution files and simplifies local refactoring without impacting external modules.
- Localizing type contracts enhances developer discoverability while maintaining clear separation between contract declaration and execution logic.

## Consequences

Positive:

- Establishes a predictable, standardized contract boundary across feature modules and integration handlers.
- Eliminates circular dependency hazards between sibling operational files within the same feature directory.
- Facilitates independent testing and validation schema alignment against isolated type definitions.

Negative:

- Increases the total number of files within feature directories by requiring dedicated contract modules.
- Requires discipline during cross-domain refactoring to avoid leaking private feature types across boundaries.

## Alternatives

- Monolithic centralized repository-level type declaration store (rejected)
  Rejected because: Creates high coupling across unrelated feature domains, introduces merge contention, and obscures local domain encapsulation.
  When valid: Global primitive scalars and universally shared cross-cutting application types.
- Inline type declarations within operational execution files (rejected)
  Rejected because: Causes duplicate contract definitions, increases file size, and creates tight coupling when multiple sibling handlers must consume identical contracts.
  When valid: Single-use internal helper functions that are never exposed outside a single implementation file.

## Risks

- Developers may inadvertently import private ./types contracts from outside the owning domain directory, bypassing domain boundaries.
  Mitigation: Implement static boundary linting rules to restrict relative imports to the enclosing feature directory.
  Owner: Engineering Team
- Contract definitions in ./types may drift from runtime validation schemas if not kept in sync.
  Mitigation: Enforce type inference or static compilation checks connecting runtime validation schemas with structural types.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Co-locate the ./types module at the root of the specific feature directory, declaring all input payloads, state models, and configuration interfaces needed by sibling files.
- Export all types explicitly and ensure the ./types module does not export runtime values other than immutable contract enumerations or constant descriptors where strictly necessary.

## Continuation Context

Verify commands:

- Discover and run the repository type-checking script from the project manifest to ensure all module contract references resolve without compilation errors.
- Discover and run the project static analysis boundary linting script to ensure no forbidden deep imports cross private domain boundaries.

Accept when:

- The project type-checking verification script completes with zero errors across all feature directories.
- Static analysis checks pass with zero boundary violations regarding local module imports.

## Enforcement

- Verified by: Automated continuous integration checks executing repository type verification and architectural boundary linting.
- Verified by: Peer code review verifying that new feature contracts reside in the designated local types module.
- Violation handling: Pull requests with circular imports or cross-boundary deep imports into private feature modules will be blocked from merging until corrected.
- Exception process: Submit an architectural review request with justification to the engineering team for cross-domain contract sharing exceptions.
