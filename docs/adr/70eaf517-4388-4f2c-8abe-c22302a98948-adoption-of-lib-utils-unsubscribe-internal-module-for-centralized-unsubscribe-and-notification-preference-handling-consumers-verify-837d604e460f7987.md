---
version: 2
name: 70eaf517-4388-4f2c-8abe-c22302a98948-adoption-of-lib-utils-unsubscribe-internal-module-for-centralized-unsubscribe-and-notification-preference-handling-consumers-verify-837d604e460f7987
description: "Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Consumers Verify Repository Dependency Manifests Inspect"
metadata:
  actual:
    adr_id: 70eaf517-4388-4f2c-8abe-c22302a98948
    status: accepted
    candidate_group_id: 0abe6eb0-70c8-4af1-8032-940fdf412f57
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversations/api/**
      - lib/emails/**
      - pages/api/**
---

# Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Consumers Verify Repository Dependency Manifests Inspect

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/conversations/api/**`
- `lib/emails/**`
- `pages/api/**`

## Context

- Multiple application services dispatch outbound notifications, including digest summaries, direct messaging alerts, and yearly summaries.
- Recipients require standardized mechanisms to update notification preferences or unsubscribe from specific communication streams in accordance with legal and privacy requirements.
- Independent routes and background workers previously risked duplicating token verification and suppression checks across disparate feature boundaries.

## Problem Statement

Fragmented implementations of notification unsubscription and preference checking across background email processors and public endpoints lead to divergent suppression enforcement, increased risk of non-compliance with privacy regulations, and maintenance overhead from duplicated cryptographic token handling.

## Decision

- **R-70EAF517-001** MUST: Consumers MUST verify repository dependency manifests and inspect the lock file artifact to ensure all runtime dependencies supporting internal utility modules are pinned to exact resolved versions prior to implementation.

## Policy Block

In scope:

- Notification preference API endpoints managing viewer or user communication frequencies
- Unsubscribe webhook and HTTP route handlers processing suppression requests
- Asynchronous background workers and services dispatching email or message notifications

Out of scope:

- Direct administrative notifications and critical security alert dispatchers requiring unconditional delivery
- Internal inter-service telemetry and operational monitoring events

Exceptions:

- **EXC-20-001** Mandatory legal or transactional system notices that recipients cannot opt out of by regulation
  Approval: Security and Legal Compliance Teams
  Documentation: Document statutory exemption requirements and operational rationale in the service registry

## Rationale

- Centralizing unsubscription and preference calculations within a single internal module ensures consistent enforcement of compliance policies across asynchronous notification workers and public HTTP endpoints.
- Reusing an authoritative utility module across all communication domains eliminates security risks stemming from divergent token generation or incomplete recipient suppression.
- Coordinating preference mutations with schema validation ensures relational preference stores maintain integrity across diverse notification channels.

## Consequences

Positive:

- Guarantees unified unsubscription token verification and suppression rules across all dispatching services.
- Reduces regulatory compliance exposure by preventing unwanted email delivery to suppressed recipients.
- Standardizes data validation and persistence patterns across multiple API preference endpoints.

Negative:

- Creates an internal dependency where changes to the unsubscribe utility contract can affect multiple notification pipelines.
- Requires new notification dispatch workflows to explicitly wire preference suppression checks into processing loops.

## Alternatives

- Inline unsubscription token handling within each independent notification route and dispatch worker (rejected)
  Rejected because: Duplicating cryptographic token generation and suppression queries across multiple routes leads to inconsistent validation logic and compliance risks.
  When valid: Prototyping isolated proof-of-concept features without external notification delivery.
- Third-party hosted preference management and unsubscription external service (rejected)
  Rejected because: Introduces external network latency and unnecessary operational dependencies for core application preference storage.
  When valid: Large enterprise multi-tenant organizations requiring third-party marketing preference federation.

## Risks

- Breaking changes in the shared unsubscribe module interface could disrupt asynchronous notification queues and API endpoints simultaneously
  Mitigation: Maintain strict unit and contract testing suites for utility exports and follow semantic contract evolution
  Owner: Core Engineering Team
- Omission of suppression checks in new asynchronous message dispatchers resulting in unwanted communications
  Mitigation: Enforce automated integration tests verifying suppression honoring before message transmission
  Owner: Feature Engineering Teams

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Developers implementing notification dispatchers must import the centralized unsubscribe module to generate signed suppression links and verify recipient preference states.
- Endpoint handlers accepting preference mutations must parse incoming payloads against shared notification preference validation schemas prior to executing database updates.

## Continuation Context

Verify commands:

- Discover and run the project's static analysis test suite to verify imports of the centralized unsubscribe module in all notification and unsubscription endpoints.
- Discover and execute the automated test runner targeting notification dispatch and unsubscribe preference test suites.
- Discover and run repository typecheck scripts to confirm interface compatibility across all modules consuming the unsubscribe utility.

Accept when:

- All notification dispatchers and preference update endpoints route suppression checks and token handling through the centralized unsubscribe utility without inline duplication.
- Automated unit and integration test suites for unsubscribe token validation and preference persistence pass with zero failures.
- Static analysis and type validation checks complete with zero errors across all modules consuming the unsubscribe utility.

## Enforcement

- Verified by: Automated continuous integration pipelines validating static analysis and test suite execution
- Verified by: Peer code reviews mandatory for any changes touching notification dispatch pipelines or preference routes
- Violation handling: Pull requests introducing ad-hoc unsubscription logic or bypassing centralized suppression utilities are blocked from merging
- Violation handling: Discovered regressions require immediate remediation and test coverage additions before deployment
- Exception process: Submit an architectural review request with written legal or technical justification for non-standard notification handling to the core engineering team.
