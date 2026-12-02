---
version: 2
name: d7f3b446-d225-4e56-92ca-f2c26c86bfa9-internal-feature-flags-module-lib-featureflags-adoption-for-entitlement-and-capability-gating-feature-definitions-tenant-plan-entitlement-resolutions
description: "Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Feature Definitions Tenant Plan Entitlement Resolutions"
metadata:
  actual:
    adr_id: d7f3b446-d225-4e56-92ca-f2c26c86bfa9
    status: accepted
    candidate_group_id: 05221b10-4ebe-459b-b869-3cdcf9ba47ff
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/storage/**
      - ee/limits/**
      - lib/api/**
      - lib/featureFlags/**
      - lib/hooks/**
      - pages/api/**
---

# Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Feature Definitions Tenant Plan Entitlement Resolutions

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `ee/features/storage/**`
- `ee/limits/**`
- `lib/api/**`
- `lib/featureFlags/**`
- `lib/hooks/**`
- `pages/api/**`

## Context

- Multiple application layers, including HTTP request handlers, asynchronous document processing routines, and user interface hooks require conditional behavior based on tenant entitlements and release states.
- Dispersed, ad-hoc entitlement checks across service handlers lead to inconsistent permission enforcement, untracked feature availability, and duplicated plan validation logic.
- The application adopts a dedicated internal feature flags module to standardize feature definitions, encapsulate tenant subscription constraints, and expose uniform evaluation mechanisms across server and client boundaries.

## Problem Statement

Without a centralized module for feature flagging, service endpoints and client components independently implement custom checks against tenant subscription plans and feature toggles. This decentralization creates divergent gating rules, increases the risk of unauthorized access to restricted features, and complicates releasing or deprecating functionality across distributed workflows.

## Decision

- **R-D7F3B446-001** MUST: Feature definitions and tenant plan entitlement resolutions MUST be encapsulated within dedicated flag definitions rather than implemented as inline conditional comparisons against tenant attributes in request handlers.

## Policy Block

In scope:

- All server-side HTTP request handlers evaluating tenant capabilities or feature availability
- Asynchronous background processing tasks and external worker jobs requiring conditional feature activation
- Client-side components and hooks presenting plan-gated interfaces or behaviors

Out of scope:

- Low-level database access layer operations that enforce structural schema integrity rather than business capability toggles
- Static public marketing views that do not depend on tenant context or authenticated session entitlements

## Rationale

- Centralizing capability gates in the dedicated feature flags module ensures uniform enforcement across heterogeneous entrypoints, including server handlers, background tasks, and user interface hooks.
- Decoupling business capability names from subscription tier structures allows tier packaging and plan definitions to evolve without refactoring operational code across service boundaries.
- A standard evaluation module provides a single integration surface for caching, observability, and remote flag synchronization.

## Consequences

Positive:

- Consistent entitlement enforcement across server endpoints, asynchronous worker routines, and client rendering
- Clear separation of concern between tenant billing plan structures and application feature availability
- Reduced duplication of authorization checks across route handlers

Negative:

- Introduction of an intermediate evaluation layer that all feature-gated code paths must depend upon
- Potential runtime overhead when evaluating complex plan constraints across high-frequency endpoints without local caching

## Alternatives

- Direct inline plan attribute checking within individual route handlers and components (rejected)
  Rejected because: Causes tight coupling between business logic and subscription schemas, resulting in scattered entitlement logic and high maintenance overhead when plan rules change
  When valid: Single-tenant applications or prototypes with static, non-tiered capability sets
- External cloud-managed feature flagging service integration across all environments (rejected)
  Rejected because: Adds external runtime network dependencies and operational cost for core tenant tier entitlements that can be resolved deterministically from local tenant state
  When valid: Scenarios requiring high-frequency percentage rollouts, user multivariate experimentation, or non-technical user marketing flag controls

## Risks

- Stale feature flag definitions accumulating across the codebase after features are universally released or deprecated
  Mitigation: Conduct periodic architectural reviews to retire obsolete flag wrappers and promote permanent capabilities directly into default workflows
  Owner: engineering team
- Evaluation latency or redundant database queries when computing tenant plan limits during request lifecycles
  Mitigation: Encapsulate resolution within memoized helpers and utilize client-side caching hooks for repeated evaluations within the same context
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
- Define individual feature predicates within dedicated modules under the centralized feature flags namespace, exporting specific evaluation functions for consumption by request handlers and background routines.
- Ensure client interfaces leverage the dedicated caching hook to synchronize feature flag states from the server evaluation endpoint while avoiding request waterfalls.

## Continuation Context

Verify commands:

- Discover the project test execution script from the repository manifest and run test suites covering feature flag evaluation modules and protected route handlers.
- Discover the static analysis and linting scripts from the repository manifest to verify that no route handlers import direct plan attributes for capability gating.

Accept when:

- All unit and integration tests for feature flag evaluation predicates pass with complete coverage of allowed and restricted scenarios.
- Static analysis confirms feature gating logic is imported exclusively from the centralized feature flags module across route handlers and client components.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test and static analysis suites
- Verified by: Mandatory peer code reviews validating that new feature gates use the centralized feature flags module rather than inline plan checks
- Violation handling: Pull requests introducing direct plan checks or bypassing the feature flags module must be blocked until refactored
- Exception process: Exceptions for one-off administrative scripts or migrations must be submitted with written architectural justification and approved by the lead architect
