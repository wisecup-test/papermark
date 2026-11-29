---
version: 2
name: b9371a8d-b727-4b79-bd10-ea7426354f52-adoption-of-next-server-for-server-route-handlers-and-middleware-before-introducing-modifying-code-depending-next
description: "Adoption of next/server for Server Route Handlers and Middleware: Before Introducing Modifying Code Depending Next"
metadata:
  actual:
    adr_id: b9371a8d-b727-4b79-bd10-ea7426354f52
    status: accepted
    candidate_group_id: f06bd313-ed5e-4d65-a027-1c5a54f1834c
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/api/**
      - lib/auth/**
      - lib/middleware/**
---

# Adoption of next/server for Server Route Handlers and Middleware: Before Introducing Modifying Code Depending Next

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `lib/api/**`
- `lib/auth/**`
- `lib/middleware/**`

## Context

- Analysis of the project codebase reveals widespread adoption of the next/server module across 51 endpoint files for request dispatching, route handling, and middleware.
- HTTP endpoints and middleware components require unified server abstractions to inspect incoming headers, manage cookies, and assemble responses across diverse deployment targets.
- Standardizing on a single core server module avoids conflicting response patterns, simplifies maintenance, and aligns server code with the hosting framework architecture.

## Problem Statement

Without a standardized server module abstraction for HTTP route handlers and middleware, backend endpoints risk introducing fragmented request parsing, inconsistent response construction, and incompatible runtime interfaces.

## Decision

- **R-B9371A8D-001** MUST: Before introducing or modifying code depending on next/server, engineers MUST discover the dependency manifest and inspect the authoritative lock artifact in the repository to determine and adhere to the exact resolved framework version.

## Policy Block

In scope:

- All server-side API route handlers providing endpoint capabilities
- All edge and server middleware handlers processing incoming requests

Out of scope:

- Client-side browser components and client state stores
- External standalone worker processes operating outside the web framework runtime

Exceptions:

- **EXC-20-001** Third-party protocol adapter handlers require raw runtime stream access not supported by next/server abstractions
  Approval: Architecture review board approval
  Documentation: Documented reasoning and stream lifecycle audit within the implementation module documentation

## Rationale

- Static analysis across 51 endpoint modules confirms pervasive adoption of next/server for routing and middleware capabilities, establishing it as the standard server runtime layer.
- Standardizing on next/server provides uniform request lifecycle handling, consistent cookie and header manipulation, and compatibility across varied server runtime deployment targets.
- Centralizing on next/server avoids fragmented HTTP handling paradigms and prevents impedance mismatches between middleware processing and route handlers.

## Consequences

Positive:

- Provides a cohesive, framework-native interface for HTTP operations across all server endpoints.
- Simplifies header, cookie, and redirect manipulation across route handlers and middleware layers.
- Maintains compatibility across deployment targets supported by the web framework runtime.

Negative:

- Couples server endpoint logic to the framework-specific next/server module interfaces.
- Requires strict lock version synchronization across dependency updates to prevent subtle server behavior shifts.

## Alternatives

- Direct usage of underlying platform HTTP server primitives (rejected)
  Rejected because: Bypassing next/server breaks portability across deployment environments and duplicates header and response normalization logic.
  When valid: Valid only in standalone daemons operating completely outside the web framework runtime.
- Adopting third-party micro-framework routing libraries inside route handlers (rejected)
  Rejected because: Introduces redundant routing abstractions and increased dependency overhead when the framework already supplies native server handling via next/server.
  When valid: Valid when legacy multi-framework services are being migrated incrementally.

## Risks

- Framework upgrades may deprecate or alter specific next/server response or request APIs.
  Mitigation: Adhere to the lock-version grounding process to verify API signatures against official documentation before performing framework upgrades.
  Owner: Backend Engineering Team
- Leaking server-only abstractions into client bundles if module boundary rules are violated.
  Mitigation: Enforce module isolation boundaries through repository build checks and static analysis.
  Owner: Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Route handlers and middleware handlers should import next/server directly to construct responses and extract incoming request metadata.
- When returning responses, prefer dedicated response constructors from next/server rather than returning bare untyped response objects.

## Continuation Context

Verify commands:

- Discover and run the project repository linting suite to ensure all route and middleware files correctly import next/server.
- Discover and execute the repository type-checking script to confirm next/server API usage aligns with the resolved dependency types.
- Discover and run the repository test suite to validate route handler and middleware response behaviors.

Accept when:

- All server route handlers and middleware modules import HTTP abstractions from next/server.
- The project repository type-checker and linting suites pass without errors related to server module interfaces.
- Automated integration tests verify successful response generation and header handling across all endpoints.

## Enforcement

- Verified by: Automated static analysis and type verification checks in continuous integration pipelines.
- Verified by: Peer code review for all modifications affecting route handlers and middleware dispatchers.
- Violation handling: Pull requests attempting to introduce custom or platform-native HTTP response constructors will be blocked in code review.
- Violation handling: Violations discovered during static analysis will fail continuous integration builds.
- Exception process: Submit an architectural review request outlining technical constraints that prevent next/server adoption for approval by lead backend architects.
