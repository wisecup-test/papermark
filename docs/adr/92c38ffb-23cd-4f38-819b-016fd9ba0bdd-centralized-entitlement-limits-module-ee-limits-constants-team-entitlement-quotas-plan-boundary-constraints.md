---
version: 2
name: 92c38ffb-23cd-4f38-819b-016fd9ba0bdd-centralized-entitlement-limits-module-ee-limits-constants-team-entitlement-quotas-plan-boundary-constraints
description: "Centralized Entitlement Limits Module (@/ee/limits/constants): Team Entitlement Quotas Plan Boundary Constraints"
metadata:
  actual:
    adr_id: 92c38ffb-23cd-4f38-819b-016fd9ba0bdd
    status: accepted
    candidate_group_id: 1a2a6d61-27d0-4177-9958-6f6cd6f61b84
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/stripe/webhooks/**
      - pages/api/teams/**
---

# Centralized Entitlement Limits Module (@/ee/limits/constants): Team Entitlement Quotas Plan Boundary Constraints

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/stripe/webhooks/**`
- `pages/api/teams/**`

## Context

- Team subscription lifecycles require consistent entitlement limits across both interactive team creation and automated billing webhook events.
- Multiple endpoints interact with team plan allocations, including checkout completions, subscription updates, and subscription cancellations.
- Duplicating plan limits across distinct handlers creates entitlement drift and increases maintenance complexity during plan updates.

## Problem Statement

Managing feature quotas and usage ceilings across disparate entry points—including user-initiated team registration, checkout session completions, subscription updates, and plan cancellations—risks entitlement drift and inconsistent boundary enforcement if quota constants are duplicated across endpoints.

## Decision

- **R-92C38FFB-001** MUST: All team entitlement quotas and plan boundary constraints MUST be sourced directly from the `@/ee/limits/constants` module rather than defined locally within service endpoints.

## Policy Block

In scope:

- Team provisioning routines, subscription lifecycle event handlers, and entitlement quota assignment workflows.
- All services and handlers updating team subscription tiers and persistent limit configurations.

Out of scope:

- Unauthenticated public landing endpoints that do not manipulate team plan states or entitlement limits.
- Third-party billing client network connection parameters and external provider authentication configurations.

Exceptions:

- **EXC-001** Ad-hoc enterprise agreements require negotiated resource quotas that diverge from standard plan tiers
  Approval: Engineering leadership and product architecture review
  Documentation: Document custom quota configurations directly within customer enterprise team metadata

## Rationale

- Centralizing quota and tier limit definitions in an internal limits module provides a single authoritative source for entitlements across the application.
- Synchronizing limit definitions onto team records during subscription lifecycle events guarantees consistent feature enforcement across synchronous and asynchronous execution paths.
- Utilizing structured clones of predefined limit constants prevents accidental in-memory mutation across concurrent team operations.

## Consequences

Positive:

- Single source of truth for plan tier limits across asynchronous webhook events and synchronous provisioning APIs.
- Eliminates inconsistent entitlement states between newly registered teams and teams upgraded through checkout sessions.
- Decouples billing provider webhook processing from arbitrary hardcoded quota values.

Negative:

- Persisting limit snapshots onto team records requires active migration or synchronization routines when base plan constants change.
- Internal module exports couple billing webhook execution paths to application-specific entitlement structures.

## Alternatives

- Inline quota definitions declared directly inside individual endpoint handlers (rejected)
  Rejected because: Leads to entitlement drift and maintenance overhead when plan limits change across billing and provisioning lifecycles
  When valid: One-off prototyping spikes with no persistence or multi-endpoint lifecycle coordination
- Dynamic database lookup of plan limits on every request without persisting snapshots onto team records (rejected)
  Rejected because: Increases database query overhead and complicates grandfathered plan support or account-specific plan variations
  When valid: Systems where all accounts immediately adopt revised global limits without tier versioning or historical locks

## Risks

- Persistent team limit records may become out of sync with updated global tier constants if base defaults change.
  Mitigation: Implement administrative synchronization routines to update persisted team records when base tier constants change.
  Owner: engineering team
- Discrepancies between limit constant structures and data persistence schemas could cause runtime errors during team provisioning.
  Mitigation: Enforce static type contracts to ensure all exported limit objects satisfy the required persistence schema.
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
- Cloned limit objects assigned during team creation or tier transition must preserve structural integrity to prevent runtime mutation of shared limit instances.
- When modifying base plan limits within the centralized module, evaluate whether existing persisted team records require backward-compatible synchronization routines.

## Continuation Context

Verify commands:

- Discover the repository test execution script from the workspace configuration and execute the suite targeting entitlement limit synchronization and team provisioning.
- Discover the static analysis and type verification script from the package configuration and run it against all entitlement and billing handlers.

Accept when:

- All team provisioning and subscription transition tests pass with entitlement limits matching the centralized limit definitions.
- Static type analysis confirms that all persisted team limit assignments adhere to the structural types defined by the internal limits module.

## Enforcement

- Verified by: Automated test suites validating team plan mutations and webhook synchronization handlers.
- Verified by: Peer code reviews confirming all quota definitions are imported from the centralized limits module.
- Violation handling: Pull requests introducing hardcoded limit structures or inline quota bypasses will fail review and automated verification.
- Violation handling: Violations detected in repository builds must be refactored to consume centralized exports before merging.
- Exception process: Submit an architectural review request outlining the commercial or technical rationale for bespoke plan quota overrides.
- Exception process: Obtain approval from engineering leadership and document the custom entitlement configuration in team metadata.
