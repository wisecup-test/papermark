---
version: 2
name: c5103041-b7bf-4500-9521-d7b9d9591922-next-js-runtime-environment-variable-resolution-via-process-env-application-modules-access-runtime-environment-configuration
description: "Next.js Runtime Environment Variable Resolution via process.env: Application Modules Access Runtime Environment Configuration"
metadata:
  actual:
    adr_id: c5103041-b7bf-4500-9521-d7b9d9591922
    status: accepted
    candidate_group_id: b9388e27-9a55-4a99-8ca6-0138b78c4fdc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/**
      - ee/emails/**
      - ee/features/**
      - ee/stripe/**
      - lib/**
---

# Next.js Runtime Environment Variable Resolution via process.env: Application Modules Access Runtime Environment Configuration

Date: 2025-02-17
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `components/**`
- `ee/emails/**`
- `ee/features/**`
- `ee/stripe/**`
- `lib/**`

## Context

- Application features across client components, route handlers, background tasks, and utility modules require configuration values, external credentials, and deployment environment indicators.
- The framework provides native environment variable handling using process.env, with build-time substitution for client-side variables and runtime injection for server-side execution.
- Analysis of 129 codebase files reveals widespread reliance on direct process.env lookups for operational toggles, service endpoints, and environment tier switching.

## Problem Statement

Applications require a consistent and secure method to access runtime configuration, deployment tiers, and service secrets without leaking private credentials into browser bundles or introducing unwieldy configuration abstractions.

## Decision

- **R-C5103041-001** MUST: Application modules MUST access runtime environment configuration through the Next.js process.env interface, strictly separating client-exposed properties prefixed with NEXT_PUBLIC_ from server-only runtime secrets.

## Policy Block

In scope:

- All client and server code modules requiring runtime configuration, environment tier detection, or service credentials.

Out of scope:

- Static constants, build-time feature toggles determined entirely at compile time without environment injection, and non-configurable domain logic.

## Rationale

- Direct resolution through process.env leverages framework-native variable injection without requiring third-party configuration wrappers or initialization lifecycles.
- Differentiating client-exposed variables with specific prefixes prevents unintended disclosure of sensitive server secrets in client bundles.
- Consistent environment variable handling across 129 files establishes a uniform mental model for runtime configuration and environment differentiation.

## Consequences

Positive:

- Eliminates boilerplate configuration loaders and maintains alignment with native framework runtime behavior.
- Provides clear separation between public browser-safe values and protected server-only secrets.
- Enables uniform environment configuration across local development, testing, and production deployment tiers.

Negative:

- Direct variable access lacks centralized compile-time schema validation, creating potential for runtime failures if variables are missing.
- Decentralized lookups across numerous files can make auditing all active configuration requirements more difficult.

## Alternatives

- Centralized configuration service with schema validation at boot (rejected)
  Rejected because: Introduces startup latency, complex dependency wiring, and deviation from native framework bundling behavior across client and server boundaries.
  When valid: When strict schema enforcement at process launch is mandated across multiple distributed services.
- Dynamic remote configuration fetching via external API on every request (rejected)
  Rejected because: Adds network latency to route execution and creates an availability dependency on external configuration stores.
  When valid: When configuration values must update in real time without triggering deployment cycles.

## Risks

- Accidental exposure of sensitive server secrets to client-side bundles through improper variable prefixing.
  Mitigation: Automated linting rules and bundle analysis checks to reject client imports accessing unprefixed environment properties.
  Owner: engineering team
- Runtime failure caused by missing environment variables that are not detected until execution of rarely used code paths.
  Mitigation: Entry-point validation guards and runtime health checks for all critical operational variables.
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
- Isolate client-exposed variables by applying the designated framework prefix exclusively to non-sensitive values intended for browser consumption.
- Group related environment variable resolutions into domain-level configuration modules when multiple related variables govern a cohesive subsystem.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting scripts from the repository manifest to verify compliance with environment variable naming and access conventions.
- Discover and execute the type-checking and build verification scripts from the project manifest to ensure build-time environment variable substitution succeeds without errors.
- Discover and run the automated test suite scripts from the repository manifest to confirm that configuration resolution functions correctly across simulated environments.

Accept when:

- All environment variable accesses adhere to framework client and server visibility constraints without bundle leaks.
- Static analysis and build scripts execute without missing variable warnings or undeclared configuration access errors.
- Automated test suites pass across all targeted deployment environments.

## Enforcement

- Verified by: Continuous integration static analysis checks
- Verified by: Automated bundle inspection scripts
- Verified by: Peer code review
- Violation handling: Pull requests introducing unauthorized environment variable access or missing prefix compliance must be blocked until remediated.
- Exception process: Architectural review approval documented in an issue tracker exception ticket prior to merging.
