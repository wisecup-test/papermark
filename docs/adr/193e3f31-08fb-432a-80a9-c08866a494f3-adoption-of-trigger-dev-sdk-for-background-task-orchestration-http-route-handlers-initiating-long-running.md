---
version: 2
name: 193e3f31-08fb-432a-80a9-c08866a494f3-adoption-of-trigger-dev-sdk-for-background-task-orchestration-http-route-handlers-initiating-long-running
description: "Adoption of @trigger.dev/sdk for Background Task Orchestration: Http Route Handlers Initiating Long Running"
metadata:
  actual:
    adr_id: 193e3f31-08fb-432a-80a9-c08866a494f3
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

# Adoption of @trigger.dev/sdk for Background Task Orchestration: Http Route Handlers Initiating Long Running

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `ee/features/**`
- `lib/api/documents/**`
- `lib/trigger/**`
- `lib/utils/**`
- `pages/api/teams/**`
- `trigger.config.ts`

## Context

- Asynchronous workflows including file conversion, archive compilation, artificial intelligence indexing, and subscription operations require durable orchestration outside the request lifecycle.
- Synchronous HTTP handlers face execution timeouts and resource constraints when handling long-running, multi-step operations.
- Static analysis identifies widespread adoption of `@trigger.dev/sdk` across route handlers and task execution modules to coordinate background workflows and track task progress.

## Problem Statement

Long-running operations such as PDF conversion, file archiving, AI embeddings, and external service synchronization cannot reliably execute within synchronous HTTP request boundaries without risking timeouts, connection drops, and inconsistent execution state across distributed server instances.

## Decision

- **R-193E3F31-001** MUST: HTTP route handlers initiating long-running or multi-stage operations MUST dispatch the workflow asynchronously via `@trigger.dev/sdk` and return execution references rather than awaiting completion within the synchronous request lifecycle.

## Policy Block

In scope:

- All background jobs, asynchronous batch operations, and compute-heavy file transformations.
- API route handlers that trigger or monitor asynchronous background operations.
- Artificial intelligence document processing and archival workflows requiring incremental progress tracking.

Out of scope:

- Synchronous read and write operations that complete well within HTTP request timeouts.
- Purely in-memory synchronous data transformations that do not perform external I/O or long-running computations.

## Rationale

- Direct evidence across 36 files confirms consistent use of `@trigger.dev/sdk` to decouple asynchronous workloads from HTTP route handlers.
- Centralizing task execution and progress reporting via a unified client prevents fragmented ad-hoc queuing solutions across feature domains.
- Standardizing on task metadata interfaces enables uniform status tracking and polling patterns across client-facing endpoints.

## Consequences

Positive:

- Isolates long-running and resource-heavy processing from synchronous HTTP request boundaries.
- Provides standardized progress and status reporting across complex multi-step pipelines.
- Enables granular queue concurrency limits and durable retries without bespoke queue infrastructure.

Negative:

- Introduces an external runtime dependency for background task scheduling, queue coordination, and state persistence.
- Increases system complexity by shifting operations to an eventually consistent asynchronous model requiring status polling or notifications.
- Requires strict discipline around payload serialization and schema validation between dispatchers and task runners.

## Alternatives

- Synchronous execution within request-response handlers (rejected)
  Rejected because: Long-running operations such as document conversion, artificial intelligence processing, and archive creation exceed execution timeouts and degrade client responsiveness.
  When valid: Operations that execute in under one hundred milliseconds and require immediate synchronous response data.
- In-memory process queues and background timers (rejected)
  Rejected because: In-memory queues fail across ephemeral compute instances and do not provide persistent run tracking, retry semantics, or cross-instance concurrency controls.
  When valid: Single-instance standalone environments with no need for state persistence across restarts.

## Risks

- Outage or network degradation of the orchestration platform can impact background task triggering and execution.
  Mitigation: Implement resilient retry policies, error handling handlers, and circuit breakers for external service dispatch.
  Owner: engineering team
- Schema drift between task dispatch payloads and background task handler expectations can cause runtime job failures.
  Mitigation: Enforce strict schema validation on task inputs and outputs using versioned schema contracts across boundaries.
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
- Define background tasks with granular metadata tracking to provide clients with incremental execution stage visibility.
- Configure shared queue definitions with explicit concurrency limits to prevent resource exhaustion during burst workloads.
- Ensure all task inputs and outputs are strictly serializable and decoupled from ephemeral server runtime instances.

## Continuation Context

Verify commands:

- Discover the project verification scripts in the repository manifest and execute type checking across all background task definitions and invocation routes.
- Discover and execute the test runner to validate task triggering, queue interactions, and status polling endpoints against test assertions.
- Discover the repository linting scripts and run static analysis to confirm compliance with background task schema and metadata conventions.

Accept when:

- All asynchronous task declarations and dispatch locations pass static type verification with zero unresolved types against the resolved library interfaces.
- API endpoints initiating long-running workflows return task run references and execute without blocking request lifecycles.
- Task status tracking endpoints successfully retrieve run state without direct execution coupling.

## Enforcement

- Verified by: Automated build and static analysis pipelines verifying library imports and task invocation signatures.
- Verified by: Peer code review confirming background tasks use the standardized orchestration client and centralized queues.
- Verified by: Automated test suites validating task triggering and status polling contracts.
- Violation handling: Pull requests introducing unapproved asynchronous queue clients or bypassing background task conventions will be blocked by automated checks.
- Violation handling: Non-compliant asynchronous implementations flagged during review must be refactored to use the standardized background task client before deployment.
- Violation handling: Direct synchronous execution of heavy background workloads within route handlers must be migrated to task queues upon discovery.
- Exception process: Submit an architectural exception request documenting why background orchestration via the standardized client is impractical for the specific use case.
- Exception process: Obtain formal approval from architectural deciders before introducing alternative asynchronous execution mechanisms.
- Exception process: Record any granted exceptions with expiration milestones in architectural review tracking.
