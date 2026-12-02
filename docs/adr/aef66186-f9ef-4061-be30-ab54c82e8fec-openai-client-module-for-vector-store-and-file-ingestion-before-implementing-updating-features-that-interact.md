---
version: 2
name: aef66186-f9ef-4061-be30-ab54c82e8fec-openai-client-module-for-vector-store-and-file-ingestion-before-implementing-updating-features-that-interact
description: "OpenAI Client Module for Vector Store and File Ingestion: Before Implementing Updating Features That Interact"
metadata:
  actual:
    adr_id: aef66186-f9ef-4061-be30-ab54c82e8fec
    status: accepted
    candidate_group_id: e6aeed5d-6538-4d6e-82c9-7e4f0c20748f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/ai/lib/**
---

# OpenAI Client Module for Vector Store and File Ingestion: Before Implementing Updating Features That Interact

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/ai/lib/**`

## Context

- Artificial intelligence features require vector stores and file ingestion pipelines to support retrieval-augmented generation across team and dataroom boundaries.
- Asynchronous document processing workers and vector store lifecycle handlers require consistent OpenAI API client access with uniform authentication and configuration.
- Direct ad-hoc instantiation of third-party API clients across distributed job handlers creates configuration drift and uncoordinated error handling.

## Problem Statement

Managing document embeddings and vector store indexing across background processing workers and service endpoints requires coordinated interactions with external AI platform APIs. Without a unified client module and strict calling conventions for vector stores and file resources, services risk inconsistent metadata handling, uncoordinated lifecycle deletions, and duplicated client configuration across processing pipelines.

## Decision

- **R-AEF66186-001** MUST: Before implementing or updating features that interact with the external AI client library, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and confirm API compatibility against official version documentation.

## Policy Block

In scope:

- All document processing workers, background ingestion triggers, and vector store lifecycle management services handling AI indexing.
- All internal services orchestrating OpenAI vector stores and assistant file uploads.

Out of scope:

- Local file storage operations and direct database queries that do not interact with vector indexing or AI file endpoints.
- Alternative external model providers that do not utilize vector store or assistant file storage APIs.

Exceptions:

- **EXC-20-001** A background pipeline requires specialized streaming or non-vector model endpoints where standard vector store client methods do not apply.
  Approval: Engineering Lead and AI Platform Owner
  Documentation: Document exception in the module design specification with reference to this ADR.

## Rationale

- Centralizing OpenAI SDK interactions through an internal client module ensures consistent credentials, transport configurations, and observability across both asynchronous background queues and synchronous service modules.
- Enforcing uniform vector store lifecycle methods prevents orphaned resources in the external platform by ensuring consistent file association, metadata tagging, and deletion semantics.
- Standardizing file ingestion with the assistants purpose parameter aligns document preprocessing pipelines across diverse file types including PDF, image, and spreadsheet formats.

## Consequences

Positive:

- Guarantees consistent configuration, authentication, and error handling across background processing jobs and vector store services.
- Prevents resource leaks and orphaned vector stores through explicit lifecycle deletion and cleanup conventions.
- Facilitates metadata traceability by attaching contextual attributes to vector store entities and files during creation.

Negative:

- Couples document indexing pipelines tightly to the OpenAI Vector Stores API structure.
- Requires strict synchronization between persistent database document version records and external file identifiers.
- Exposes background workers to external API rate limits and upstream schema shifts.

## Alternatives

- Ad-hoc direct OpenAI SDK instantiation per background job and service file (rejected)
  Rejected because: Leads to duplicate client configurations, inconsistent credential resolution, and fragmented error handling across modules.
  When valid: Only in standalone isolated scripts that do not run within the application platform architecture.
- Self-hosted vector database integration with custom embedding generation pipelines (rejected)
  Rejected because: Introduces significant operational overhead for hosting, scaling, and indexing infrastructure compared to managed external vector stores.
  When valid: When enterprise compliance mandates fully on-premises data isolation and disallows third-party cloud vector storage.

## Risks

- External API rate limiting or temporary outages during high-volume document ingestion.
  Mitigation: Implement background job retry mechanisms with exponential backoff and track processing progress in metadata.
  Owner: Engineering Team
- Divergence between external vector store state and database document version records upon partial processing failures.
  Mitigation: Persist external file identifiers to document version records immediately upon successful creation and verify file existence before re-uploading.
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
- Ensure all background trigger handlers pass document identifiers and version metadata when registering files in vector stores to support search filtering and attribution.
- Centralize vector store cleanup routines to guarantee that corresponding vector stores are deleted whenever parent team or dataroom entities are decommissioned.

## Continuation Context

Verify commands:

- echo "Discover project manifest and run unit and integration test suites for AI file processing and vector store modules"
- echo "Discover project linter and static analyzer configuration and verify that all external AI client imports use the centralized client module"

Accept when:

- All discovered automated tests for document processing and vector store operations pass without failure.
- Static analysis confirms that no service or worker instantiates unauthorized direct client instances bypassing the centralized module.

## Enforcement

- Verified by: Automated static analysis and linting rules in continuous integration pipelines.
- Verified by: Mandatory peer code review for any changes introducing AI client imports or vector store interactions.
- Violation handling: Automated continuous integration checks reject pull requests containing direct third-party client instantiations or unapproved vector store patterns.
- Violation handling: Engineers must refactor non-compliant implementations to import from the centralized module prior to merge approval.
- Exception process: Submit an architectural review request outlining the specialized API requirement, security review approval, and fallback strategy.
