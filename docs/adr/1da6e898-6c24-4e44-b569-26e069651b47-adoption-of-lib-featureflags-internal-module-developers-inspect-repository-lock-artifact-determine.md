---
version: 2
name: 1da6e898-6c24-4e44-b569-26e069651b47-adoption-of-lib-featureflags-internal-module-developers-inspect-repository-lock-artifact-determine
description: "Adoption of @/lib/featureFlags Internal Module: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 1da6e898-6c24-4e44-b569-26e069651b47
    status: accepted
    candidate_group_id: a2df211e-f64c-4068-916b-2522e61a7dfa
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/featureFlags/**
      - pages/api/teams/**
---

# Adoption of @/lib/featureFlags Internal Module: Developers Inspect Repository Lock Artifact Determine

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `lib/featureFlags/**`
- `pages/api/teams/**`

## Context

- Multiple API endpoints require consistent gating of domain actions based on team subscriptions and operational flags.
- The codebase establishes centralized feature flag definitions co-located with plan messaging integrations.
- Direct inline conditional checks in route handlers lead to entitlement discrepancies and fragmented error messaging.

## Problem Statement

Ad-hoc entitlement checks and scattered conditional statements across API routes lead to inconsistent feature access enforcement, duplicate billing messaging logic, and fragile refactoring when subscription tiers change.

## Decision

- **R-1DA6E898-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved dependency versions before integrating third-party dependencies into the feature flags architecture.

## Policy Block

In scope:

- All endpoint handlers and services introducing conditional feature gates or plan-based capability restrictions

Out of scope:

- Unconditional core domain logic that operates identically across all customer tiers and environments

Exceptions:

- **EXC-20-001** A critical emergency patch requires temporary bypass of flag evaluation during an active incident
  Approval: Lead Architect or Engineering Director
  Documentation: Incident response ticket detailing the temporary bypass and rollback plan

## Rationale

- Centralizing feature gating within @/lib/featureFlags standardizes entitlement checks across disparate backend handlers.
- Coordinating feature flags with plan messaging decouples endpoint logic from customer-facing billing upgrade communications.
- Modular flag definitions isolate distinct capabilities into individual units, simplifying testing and eventual flag retirement.

## Consequences

Positive:

- Ensures unified enforcement of feature access rules across all API routes
- Simplifies deprecation and modification of plan-gated capabilities
- Standardizes upgrade messaging returned when encountering plan boundaries

Negative:

- Introduces an additional layer of module indirection for conditional logic
- Requires maintaining discrete flag definition modules as features evolve

## Alternatives

- Inline plan checks directly inside route handlers (rejected)
  Rejected because: Duplicates billing logic across multiple endpoints and risks inconsistent entitlement enforcement across routes
  When valid: Valid when prototyping single-file disposable proofs of concept outside production services
- External hosted feature flag software-as-a-service (rejected)
  Rejected because: Introduces external network latency and runtime availability dependencies for core billing plan checks
  When valid: Valid when conducting fine-grained percentage rollouts or multivariant user interface experiments

## Risks

- Coupling between feature flags and billing messaging modules could create circular dependencies if improperly structured
  Mitigation: Enforce unidirectional dependency flow where feature flag modules import plan messaging but plan messaging never imports feature flags
  Owner: engineering team
- Stale feature flags accumulate over time, increasing cognitive load and maintenance burden
  Mitigation: Establish periodic audits to retire fully rolled-out flags and prune obsolete modules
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
- Organize each feature flag definition within dedicated modules beneath the feature flag namespace.
- Ensure flag evaluation returns structured outcomes enabling calling routes to trigger consistent billing upgrade workflows.

## Continuation Context

Verify commands:

- discover_test_runner && run_feature_flag_test_suite
- discover_linter && run_linter_on_feature_flag_modules
- discover_typechecker && run_typecheck

Accept when:

- All feature flag unit tests pass without errors.
- Static type analysis and module linting pass across all feature flag definitions and consumer endpoints.
- No direct inline plan checks exist outside the designated feature flags module.

## Enforcement

- Verified by: Automated continuous integration checks verifying module imports and passing unit tests
- Verified by: Peer code reviews ensuring all plan-restricted endpoints invoke feature flag evaluations
- Violation handling: Pull requests introducing bypasses or direct inline checks are blocked until refactored to use the feature flags module
- Exception process: Formal architectural review submission documented in the repository issue tracker with approval from technical leadership
