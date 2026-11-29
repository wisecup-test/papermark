---
version: 2
name: fd693b2a-4817-4be9-8b82-6f38576e5f56-adoption-of-lib-webhook-send-webhooks-for-outbound-webhook-dispatch-outbound-webhook-event-dispatches-route-through
description: "Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Outbound Webhook Event Dispatches Route Through"
metadata:
  actual:
    adr_id: fd693b2a-4817-4be9-8b82-6f38576e5f56
    status: accepted
    candidate_group_id: 90449304-e7ce-49d2-9716-2f8f1705a710
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/api/views/**
      - lib/webhook/triggers/**
---

# Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Outbound Webhook Event Dispatches Route Through

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `lib/api/views/**`
- `lib/webhook/triggers/**`

## Context

- Multiple domain event triggers require dispatching notifications to external HTTP webhook endpoints when resource lifecycle events occur.
- Outbound notifications must adhere to organizational policies such as subscription status validation and event-type subscription filtering.
- Directly embedding HTTP delivery, signing, and error handling across individual event triggers produces code duplication and inconsistent delivery semantics.
- The codebase establishes a unified dispatch pipeline importing @/lib/webhook/send-webhooks alongside database queries and team pause checks.

## Problem Statement

Decentralized outbound webhook delivery across disparate domain handlers leads to duplicated HTTP transport logic, inconsistent payload signing, and failure to respect billing status gates. An architectural mechanism is required to standardize how domain triggers verify subscriber eligibility, query destination endpoints, and execute reliable webhook dispatching.

## Decision

- **R-FD693B2A-001** MUST: Outbound webhook event dispatches MUST route through the centralized @/lib/webhook/send-webhooks module rather than constructing direct HTTP requests or managing custom dispatch logic within domain handlers.

## Policy Block

In scope:

- All domain event triggers and API endpoints responsible for emitting outbound webhook notifications.
- Integration points where external notification delivery is initiated based on entity lifecycle changes.

Out of scope:

- Internal inter-service messaging or synchronous internal RPC mechanisms that do not communicate with external customer webhook endpoints.
- Inbound webhook ingestion handlers receiving events from external third-party providers.

Exceptions:

- **EXC-20-001** A domain event requires an isolated asynchronous worker pipeline with specialized transport requirements exceeding standard dispatch capabilities.
  Approval: Architecture Review Board
  Documentation: Document rationale and security review in the module architecture record.

## Rationale

- Centralizing delivery via @/lib/webhook/send-webhooks ensures uniform header creation, secret signing, and retry management across all event types.
- Co-locating subscription filtering via database query criteria and account status verification ensures inactive or unentitled teams cannot generate outbound traffic.
- Restricting query selections to endpoint identifiers, target URLs, and signing secrets minimizes database retrieval overhead and avoids exposing unnecessary credentials.

## Consequences

Positive:

- Standardizes outbound webhook payload delivery, signature computation, and error isolation within a single module.
- Enforces consistent billing cancellation and team pause checks prior to initiating external network calls.
- Reduces query overhead by selecting only essential webhook destination fields.

Negative:

- Couples all webhook trigger handlers to the internal dispatch module interface.
- Requires each trigger handler to explicitly coordinate account status checks and subscriber database queries before invoking dispatch.

## Alternatives

- Direct HTTP client invocation within individual domain event trigger handlers (rejected)
  Rejected because: Leads to fragmented error handling, inconsistent signing and header management, and duplicated transport logic across domain handlers.
  When valid: Valid only in isolated prototypes without shared delivery infrastructure or signing requirements.
- Asynchronous message broker queuing for all webhook events prior to dispatch handling (deferred)
  Rejected because: Adds infrastructure overhead when synchronous database filtering and direct module dispatch satisfy throughput requirements.
  When valid: Valid when outbound webhook traffic volume requires distributed queuing and background worker pools.

## Risks

- Handlers failing to perform the team pause check prior to dispatch could leak event notifications for suspended accounts.
  Mitigation: Enforce automated lint rules and unit test assertions that verify account pause status gating in all trigger pathways.
  Owner: engineering team
- Changes to the dispatch module signature or contract could break downstream trigger handlers across multiple domain areas.
  Mitigation: Maintain strict interface contracts and run comprehensive test suites across all trigger handlers during verification.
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
- Trigger implementations must assemble domain event payloads using minimal entity queries and delegate actual HTTP transmission to the centralized dispatch module.
- Webhook subscriber queries should filter active endpoints using array containment on the trigger list matching the specific event name.

## Continuation Context

Verify commands:

- Discover the test runner defined in the project repository configuration and execute the test suite covering webhook dispatch handlers.
- Discover the static analysis and linter scripts defined in the project manifest and execute them against outbound webhook trigger modules.
- Discover the type check script defined in the project workspace configuration and run it to verify type conformance across all webhook dispatch calls.

Accept when:

- All unit and integration tests covering webhook trigger handlers execute with zero failures.
- Type checking and static analysis validations pass without errors across all trigger and dispatch modules.

## Enforcement

- Verified by: Automated continuous integration test suites validating trigger execution and delivery suppression on paused accounts.
- Verified by: Static type analysis and peer code reviews for all pull requests modifying webhook dispatch paths.
- Violation handling: Pull requests bypassing the centralized dispatch module or omitting account pause verification will be rejected during automated checks and code review.
- Exception process: Exceptions require submission of an architectural change proposal detailing the specialized dispatch requirement, reviewed and approved by the Architecture Review Board.
