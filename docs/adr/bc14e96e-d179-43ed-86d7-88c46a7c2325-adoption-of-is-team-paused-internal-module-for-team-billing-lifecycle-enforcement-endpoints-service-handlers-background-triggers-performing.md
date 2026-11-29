---
version: 2
name: bc14e96e-d179-43ed-86d7-88c46a7c2325-adoption-of-is-team-paused-internal-module-for-team-billing-lifecycle-enforcement-endpoints-service-handlers-background-triggers-performing
description: "Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Endpoints Service Handlers Background Triggers Performing"
metadata:
  actual:
    adr_id: bc14e96e-d179-43ed-86d7-88c46a7c2325
    status: accepted
    candidate_group_id: 2a062ade-7cf5-403d-9d64-d917922ade3a
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/templates/api/datarooms/**
      - lib/api/**
      - lib/webhook/triggers/**
      - pages/api/**
---

# Adoption of is-team-paused Internal Module for Team Billing Lifecycle Enforcement: Endpoints Service Handlers Background Triggers Performing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/templates/api/datarooms/**`
- `lib/api/**`
- `lib/webhook/triggers/**`
- `pages/api/**`

## Context

- Team subscription lifecycles include paused states where resource mutations and file uploads must be blocked.
- The architecture encompasses diverse execution contexts including API routes, custom file streaming servers, and asynchronous trigger handlers.
- Decentralized status checks risk inconsistent enforcement of subscription boundaries and potential billing evasion.

## Problem Statement

When a team account enters a paused subscription state, failing to uniformly halt data modifications, document ingestion, and background asset generation across diverse entry points risks resource abuse, billing circumvention, and data inconsistencies. A unified, reusable mechanism is required to reliably verify team operational status before any state-modifying action proceeds.

## Decision

- **R-BC14E96E-001** MUST: All endpoints, service handlers, and background triggers performing state mutations or resource ingestion for a team MUST evaluate team suspension status using the is-team-paused module prior to executing domain logic.

## Policy Block

In scope:

- All API endpoints accepting write operations, updates, duplications, or deletions scoped to a team.
- All file upload and streaming ingestion handlers receiving team documents.
- All background triggers and asynchronous processors generating team-scoped resources.

Out of scope:

- Public unauthenticated read endpoints that do not query or mutate paused team resources.
- System administrative maintenance operations performed outside tenant workflows.

## Rationale

- Observed across 21 files, the internal is-team-paused module provides a unified interface for evaluating team suspension states.
- Invoking isTeamPausedById directly within request handlers ensures that standard routes, custom upload servers, and asynchronous triggers share identical authorization constraints.
- Centralizing status evaluation logic into an internal module allows future modifications to billing pause policies without refactoring individual domain controllers.

## Consequences

Positive:

- Guarantees consistent subscription lifecycle enforcement across standard routes, streaming upload protocols, and background workers.
- Centralizes pause logic and team status evaluation into a single tested internal module.
- Prevents resource exhaustion and billing bypass from paused or canceled accounts.

Negative:

- Requires explicit invocation within every new write handler, placing burden on engineering discipline.
- Adds a database status evaluation step to the execution lifecycle of team-scoped operations.

## Alternatives

- Inline database queries checking pause status attributes in each individual route handler (rejected)
  Rejected because: Causes duplicated querying logic, inconsistent error formatting, and high maintenance overhead across dozens of endpoints.
  When valid: Single-endpoint proof-of-concept prototypes with no shared modules.
- Framework-level global middleware intercepting HTTP requests (rejected)
  Rejected because: Fails to govern background workers, asynchronous triggers, and custom upload protocol servers that operate outside standard web request pipelines.
  When valid: Monolithic web applications where all traffic strictly passes through identical request gateways.

## Risks

- Developers creating new team mutation endpoints might omit calling the pause check.
  Mitigation: Enforce static analysis and pull request review to verify that all newly introduced team mutation routes invoke the pause check.
  Owner: Engineering Team
- Increased database lookups on high-frequency endpoints evaluating pause status.
  Mitigation: Maintain efficient indexed lookups or short-lived caching for team pause status.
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
- Integrate isTeamPausedById at the earliest validation stage of request processing, immediately following tenant authentication and authorization.
- Ensure asynchronous background triggers and streaming file transfer handlers execute pause status checks before initializing storage operations or heavy compute tasks.

## Continuation Context

Verify commands:

- grep -r "isTeamPaused" .
- echo "Discover and execute test suite covering team pause verification across endpoints"

Accept when:

- All test suites verifying team mutation handlers confirm that paused teams receive access-denied responses.
- Static code analysis verifies that all team-scoped creation, update, and upload handlers invoke isTeamPausedById.

## Enforcement

- Verified by: Continuous integration test suites verifying access rejection for paused teams across mutation endpoints.
- Verified by: Automated code inspection and pull request review verifying invocation of pause checks in new write routes.
- Violation handling: Pull requests introducing team mutations without pause verification are blocked from merging.
- Violation handling: Discovered unvalidated mutation paths are treated as high-priority defects and remediated immediately.
- Exception process: Exceptions require documented technical justification demonstrating read-only operations and approval from the technical lead.
