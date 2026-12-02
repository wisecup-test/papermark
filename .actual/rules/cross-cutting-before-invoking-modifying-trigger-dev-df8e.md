---
version: 2
name: cross-cutting-before-invoking-modifying-trigger-dev-df8e
description: "Adoption of @trigger.dev/sdk for Background Task Orchestration: Before Invoking Modifying Trigger Dev Sdk"
metadata:
  actual:
    adr_id: df8e0c05-2c7b-47ac-a250-6705cc8a85ea
    status: accepted
    candidate_group_id: 6df65b97-5693-49fd-b485-902ea3d143c3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - lib/api/documents/**
      - lib/trigger/**
      - lib/utils/**
      - pages/api/teams/**
      - trigger.config.ts
---

# Adoption of @trigger.dev/sdk for Background Task Orchestration: Before Invoking Modifying Trigger Dev Sdk

Scope: applies to `app/**`, `ee/features/**`, `lib/api/documents/**`, `lib/trigger/**`, `lib/utils/**`, `pages/api/teams/**`, `trigger.config.ts`.

These rules are ALWAYS ACTIVE for:
- All background jobs, asynchronous batch operations, and compute-heavy file transformations.
- API route handlers that trigger or monitor asynchronous background operations.
- Artificial intelligence document processing and archival workflows requiring incremental progress tracking.

### Rules

- **R-DF8E0C05-001** MUST: Before invoking or modifying `@trigger.dev/sdk` task definitions or dispatch clients, the consumer MUST inspect the repository lock artifact to determine the exact resolved library version and adhere strictly to its documented interfaces.

### Verify

- Discover the project verification scripts in the repository manifest and execute type checking across all background task definitions and invocation routes.
- Discover and execute the test runner to validate task triggering, queue interactions, and status polling endpoints against test assertions.
- Discover the repository linting scripts and run static analysis to confirm compliance with background task schema and metadata conventions.

**Accept when:**

- All asynchronous task declarations and dispatch locations pass static type verification with zero unresolved types against the resolved library interfaces.
- API endpoints initiating long-running workflows return task run references and execute without blocking request lifecycles.
- Task status tracking endpoints successfully retrieve run state without direct execution coupling.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated build and static analysis pipelines verifying library imports and task invocation signatures.
- Verified by: Peer code review confirming background tasks use the standardized orchestration client and centralized queues.
- Verified by: Automated test suites validating task triggering and status polling contracts.
- Violation handling: Pull requests introducing unapproved asynchronous queue clients or bypassing background task conventions will be blocked by automated checks.
- Violation handling: Non-compliant asynchronous implementations flagged during review must be refactored to use the standardized background task client before deployment.
- Violation handling: Direct synchronous execution of heavy background workloads within route handlers must be migrated to task queues upon discovery.
- Exception process: Submit an architectural exception request documenting why background orchestration via the standardized client is impractical for the specific use case.
- Exception process: Obtain formal approval from architectural deciders before introducing alternative asynchronous execution mechanisms.
- Exception process: Record any granted exceptions with expiration milestones in architectural review tracking.
</enforcement>
