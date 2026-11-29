---
version: 2
name: cross-cutting-terminal-job-states-including-completion-42ec
description: "Adoption of @/lib/redis-download-job-store for Asynchronous Download State Management: Terminal Job States Including Completion Expiration"
metadata:
  actual:
    adr_id: 42ecc120-6e70-4c01-938f-59f25e01b085
    status: accepted
    candidate_group_id: e7930c4c-ecc2-41a3-8358-337794c05356
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/datarooms/**
      - pages/api/links/download/**
---

# Adoption of @/lib/redis-download-job-store for Asynchronous Download State Management: Terminal Job States Including Completion Expiration

Scope: applies to `components/datarooms/**`, `pages/api/links/download/**`.

These rules are ALWAYS ACTIVE for:
- Asynchronous file export, bulk download generation, and folder packaging workflows.
- Client progress monitoring components interacting with background download jobs.

### Rules

- **R-42ECC120-001** MUST: Terminal job states including completion, expiration, and unrecoverable failure MUST record definitive status flags in the store to allow clean client modal dismissal and state eviction.

### Verify

- Discover the project verification runner from the repository configuration and execute the static analysis suite against modules importing @/lib/redis-download-job-store.
- Discover the repository test runner from the workspace manifest and execute the test suite covering download job state persistence and retrieval.

**Accept when:**

- Static analysis validates that all asynchronous download endpoints and progress presentation components interface with download state through @/lib/redis-download-job-store.
- Automated test suites for bulk and folder download flows pass cleanly with verified state transitions and error handling.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated linting and static analysis checks.
- Verified by: Pull request peer code review for download endpoints and UI components.
- Violation handling: Reject code contributions that implement custom or unshared job tracking mechanisms outside @/lib/redis-download-job-store.
- Violation handling: Flag unmanaged polling implementations during review for remediation.
- Exception process: Submit an architectural review request outlining why synchronous streaming or alternative persistence is required.
- Exception process: Obtain explicit sign-off from the technical lead prior to merging alternative download coordination patterns.
</enforcement>
