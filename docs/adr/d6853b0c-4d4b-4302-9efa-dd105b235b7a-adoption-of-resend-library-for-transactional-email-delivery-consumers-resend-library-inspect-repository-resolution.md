---
version: 2
name: d6853b0c-4d4b-4302-9efa-dd105b235b7a-adoption-of-resend-library-for-transactional-email-delivery-consumers-resend-library-inspect-repository-resolution
description: "Adoption of Resend Library for Transactional Email Delivery: Consumers Resend Library Inspect Repository Resolution"
metadata:
  actual:
    adr_id: d6853b0c-4d4b-4302-9efa-dd105b235b7a
    status: accepted
    candidate_group_id: aac65b6e-9a72-44c7-a03e-4bbc1fe4cd39
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/api/cron/welcome-user/**
      - ee/features/**
      - lib/emails/**
      - lib/integrations/**
---

# Adoption of Resend Library for Transactional Email Delivery: Consumers Resend Library Inspect Repository Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/api/cron/welcome-user/**`
- `ee/features/**`
- `lib/emails/**`
- `lib/integrations/**`

## Context

- Transactional email dispatch occurs across multiple domain areas, including user authentication, data room activities, billing renewals, export notifications, and scheduled background jobs.
- Direct disparate email delivery mechanisms across multiple subsystems would create inconsistent error handling, fragmented authentication credential management, and divergent observability.
- The codebase standardizes on a unified Resend client module to handle all outbound electronic mail delivery across both core and enterprise feature domains.
- Observed usage across 37 files demonstrates a consistent pattern of pairing the email client with dedicated email template components and runtime environment checks.

## Problem Statement

Dispersed application modules and background worker routes require a unified, reliable mechanism for dispatching transactional notifications, account verifications, and system alerts. Without a standardized email delivery client, individual feature modules risk introducing fragmented delivery mechanisms, inconsistent error handling, divergent configuration sources, and uncoordinated outbound transmission behaviors.

## Decision

- **R-D6853B0C-001** MUST: Consumers of the Resend library MUST inspect the repository resolution artifact to determine the exact resolved dependency version and verify API compatibility against official version-specific documentation prior to implementation.

## Policy Block

In scope:

- Outbound transactional email dispatch, including user verification, authentication tokens, system notifications, and cron-triggered communications.
- Application services and background task handlers generating outbound electronic mail.

Out of scope:

- Inbound email ingestion, webhook parsing, and mail receiving pipelines.
- Client-side browser rendering of preview interfaces without outbound network dispatch.

Exceptions:

- **EXC-20-001** Local integration test suites requiring mock mail sinks or disconnected network operation.
  Approval: Principal Architect or Core Infrastructure Team
  Documentation: Document mock transport configurations within test suite setup documentation.

## Rationale

- Standardizing outbound email communication on Resend provides a cohesive delivery API across notification dispatchers, enterprise feature workflows, and scheduled cron routes.
- Centralizing email dispatch through a single client module ensures consistent error logging, runtime environment configuration enforcement, and simplified credential governance across all 37 calling files.
- Decoupling email transmission via the client library from template component rendering preserves clean architectural boundaries between presentation markup and transport infrastructure.

## Consequences

Positive:

- Unified email delivery interface across all core and enterprise application domains.
- Centralized governance of email service credentials and runtime environment configuration.
- Consistent error logging and failure handling across all outbound message dispatch points.
- Clean separation between email template presentation components and delivery infrastructure.

Negative:

- Architectural lock-in to the Resend API and delivery ecosystem for all transactional messaging.
- Network latency overhead from third-party API communication during synchronous dispatch if not queued asynchronously.
- Potential service disruption across all notification channels if the external email delivery provider experiences downtime.

## Alternatives

- Direct SMTP transport via internal mail transfer agents (rejected)
  Rejected because: Managing raw SMTP connections increases infrastructure operational overhead, requires complex connection pool management, and lacks native integration with modern component-based email template systems.
  When valid: Valid in air-gapped on-premises deployments where external API connectivity is strictly prohibited by security policy.
- Multi-vendor email provider abstraction layer with runtime fallback (rejected)
  Rejected because: Introduces unnecessary abstraction complexity and maintenance burden for transactional delivery needs that are reliably served by a single specialized provider.
  When valid: Valid when contract SLA requirements mandate automated multi-cloud failover across distinct email delivery vendors.

## Risks

- External email delivery API outages or rate limit exhaustion can cause dropped or delayed transactional messages.
  Mitigation: Implement background job retry mechanisms and verify queue-backed asynchronous dispatch for high-volume notification routes.
  Owner: Core Infrastructure and Platform Engineering Teams
- Unintentional delivery of test or staging emails to real users due to misconfigured runtime environment parameters.
  Mitigation: Enforce runtime environment validation rules that inhibit external dispatch in non-production environments.
  Owner: Security and Platform Engineering Teams

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Wrap all outbound client invocations in try-catch error boundary blocks to ensure transmission failures are logged and do not cause unhandled runtime exceptions in caller flows.
- Organize notification dispatch helpers by feature domain while importing the shared delivery client module, keeping template rendering logic separate from transport logic.

## Continuation Context

Verify commands:

- Discover the repository dependency inspection scripts and execute the resolution verification workflow to confirm that the email client dependency matches the exact locked version.
- Discover and run the project static analysis and linting suites to ensure all outbound email modules import the authorized email client module.
- Discover and execute the project automated test suites to validate that email dispatch handlers correctly trigger delivery calls and handle transmission errors.

Accept when:

- All outbound transactional email dispatch modules import the centralized Resend client without introducing unapproved alternative email transports.
- Automated test suites and static analysis checks pass with zero unhandled email transmission errors or unauthorized dependency imports.

## Enforcement

- Verified by: Automated static analysis and module import boundary rules in continuous integration pipelines.
- Verified by: Peer code review for all pull requests modifying email dispatch functions or notification workflows.
- Violation handling: Pull requests containing unauthorized direct SMTP connections or alternative email provider clients will be blocked by continuous integration.
- Violation handling: Detected violations in existing code must be refactored to use the centralized email client module before merging.
- Exception process: Submit an architectural review request to the Platform Engineering Team detailing business or technical justification for alternative email dispatch mechanisms.
