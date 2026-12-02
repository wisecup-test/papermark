---
version: 2
name: cross-cutting-consumers-resend-library-inspect-reposit-d685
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

Scope: applies to `app/api/cron/welcome-user/**`, `ee/features/**`, `lib/emails/**`, `lib/integrations/**`.

These rules are ALWAYS ACTIVE for:
- Outbound transactional email dispatch, including user verification, authentication tokens, system notifications, and cron-triggered communications.
- Application services and background task handlers generating outbound electronic mail.

### Rules

- **R-D6853B0C-001** MUST: Consumers of the Resend library MUST inspect the repository resolution artifact to determine the exact resolved dependency version and verify API compatibility against official version-specific documentation prior to implementation.

### Verify

- Discover the repository dependency inspection scripts and execute the resolution verification workflow to confirm that the email client dependency matches the exact locked version.
- Discover and run the project static analysis and linting suites to ensure all outbound email modules import the authorized email client module.
- Discover and execute the project automated test suites to validate that email dispatch handlers correctly trigger delivery calls and handle transmission errors.

**Accept when:**

- All outbound transactional email dispatch modules import the centralized Resend client without introducing unapproved alternative email transports.
- Automated test suites and static analysis checks pass with zero unhandled email transmission errors or unauthorized dependency imports.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and module import boundary rules in continuous integration pipelines.
- Verified by: Peer code review for all pull requests modifying email dispatch functions or notification workflows.
- Violation handling: Pull requests containing unauthorized direct SMTP connections or alternative email provider clients will be blocked by continuous integration.
- Violation handling: Detected violations in existing code must be refactored to use the centralized email client module before merging.
- Exception process: Submit an architectural review request to the Platform Engineering Team detailing business or technical justification for alternative email dispatch mechanisms.
</enforcement>
