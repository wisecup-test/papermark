---
version: 2
name: c74d4a99-1262-4464-82b0-48048589e6fc-adoption-of-ee-features-ai-lib-trigger-module-for-asynchronous-ai-indexing-route-handlers-requiring-document-indexing-vector
description: "Adoption of @/ee/features/ai/lib/trigger Module for Asynchronous AI Indexing: Route Handlers Requiring Document Indexing Vector"
metadata:
  actual:
    adr_id: c74d4a99-1262-4464-82b0-48048589e6fc
    status: accepted
    candidate_group_id: ed1f7bbf-f977-47f8-8ed2-44450f7d7677
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - pages/api/teams/**
---

# Adoption of @/ee/features/ai/lib/trigger Module for Asynchronous AI Indexing: Route Handlers Requiring Document Indexing Vector

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `pages/api/teams/**`

## Context

- HTTP route handlers responsible for document management and dataroom curation require vector embeddings and AI indexing.
- Synchronous execution of vector store generation and document embedding during HTTP requests introduces prohibitive latency and risks request timeouts.
- The application isolates background job execution using the internal @/ee/features/ai/lib/trigger module across API route handlers.
- Failure in triggering background AI processing must be captured without rolling back successfully persisted database records.

## Problem Statement

Document and dataroom management endpoints must synchronize state with AI vector stores without blocking synchronous client responses or risking timeout failures. Direct synchronous indexing inside HTTP request lifecycles creates severe latency bottlenecks, exposes clients to upstream AI provider outages, and degrades database transaction performance. A standardized asynchronous background processing abstraction is necessary to reliably trigger indexing tasks while maintaining transactional integrity.

## Decision

- **R-C74D4A99-001** MUST: Route handlers requiring AI document indexing or vector store updates MUST dispatch these operations asynchronously via the @/ee/features/ai/lib/trigger module rather than executing them synchronously within the request lifecycle.

## Policy Block

In scope:

- All HTTP route handlers and API controllers that perform document creation, document updating, or dataroom curation involving AI capabilities.
- All service layers provisioning or synchronizing team and dataroom vector stores.

Out of scope:

- Read-only queries and document retrieval endpoints that do not modify or require AI indexing.
- Synchronous deterministic document validations and database transactions that do not interact with vector stores or AI services.

## Rationale

- Evidence across four API endpoints demonstrates consistent usage of the @/ee/features/ai/lib/trigger module to offload AI indexing operations.
- Decoupling AI vector operations through an asynchronous trigger prevents HTTP timeouts and ensures resilient background processing with retry capability.
- Encapsulating trigger logic behind an internal module isolates route handlers from underlying background queue and workflow engine implementation details.

## Consequences

Positive:

- HTTP response latencies remain low and predictable regardless of document size or embedding complexity.
- AI indexing failures do not invalidate successful document uploads or metadata persistence in the primary database.
- Standardizes dispatch error handling, logging, and background task observability across API routes.

Negative:

- Introduces eventual consistency where documents are visible in datarooms before vector indexing is finalized.
- Requires developers to monitor background job failure states outside the HTTP request lifecycle.
- Adds an architectural dependency on background task execution infrastructure.

## Alternatives

- Synchronous in-process AI indexing within HTTP request handlers (rejected)
  Rejected because: Document processing and vector store generation frequently exceed HTTP connection timeouts, severely impair user experience, and risk partial state failure if requests terminate prematurely.
  When valid: Acceptable only in isolated local test harnesses where background task execution infrastructure is unavailable.
- Direct invocation of external workflow SDKs inside individual API route handlers without an internal abstraction module (rejected)
  Rejected because: Coupling individual route handlers directly to external software development kits creates vendor lock-in, duplicates client configuration, and impedes centralized payload authorization and observability.
  When valid: Acceptable in small exploratory prototypes that lack shared infrastructure.

## Risks

- Trigger dispatch failure after database transaction commit leaves documents in an unindexed state without notifying clients.
  Mitigation: Enforce structured error logging and provide background reconciliation workers to detect and re-enqueue unindexed entities.
  Owner: engineering team
- Breaking contract changes between the trigger module and background workflow tasks during deployments.
  Mitigation: Enforce strict schema validation and backward compatibility checks on all trigger event payloads.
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
- When integrating document or dataroom lifecycle events with AI capabilities, import the trigger module directly from its internal library path rather than invoking external task runners directly.
- Ensure all trigger invocations are wrapped in error-handling blocks that capture failure events with contextual document and team identifiers while allowing the primary HTTP response to return successfully.

## Continuation Context

Verify commands:

- # Discover the project test runner from the dependency manifest and run integration suites for API route triggers
- # Discover the project static analysis tool and verify type contracts and import boundaries for the trigger module

Accept when:

- All API route handlers triggering AI indexing import the centralized @/ee/features/ai/lib/trigger module without direct external SDK couplings.
- Static type verification and unit test suites pass without errors when validating trigger dispatch error-handling paths.

## Enforcement

- Verified by: Automated static analysis and linting rules restricting direct external background task imports in route handlers.
- Verified by: Pull request code reviews verifying defensive error handling around all trigger dispatch calls.
- Violation handling: Pull requests containing synchronous AI indexing or unhandled trigger dispatch calls will be rejected during automated checks and code reviews.
- Violation handling: Violations in production code will require an immediate corrective patch to restore asynchronous processing.
- Exception process: Exceptions require written approval from the platform engineering architecture lead documenting reasons why asynchronous processing is non-viable.
