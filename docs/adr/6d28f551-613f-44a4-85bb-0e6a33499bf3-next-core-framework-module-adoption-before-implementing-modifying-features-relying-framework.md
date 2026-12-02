---
version: 2
name: 6d28f551-613f-44a4-85bb-0e6a33499bf3-next-core-framework-module-adoption-before-implementing-modifying-features-relying-framework
description: "Next Core Framework Module Adoption: Before Implementing Modifying Features Relying Framework"
metadata:
  actual:
    adr_id: 6d28f551-613f-44a4-85bb-0e6a33499bf3
    status: accepted
    candidate_group_id: b02eba2b-a266-4d59-8a69-22667ef626eb
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - ee/stripe/webhooks/**
      - lib/**
---

# Next Core Framework Module Adoption: Before Implementing Modifying Features Relying Framework

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `ee/features/**`
- `ee/limits/**`
- `ee/stripe/webhooks/**`
- `lib/**`

## Context

- The application architecture requires a unified runtime framework to coordinate server-side HTTP request handling, API routing, and user interface delivery across core and enterprise feature domains.
- Multiple distinct subsystem domains, including authentication pages, billing cancellation routes, dataroom operations, and webhook receivers, import and utilize the Next framework modules for request-response processing.
- Without an authoritative architectural decision establishing Next as the standard application framework, subsystem implementations risk introducing fragmented server runtimes or conflicting routing abstractions.

## Problem Statement

Diverse application components across standard and enterprise domains require a standardized server runtime and routing framework to handle HTTP endpoints, API transactions, and page rendering without proliferating bespoke server architectures or disparate routing patterns.

## Decision

- **R-6D28F551-001** MUST: Before implementing or modifying features relying on framework capabilities, engineers MUST consult the repository dependency manifest and lock artifact to resolve the exact locked version of the framework according to the lock-version grounding policy.

## Policy Block

In scope:

- All web application routes, HTTP API endpoints, authentication flows, and webhook ingestion handlers within core and enterprise modules.
- Server-side request guards, middleware layers, and presentation components interacting directly with framework runtime interfaces.

Out of scope:

- External third-party software development kits and independent data persistence client configurations that operate independently of HTTP request routing.
- Standalone CLI utilities, background task definitions, or decoupled database migration scripts that do not execute within the web application runtime.

Exceptions:

- **EXC-20-001** An asynchronous worker or detached background processing script must execute outside the HTTP request-response lifecycle.
  Approval: Architecture Review Board approval and lead platform engineer review
  Documentation: Document the architectural boundary, process isolation model, and communication protocol in the subsystem architecture documentation.

## Rationale

- Analysis of 37 files across standard and enterprise domains demonstrates comprehensive reliance on the Next core framework modules for route handling, page delivery, and API execution.
- Standardizing on a single full-stack runtime consolidates endpoint handling, simplifies security guard enforcement, and avoids duplicated web server configurations across feature boundaries.
- Explicitly binding application routing to the core framework runtime ensures consistent request lifecycle management, input validation hooks, and transactional boundary handling across all endpoints.

## Consequences

Positive:

- Unified architectural model across frontend views, backend API routes, and webhook processing endpoints.
- Simplified developer onboarding and shared patterns for authentication guards, error handling, and parameter validation.
- Streamlined maintenance by consolidating dependency updates and security patching onto a single core application runtime.

Negative:

- Architectural coupling to framework-specific routing conventions, server interfaces, and release upgrade lifecycles.
- Constraints on long-running compute jobs within HTTP request cycles, necessitating separate background execution infrastructure.

## Alternatives

- Decoupled standalone microservices using disparate HTTP server runtimes for core features and enterprise modules. (rejected)
  Rejected because: Introducing multiple standalone web server engines increases operational overhead, duplicates authentication guards, and fragments shared domain models across repositories.
  When valid: When distinct enterprise subsystems require independent scaling characteristics, isolated deployability, or heterogeneous programming languages.
- Separate single-page application frontend and standalone Express or Fastify backend API servers. (rejected)
  Rejected because: Maintaining separate client and server codebases adds deployment complexity and prevents cohesive co-location of route handlers and view presentation layers evidenced throughout the codebase.
  When valid: When the frontend client must support multiple non-web targets or when API services must be shared with native mobile applications without unified routing.

## Risks

- Breaking changes or deprecated server interfaces introduced during major framework runtime upgrades.
  Mitigation: Enforce strict dependency lock-version grounding, evaluate framework migration guides prior to version increments, and maintain regression test coverage across all route handlers.
  Owner: platform engineering team
- Accidental bleeding of server-only secrets or execution logic into client-facing modules.
  Mitigation: Strictly isolate server-only imports within dedicated server-side modules and route handlers, enforced via build-time module boundary linting.
  Owner: application security team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Inspect the dependency manifest and lock artifact to confirm the exact resolved version of the framework before implementing new routes or consuming server modules.
- Maintain clear separation between client-rendered components and server-executed route handlers, ensuring sensitive service credentials remain restricted to server runtime execution.
- Structure domain-specific route handlers within their respective feature namespaces to maintain modular ownership while sharing common runtime middleware guards.

## Continuation Context

Verify commands:

- Discover the project dependency manifest and lock artifact, and inspect the registered framework module version.
- Identify and execute the repository type-check and linting scripts to verify compliance with framework import boundaries.
- Run the automated test suite specified in the repository configuration to validate all route handlers and server runtime endpoints.

Accept when:

- All application route handlers and server modules import and execute within the approved core framework runtime without type or import errors.
- Repository linting, static analysis, and automated test commands pass cleanly without configuration violations.
- No unauthorized secondary HTTP server runtimes or incompatible routing frameworks are declared in the dependency manifest.

## Enforcement

- Verified by: Automated static analysis and linting checks executing in the continuous integration pipeline.
- Verified by: Mandatory peer code review for all new route additions, server module imports, and manifest modifications.
- Violation handling: Continuous integration build failure upon detection of unapproved web server frameworks or direct low-level socket listeners.
- Violation handling: Rejection of pull requests that bypass standard framework route handler conventions or lock-version grounding rules.
- Exception process: Submit an architectural exception request detailing technical justification, workload constraints, and isolation plans to the architecture review board.
- Exception process: Obtain formal sign-off from the platform lead and document approved exceptions with an expiration and review date.
