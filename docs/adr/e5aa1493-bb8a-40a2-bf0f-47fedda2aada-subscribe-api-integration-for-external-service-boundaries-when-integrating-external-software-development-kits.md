---
version: 2
name: e5aa1493-bb8a-40a2-bf0f-47fedda2aada-subscribe-api-integration-for-external-service-boundaries-when-integrating-external-software-development-kits
description: "subscribe API Integration for External Service Boundaries: When Integrating External Software Development Kits"
metadata:
  actual:
    adr_id: e5aa1493-bb8a-40a2-bf0f-47fedda2aada
    status: accepted
    candidate_group_id: fd9653b8-8fb6-47f7-bb1e-03f7b135c9b0
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# subscribe API Integration for External Service Boundaries: When Integrating External Software Development Kits

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`

## Context

- The codebase coordinates external integration boundaries across user lifecycle events, interactive communication services, and scheduled tasks.
- Static analysis identified direct calls to external boundary functions including subscribe across distinct modules handling user onboarding and email confirmation.
- These integration calls execute directly within request and task lifecycles without a unified message broker or queue abstraction layer.
- Inconsistent boundary handling creates coupling between application workflows and third-party API reliability.

## Problem Statement

Direct invocations of external integration APIs such as subscribe across disparate route handlers introduce tight coupling between synchronous application execution paths and third-party services. Without formalized boundary isolation and decoupled message handling, transient external failures and latency spikes degrade core user workflows and produce inconsistent integration architectures across separate domain modules.

## Decision

- **R-E5AA1493-001** MUST: When integrating external software development kits or boundary libraries, the engineering team MUST inspect the repository dependency configuration to identify the resolved version and verify that all invoked functions exist in that version before implementation.

## Policy Block

In scope:

- All backend handlers, background tasks, and API routes that interact with external service boundaries or dispatch asynchronous messages.

Out of scope:

- Internal database queries and direct synchronous state updates within the core persistence layer.

Exceptions:

- **EXC-27-001** Synchronous validation or health check endpoints require immediate inline response without external side effects.
  Approval: Lead Architect
  Documentation: Record the architectural justification within the integration service module documentation.

## Rationale

- Direct inline execution of external boundary calls across route handlers increases vulnerability to downstream service outages and rate limits.
- Standardizing boundary adapters isolates external provider interfaces and allows failure handling policies to be applied consistently.
- Preventing conflation between domain-specific communication functions and generalized message queues preserves clear domain boundaries.

## Consequences

Positive:

- Improved isolation between external service provider integrations and primary route execution logic.
- Consistent error handling and failure mitigation across background and foreground boundary calls.
- Cleaner domain boundaries preventing disparate operations from sharing inappropriate abstractions.

Negative:

- Additional boilerplate required to define dedicated adapter boundaries for external service calls.
- Increased indirection when tracing external API integration logic through boundary layers.

## Alternatives

- Adopt a centralized message queue broker for all external boundary dispatches (rejected)
  Rejected because: Introducing a dedicated message broker adds unnecessary operational complexity for simple audience subscription updates and direct synchronous communication flows.
  When valid: Valid when asynchronous throughput requirements exceed direct execution capacity and require complex durable retry topologies.
- Retain inline third-party API calls across individual route handlers without adapters (rejected)
  Rejected because: Inline calls tightly couple request lifecycles to external service availability and duplicate integration logic across unrelated modules.
  When valid: Valid for disposable prototypes or single-purpose scripts with no long-term maintenance requirements.

## Risks

- External service latency during boundary execution may delay overall request completion if not handled asynchronously.
  Mitigation: Enforce asynchronous execution or background worker scheduling for all side-effecting boundary dispatches.
  Owner: Engineering Team
- Third-party SDK interface updates may introduce breaking changes across boundary adapters.
  Mitigation: Verify exact locked versions and interface signatures against repository dependency lock configurations before applying updates.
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
- Isolate external API calls into dedicated integration service modules that handle authentication, payload formatting, and error logging.
- Use background processing for non-critical external boundary calls and notifications.

## Continuation Context

Verify commands:

- Discover the project test execution script from the repository manifest and execute integration boundary test suites to verify adapter behavior.
- Discover the project static analysis and linting script from repository configuration and execute it to verify boundary isolation constraints.

Accept when:

- All boundary test suites pass without unhandled rejections during external integration calls.
- Static analysis reports zero boundary isolation errors across integration adapters.

## Enforcement

- Verified by: Automated code analysis in continuous integration pipelines checking for unhandled external boundary calls.
- Verified by: Peer code reviews verifying architectural compliance with boundary adapter patterns.
- Violation handling: Pull requests containing direct unencapsulated external boundary calls will be blocked from merging.
- Violation handling: Detected violations must be refactored into designated boundary adapters prior to approval.
- Exception process: Submit an architectural review request outlining technical constraints that necessitate direct inline integration.
- Exception process: Obtain explicit sign-off from the technical lead and record the exception in the module documentation.
